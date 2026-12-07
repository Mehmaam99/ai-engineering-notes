# AI Engineering 1-Line Rapid Revision (`Modules 1–4`)

> **Purpose:** Fast 5-minute revision before any AI Engineer interview. One crisp line per concept.

---

## Module 1: LLM Fundamentals (Days 1–6)
1. **NLP Evolution:** Rule-based/TF-IDF ignored word order → RNNs/LSTMs read sequentially (slow, forgot early context) → **Transformers** process all tokens in parallel via Self-Attention.
2. **Autoregressive Generation:** An LLM predicts one token at a time, appends it back to the input, and repeats until `<EOS>`.
3. **Training Stages:** **Pre-training** (Base model = text completer) → **SFT** (Q&A assistant) → **RLHF/DPO** (safe, polite, aligned).
4. **Proprietary vs Open-Weight:** Use **Proprietary** (`GPT`/`Claude`) for speed-to-market & top reasoning; **Open-Weight** (`Llama`/`Qwen`) for data privacy, LoRA fine-tuning, and cost control at scale.
5. **Self-Attention ($Q, K, V$):** Query asks *"what am I looking for?"*, Key advertises *"what am I?"*, Value passes *"my meaning"* — divided by $\sqrt{d_k}$ to keep Softmax gradients stable.
6. **Causal Masking & Complexity:** Masks future tokens (`-∞`) so GPT can't peek during training; Self-Attention costs $O(N^2)$ (doubling context = 4x compute).
7. **Tokenization (BPE):** `1 token ≈ 4 chars` or `0.75 English words`; JSON and Roman Urdu split into extra sub-tokens, costing 2x–4x more.
8. **Input vs Output Cost:** Input is processed in parallel (**Prefill** = fast/cheap); Output is generated 1-by-1 (**Decode** = memory-bound, **3x–5x costlier**).
9. **TTFT vs TPOT:** **TTFT** = wait until the **1st output token** appears; **TPOT** = speed of each next token; long answers take much longer than long questions.
10. **Context ≠ Memory:** Context window is temporary RAM (resets every call); long-term memory requires **PostgreSQL + RAG**; dumping 128k+ causes **Lost in the Middle**.
11. **Multimodal (Images/Audio/PDFs):** Vision LLMs split images into patches (`Low-Res ~85` vs `High-Res ~765+` tokens; use **YOLO** for counting); `Whisper + pyannote` beats Native Audio for transcripts/diarization/cost; scanned/table PDFs need **OCR or Vision LLM → Markdown**.
12. **Sampling Parameters:** `temperature=0, top_p=1` for RAG/JSON; tune **one** at a time; `seed` improves reproducibility when `temp > 0`.
13. **`finish_reason`:** Always check before parsing JSON — `"stop"` = complete, `"length"` = truncated at `max_tokens` (danger!).
14. **JSON Mode vs Strict Schema:** JSON Mode guarantees syntax only; **Strict Schema (Pydantic + Constrained Decoding)** guarantees exact keys & types (but not factual truth).
15. **Where LLMs Fail:** **Intrinsic** hallucination contradicts context; **Extrinsic** invents fake facts; math/counting (`"strawberry"`) fails due to sub-word tokens (use **Tools**); **Sycophancy** agrees with wrong users due to RLHF.
16. **Choosing a Model:** Start with **Frontier + Evals** baseline → downgrade to small model if 90–95%+ matches; use **Model Routing** (classifier splits simple vs hard) or **Cascading** (try small first); avoid **Reasoning Models** (`o3`/`R1`) in real-time voice due to hidden thinking tokens.

---

## Module 2: Building with LLM APIs (Days 7–17)
17. **SDK vs Unified Interface:** Raw SDKs lock you into one provider's syntax; **LangChain `ChatModels`** give one `.invoke()` / `.stream()` / `.batch()` API to switch providers in 1 line.
18. **Stateless APIs & History:** LLM APIs forget everything between calls — backend must re-send history using **Sliding Window** + **Summarization**.
19. **Response Metadata:** Always inspect `usage_metadata` (tokens/cost) and `response_metadata["finish_reason"]` (truncation), not just `res.content`.
20. **Quantization:** Compressing weights (`FP16 → 4-bit`) cuts VRAM by **~75%** (`8B`: `16 GB → ~4.5 GB`) so models fit on laptops.
21. **`Ollama` vs `vLLM` & `base_url`:** **`Ollama`** is for local single-user dev; **`vLLM`** uses `PagedAttention` + `Continuous Batching` for 100+ concurrent users; both support OpenAI-compatible `base_url`.
22. **SSE vs WebSockets:** Use **SSE** (`text/event-stream`, 1-way HTTP) for text chat; use **WebSockets** (2-way) for live bidirectional audio.
23. **Stream Cancellation & Errors:** Check `await request.is_disconnected()` + `finally: await stream.aclose()` to stop billing on "Stop"; send `event: error` mid-stream since `HTTP 200` is already sent.
24. **Tool Calling:** LLMs **never** run code — they output JSON (`tool_calls`) using your **`@tool` docstring**, your Python backend executes safely, and returns `ToolMessage`.
25. **Multi-Turn Loops & Context Trimming:** Always cap loops with **`MAX_STEPS`**; run independent tools with `asyncio.gather()`; trim history by **token count** (`tiktoken`), filter huge tool JSONs, and feed errors back in `ToolMessage`.
26. **Retries, Jitter & Fallbacks:** Retry `429`/`500–504` with **Exponential Backoff + Jitter** (stops **Thundering Herd**), fail fast on `400`/`401`/`403`/`404`, and pair `.with_fallbacks()` with a **Circuit Breaker**.

