# Days 97–100 (Module 6): AI System Design, LLMOps & CV Prep (Easy Study Guide)

---

## 1. 45-Minute AI System Design Interview Ka 5-Step Blueprint
Jab interviewer bole *"Design a Real-Time Voice/Support Copilot for 100k users"*, to seedha tools mat gino — ye **5 steps** bolo:
1. **Requirements & Math:** TTFT kitna chahiye (`< 500ms`), daily requests kitni hain, PII/privacy rules kya hain, aur monthly token cost estimate.
2. **Architecture Flow:** `Client → FastAPI (SSE/WS) → Parallel Guardrail + Redis Semantic Cache → Hybrid RAG (pgvector + BM25 + Reranker) → Model Router (Small vs Frontier)`.
3. **Trade-Offs Explain Karo:** `SSE` vs `WebSockets` kyun? `pgvector` kyun? `Workflow` vs `Agent` kyun? `Whisper + pyannote` vs Native Audio kyun?
4. **Failures & Safety:** `429` Backoff + Jitter, `.with_fallbacks()` + Circuit Breaker, `is_disconnected()` cancellation, `Mask → LLM → Unmask` PII, HITL `interrupt()`.
5. **Evals & Tracing:** RAGAS (`Precision, Recall, Faithfulness`) + LangSmith/Langfuse Tracing.

---

## 2. LLMOps: Tracing & CI/CD Eval Gates
- **Tracing (LangSmith / Langfuse / OpenTelemetry):**
  - Har request ke har step ka X-ray dikhata hai: `Query Rewrite (120ms)` → `pgvector (25ms)` → `Rerank (90ms)` → `LLM (600ms)` — taake turant pata chale latency ya ghalat jawab kahan se aaya.
- **CI/CD Eval Gate (GitHub Actions):**
  - Har PR par `pytest` + Golden Dataset evals run hon — agar accuracy/schema pass rate `< 95%` gire, to merge block ho jaye!

---

## 3. Apne CV Projects Defend Karna (Xloop / PurposeLee / OrbitThink)
Har project ke liye **60-second pitch** ready rakho:
- **Metrics:** e.g., *500+ clinical sessions/month, 60% time saved*.
- **Architecture Trade-offs:** *"`Whisper + pyannote` isliye choose kiya kyunke diarization, auditable transcript, aur kam cost chahiye thi."*
- **Hardest Bug Solved:** Ek real production challenge aur uska fix!

---

## Quick Interview Q&A
1. **AI System Design answer kaise structure karein?** Requirements/Math → High-level Architecture → Trade-offs → Guardrails/Fallbacks → Evals/Tracing.
2. **RAG/Agent apps mein Tracing kyun zaroori hai?** Ek request mein multiple LLM/DB/tool calls hoti hain — har step ki latency, tokens, aur retrieved chunks dekhne ke liye.
3. **CI/CD Eval Gate kya hai?** GitHub Actions mein automated `pytest` + Golden Dataset check taake broken prompts deploy na hon.
