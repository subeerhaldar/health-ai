# Report D – Architecture Risk Register & Report E – Target Architecture

---

# Report D – Architecture Risk Register

Probabilities and impacts are rated `Low / Medium / High / Critical` assuming exposure beyond a local developer laptop.

| ID | Risk Description | Root Cause (Code Evidence) | OWASP / Std | Prob. | Impact | Severity | Mitigation | Verification Method |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **R-01** | **Unauthorized PHI access & role impersonation** | Zero AuthN/AuthZ across Gateway, SignalR, MCP, RAG, Workflows; raw client `role`/`userId` injected into system prompt ([SessionChatHistoryService.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Services/SessionChatHistoryService.cs#L15-L18)). | LLM01 / LLM06 / ASI03 / DPDP | High | Critical | **Critical** | OIDC/OAuth 2.1 JWT at Gateway & all services; RBAC/ABAC claims; remove client-supplied `role`; enforce consent & patient-context checks in tool filter. | Integration auth tests (401/403), cross-patient IDOR tests, pen-test. |
| **R-02** | **Cross-origin credential hijacking (CSRF / CSWSH)** | `SetIsOriginAllowed(_ => true)` + `AllowCredentials()` in [gateway/Program.cs](file:///d:/Code/health-ai/gateway/Program.cs#L10-L13) and [Orchestrator.Api/Program.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Program.cs#L56-L59). | OWASP API / Web | High | High | **Critical** | Restrict CORS to explicit origin allowlist; enforce SignalR auth header / token & `Origin` validation. | Automated HTTP/WebSocket origin rejection tests. |
| **R-03** | **PHI leakage to unvetted free-tier LLM provider** | Raw patient records & IDs sent to OpenRouter `:free` models with no DPA/BAA/ZDR or PII masking ([Orchestrator.Api/appsettings.json](file:///d:/Code/health-ai/src/Orchestrator.Api/appsettings.json#L10)). | LLM02 / DPDP / HIPAA | High | Critical | **Critical** | Replace `:free` tier with enterprise DPA/BAA model endpoints (or self-hosted); add PHI pseudonymization & log scrubbing before egress. | DLP/egress inspection tests & contract review. |
| **R-04** | **Unsafe autonomous clinical write actions** | `ScheduleAppointmentAsync` & `RequestPrescriptionRefillAsync` fire immediately with no HITL confirmation or allergy/interaction checks ([WorkflowPlugin.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Plugins/WorkflowPlugin.cs)). | LLM06 / ASI02 / ASI09 | High | Critical | **Critical** | Require explicit clinician/user approval card + deterministic drug-allergy/interaction gate + signed action token before publishing saga commands. | End-to-end HITL tests; verify zero state mutation without approval token. |
| **R-05** | **Silent data fabrication & timezone corruption in scheduling** | Unparseable dates silently schedule `UtcNow.AddDays(7)`; `SpecifyKind(..., Utc)` drops offsets ([WorkflowPlugin.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Plugins/WorkflowPlugin.cs#L25-L31)). | LLM09 / Clinical Correctness | High | High | **High** | Reject invalid/ambiguous dates and ask for clarification; use `DateTimeOffset` preserving caller timezone. | Unit tests covering invalid, relative, DST, and offset-bearing dates. |
| **R-06** | **RAG crashes & silent vector corruption** | `vector(1024)` schema vs 384-dim constant fallback in [OpenRouterEmbeddingService.cs](file:///d:/Code/health-ai/src/RagService.Api/Services/OpenRouterEmbeddingService.cs#L62); HNSW bypassed by `ToListAsync()` ([RagService.Api/Program.cs](file:///d:/Code/health-ai/src/RagService.Api/Program.cs#L86)). | LLM08 / Availability | High | High | **High** | Push cosine query to PostgreSQL `pgvector`; enforce dimension assertion; remove constant mock fallback; fail closed with circuit breaker. | Integration test against real `pgvector` container + simulated provider outage test. |
| **R-07** | **Outdated/hallucinated clinical guidance & missed emergencies** | No guideline version/effective date, no similarity threshold, no citation grounding check, no emergency red-flag triage detector. | LLM09 / Clinical Safety | High | Critical | **Critical** | Deterministic red-flag escalation gate; add `EffectiveDate`/`Version`/`Authority`; distance cutoff; verified inline citations; persistent CDS disclaimer. | Red-flag triage test suite + RAG faithfulness/abstention evals. |
| **R-08** | **Indirect prompt injection & agent goal hijack** | Untrusted RAG chunks and EHR strings fed directly into LLM prompt; raw `patientId` interpolated into URL paths ([PatientDataPlugin.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Plugins/PatientDataPlugin.cs#L20,L31)). | LLM01 / ASI01 / SSRF | Medium | Critical | **Critical** | Strict ID validation + `Uri.EscapeDataString`; delimit untrusted tool/RAG outputs; disable write tools when processing untrusted external content; run prompt-injection red-team suite. | Adversarial injection regression suite (Promptfoo/Garak) & SSRF tests. |
| **R-09** | **Stuck workflows & lost clinical audit trail** | Sagas publish no downstream commands and have no consumers; no Outbox/Inbox or concurrency token; `SetCompletedWhenFinalized()` deletes completed saga rows ([AppointmentSchedulingSaga.cs](file:///d:/Code/health-ai/src/WorkflowEngine.Api/Sagas/AppointmentSchedulingSaga.cs#L56)). | Reliability / Compliance | High | High | **High** | Add MassTransit EF Core Outbox/Inbox, optimistic concurrency (`xmin`), timeouts/DLQ, real consumers, and separate append-only audit table. | Chaos/duplicate-message tests + verify audit rows survive saga completion. |
| **R-10** | **Unbounded RAM/token consumption & DoS** | In-memory unbounded `ConcurrentDictionary` ([SessionChatHistoryService.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Services/SessionChatHistoryService.cs#L8)), no rate limiting, no max tool-loop bound, no `CancellationToken`. | LLM10 / ASI10 | High | High | **High** | Externalize sessions to Redis with TTL; add YARP rate limiting, token budgets, `MaximumAutoInvokeAttempts`, and request timeouts. | Load test + runaway-loop/token-budget test. |
| **R-11** | **EOL runtime & unpatched dependency CVEs** | `.NET 8.0` EOL on Nov 10, 2026; `NU1903` suppressed in [Directory.Build.props](file:///d:/Code/health-ai/Directory.Build.props#L8); `Npgsql` version drift. | LLM03 / ASI04 / Supply Chain | High | High | **High** | Upgrade to `.NET 10 LTS`; add `Directory.Packages.props`; re-enable `NU1903`; generate SBOM + run Trivy/Grype/Dependabot in CI. | CI build fails on Critical/High CVEs. |
| **R-12** | **Broken routing & disabled tool calls** | Hardcoded `string.Contains("am")` routing ([ChatHub.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Hubs/ChatHub.cs#L40)); missing `AutoInvokeKernelFunctions` on 2 of 3 agents ([HealthAgentFactory.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Agents/HealthAgentFactory.cs#L26-L50)). | Functional Correctness | High | Medium | **High** | Replace with structured intent router or unified tool-calling agent; configure `FunctionChoiceBehavior.Auto()` (or Agent Framework 1.0). | Orchestrator unit/eval suite covering 50+ multi-intent prompts. |
| **R-13** | **Secret exposure via build context & debug endpoints** | Missing `.dockerignore` exposes `.env` to Docker build context; `/test-embed` leaks `ex.ToString()` ([RagService.Api/Program.cs](file:///d:/Code/health-ai/src/RagService.Api/Program.cs#L99)); raw `ex.Message` sent in `ChatHub.cs:81`. | Info Disclosure | Medium | High | **High** | Add `.dockerignore`; remove `/test-embed`; map exceptions to opaque error IDs; use Key Vault/Secrets Manager. | Container image audit (`dive`/grep) + negative endpoint tests. |
| **R-14** | **Zero CI/CD, observability & recovery readiness** | Empty `.github/workflows/`; no OTel traces, metrics, SLOs, backups, or restore tests; non-reproducible `frontend/Dockerfile`. | Operational | High | High | **High** | Add GitHub Actions CI/CD, multi-stage Dockerfiles, OpenTelemetry + dashboards, automated Postgres backups + quarterly restore drills. | Green CI build from clean clone + verified staging restore drill. |
| **R-15** | **Silent mis-scaling & DB migration race** | Startup `db.Database.Migrate()` in RAG & Workflow APIs; in-memory SignalR/chat state breaks >1 replica. | Reliability | Medium | Medium | **Medium** | Move migrations to init job/CI step; add Redis backplane for SignalR + session store. | Multi-replica rolling deploy test. |

---

# Report E – Target Architecture

## 1. Logical Architecture Diagram

The target architecture preserves the repository's clean concepts while fixing security, clinical safety, durability, RAG accuracy, and observability gaps—**without introducing unnecessary microservices**.

```mermaid
flowchart TB
    subgraph Client["Presentation Tier"]
        UI["Angular UI (OIDC, Streaming, Citations, HITL Cards, Disclaimers)"]
    end

    subgraph Edge["Trust Boundary 1: Edge / Gateway"]
        GW["YARP API Gateway (.NET 10 LTS)\nTLS · OIDC JWT · Rate Limiting · CORS Allowlist · Security Headers"]
        IDP["Identity Provider (OIDC / OAuth 2.1)\nEntra ID / Keycloak + ABDM/HPR Claims"]
    end

    subgraph Core["Trust Boundary 2: Application & Agent Tier"]
        ORCH["Orchestrator Service\n(Microsoft Agent Framework 1.0)\n• Deterministic Emergency Triage Gate\n• Input/Output Safety Guardrails\n• Policy & Consent Filter (RBAC/ABAC)\n• Bounded Tool Loops & HITL Pause"]
        REDIS["Redis\n(Session State · SignalR Backplane · Non-PHI Guideline Cache)"]
        RAG["RAG Service\n(Ingestion Worker + Hybrid Search API)\n• PDF/OCR + Hierarchical Chunker\n• pgvector HNSW + tsvector BM25 + RRF\n• Reranker · Version/Authority Filter"]
        INT["Hospital Integration API\n(FHIR R4 / NRCeS Adapter + Optional Real MCP Server)\n• Consent Check · Allergy/DDI Safety Check\n• Parallel Fan-Out + Polly v8 Resilience"]
        WF["Workflow Engine\n(MassTransit + EF Core Outbox/Inbox)\n• Appointment & Refill Sagas\n• Real Consumers · Timeouts · DLQ\n• Clinician Approval Gate"]
    end

    subgraph Data["Trust Boundary 3: Data & Messaging"]
        PG[("PostgreSQL 16 + pgvector\n(Schemas: rag · workflow · audit · sessions)")]
        AUDIT[("Append-Only Audit Ledger\n(PHI Access + AI Trace + Consent)")]
        RMQ["RabbitMQ (TLS + Non-Default Auth + DLQ)"]
    end

    subgraph AI["Trust Boundary 4: Governed AI Gateway"]
        MGW["Model Gateway\n(Tiered Routing · Fallback · Token Caps · ZDR/DPA/BAA)"]
        LLM["Enterprise LLM / SLM Providers\n(Azure OpenAI / Bedrock / Self-Hosted)"]
        SAFETY["Safety & PII Scrubber\n(Presidio / Content Safety)"]
    end

    subgraph Obs["Observability & Quality"]
        OTEL["OpenTelemetry Collector\n(Traces · Metrics · PHI-Scrubbed Logs)"]
        EVAL["LLMOps / Eval Platform\n(Langfuse / Arize Phoenix · Golden Datasets)"]
    end

    UI -->|HTTPS + WSS / JWT| GW
    UI -.->|Auth Code + PKCE| IDP
    GW -->|Validate JWT| IDP
    GW --> ORCH
    GW --> RAG
    GW --> INT
    GW --> WF

    ORCH <--> REDIS
    ORCH --> SAFETY
    SAFETY --> MGW
    MGW --> LLM
    ORCH -->|Internal mTLS/JWT| RAG
    ORCH -->|Internal mTLS/JWT| INT
    ORCH -->|HITL-Approved Only| WF

    RAG --> PG
    WF <--> PG
    WF <--> RMQ
    ORCH --> AUDIT
    INT --> AUDIT
    WF --> AUDIT
    RAG --> AUDIT

    ORCH -.-> OTEL
    RAG -.-> OTEL
    INT -.-> OTEL
    WF -.-> OTEL
    OTEL --> EVAL
```

## 2. Agent Execution & Safety Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor User as Clinician (Authenticated)
    participant UI as Angular UI
    participant GW as YARP Gateway
    participant Triage as Deterministic Triage & Guardrails
    participant Agent as Agent Runtime (MAF 1.0)
    participant Policy as AuthZ / Consent / HITL Filter
    participant Tools as RAG / FHIR Integration / Workflow
    participant Audit as Append-Only Audit Ledger

    User->>UI: Submits clinical query
    UI->>GW: WSS / SignalR + Bearer JWT
    GW->>Triage: Forward verified claims + query
    Triage->>Triage: Red-flag check + Injection check + PII mask
    alt Emergency red-flag detected
        Triage-->>UI: Immediate deterministic emergency escalation (bypass LLM)
        Triage->>Audit: Log escalation event
    else Safe to proceed
        Triage->>Agent: Invoke with bounded loop, token cap & CancellationToken
        Agent->>Policy: Request tool call (e.g., GetLabResults / ScheduleAppointment)
        Policy->>Policy: Verify RBAC/ABAC + Patient Consent + ID format
        alt Write / Side-effecting Tool
            Policy-->>UI: Request HITL Approval Card (Action Summary + Expiry)
            User->>UI: Explicit Approve (signed token)
            UI->>Policy: Submit signed approval
        end
        Policy->>Tools: Execute with Polly v8 + Idempotency-Key
        Tools-->>Agent: Typed, delimited (untrusted) data + citations
        Agent->>Triage: Output grounding, citation & disclaimer check
        Triage-->>UI: Stream tokens + Verified Citations + Tool Trace + Disclaimer
        Triage->>Audit: Log traceId, userId, patientId, model/prompt ver, chunkIds, toolCalls
    end
```

## 3. Component Responsibilities & Security Boundaries

- **Trust Boundary 1 (Edge):** YARP Gateway terminates TLS, validates OIDC JWTs, enforces rate limits (per user/IP/tenant), restricts CORS, adds HSTS/CSP headers, and attaches correlation/trace IDs. No backend container exposes public ports directly.
- **Trust Boundary 2 (App/Agent):**
  - `Orchestrator` owns conversation flow, deterministic emergency triage, input/output guardrails, tool authorization filters, HITL pause/resume, and token streaming.
  - `RAG Service` owns **retrieval + ingestion only** (no redundant final LLM call when invoked by Orchestrator; exposes standalone Q&A only if needed). Separate async worker processes PDF/OCR/chunking/embedding jobs.
  - `Hospital Integration API` owns typed FHIR R4/NRCeS adapters, canonical patient matching (MRN/ABHA), allergy/DDI safety checks, and optional **real MCP Streamable HTTP endpoint** strictly for external AI hosts.
  - `Workflow Engine` owns deterministic, auditable sagas with EF Core Outbox/Inbox, optimistic concurrency, timeouts, compensation, DLQ, and real downstream consumers.
- **Trust Boundary 3 (Data):** Separate PostgreSQL schemas (`rag`, `workflow`, `audit`, `sessions`) or dedicated DB users with least-privilege grants. Append-only `audit` table has `INSERT`-only grant for application roles. RabbitMQ uses TLS + rotated credentials + DLQ topology.
- **Trust Boundary 4 (AI Gateway):** All LLM calls flow through one gateway enforcing enterprise DPA/BAA providers, ordered fallbacks, temperature/token limits, cost quotas, and PII redaction before egress.

## 4. Deployment & Observability Architecture

- **Dev / CI:** Reproducible multi-stage Docker Compose with `.dockerignore`, non-root containers, healthchecks, and **Synthea synthetic patient data** (zero real PHI).
- **Production:** Managed Kubernetes (AKS/EKS/GKE) or Azure Container Apps; `.NET 10 LTS` base images; separate DB migration Job before rollout; HPA scaling on CPU/queue-depth/RPS; encrypted managed Postgres (automated daily backups + PITR) and HA RabbitMQ; Key Vault/Secrets Manager with CSI driver; regional data residency (e.g., India `ap-south-1` / `centralindia` for DPDP).
- **Observability:** OpenTelemetry Collector exporting traces (end-to-end across Gateway → Orchestrator → Tools → LLM), GenAI metrics (token usage, latency p50/p95/p99, error rate, abstention rate, cost/query), and PHI-scrubbed Serilog JSON logs.
- **SLOs (Initial Production Targets):**
  - Non-LLM API availability: `99.9%`
  - Copilot time-to-first-token (TTFT) p95: `< 2.5s`
  - RAG hybrid retrieval p95: `< 150ms`
  - Zero unauthorized cross-patient access (severity-0 security SLO)
  - Zero unverified/unapproved side-effecting write actions