---

## Module 3: Prompt Engineering (Days 18–24)
27. **5-Part Prompt & Delimiters:** Structure prompts as `Role + Task + Positive Constraints + <delimited data> + Format`; wrap untrusted text in `<document>` tags and **never** put secrets in System Prompts.
28. **Prompting Patterns:** **Zero-Shot** (0 examples) → **Few-Shot** (2–5 examples for format) → **CoT** (scratchpad tokens) → **Self-Consistency** (majority vote, $N\times$ cost) → **ReAct** (`Thought → Action → Observation`).
29. **Prompt Injection Defense:** **Indirect Injection** hides inside external PDFs/emails; defend with **Delimiters + Least-Privilege Tools + HITL + Guardrails**.
30. **Systematic Prompt Evals:** Replace "vibes testing" with **Golden Dataset + `pytest` checks + LLM-as-a-Judge** versioned in Git CI/CD.

---

## Module 4: RAG — Retrieval-Augmented Generation (Days 25–56)
31. **RAG vs Fine-Tuning:** Use **RAG** for fresh/private facts, citations, and access control; use **Fine-Tuning (LoRA)** for tone, style, and format (freezes 98% of weights, trains tiny adapters).
32. **Embeddings & Similarity:** Dense embeddings map meaning to vectors (always use the **same** embedding model for docs & queries); **Cosine Similarity** (angle) and **Dot Product** match when vectors are normalized; **L2** = straight-line distance.
33. **Chunking & Metadata:** Use **Recursive Splitting** (`300–800` tokens + `10–20%` overlap); **Parent-Child** searches small chunks (`150` tokens) and feeds the large parent (`800` tokens) to the LLM; prepend `[Doc | Section]` headers + metadata.
34. **Vector DBs (`HNSW` vs `IVF-Flat`) & `pgvector`:** **HNSW** is a fast graph (~99% recall, high RAM, no training); **IVF-Flat** uses clusters (low RAM, needs training); **`pgvector`** keeps relational data + vectors in one ACID DB; always **Pre-Filter** metadata before Top-K.
35. **Hybrid Search & Reranking:** Combine **BM25** (exact codes like `ERR-4042`) + **Dense Vectors** via **RRF** (rank fusion), then run **Two-Stage Retrieval**: Bi-Encoder (`Top-50`, 20ms) → Cross-Encoder Reranker (`Top-5`, accurate); use **Query Rewriting** for follow-ups.
36. **RAGAS & Debugging:** **Precision** = low noise (fix with Reranker); **Recall** = nothing missed (fix with `Top-K`/Hybrid); **Faithfulness** = grounded in `<context>` (fix with `temp=0` + strict prompt); inspect `retrieved_chunks` first to separate **Retrieval** vs **Generation** bugs.

---

## Module 5: AI Agents (Days 57–83)
37. **Workflow vs Agent:** Use **Workflow** for fixed repeatable steps (`Audio → Summary → DB`); use **Autonomous Agent** only when dynamic tool choice is needed.
38. **Agent Patterns:** **ReAct** (`Thought → Action → Obs`, adaptive), **Plan-and-Execute** (plan once, execute cheaply), **Reflection** (`Draft → Critique → Fix`, high quality, higher latency).
39. **LangGraph:** Cyclic State Machine (`State` + `add_messages` reducer, `Nodes`, `Conditional Edges`); **`PostgresSaver` + `thread_id`** gives crash recovery, multi-turn memory, and HITL.
40. **Agent Memory & HITL:** **Short-Term** = `thread_id` (1 chat); **Long-Term** = `user_id` (`Semantic` facts, `Episodic` past runs, `Procedural` rules); **`interrupt()`** pauses risky tools to Postgres and resumes via `Command(resume=...)` without blocking servers.
41. **MCP & Multi-Agent:** **MCP** ("USB-C for AI") turns $M \times N$ into $M + N$ exposing **Tools, Resources, Prompts** over `stdio` (local) or `HTTP/SSE` (remote); stick to **1 Single Agent** until >10–15 tools or strict isolation requires **Supervisor/Handoff**.

---

## Module 6: Shipping to Production (Days 84–100)
42. **Guardrails & PII:** Run fast **Input/Output Guardrails** in **parallel** with main LLM via `asyncio.gather()` (zero extra latency); protect sensitive PII with **Mask → LLM → Unmask** (Presidio/regex).
43. **Semantic & Prefix Caching:** **Redis Semantic Cache** (`Cosine >= 0.95`) answers paraphrased FAQs in ~20ms at $0 cost (never cache private user data!); **Provider Prefix Caching** gives 50–90% discounts when static instructions stay first and dynamic timestamps stay last.
44. **Fine-Tuning (`LoRA`/`QLoRA`):** Follow `Prompting → RAG → Fine-Tuning`; **LoRA** freezes base weights and trains 1–2% adapters; **QLoRA** 4-bit quantizes the base to fine-tune 8B on a 16GB GPU; **Distillation** trains a fast 8B on Frontier outputs for 20x savings.
45. **AI System Design & LLMOps:** Answer System Design in 5 steps (`Math → Architecture → Trade-offs → Safety → Evals`); use **Tracing** (LangSmith/Langfuse) to X-ray every step and **CI/CD Eval Gates** (`pytest` on every PR) to block regressions.
