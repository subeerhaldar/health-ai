# Report F – Implementation Roadmap, Report G – Technology Recommendations & Report H – Interview & Learning Opportunities

---

# Report F – Dependency-Aware Implementation Roadmap

## P0 – Critical Safety, Security & Correctness (Weeks 1–3)

| Item | Problem Solved | Proposed Implementation | Reuse / New | Dependencies | Acceptance Criteria & Required Tests |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **P0.1 Hygiene & EOL Upgrade** | `.NET 8` EOL (Nov 10, 2026), `NU1903` suppressed, missing `.dockerignore`, broken `frontend/Dockerfile`. | Upgrade to `.NET 10 LTS`, add `Directory.Packages.props`, remove `NU1903` suppression, add `.dockerignore`, convert `frontend/Dockerfile` to multi-stage build. | Reuse all `.csproj`s; new `Directory.Packages.props`, `.dockerignore`. | None | Clean clone builds via `docker compose up --build`; zero High/Critical CVEs. |
| **P0.2 AuthN/AuthZ & CORS Lockdown** | Anyone can spoof `role`, read any `patientId`, hijack via CORS/CSWSH. | Add OIDC/JWT Bearer validation at Gateway, SignalR Hub, RAG, Integration, Workflows; strict CORS allowlist; derive `userId`/`role` from JWT claims only. | New auth middleware + IdP (Keycloak dev / Entra prod). | P0.1 | Unauthenticated calls return `401`; cross-patient/wrong-role calls return `403`; disallowed CORS origin blocked. |
| **P0.3 Fix Orchestrator Routing, Tooling & Injection** | Substring `"am"` bug; missing tool-calling on 2 agents; prompt injection in `SessionChatHistoryService`; raw `patientId` URL interpolation. | Replace keyword routing with structured intent router/unified agent; enable `FunctionChoiceBehavior.Auto()`; remove dead `AgentFactory.cs`; validate & URL-encode `patientId`; add `MaximumAutoInvokeAttempts` + `CancellationToken`. | Refactor `ChatHub`, `HealthAgentFactory`, `PatientDataPlugin`. | P0.2 | 50-case routing & tool-selection test suite passes ≥95%; SSRF & injection unit tests pass. |
| **P0.4 Fix RAG Critical Bugs** | 384 vs 1024 crash; HNSW bypassed (`ToListAsync`); fake constant-vector fallback; `/test-embed` stack leak; model hyphen mismatch. | Push `CosineDistance` to `pgvector` HNSW; validate vector length; delete mock fallback & `/test-embed`; pin embedding model; add similarity cutoff; remove redundant LLM completion in RAG when called by Orchestrator. | Refactor `RagService.Api/Program.cs`, `OpenRouterEmbeddingService.cs`. | P0.1 | Real `pgvector` Testcontainers integration test verifies HNSW query & fail-closed outage behavior. |
| **P0.5 Fix Workflow Date Fabrication & HITL** | Silent `+7 days` scheduling; timezone loss; unapproved write tools. | Reject invalid/ambiguous dates; use `DateTimeOffset`; add SignalR HITL approval flow requiring signed confirmation token before calling `ScheduleAppointment` or `RequestPrescriptionRefill`. | Refactor `WorkflowPlugin.cs`, `ChatHub.cs`, Angular chat UI. | P0.2, P0.3 | Unit tests for invalid/offset dates; E2E test confirms zero saga published without explicit approval. |
| **P0.6 Clinical Safety Floor & Audit Ledger** | No emergency triage, disclaimers, allergy/DDI check, or immutable audit logs. | Add deterministic red-flag triage gate, persistent CDS disclaimer banner, stub/real allergy-DDI check before refill, append-only `audit` table, and stop deleting finalized saga evidence. | New `SafetyGuardrailService`, `AuditLedgerDbContext`. | P0.2 | Red-flag prompts return emergency notice without LLM call; audit row persisted for every PHI read/AI action. |

## P1 – Core Production Engineering (Weeks 4–8)

