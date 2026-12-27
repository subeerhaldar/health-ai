# Report B – Complete Concept Inventory & Report C – Missing Concepts

**Status Key:** `1` Implemented & verified · `2` Partially implemented · `3` Documented, not implemented · `4` Missing · `5` Incorrectly implemented · `6` Unable to verify  
**Priority Key:** `P0` Critical safety/security/correctness · `P1` Core production engineering · `P2` Advanced capability · `P3` Experimental/optional

---

# Report B – Complete Concept Inventory

## 2A. LLM Engineering

| Concept | Why It Matters | Status | Evidence | Priority | Recommended Action |
| :--- | :--- | :---: | :--- | :---: | :--- |
| Model selection & tiering | Matches task complexity, latency, cost, and safety | **2** | Uses single free-tier `nvidia/nemotron-3.5-lightning:free` in [appsettings.json](file:///d:/Code/health-ai/src/Orchestrator.Api/appsettings.json#L10) and [RagService appsettings.json](file:///d:/Code/health-ai/src/RagService.Api/appsettings.json#L8); fallback string differs (`gemma-2-9b-it:free` in [Program.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Program.cs#L44)). | P0 | Use enterprise SLA models with BAA/DPA; route simple classification to SLMs/cheaper models and clinical synthesis to frontier models. |
| Context window & token budgeting | Prevents overflow errors, truncation of safety prompts, and runaway costs | **4** | [SessionChatHistoryService.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Services/SessionChatHistoryService.cs) appends unlimited turns with no `ChatHistoryTruncationReducer` or token counter. | P1 | Add token counting + sliding-window / summary reducer preserving system safety prompt. |
| Structured outputs & constrained decoding | Eliminates JSON parse errors and silent tool parameter hallucinations | **4** | No JSON Schema / `ResponseFormat` enforcement in Orchestrator or RAG completion calls. | P1 | Use structured outputs for intent routing, citations, and clinical note extraction. |
| Function / tool calling | Core mechanism for grounded data retrieval and workflow triggers | **5** | Enabled only on `WorkflowExecutionAgent` ([HealthAgentFactory.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Agents/HealthAgentFactory.cs#L68-L71)) using obsolete `ToolCallBehavior`. Missing on other 2 agents. | P0 | Migrate all agents to `FunctionChoiceBehavior.Auto()` (or Agent Framework 1.0) with strict schema validation. |
| Prompt templates & versioning | Enables A/B testing, rollback, auditability, and regression tracking | **4** | Prompts are inline C# string literals in `HealthAgentFactory.cs`, `SessionChatHistoryService.cs`, and `OpenRouterCompletionService.cs`. | P1 | Externalize versioned prompt templates (e.g., YAML/Prompty) with version ID logged per run. |
| Model routing & provider fallback | Mitigates provider outages, rate limits, and model deprecation | **4** | Only a hardcoded mock fallback string in [OpenRouterCompletionService.cs](file:///d:/Code/health-ai/src/RagService.Api/Services/OpenRouterCompletionService.cs#L70-L71). | P1 | Introduce model gateway (Azure AI Foundry / LiteLLM / Portkey) with ordered fallbacks across approved providers. |
| Temperature & sampling controls | Low temperature reduces clinical variance/hallucination | **4** | Not explicitly configured in either Orchestrator or RagService (`0.0–0.2` recommended for clinical grounding). | P1 | Explicitly set `Temperature`, `TopP`, `MaxTokens` per task profile. |
| Streaming & partial responses | Critical for perceived latency and cancelability | **3** | Buffered into `StringBuilder` in [ChatHub.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Hubs/ChatHub.cs#L54-L77). | P1 | Stream tokens via SignalR `IAsyncEnumerable` or Server-Sent Events (SSE). |
| Semantic / response caching | Cuts latency and LLM cost for repeated guideline queries | **4** | Not present. | P2 | Add Redis exact + semantic cache for *non-PHI* guideline queries only (never cache cross-patient PHI responses!). |
| Prompt optimization / DSPy / automated tuning | Measurably improves accuracy over manual prompt edits | **4** | Not present. | P3 | Add once golden evaluation dataset exists. |
| Small language models (SLMs) & quantization | Lowers cost/latency for classification, PII scrubbing, or on-prem PHI inference | **4** | Not present. | P2 | Evaluate SLMs (e.g., Phi-4 / Llama-3.2 3B–8B) for routing, redaction, and local deployment options. |

## 2B. Agentic AI Architecture

| Concept | Why It Matters | Status | Evidence | Priority | Recommended Action |
| :--- | :--- | :---: | :--- | :---: | :--- |
| Intent routing & dynamic branching | Routes queries accurately without brittle hacks | **5** | Hardcoded `string.Contains` in [ChatHub.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Hubs/ChatHub.cs#L37-L50) (`"am"`/`"pm"` bug). | P0 | Replace with structured LLM classifier or unified tool-calling agent with clear tool descriptions. |
| Multi-agent collaboration / Supervisor-Worker | Coordinates complex cases spanning EMR + Guidelines + Workflows | **3** | Listed as TODO in README; no handoff, supervisor, or group chat exists. | P2 | Adopt Microsoft Agent Framework 1.0 graph workflows only for genuinely multi-step tasks. |
| Bounded execution loops & termination | Prevents infinite tool-call loops and cost explosions (OWASP ASI10) | **4** | No max iteration count, max token budget, or wall-clock timeout passed to `agent.InvokeAsync`. | P0 | Enforce `MaximumAutoInvokeAttempts`, request timeouts, and `CancellationToken` (`Context.ConnectionAborted`). |
| Agent identity & least-privilege permissions | Prevents privilege escalation (OWASP ASI03) | **4** | `role` is client-supplied plain text in system prompt; all plugins execute unconditionally. | P0 | Enforce tool-level authorization policy inside `IFunctionInvocationFilter` using verified JWT claims. |
| Short-term & long-term memory | Preserves continuity without unbounded RAM growth | **5** | Unbounded, non-thread-safe `ConcurrentDictionary<string, ChatHistory>` in [SessionChatHistoryService.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Services/SessionChatHistoryService.cs#L8). | P1 | Move session state to Redis/PostgreSQL with TTL, locking, and separate patient-isolated episodic memory. |
| Human-in-the-loop (HITL) | Essential before appointments, refills, orders, or clinical actions | **4** | Write tools execute immediately without confirmation ([WorkflowPlugin.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Plugins/WorkflowPlugin.cs)). | P0 | Require explicit user/clinician confirmation step via SignalR approval card + signed backend action token. |
| Agent checkpoints & resumability | Allows pausing for HITL approval or recovering from crashes | **4** | Not present for agent layer (MassTransit exists only for downstream saga stubs). | P1 | Separate durable workflow execution from agent turns; persist pending approvals. |
| Reflection / self-critique / Plan-and-Execute | Reduces errors on multi-step clinical reasoning | **4** | Not present. | P2 | Apply bounded verifier step for high-risk clinical synthesis outputs. |
| Deterministic vs non-deterministic separation | Ensures side effects & safety checks remain predictable | **5** | LLM decides date parsing/defaults and triggers sagas directly without deterministic validation. | P0 | Move validation, policy checks, and triage rules into deterministic C# services. |

## 2C. RAG and Knowledge Engineering

| Concept | Why It Matters | Status | Evidence | Priority | Recommended Action |
| :--- | :--- | :---: | :--- | :---: | :--- |
| Document ingestion & OCR pipeline | Extracts text/tables from clinical PDFs, scans, discharge summaries | **4** | `/rag/ingest` accepts raw string only ([RagModels.cs](file:///d:/Code/health-ai/src/RagService.Api/Models/RagModels.cs#L12)). | P1 | Build async ingestion worker (PDF/OCR via Document Intelligence/Tika, table-aware parsing, content hashing). |
| Semantic / hierarchical chunking | Preserves clinical context (dosages, contraindications, sections) | **4** | No chunker exists. | P1 | Implement section-aware hierarchical/parent-child chunking with overlap and metadata headers. |
| Embedding model & dimension consistency | Guarantees valid cosine similarity math | **5** | `vector(1024)` in [RagDbContext.cs](file:///d:/Code/health-ai/src/RagService.Api/Data/RagDbContext.cs#L26) vs 384-dim constant fallback in [OpenRouterEmbeddingService.cs](file:///d:/Code/health-ai/src/RagService.Api/Services/OpenRouterEmbeddingService.cs#L62). Model name hyphen drift (`lfm-2.5` vs `lfm2.5`). | P0 | Fix dimension contract, validate vector length on return, remove fake embedding fallback, pin model version. |
| Vector indexing (`pgvector` HNSW execution) | Keeps query latency sub-50ms at scale | **5** | HNSW index created ([RagDbContext.cs](file:///d:/Code/health-ai/src/RagService.Api/Data/RagDbContext.cs#L29-L32)), **bypassed** by `db.Documents.ToListAsync()` ([Program.cs](file:///d:/Code/health-ai/src/RagService.Api/Program.cs#L86)). | P0 | Push `OrderBy(x => x.Embedding.CosineDistance(queryEmbedding)).Take(topK)` to PostgreSQL. |
| Hybrid retrieval (BM25 + dense) & reranking | Critical for exact medical codes, drug names, and dosages | **4** | Pure dense vector search only; no `tsvector`/BM25 or cross-encoder reranker. | P1 | Add PostgreSQL `tsvector` + Reciprocal Rank Fusion (RRF) + optional cross-encoder reranking. |
| Minimum similarity threshold | Prevents hallucinating from irrelevant retrieved chunks | **4** | Always returns `TopK` regardless of distance. | P1 | Add configurable distance cutoff; return "insufficient evidence" when below threshold. |
| Query rewriting / decomposition / multi-query | Handles vague clinician phrasing and compound questions | **4** | Passes raw user query directly to embedding service. | P2 | Add query expansion/rewrite for medical synonyms (e.g., T2DM ↔ Type 2 Diabetes). |
| Temporal & version-aware retrieval | Outdated clinical guidelines can harm patients | **4** | [DocumentChunk.cs](file:///d:/Code/health-ai/src/RagService.Api/Entities/DocumentChunk.cs) has no `EffectiveDate`, `Version`, `SourceAuthority`, or `IsActive`. | P0 | Add guideline provenance, effective dates, superseding links, and filter expired guidelines. |
| Citation generation & verification | Enables clinician verification & builds safe trust | **2** | Returns `Sources` list, but prompt omits IDs/titles and performs zero inline citation grounding check. | P1 | Inject chunk IDs/titles/dates into prompt, enforce `[Source:id]` citations, verify claims against cited text. |
| Retrieval authorization & poisoning defense | Prevents cross-tenant leaks and malicious knowledge injection (OWASP LLM04/LLM08) | **4** | `/rag/ingest` is unauthenticated; zero tenant/role metadata filters on `/rag/query`. | P0 | Authenticate `/rag/ingest` (admin/curator role + review workflow) and enforce metadata ACL filtering. |
| Graph RAG / Medical Knowledge Graph | Captures multi-hop drug-gene-disease-contraindication relations | **4** | Not present. | P3 | Evaluate only if structured pharmacology/FHIR ontology queries require multi-hop reasoning. |

## 2D. MCP and Agent Tool Ecosystem

| Concept | Why It Matters | Status | Evidence | Priority | Recommended Action |
| :--- | :--- | :---: | :--- | :---: | :--- |
| MCP protocol compliance (JSON-RPC, Streamable HTTP) | True interoperability with MCP clients/servers | **3** | [McpClient.Api.csproj](file:///d:/Code/health-ai/src/McpClient.Api/McpClient.Api.csproj) contains zero MCP SDK packages. | P2 | Either implement official `ModelContextProtocol` C# SDK (Streamable HTTP) or rename service to `HospitalIntegration.Api`. |
| OAuth 2.1 MCP authorization (RFC 9728 / RFC 8707) | Prevents confused-deputy & token passthrough attacks | **4** | Zero auth on `/mcp/*`. | P0 | Implement JWT/OAuth 2.1 bearer validation bound to resource audience. |
| Tool schema validation & untrusted output handling | Stops SSRF, path injection, and indirect prompt injection | **5** | Raw `patientId` string interpolation in [PatientDataPlugin.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Plugins/PatientDataPlugin.cs#L20,L31). | P0 | Validate IDs with strict regex/allowlist, URL-encode, delimit tool outputs as untrusted data. |
| Tool timeout, cancellation, retry, idempotency | Prevents hanging threads and duplicate appointments/refills | **4** | No Polly resilience, no `CancellationToken`, no idempotency keys on plugins or `McpClient.Api`. | P1 | Configure `AddStandardResilienceHandler()` (Polly v8) and `Idempotency-Key` headers for writes. |
| Parallel connector fan-out | Cuts latency across EMR/HIS/CRM/Pharmacy | **5** | Sequential `foreach` loop in [McpClient.Api/Program.cs](file:///d:/Code/health-ai/src/McpClient.Api/Program.cs#L50-L64). | P1 | Use `Task.WhenAll` with per-connector timeout. |
| A2A protocol & external API interoperability | Enables cross-vendor agent delegation | **4** | Not present. | P3 | Monitor; unnecessary for single-organization MVP. |

## 2E. AI Safety and Guardrails

| Concept | Why It Matters | Status | Evidence | Priority | Recommended Action |
| :--- | :--- | :---: | :--- | :---: | :--- |
| Input/output guardrails & jailbreak detection | Blocks prompt injection & unsafe content (OWASP LLM01/LLM05) | **4** | Zero guardrail middleware or classifier anywhere. | P0 | Add layered input/output guardrails (deterministic rules + classifier/Content Safety API). |
| Indirect prompt injection defense | Malicious text in EHR notes or RAG docs hijacks agent goals (ASI01) | **4** | Tool outputs and RAG chunks flow directly into LLM prompt with no trust boundary framing or tool-restriction. | P0 | Separate untrusted data delimiters, strip instruction-like patterns, enforce least-privilege tool allowlists. |
| PII/PHI detection & masking | Prevents leaking PHI to external LLMs/logs (OWASP LLM02) | **4** | Raw patient IDs/records sent straight to OpenRouter `:free` and logged by Serilog. | P0 | De-identify/pseudonymize before LLM calls; scrub PHI from logs/telemetry; use DPA-covered models. |
| Emergency & red-flag triage escalation | Life-safety requirement for healthcare AI | **4** | Not present. | P0 | Deterministic red-flag detector short-circuiting LLM to display urgent emergency instructions (e.g., 108/112/911). |
| Hallucination & medical misinformation checks | Prevents fabricated dosages/diagnoses (OWASP LLM09) | **4** | Only a weak prompt line in `OpenRouterCompletionService.cs:30`. | P0 | Add citation grounding check, confidence/abstention UX, and deterministic dosage/allergy safety rules. |
| Adversarial testing / AI red teaming | Validates defenses before deployment | **4** | Zero adversarial test cases. | P1 | Build automated prompt-injection, jailbreak, and clinical-safety eval suite (e.g., Promptfoo / Garak / PyRIT). |

## 2F. Healthcare-Specific AI Architecture

| Concept | Why It Matters | Status | Evidence | Priority | Recommended Action |
| :--- | :--- | :---: | :--- | :---: | :--- |
| Patient identity & matching (MRN / ABHA) | Prevents mixing records between two "John Does" | **4** | Uses arbitrary strings like `"JohnDoe123"` vs `"p-123"` across UI and tests. | P0 | Standardize canonical patient identifier (FHIR `Patient.id`, MRN, ABHA ID) with deterministic matching. |
| Patient consent management | Legal requirement (DPDP Act 2023 / HIPAA) | **4** | Not present. | P0 | Enforce consent artifact verification prior to accessing or sharing records. |
| HL7 / FHIR R4 & clinical terminology (SNOMED CT, LOINC, ICD-10/11) | Standardizes records, lab units, reference ranges, and codes | **4** | Untyped `JsonObject` stubs; labs lack LOINC codes, UCUM units, and reference ranges. | P1 | Adopt typed FHIR R4 models (Firely SDK / NRCeS ABDM profiles). |
| Drug interaction, allergy & dosage checking | Prevents life-threatening medication errors | **4** | `EmrConnector` & `PharmacyConnector` have zero allergy fields; `PrescriptionRefillSaga` has no safety check. | P0 | Integrate deterministic drug-allergy/interaction check before any refill/order proposal. |
| Clinical Decision Support (CDS) boundaries | Distinguishes informational copilot from regulated SaMD | **4** | Zero disclaimers, intended-use statement, or clinician-only boundary. | P0 | Define intended use explicitly as non-autonomous CDS; display persistent disclaimers & require clinician sign-off. |
| Tamper-resistant clinical audit trail | Legal/forensic accountability for PHI access & AI advice | **4** | No audit table; finalized sagas are deleted by `SetCompletedWhenFinalized()`. | P0 | Add append-only audit log recording user, role, patient, consent, tool args, model/prompt version, output hash, and timestamp. |
| Data retention, erasure & synthetic data | Compliance with DPDP/GDPR rights & safe dev testing | **4** | No retention/deletion workflow; no synthetic data generator (Synthea). | P1 | Implement retention policy, soft-delete/erasure workflows, and use Synthea-generated synthetic cohorts for dev/test. |
| DICOM / medical imaging pipelines | Required for real radiology support | **4** | `PacsConnector` returns 2 hardcoded JSON strings. | P2 | Out of scope for MVP unless radiology workflow is explicitly required. |

## 2G. AI Evaluation & Quality Engineering

| Concept | Why It Matters | Status | Evidence | Priority | Recommended Action |
| :--- | :--- | :---: | :--- | :---: | :--- |
| Golden datasets & ground-truth validation | Measures real clinical/retrieval quality | **4** | Only 1 unit test with 3 synthetic orthogonal vectors ([RetrievalRankingTests.cs](file:///d:/Code/health-ai/tests/RagService.Tests/RetrievalRankingTests.cs)). | P1 | Curate clinician-reviewed Q&A + expected-citation + expected-tool datasets. |
| RAG evaluation (Recall@k, MRR, Faithfulness, Relevance) | Detects retrieval regressions objectively | **4** | Not present. | P1 | Integrate RAGAS / DeepEval / TruLens metrics in CI. |
| Tool-selection & agent task-completion evals | Catches broken routing and parameter bugs | **4** | Zero tests for `Orchestrator.Api`! | P0 | Add deterministic eval suite testing routing, tool args, refusal, and safety boundaries. |
| LLM-as-a-Judge & human clinician review | Scales evaluation while preserving clinical ground truth | **4** | Not present. | P1 | Combine automated judge for regressions with periodic clinician grading. |
| CI/CD eval gates & drift detection | Blocks prompt/model regressions before production | **4** | Empty `.github/workflows/`. | P1 | Gate PRs on eval thresholds; monitor production feedback & drift. |

## 2H. LLMOps & AI Observability

| Concept | Why It Matters | Status | Evidence | Priority | Recommended Action |
| :--- | :--- | :---: | :--- | :---: | :--- |
| Distributed tracing (OpenTelemetry) | Debugs multi-hop Gateway → Orchestrator → RAG/MCP/Workflow | **4** | No OTel packages in any `.csproj`. | P1 | Instrument ASP.NET Core, HttpClient, EF Core, MassTransit, and OTel GenAI semantic conventions. |
| Token consumption, latency & cost tracking | Prevents surprise bills & detects degradation | **4** | Not captured anywhere. | P1 | Export per-model/per-tenant token & latency metrics to Prometheus/OTLP + Grafana/Langfuse. |
| Agent execution replay & feedback loop | Essential for post-incident clinical forensics | **4** | Not present. | P2 | Record trace ID, prompt/model version, retrieved chunk IDs, tool calls, and thumbs-up/down feedback. |
| Privacy in telemetry | Logs must never leak PHI | **4** | `SerilogRequestLogging()` + raw exception returns risk PHI exposure. | P0 | Add structured log enrichment + PHI redaction processor. |

## 2I. AI Infrastructure & Deployment

| Concept | Why It Matters | Status | Evidence | Priority | Recommended Action |
| :--- | :--- | :---: | :--- | :---: | :--- |
| Container hygiene & reproducible builds | Ensures reliable builds & minimizes attack surface | **5** | [frontend/Dockerfile](file:///d:/Code/health-ai/frontend/Dockerfile) needs pre-built `dist/`; no `.dockerignore`; `ASPNETCORE_ENVIRONMENT=Development` everywhere in [docker-compose.yml](file:///d:/Code/health-ai/docker-compose.yml). | P0 | Multi-stage Node build, add `.dockerignore`, run as non-root, use Production env configs. |
| Health checks (liveness/readiness), HA, DR, backups | Enables self-healing & recovery | **2** | Only shallow `AddHealthChecks()` (no Postgres/RabbitMQ/OpenRouter dependency checks); missing on `ApiGateway`. | P1 | Add `/health/live` and `/health/ready` checks, backup automation, tested restore runbooks. |
| Kubernetes / IaC / secrets management | Production orchestration & zero plaintext secrets | **4** | Docker Compose only; no Terraform/Bicep/Helm/Key Vault. | P1 | Add IaC + secret store (Azure Key Vault / AWS Secrets Manager / HashiCorp Vault) before prod. |
| Runtime support lifecycle | Unpatched CVEs violate security compliance | **5** | `.NET 8.0` reached **EOL Nov 10, 2026**. | P0 | Upgrade all projects and Docker base images to **`.NET 10 LTS`**. |

## 3. Enterprise Software Engineering Blind Spots (Applicability)

- **Appropriate Now (Missing/Incomplete):**
  - **Clean Architecture / Modular Boundaries:** Partially present, but `ChatHub` mixes concerns.
  - **Transactional Outbox & Inbox (`MassTransit.EntityFrameworkCore`):** **Critical missing** in `WorkflowEngine.Api` — risks lost or duplicated events.
  - **Idempotency Keys:** **Critical missing** on `/workflows/*/start` and tool writes.
  - **Optimistic/Pessimistic Concurrency Control:** **Missing** on `AppointmentSagaState` & `PrescriptionSagaState`.
  - **API Versioning & Backward Compatibility:** **Missing** (`/rag/query`, `/mcp/*`, `/workflows/*`).
  - **Circuit Breakers, Bulkheads, Timeouts, Jitter:** **Missing** on Orchestrator, McpClient, and partially missing on RagService.
  - **Dead-Letter Queue (DLQ) Handling & Saga Timeouts:** **Missing** in `RabbitMqExtensions.cs`.
  - **Rate Limiting:** **Missing** at YARP Gateway (huge DoS/LLM-bill risk — OWASP LLM10).
  - **DB Migration Automation:** Startup `Database.Migrate()` creates multi-replica race conditions.
  - **Graceful Shutdown & Distributed Locking:** **Missing**.
- **Unnecessary / Overkill for Current Stage:**
  - **Event Sourcing** (full event store) — overkill here; append-only audit log + saga state suffices.
  - **Complex Multi-Region Active-Active** — premature until regulatory residency/SLA demands it.
  - **Service Mesh (Istio/Linkerd)** — premature for 4 services; mTLS via container platform/Envoy suffices.

## 4. Security, Privacy & Governance (Highlights)

- **Zero AuthN/AuthZ:** No JWT, OIDC, RBAC, ABAC, or service-to-service auth anywhere.
- **Wide-open CORS with Credentials:** `SetIsOriginAllowed(_ => true)` + `AllowCredentials()` in [gateway/Program.cs](file:///d:/Code/health-ai/gateway/Program.cs#L10-L13) and [Orchestrator.Api/Program.cs](file:///d:/Code/health-ai/src/Orchestrator.Api/Program.cs#L56-L59).
- **Suppressed Vulnerability Scanning:** `<NoWarn>$(NoWarn);NU1903</NoWarn>` in [Directory.Build.props](file:///d:/Code/health-ai/Directory.Build.props#L8).
- **Exposed Stack Trace / Debug Endpoint:** `GET /test-embed` returns `ex.ToString()` ([RagService.Api/Program.cs](file:///d:/Code/health-ai/src/RagService.Api/Program.cs#L99)).
- **Missing Encryption at Rest / Key Rotation / Secret Rotation / SBOM / SAST / Threat Model.**
- **Default RabbitMQ Credentials:** `guest:guest` in [RabbitMqExtensions.cs](file:///d:/Code/health-ai/src/Shared.Infrastructure/RabbitMq/RabbitMqExtensions.cs#L20).
- **Indian Regulatory Gaps (DPDP Act 2023 + ABDM):** No itemized consent notice, withdrawal/erasure API, Data Principal rights workflow, CERT-In/DPBI breach-reporting readiness, ABHA ID linking, or NRCeS FHIR R4 compliance. *(Note: No regulatory compliance is claimed or achieved.)*

## 5. Frontend & UX

- **Hardcoded Mock Views:** `Patient360Component` and `WorkflowManagerComponent` ignore backend entirely; `McpService` and `WorkflowService` are empty.
- **Hardcoded Identity/URL:** `userId="JohnDoe123"`, `role="doctor"`, `http://localhost:5000/orchestrator/chatHub`.
- **Missing UX Essentials:** Token streaming, markdown rendering, tool-execution trace drawer, citation popovers, HITL approval cards, error/retry UI, thinking indicator, cancel generation button, clinical disclaimer banner, emergency escalation modal, consent controls, accessibility (WCAG 2.1 AA / `aria-live`), multilingual/i18n, and document upload.

## 6. DevOps, CI/CD & Operations

- **Empty `.github/workflows/`** — zero automated builds, tests, contract tests, E2E tests, AI evals, SAST/DAST/SCA, container scans, or deployment pipelines.
- **Missing:** Blue-green/canary rollouts, rollback procedures, automated DB migration jobs, backup/restore drills, SLOs/SLIs/error budgets, incident runbooks, and cost alerts.

---

# Report C – Missing Concepts (Not Previously Documented in Repo)

### Critical Omissions (Must Address Before Any Real Users)
1. **OWASP Top 10 for Agentic Applications (ASI01–ASI10)** threat model (Goal Hijack, Tool Misuse, Privilege Abuse, Memory Poisoning, Cascading Failures, Human-Agent Trust Exploitation).
2. **Deterministic Emergency Triage & Clinical Escalation Gate** (bypassing LLM entirely for life-threatening symptoms).
3. **Structured Patient Identity Matching & Consent Verification** (MRN / ABHA / DPDP consent artifacts).
4. **Drug-Allergy & Drug-Interaction Deterministic Safety Check** prior to prescription actions.
5. **Append-Only Tamper-Evident Clinical & AI Audit Ledger** (preserving completed workflows instead of deleting finalized sagas).
6. **Indirect Prompt Injection Isolation** (data/instruction separation for EHR text and RAG chunks).
7. **Abstention & Evidence-Thresholding** (knowing when *not* to answer clinically).
8. **Token Budgeting, Rate Limiting & Cost Caps** (OWASP LLM10 Unbounded Consumption).
9. **.NET 8 EOL Remediation** (upgrade to `.NET 10 LTS`).

### Important Omissions
10. **Hybrid Retrieval (BM25/`tsvector` + Dense Vector + RRF)** & **Cross-Encoder Reranking**.
11. **Temporal / Guideline-Version-Aware RAG** (`EffectiveDate`, superseding guidelines, authority ranking).
12. **Transactional Outbox / Inbox & Saga Concurrency Control** (`xmin`/pessimistic lock).
13. **OpenTelemetry GenAI Semantic Conventions** & **LLMOps Tracing** (Langfuse/Arize Phoenix).
14. **Golden Evaluation Datasets, RAGAS/DeepEval Metrics & CI Eval Gates**.
15. **SignalR Backplane (Redis) & Session Externalization** for horizontal scaling.
16. **Automated SBOM, Dependency Scanning & `.dockerignore` Hygiene**.
17. **Model Gateway & Multi-Provider Fallback** (replacing single `:free` OpenRouter dependency).

### Advanced Capabilities
18. **Parent-Child / Contextual Retrieval** (e.g., Anthropic Contextual Retrieval prepending document-level context before embedding).
19. **Agent Execution Checkpoints & Replay** for clinical incident investigation.
20. **Automated Claim-Level Citation Verification** (NLI / entailment checker ensuring every clinical claim maps to a cited chunk).
21. **Multi-Language Clinical UI & Translation Safety** (critical for Indian healthcare deployments).
22. **Semantic Caching (Non-PHI Only)** for frequent clinical guideline lookups.
23. **Synthetic Patient Cohort Generation** (e.g., **Synthea**) for safe non-PHI dev/eval/demo environments.

### Emerging Capabilities (Evaluated for 2026)
| Concept | Assessment | Rationale |
| :--- | :--- | :--- |
| **Microsoft Agent Framework 1.0 (GA Apr 2026)** | **1 – Relevant now** | Official successor unifying Semantic Kernel + AutoGen with native graph workflows, MCP, and A2A support. |
| **MCP Streamable HTTP + OAuth 2.1 (RFC 9728 / 8707)** | **1 – Relevant now** (if exposing tools externally) | Current MCP security standard; replaces legacy SSE transport and prevents token passthrough. |
| **Durable Agent Execution Engines (Temporal / Dapr Workflows)** | **2 – Worth monitoring** | Valuable once long-running multi-day human-in-the-loop care pathways exceed simple MassTransit sagas. |
| **Graph RAG / Clinical Ontologies (SNOMED/RxNorm KG)** | **2 – Worth monitoring** | Useful for complex comorbidity/pharmacology reasoning; avoid premature operational overhead today. |
| **Small Language Models (SLMs) & On-Prem Inference** | **2 – Worth monitoring** | Strong fit for low-latency routing, PHI redaction, and strict data-residency hospital deployments. |
| **Voice Agents (Ambient Scribe / STT-TTS)** | **2 – Worth monitoring** | High clinical ROI for SOAP notes, but adds latency, diarization, and medical transcription safety requirements. |
| **Agent-to-Agent (A2A) Protocol** | **3 – Unnecessary now** | Only needed for cross-organization/multi-vendor agent interoperability. |
| **Computer-Use Agents** | **3 – Unnecessary now** | High security/reliability risk for clinical EHRs; use structured FHIR/REST APIs instead. |
| **Federated Learning** | **3 – Unnecessary now** | Irrelevant unless training custom foundation/clinical models across hospitals. |

### Optional Capabilities
- **DICOM / Multimodal Radiology RAG** (vision models over imaging studies) — only if radiology is in product scope.
- **ICD-10 / CPT Automated Coding Assistant** — high revenue-cycle value, but requires separate coding audit workflow.
- **Patient-Facing Readability Adaptation** (switching jargon vs plain-language mode by verified role).
