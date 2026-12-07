# 100 Days of AI Engineering Roadmap (Interview-First + End Projects)

**Source:** `https://ai-engineer-roadmap-2026.vercel.app/100-days`  
**Strategy:** Complete **Modules 1–6 (Interview Prep + Notes + Track-1 Shorts: Topics, Scripts & Image Prompts)** at your fastest pace, then build **2 Live Real-Time Showcase Projects** at the end. Replace `☐` with `✅` when done.

---

## Module 1: LLM Fundamentals (Days 1–6) — *Exact Accelerated Roadmap*

| Day | Unit | Topic | Notes (`.md`) | Shorts (Topic + Script + Prompts) | Done |
| :---: | :---: | :--- | :---: | :---: | :---: |
| **1** | **1.1** | **How LLMs Work (Intro, Evolution, Next-Token Prediction, Base vs Instruct)** | ✅ | ✅ *(3 Shorts)* | ✅ |
| **2** | **1.2** | **Tokens, Context and Latency** (Tokens vs words, Input vs Output cost, TTFT/TPOT, Context ≠ Memory, Bigger ≠ Better) | ✅ | ✅ *(6 Shorts)* | ✅ |
| **3** | **1.3** | **Beyond Text: Images, Audio and PDFs** (Multimodal inputs, Vision tokens, Audio/PDF parsing) | ✅ | ✅ *(3 Shorts)* | ✅ |
| **4** | **1.4** | **Controlling Output** (Temperature, Top-P, Max Tokens, Stop Sequences, Structured Output/JSON) | ✅ | ✅ *(4 Shorts)* | ✅ |
| **5** | **1.5** | **Where LLMs Fail** (Hallucinations, Knowledge Cutoffs, Math/Reasoning limits, Sycophancy, Prompt Sensitivity) | ✅ | ✅ *(3 Shorts)* | ✅ |
| **6** | **1.6** | **Choosing a Model** (Proprietary vs Open-Weight, Frontier vs Small/Fast models, Cost/Latency/Quality trade-offs) | ✅ | ✅ *(2 Shorts)* | ✅ |

---

## Module 2: Building with LLM APIs (Days 7–17) — *Accelerated Roadmap*

| Day | Unit | Topic | Notes (`.md`) | Shorts (Topic + Script + Prompts) | Done |
| :---: | :---: | :--- | :---: | :---: | :---: |
| **7** | **2.1** | **LangChain Basics & Conversations** (Chat models, message roles, stateless history, prompt templates, API keys & token inspection) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **8** | **2.2** | **Open & Local Models** (Ollama / Hugging Face / Groq, running open-weight models locally or via fast APIs) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **9–10** | **2.3** | **Parameters & Streaming Responses (SSE)** (`temperature`, `top_p`, `text/event-stream`, TTFT, `asyncio` cancellation) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **11–12** | **2.4** | **Structured Outputs & Tool Calling** (JSON Mode, Pydantic v2 schemas, defining tools & executing functions) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **13–14** | **2.5** | **Multi-turn Tool Loops & Context Management** (Decide → Execute → Evaluate, `tiktoken`, sliding window/summarization) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **15–16** | **2.6** | **Error Handling, Retries & Multimodal APIs** (`429` exponential backoff + jitter, fallbacks, Images/Audio/PDFs) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **17** | **2.7** | **Module 2 Revision & Interview Q&A** (Async FastAPI, Streaming, Retries, Structured Outputs, Tool Calling) | ✅ | — | ✅ |

---

## Module 3: Prompt Engineering (Days 18–24)

| Days | Topic Group | Notes (`.md`) | Shorts (Topic + Script + Prompts) | Done |
| :---: | :--- | :---: | :---: | :---: |
| **18–19** | **Prompt Anatomy & Separation** (System vs User instructions, delimiters, avoiding prompt leakage) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **20–21** | **Prompting Patterns** (Zero-shot, Few-shot, Chain-of-Thought, Self-Consistency, ReAct) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **22–23** | **Prompt Reliability & Safety** (Prompt injection defense, jailbreak guardrails, output validation) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **24** | **Systematic Prompt Evaluation** (Measuring accuracy with `pytest` / Promptfoo, prompt versioning) | ✅ | ✅ *(included)* | ✅ |

---

## Module 4: RAG — Retrieval-Augmented Generation (Days 25–56)

| Days | Topic Group | Notes (`.md`) | Shorts (Topic + Script + Prompts) | Done |
| :---: | :--- | :---: | :---: | :---: |
| **25–29** | **RAG Fundamentals & Embeddings** (Why RAG vs Fine-Tuning, dense embeddings, cosine similarity) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **30–35** | **Document Parsing & Chunking Strategies** (Fixed, recursive, semantic, parent-child chunking, metadata) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **36–42** | **Vector Databases & Indexing** (`pgvector`, Qdrant/Chroma, HNSW vs IVF-Flat, filtering) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **43–49** | **Hybrid Search & Reranking** (BM25 + Dense Vectors, RRF, Cross-Encoder Reranking, Query Rewriting) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **50–56** | **RAG Evaluation & Production Debugging** (RAGAS: Faithfulness, Context Precision/Recall, Citations) | ✅ | ✅ *(2 Shorts)* | ✅ |

---

## Module 5: AI Agents (Days 57–83)

| Days | Topic Group | Notes (`.md`) | Shorts (Topic + Script + Prompts) | Done |
| :---: | :--- | :---: | :---: | :---: |
| **57–63** | **Agentic Loops & Planning** (ReAct, Plan-and-Execute, Reflection, Workflows vs Autonomous Agents) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **64–70** | **LangGraph & Stateful Orchestration** (State, Nodes, Conditional Edges, Cycles, Checkpointing) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **71–76** | **Agent Memory & Human-in-the-Loop (HITL)** (Short-term vs PostgreSQL long-term memory, approval gates) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **77–83** | **MCP (Model Context Protocol) & Multi-Agent** (MCP servers/clients, Supervisor patterns, error recovery) | ✅ | ✅ *(2 Shorts)* | ✅ |

---

## Module 6: Shipping to Production (Days 84–100)

| Days | Topic Group | Notes (`.md`) | Shorts (Topic + Script + Prompts) | Done |
| :---: | :--- | :---: | :---: | :---: |
| **84–88** | **Guardrails, Security & PII Redaction** (Input/Output validation, prompt injection, secrets & compliance) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **89–92** | **Cost, Latency & Semantic Caching** (Redis semantic cache, model routing, token/cost observability) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **93–96** | **Open Models & Fine-Tuning (LoRA)** (Ollama/vLLM, Unsloth LoRA, when to Fine-Tune vs RAG) | ✅ | ✅ *(2 Shorts)* | ✅ |
| **97–100** | **AI System Design, LLMOps & Mock Interviews** (Tracing, CI/CD eval gates, scaling, CV deep-dives) | ✅ | ✅ *(2 Shorts)* | ✅ |

---

## End Phase: Live Showcase Projects & Job Blitz
- [ ] **Project #1:** Real-Time Voice/Audio AI Copilot + Hybrid RAG (`ai-voice-rag-copilot` — FastAPI + WebSockets + `pgvector` + React, deployed live).
- [ ] **Project #2:** Guarded Multi-Agent Ops Platform with MCP + LangGraph + HITL + Eval Dashboard (deployed live).
- [ ] **Portfolio & Outreach:** Update `syedmuhammadmehmam.site`, pin both GitHub repos, and launch targeted Senior AI Engineer applications.
