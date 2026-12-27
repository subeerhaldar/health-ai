# Healthcare AI (`health-ai`) – Architecture Audit Summary

**Repository Audited:** `d:\Code\health-ai` (`https://github.com/subeerhaldar/health-ai`)  
**Head Commit:** `8eb5464` (*Updated readme*)  
**Audit Date:** December 27, 2026  

## Overall Verdict: **POC Only — Not Production-Ready or Clinically Deployable**

| Dimension | Score | Rating |
| :--- | :---: | :--- |
| **Engineering Completeness** | **2.2 / 5.0** | POC / Early Prototype |
| **Operational Readiness** | **1.0 / 5.0** | Not Ready |
| **Clinical Readiness** | **0.3 / 5.0** | Unsafe for Clinical Use |

## Deliverable Reports (Reports A–H)

- [report_a_executive_and_challenge.md](report_a_executive_and_challenge.md) — **Report A**: Executive Assessment, readiness scores, README-vs-Reality evidence matrix, strengths, blind spots, Top 20 recommendations, and independent architecture challenge.
- [report_b_c_concepts_and_blindspots.md](report_b_c_concepts_and_blindspots.md) — **Reports B & C**: Complete concept inventory across LLM engineering, Agentic AI, RAG, MCP, AI safety, healthcare, evaluation, LLMOps, infra, enterprise engineering, security, frontend, and DevOps, plus missing concepts and emerging 2026 tech assessments.
- [report_d_e_risks_and_target_arch.md](report_d_e_risks_and_target_arch.md) — **Reports D & E**: Risk register mapped to OWASP LLM Top 10, OWASP Agentic AI (ASI01–ASI10), DPDP/ABDM, and clinical safety, plus target architecture and agent execution lifecycle Mermaid diagrams.
- [report_f_g_h_roadmap_tech_portfolio.md](report_f_g_h_roadmap_tech_portfolio.md) — **Reports F, G & H**: Dependency-aware P0–P3 implementation roadmap, Adopt/Evaluate/Avoid technology matrix (including `.NET 10 LTS` & Microsoft Agent Framework 1.0 GA), and portfolio/interview opportunities.

## Highest-Priority Findings to Address First

1. **Zero AuthN/AuthZ + System Prompt Role Spoofing:** Client-supplied `userId`/`role` go straight into the system prompt (`src/Orchestrator.Api/Services/SessionChatHistoryService.cs:15-18`) behind wide-open `AllowCredentials()` CORS.
2. **Silent Scheduling Bugs & No HITL:** `src/Orchestrator.Api/Plugins/WorkflowPlugin.cs:25-31` silently books `UtcNow.AddDays(7)` on parse failures and fires write sagas without human confirmation.
3. **Broken RAG Execution & Vector Mismatch:** `src/RagService.Api/Program.cs:86` loads all embeddings into RAM (bypassing `pgvector` HNSW), and `src/RagService.Api/Services/OpenRouterEmbeddingService.cs:62` falls back to 384-dim constant vectors against a `vector(1024)` column.
4. **Routing & Tool-Calling Defects:** `src/Orchestrator.Api/Hubs/ChatHub.cs:37-50` uses brittle keyword matching (`"am"`/`"pm"` collisions), and only 1 of 3 agents enables auto tool invocation (`src/Orchestrator.Api/Agents/HealthAgentFactory.cs:26-74`).
5. **EOL Runtime & Missing Safety/Ops Foundations:** `.NET 8.0` reached EOL on November 10, 2026; `NU1903` is suppressed; `.github/workflows/` is empty; no `.dockerignore`; `frontend/Dockerfile` requires pre-built `dist/`; and no emergency triage, clinical disclaimers, or audit ledger exist.

## Next Decisions

- Start implementing **P0 fixes** (AuthN/AuthZ, `.NET 10 LTS` upgrade, RAG `pgvector` fixes, and Orchestrator guardrails).
- Choose target scope: **India ABDM/DPDP** deployment vs. **AI Architect portfolio demo**.
