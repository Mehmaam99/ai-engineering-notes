# Day 6 (Unit 1.6): Choosing a Model

## 1. The Iron Triangle: Quality vs Speed (Latency) vs Cost
In production AI engineering, there is no single "best" model—every model choice balances three competing axes:
- **Quality (Accuracy / Reasoning):** How well the model handles complex instructions, edge cases, and multi-step logic.
- **Speed (Latency / TTFT & TPOT):** Critical for real-time UX (voice copilots, autocomplete, live chat).
- **Cost ($ per 1M input/output tokens):** Critical at scale (millions of requests per month).

**Rule of Thumb:** Using a flagship frontier model for a simple classification or extraction task is over-engineering—it burns 10x–30x more money and adds unnecessary latency.

---

## 2. Frontier / Reasoning Models vs Small / Fast Models
- **Frontier & Reasoning Models (e.g., GPT-4o, Claude Sonnet/Opus, o3-mini / DeepSeek-R1):**
  - **Best for:** Complex coding, multi-step agent planning, legal/medical synthesis, subtle edge cases.
  - **Trade-off:** Higher cost and higher latency (especially reasoning models that emit hidden "thinking" tokens before answering).
- **Small & Fast Models (e.g., Llama-3.1-8B, Qwen-7B, GPT-4o-mini, Haiku, Groq-hosted Llama):**
  - **Best for:** Intent classification, sentiment analysis, simple JSON extraction, routing, summarizing short chunks.
  - **Trade-off:** Weaker on deep multi-step reasoning, but **10x–30x cheaper** and **sub-second latency**.

---

## 3. Model Routing & Cascading (Senior System Design Pattern)
Instead of sending 100% of traffic to one model, production systems use **two patterns**:
1. **Model Router:** A lightweight classifier (or fast 8B model) inspects the incoming query:
   - Simple FAQ / extraction → routes to **Small/Fast model** (80% of traffic).
   - Complex analysis / multi-step reasoning → routes to **Frontier model** (20% of traffic).
   - **Result:** Cuts API bills by **60%–80%** while keeping quality high.
2. **Model Cascading (Fallback Upgrade):** Try the cheap/fast model first; only escalate to the frontier model if confidence is low or schema validation fails.

---

## 4. Build vs Buy Checklist (How to Decide in Interviews)
1. **Start with a Frontier API + Evals:** Build your baseline and golden test dataset first so you know what "100% quality" looks like.
2. **Distill / Downgrade with Data:** Test smaller models (`4o-mini`, `Llama-8B`) against that same eval set—if accuracy holds at 95%+, switch and save 20x cost.
3. **Privacy / Compliance Check:**
   - Standard SaaS → Proprietary API (OpenAI/Anthropic/Gemini).
   - Strict HIPAA / Banking / On-Prem → Self-hosted Open-Weight (`vLLM` / `Ollama` in your VPC) or Enterprise Zero-Data-Retention (ZDR) endpoints.
4. **Never use Reasoning Models (`o1`/`o3`/`R1`) for simple real-time chat:** Hidden thinking tokens add seconds of TTFT delay and extra output token cost!

---

## Key Interview Q&As
1. **How do you choose between a large frontier model and a small fast model in production?**
   - Start with a frontier model to establish an accuracy baseline on an eval suite, then benchmark smaller models (or use a **Model Router** to send 80% of simple tasks to a small model and 20% complex tasks to the frontier model).
2. **When should you NOT use a reasoning model (like o3 / DeepSeek-R1)?**
   - For latency-sensitive real-time chat, voice copilots, or simple extraction—because thinking tokens inflate TTFT latency and output token cost.
3. **What are the 3 hosting options for Open-Weight models?**
   - (1) Managed fast inference APIs (Groq, Together), (2) Private cloud VPC (`vLLM` / TGI on AWS/Azure GPUs), or (3) Local edge (`Ollama` / `llama.cpp`).