| Item | Problem Solved | Proposed Implementation | Reuse / New | Dependencies | Acceptance Criteria & Required Tests |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **P1.1 CI/CD & Quality Gates** | Empty `.github/workflows/`. | Add GitHub Actions: build, unit/integration tests (Testcontainers), Angular build/test, Trivy container scan, SBOM (Syft), Dependabot. | New `.github/workflows/*.yml`. | P0.1 | PRs blocked on failed test, build, or Critical CVE. |
| **P1.2 Durable Messaging & Sagas** | Sagas stall in `Requested`; no Outbox/Inbox, concurrency, retries, DLQ, or consumers. | Add MassTransit EF Core Outbox/Inbox, `xmin` concurrency, timeout schedules, retry/DLQ config, RabbitMQ non-default creds, and real scheduling/eligibility/notification consumers. | Refactor `WorkflowEngine.Api` & `RabbitMqExtensions.cs`. | P0.1 | Integration tests cover happy path, unavailability, denial, timeout, duplicate delivery, and DLQ routing. |
| **P1.3 Resilience & Parallelism** | No timeouts, circuit breakers, jitter, or parallel connector fan-out. | Replace raw `HttpClient`s with `AddStandardResilienceHandler()` (Polly v8); parallelize `McpClient.Api` connector calls with `Task.WhenAll`; add `Idempotency-Key` headers. | Reuse plugins & `McpClient.Api`. | P0.3 | Chaos/latency tests verify timeout & circuit-breaker tripping within SLO. |
| **P1.4 Externalized Sessions, Streaming & Real UI** | In-memory chat leaks RAM & blocks scaling; buffered responses; hardcoded mock Angular views. | Move chat sessions + SignalR backplane to Redis with TTL/token trimming; implement token streaming (`IAsyncEnumerable`/SSE); wire `McpService`, `WorkflowService`, `Patient360`, `WorkflowManager`, markdown table rendering, citations, and error UX. | Reuse Angular shell; add Redis. | P0.2, P0.5 | 2-replica Orchestrator test preserves session continuity; UI loads live backend data. |
| **P1.5 Hybrid RAG & Ingestion Pipeline** | Raw-string ingest only; no chunker, OCR, BM25, versioning, or citations. | Add async ingestion worker (PDF/OCR + hierarchical chunking + content hash + `EffectiveDate`/`Version`/`Authority`), PostgreSQL `tsvector` + dense RRF hybrid search, inline `[Source:id]` citations. | Extend `RagService.Api`. | P0.4 | Recall@5 improves over dense-only baseline on golden clinical corpus; expired guidelines excluded. |
| **P1.6 OpenTelemetry & Enterprise LLM Gateway** | Blind operations & single `:free` LLM dependency. | Add OTel Collector (traces + GenAI metrics + PHI-scrubbed Serilog); route LLMs via DPA/BAA enterprise provider with fallback & cost caps. | New OTel config + gateway config. | P0.1, P0.2 | Distributed trace spans Gateway → Orchestrator → RAG/Integration → LLM; token/cost metrics visible. |
| **P1.7 AI Evaluation Harness** | Zero quality regression measurement. | Curate golden dataset (with **Synthea** synthetic patients), run RAGAS/DeepEval (Recall@k, Faithfulness, Citation Accuracy) + Promptfoo adversarial prompt-injection suite in CI. | New `evals/` directory. | P0.4, P1.5 | CI fails if faithfulness, recall, or injection defense drops below threshold. |

## P2 – Advanced Capabilities (Months 3–5)
- **P2.1 Microsoft Agent Framework 1.0 Migration:** Migrate from legacy SK 1.80 to MAF 1.0 GA for native graph workflows, checkpoints, and supervisor-worker orchestration.
- **P2.2 True FHIR R4 (NRCeS/ABDM) Integration:** Replace untyped `JsonObject` stubs with typed FHIR R4 bundles, LOINC/SNOMED/ICD-10 coding, and ABHA/Consent Manager integration (if targeting India).
- **P2.3 Real MCP Streamable HTTP Server (Conditional):** Only if external AI hosts must consume tools—expose read-only tools via official `ModelContextProtocol` C# SDK with OAuth 2.1 (RFC 9728 / 8707).
- **P2.4 Cross-Encoder Reranking & Contextual Retrieval:** Add reranker stage and document-context prepending for higher precision on complex clinical queries.
- **P2.5 Kubernetes + IaC + DR Drills:** Terraform/Bicep + Helm, separate DB migration Job, Key Vault secrets, PITR backups, automated restore verification, blue-green/canary rollouts.
- **P2.6 Multilingual Support & Accessibility (WCAG 2.1 AA):** Full i18n, screen-reader announcements (`aria-live`), and validated clinical translation safeguards.

