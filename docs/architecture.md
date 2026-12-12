# AgentOps architecture

Diagrams for the system described in [how-it-works.md](how-it-works.md). They are written in Mermaid, so GitHub renders them and they diff like code. Every box maps to a file in `src/agent_ops/`.

1. [System view](#1-system-view): what runs, and what talks to what
2. [Request pipeline](#2-request-pipeline): every way a request can be denied, held or routed
3. [Human-approval sequence](#3-human-approval-sequence): what happens to an escalated request
4. [Hexagonal layout](#4-hexagonal-layout): why the core knows nothing about FastAPI or APISIX
5. [Council decision logic](#5-council-decision-logic)
6. [Failure modes](#6-failure-modes)
7. [Known limits](#7-known-limits)

## 1. System view

```mermaid
flowchart LR
  subgraph callers["Callers"]
    agent["Agent or MCP client"]
    reviewer["Human reviewer"]
  end

  subgraph agentops["AgentOps container :8000 (FastAPI)"]
    api["api/app.py<br/>routes, DI wiring"]
    pipeline["domain/gateway.py<br/>GatewayPipeline"]
    council["council/<br/>LangGraph graph"]
    limits[("RateLimiter, SpendLedger<br/>in memory")]
    approvals[("ApprovalStore<br/>in memory, bounded")]
  end

  cfg[/"agentops.yaml<br/>spec v1.1"/]
  guard["LLM Guard :8080<br/>PII, injection, toxicity"]
  qdrant[("Qdrant :6333<br/>audit trail")]
  apisix["APISIX :9080<br/>edge router"]
  etcd[("etcd<br/>APISIX config")]
  upstream["Upstream tools and services"]
  litellm["LiteLLM :4000"]
  ollama["Ollama :11434"]

  agent -->|"POST /gateway/process"| api
  reviewer -->|"POST /governance/approvals/{id}/decision"| api
  api --> pipeline
  pipeline --> limits
  pipeline --> approvals
  pipeline --> council
  pipeline -->|"verify payload and output"| guard
  pipeline -->|"route approved request"| apisix
  api -->|"log every decision"| qdrant
  apisix --> upstream
  apisix --- etcd
  cfg -.->|"loaded at start, POST /config/reload"| pipeline
  council -.->|"planned: LLM reasoning"| litellm
  litellm -.-> ollama
```

Solid arrows exist in the code today. Dashed arrows are configuration or planned work (see [Known limits](#7-known-limits)).

## 2. Request pipeline

Cheap, deterministic checks run first, so the LLM-backed phases only see traffic that survived them.

```mermaid
flowchart TD
  start(["POST /gateway/process"]) --> known{"Known agent?"}
  known -- no --> deny
  known -- yes --> enabled{"Kill switch off?<br/>enabled: true"}
  enabled -- no --> deny
  enabled -- yes --> authn{"Token ok, when a<br/>credential is configured?"}
  authn -- no --> deny
  authn -- yes --> allow_lists{"Destination and tool<br/>on the allow-lists?"}
  allow_lists -- no --> deny
  allow_lists -- yes --> budget{"Rate limit, transaction cap,<br/>daily spend cap ok?"}
  budget -- no --> deny

  budget -- yes --> scan["Phase 1: LLM Guard scan"]
  scan --> scan_ok{"Threat at or above<br/>security_threshold?"}
  scan_ok -- "yes, enforce mode" --> deny
  scan_ok -- "scanner down, fail_closed" --> deny
  scan_ok -- "no, or fail_open, or monitor" --> verdict["Phase 2: council verdict"]

  verdict --> mode{"Monitor mode?"}
  mode -- yes --> dry["Route anyway and record<br/>would_decision"]
  mode -- no --> decision{"Decision"}
  decision -- DENY --> deny
  decision -- ESCALATE --> queue["Phase 3: hold in ApprovalStore"]
  decision -- ALLOW --> route["Phase 4: route via APISIX"]
  queue -. "human approves" .-> route
  queue -. "human rejects, or on_timeout: deny" .-> deny

  route --> out{"verify_responses?"}
  out -- yes --> scan_out["Scan response, flag if unsafe"]
  out -- no --> commit
  scan_out --> commit["Commit spend to SpendLedger"]
  commit --> done(["Response, audit entry in Qdrant"])
  dry --> done
  deny(["DENY: audit entry, 403"])
```

Two properties worth noting:

- **Spend is committed after routing**, so a blocked or failed request never consumes budget.
- **Allow-lists and the kill switch stay enforced in monitor mode.** You can dry-run the detectors, not the identity policy.

## 3. Human-approval sequence

An ESCALATE is never auto-routed. The held request waits for a reviewer, or for the timeout policy to settle it.

```mermaid
sequenceDiagram
  autonumber
  participant A as Agent
  participant G as GatewayPipeline
  participant C as Council
  participant S as ApprovalStore
  participant H as Reviewer
  participant R as APISIX

  A->>G: POST /gateway/process
  G->>G: gate, limits, LLM Guard scan
  G->>C: evaluate_request
  C-->>G: ESCALATE (moderate risk)
  G->>S: create(request, validation, analysis)
  G-->>A: held, approval id

  alt reviewer approves in time
    H->>G: POST /governance/approvals/{id}/decision (approve)
    G->>S: resolve(approved)
    G->>R: route the exact held request
    R-->>G: upstream response
    G-->>H: ALLOW, route result
  else reviewer rejects
    H->>G: decision (reject)
    G->>R: block_request
    G-->>H: DENY, reason names the reviewer
  else timeout_minutes elapses
    H->>G: first touch of the lapsed approval
    G->>S: settle lazily with on_timeout (deny by default)
    G-->>H: settled by timeout policy
  end
```

The queue is bounded (`max_size=500`, oldest-first eviction marked expired), so a flood of escalate-worthy payloads cannot exhaust memory.

## 4. Hexagonal layout

`domain/` imports nothing from FastAPI, APISIX, Qdrant or LangChain. It depends on three abstract ports. Concrete adapters are wired in one file, `api/dependencies.py`.

```mermaid
flowchart LR
  subgraph driving["Driving side"]
    http["api/app.py<br/>FastAPI routes"]
  end

  subgraph core["domain/ (framework-free)"]
    pipeline["GatewayPipeline"]
    cfgm["config.py<br/>agentops.yaml parsing"]
    enf["enforcement.py<br/>RateLimiter, SpendLedger"]
    appr["approvals.py<br/>ApprovalStore"]
  end

  subgraph ports["interfaces/ (ports, ABCs)"]
    pv["SecurityVerifierInterface"]
    pc["CoreGatewayValidatorInterface"]
    pr["APIRouterInterface"]
  end

  subgraph adapters["Adapters"]
    a1["adapters/llm_guard_verifier.py"]
    a2["council/validator_council.py<br/>LangGraph"]
    a3["adapters/apisix_router.py"]
    a4["adapters/qdrant_logger.py"]
  end

  wiring["api/dependencies.py<br/>the only place that picks adapters"]

  http --> pipeline
  pipeline --> cfgm
  pipeline --> enf
  pipeline --> appr
  pipeline --> pv
  pipeline --> pc
  pipeline --> pr
  a1 -.implements.-> pv
  a2 -.implements.-> pc
  a3 -.implements.-> pr
  wiring -.constructs.-> a1
  wiring -.constructs.-> a2
  wiring -.constructs.-> a3
  http --> a4
```

Every port has a stub in `tests/`. The adversarial end-to-end tests replay attack strings through the real pipeline with only the network I/O replaced.

## 5. Council decision logic

The LangGraph graph is linear: `risk_agent -> context_agent -> arbiter -> END`. Thresholds live in `agentops.yaml`, not in code.

```mermaid
flowchart TD
  in(["Request + LLM Guard analysis"]) --> risk["risk_agent<br/>score from verifier flags,<br/>confidence, risky patterns"]
  risk --> ctx["context_agent<br/>check payload against<br/>validation_council.rules"]
  ctx --> arb{"arbiter"}
  arb -- "context violation" --> d["DENY"]
  arb -- "risk > deny_risk" --> d
  arb -- "escalate_risk < risk <= deny_risk" --> e["ESCALATE"]
  arb -- "risk <= escalate_risk" --> a["ALLOW"]
```

Raising `escalate_risk` shrinks the human queue in a noisy deployment without touching code.

## 6. Failure modes

| Failure | `fail_closed` (default) | `fail_open` | Monitor mode |
|---|---|---|---|
| LLM Guard unreachable | Request blocked | Continues to council, infrastructure flag kept in the audit trail | Continues, decision recorded as `would_decision` |
| Qdrant unavailable | Gateway starts, audit logging disabled with a warning | same | same |
| Approval not reviewed in time | `on_timeout: deny` settles it | `on_timeout: allow` if configured | n/a |
| Unknown agent, tool or destination | DENY | DENY | DENY (identity policy is never dry-run) |

## 7. Known limits

Stated plainly, because they decide what to build next.

- **Single node.** `RateLimiter`, `SpendLedger` and `ApprovalStore` are in memory. The `check / record / resolve` shape is deliberately small so a Redis implementation can replace them without touching the pipeline.
- **The council is heuristic today.** The risk and context nodes score with flags and keyword rules. Routing their reasoning through LiteLLM to a local model is the planned extension point (dashed in the system view).
- **No MCP transport yet.** Tool calls are governed through `metadata.tool_name` and `mcp_tools_allowed`. Serving the gateway as a real MCP endpoint is on the roadmap in [STATE.md](../STATE.md).
