# Days 97–100 (Module 6): AI System Design, LLMOps & CV Storytelling

## 1. The 5-Step AI System Design Interview Framework
When an interviewer asks *"Design a Real-Time Customer Support Copilot / Voice RAG System for 100k users"*, never jump straight to tools. Follow this **5-step senior structure**:

1. **Clarify Requirements & Back-of-the-Envelope Math:**
   - Latency SLA (e.g., TTFT `< 500ms`), daily active users, average tokens/request, privacy rules (HIPAA/PII?), and monthly token cost estimate.
2. **High-Level Architecture:**
   - Client → FastAPI (SSE/WebSockets) → Input Guardrail + Semantic Cache (Redis) → Orchestrator (Workflow or LangGraph) → Hybrid RAG (`pgvector` + BM25 + Reranker) → LLM Router (`Small` vs `Frontier`).
3. **Justify Trade-Offs (Why X over Y?):**
   - Why `SSE` vs `WebSockets`? Why `pgvector` vs Pinecone? Why `Workflow` vs `Agent`? Why `Whisper + pyannote` vs Native Audio?
4. **Failure Modes, Guardrails & Fallbacks:**
   - `429` Backoff + Jitter, `.with_fallbacks()` + Circuit Breaker, `is_disconnected()` cancellation, `Mask → LLM → Unmask` PII, HITL `interrupt()`.
5. **Evals & Observability:**
   - Golden Dataset + `pytest` + RAGAS (`Precision`, `Recall`, `Faithfulness`) + Tracing.

---

## 2. LLMOps: Tracing & CI/CD Eval Gates
- **Distributed Tracing (LangSmith / Langfuse / OpenTelemetry):**
  - Logs every step of a multi-hop RAG or Agent run: `Query Rewrite (120ms)` → `Hybrid Search (25ms)` → `Rerank (90ms)` → `LLM (600ms, 420 tokens)`.
  - Essential for pinpointing *which* exact node caused high latency or a bad answer.
- **CI/CD Eval Gates (GitHub Actions):**
  - Run deterministic `pytest` schema checks + Golden Dataset evals on every Pull Request—blocking merges if Faithfulness or JSON pass rate drops below threshold (e.g., `< 95%`).

---

## 3. Defending Your CV Projects (STAR + Trade-Offs)
For every project on your CV, prepare a crisp **60-second pitch** covering:
- **Scale & Impact:** e.g., *500+ clinical sessions/month, 60% documentation time saved*.
- **Why You Chose This Stack:** e.g., *Cascaded `Whisper + pyannote` over Native Audio for speaker diarization, auditability, and cost; `LangGraph + pgvector` for stateful workflows and single-DB ACID consistency*.
- **Hardest Bug You Solved:** e.g., *Handling noisy audio, chunking boundaries, or stream cancellation*.

---

## Key Interview Q&As
1. **How do you structure an AI System Design interview answer?**
   - Clarify SLA/cost math → High-level architecture → Justify trade-offs (`SSE` vs `WS`, `pgvector`, `Hybrid RAG`, `Routing`) → Failure modes & guardrails → Evals & tracing.
2. **Why is Distributed Tracing critical in Agentic/RAG apps compared to traditional REST APIs?**
   - A single user request triggers multiple non-deterministic LLM calls, vector queries, and tool executions; tracing reveals exact token cost, latency bottlenecks, and prompt/chunk inputs per step.
3. **What is a CI/CD Eval Gate?**
   - An automated check in GitHub Actions running `pytest` + Golden Dataset evals on every prompt/code change so regressions never reach production.
