# Day 8 (Unit 2.2): Open & Local Models

## 1. What "Open-Weight" Actually Means
- **Open-Weight Models (Meta Llama, Alibaba Qwen, Mistral, DeepSeek):**
  - The trained neural network **weights** are downloadable (`safetensors` / `GGUF`), so you can inspect, fine-tune, and host them anywhere.
  - *Interview Nuance:* Most popular models are **open-weight**, not 100% "open-source" (the exact pre-training datasets and training recipes are usually not released, and some have commercial license thresholds like Llama's 700M MAU rule).

---

## 2. Quantization (How an 8B Model Fits on Your Laptop)
Every model parameter is a floating-point number. **Quantization** reduces the precision of each weight so the model uses far less VRAM and runs faster:

- **Quick VRAM Math ($\text{Parameters} \times \text{Bytes per Weight}$):**
  - **FP16 (16-bit / 2 bytes):** `8B model × 2 bytes = ~16 GB VRAM` (plus KV cache overhead).
  - **INT8 (8-bit / 1 byte):** `8B model × 1 byte = ~8 GB VRAM` (negligible quality loss).
  - **INT4 / Q4_K_M (4-bit / 0.5 bytes):** `8B model × 0.5 bytes = ~4–5 GB VRAM` — fits easily on an 8GB–16GB consumer laptop or GPU!
- **Trade-off:** Lower precision (4-bit) slashes VRAM by **~75%** and boosts decode speed (less memory bandwidth needed), with only a small drop in reasoning quality on very hard tasks.

---

## 3. Three Ways to Run Open-Weight Models
1. **Local Development (`Ollama` / `llama.cpp`):**
   - Uses `GGUF` quantized weights; runs on CPU + Apple Silicon / consumer GPU with one command (`ollama run llama3.1:8b`).
   - **Best for:** Local prototyping, offline privacy, single-user apps.
   - **Limitation:** Not built for 50+ concurrent production users.
2. **Production GPU Serving (`vLLM` / `TGI`):**
   - Runs on cloud GPUs (AWS/Azure A10G, L4, H100) using **PagedAttention** and **Continuous Batching** to serve dozens of concurrent users at high throughput.
   - **Best for:** Strict data privacy (VPC/on-prem) and high-traffic self-hosted production.
3. **Serverless Open-Weight APIs (`Groq`, `Together`, `Fireworks`):**
   - Managed fast inference over open-weight models—zero GPU ops, pay-per-token, ultra-fast TTFT/TPOT.
   - **Best for:** Moving fast in production without managing GPU clusters.

---

## 4. The OpenAI-Compatible API Standard
Almost every open model runner (`Ollama`, `vLLM`, `Groq`) exposes an **OpenAI-compatible `/v1/chat/completions` endpoint**. That means you can switch from OpenAI to a local `Ollama` model just by changing `base_url` and `model`:

```python
from langchain_openai import ChatOpenAI

# Point ChatOpenAI to local Ollama instead of api.openai.com
llm = ChatOpenAI(
    base_url="http://localhost:11434/v1",
    api_key="ollama",  # dummy key required by client
    model="llama3.1:8b",
    temperature=0,
)
```

---

## Key Interview Q&As
1. **How much VRAM does an 8B parameter model need in FP16 vs 4-bit quantization?**
   - In FP16 (2 bytes/param), ~16 GB VRAM (plus KV cache). In 4-bit quantization (0.5 bytes/param), ~4–5 GB VRAM—cutting memory by ~75%.
2. **Why would you use `vLLM` instead of `Ollama` in production?**
   - `Ollama` is great for single-user local dev, while `vLLM` uses **PagedAttention** (efficient KV cache memory) and **Continuous Batching** to handle high concurrent traffic on GPUs.
3. **How do you switch an existing OpenAI-based app to a local/self-hosted model with minimal code changes?**
   - Point the OpenAI SDK or `ChatOpenAI` to the local `vLLM` or `Ollama` **OpenAI-compatible `base_url`** (e.g., `http://localhost:11434/v1`).