## P3 – Experimental & Future Capabilities (6+ Months)
- **P3.1 Clinical Ontology / Graph RAG** (SNOMED/RxNorm multi-hop contraindication graph).
- **P3.2 Ambient Voice Scribe / SOAP Note Generation** (diarized STT + clinician-reviewed structured note drafts).
- **P3.3 Self-Hosted / Quantized SLMs** for local PHI redaction, fast routing, and air-gapped hospital deployments.
- **P3.4 Automated Prompt Optimization** (DSPy-style) driven by clinician feedback & golden evals.
- **P3.5 Multimodal Radiology / DICOM Assistance** (separate safety/regulatory track).

---

# Report G – Technology Recommendations

| Technology | Why Needed | Comparison vs Existing | Pros / Cons | Ops Complexity & Cost | Recommendation |
| :--- | :--- | :--- | :--- | :--- | :---: |
| **.NET 10 LTS** | `.NET 8.0` reached EOL on Nov 10, 2026. | Replaces `.NET 8.0`. | **Pro:** Security patches through Nov 2028, perf & AOT gains. **Con:** Minor breaking changes. | Low; free OSS. | **ADOPT (Now)** |
| **Microsoft Agent Framework 1.0** | Successor uniting SK + AutoGen (GA Apr 3, 2026). | Replaces legacy SK 1.80.0. | **Pro:** Native graph workflows, MCP/A2A, active roadmap. **Con:** Migration effort from SK 1.80. | Low–Med; free OSS. | **ADOPT (P2)** |
| **Keycloak / Entra ID (OIDC + OAuth 2.1)** | Closes critical zero-auth vulnerability. | Replaces nothing (currently missing). | **Pro:** Standards-based JWT, RBAC/ABAC, PKCE. **Con:** IdP setup/ops. | Med; Keycloak OSS / Entra per-MAU. | **ADOPT (Now)** |
| **Redis** | Externalizes chat sessions, SignalR backplane, rate limits, non-PHI cache. | Replaces unbounded `ConcurrentDictionary`. | **Pro:** Horizontal scaling, TTL, fast. **Con:** Extra stateful infra. | Low–Med; managed tier cost. | **ADOPT (P1)** |
| **`Microsoft.Extensions.Http.Resilience` (Polly v8)** | Standardized timeouts, retries+jitter, circuit breakers. | Replaces ad-hoc Polly v7 in RagService only. | **Pro:** First-party .NET, composable. **Con:** Minimal. | Very Low; free OSS. | **ADOPT (P1)** |
| **OpenTelemetry + Langfuse / Arize Phoenix** | Distributed tracing + LLMOps token/cost/eval tracking. | Replaces console-only Serilog. | **Pro:** Vendor-neutral, GenAI conventions, prompt versioning. **Con:** Collector + storage ops. | Med; OSS self-host or SaaS. | **ADOPT (P1)** |
| **Enterprise LLM Endpoint (Azure OpenAI / Bedrock / Vertex)** | Replaces `:free` OpenRouter lacking SLA/DPA/BAA. | Replaces `openrouter.ai` `:free`. | **Pro:** ZDR, BAA/DPA, data residency, SLAs. **Con:** Pay-per-token cost. | Low; metered token cost. | **ADOPT (Now)** |
| **Firely FHIR R4 SDK** | Typed healthcare interoperability (HL7/FHIR/ABDM). | Replaces untyped `JsonObject` stubs. | **Pro:** Standards-compliant validation. **Con:** Learning curve. | Low; OSS core. | **EVALUATE (P2)** |
| **Official `ModelContextProtocol` C# SDK** | Genuine MCP Streamable HTTP + OAuth 2.1 compliance. | Replaces fake REST-only "MCP" facade. | **Pro:** Real tool interoperability. **Con:** Overkill for internal-only APIs. | Low–Med; free OSS. | **EVALUATE (Conditional)** |
| **Temporal / Dapr Workflows** | Durable long-running multi-day human workflows. | Competes with MassTransit sagas. | **Pro:** Replayable durable execution, great retry/timer UX. **Con:** Heavy infra vs MassTransit. | High; extra cluster/server. | **EVALUATE (P2+)** |
| **RAGAS / DeepEval / Promptfoo** | Automated RAG quality & adversarial red-teaming. | Replaces zero AI evals. | **Pro:** CI-friendly metrics, catches regressions. **Con:** Python tooling in a .NET repo. | Low–Med; OSS + judge token cost. | **ADOPT (P1)** |
| **Synthea** | Generates realistic non-PHI synthetic patients. | Replaces `"JohnDoe123"` hardcoded stubs. | **Pro:** Safe dev/eval/demo cohorts, FHIR export. **Con:** Synthetic artifacts. | Very Low; free OSS. | **ADOPT (P1)** |
| **Dedicated Vector DB (Qdrant / Pinecone / Milvus)** | Dedicated vector search engine. | Competes with `pgvector` HNSW. | **Pro:** Advanced filtering at huge scale. **Con:** Dual-write sync complexity. | High; extra DB cost. | **AVOID (For now)** — `pgvector` HNSW handles millions of chunks cleanly once actually queried in DB. |
| **Neo4j / Knowledge Graph DB** | Multi-hop Graph RAG. | New category. | **Pro:** Strong ontology traversal. **Con:** High ingestion/maintenance cost. | High. | **AVOID (For now)** — Revisit only in P3. |
| **Service Mesh (Istio / Linkerd)** | Pod-to-pod mTLS & traffic shaping. | New infra layer. | **Pro:** Zero-trust L4/L7 mesh. **Con:** Huge ops burden for 4 services. | High. | **AVOID (For now)** |

---

# Report H – Interview & Learning Opportunities

This repository is actually a **goldmine of real-world AI Architect / Staff Engineer interview stories** once you understand its gaps and fixes:

1. **The "RAG That Secretly Wasn't Using `pgvector`" Story:** Diagnosing `ToListAsync()` bypassing an HNSW index, spotting the 384-vs-1024 dimension fallback bug, and explaining why silent mock embeddings corrupt cosine similarity.
2. **Deterministic Guardrails vs. Probabilistic Agents in High-Stakes Domains:** Why emergency triage, date validation, drug-allergy checks, and write-action approvals must live *outside* the LLM prompt.
3. **Securing Agentic AI (OWASP LLM Top 10 + Agentic AI ASI01–ASI10):** Real examples from this repo—raw `role` injection into system prompts, indirect prompt injection via EHR/RAG, SSRF via tool parameters, confused-deputy OAuth, and unbounded token loops.
4. **Durable Workflows vs. Non-Deterministic Agents:** Explaining why MassTransit sagas (with Outbox/Inbox, optimistic concurrency, timeouts, and immutable audit ledgers) should execute side effects *after* HITL approval rather than letting an LLM fire them directly.
5. **Protocol Discipline ("When NOT to Use MCP"):** Comparing ordinary REST/FHIR APIs for internal microservices vs. true MCP (Streamable HTTP + OAuth 2.1 RFC 9728/8707) for cross-host tool ecosystems.
6. **Modular Monolith vs. Microservices Trade-Off:** Justifying when 4 services + RabbitMQ helps (isolation, async workflows, independent RAG ingestion scaling) versus when it creates premature operational drag.
7. **Building Measurable Healthcare AI (LLMOps & Evals):** Designing golden datasets with Synthea, evaluating hybrid BM25+dense RAG (Recall@k, MRR, faithfulness, citation entailment), and instrumenting OpenTelemetry GenAI traces without leaking PHI.
8. **Navigating Framework Churn (Semantic Kernel → Microsoft Agent Framework 1.0) & Runtime EOL (.NET 8 → .NET 10 LTS):** Demonstrating pragmatic technical leadership by tracking official lifecycles rather than chasing buzzwords.
9. **India Digital Health Architecture (DPDP Act 2023 + ABDM + NRCeS FHIR R4):** Showing mastery of consent artifacts, HIP/HIU federated design, data residency, purpose limitation, and Clinical Decision Support vs. regulated SaMD boundaries.
