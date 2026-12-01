# Day 8 (Unit 2.2): Open & Local Models (Roman Urdu + Interview Prep)

---

## 1. "Open-Weight" ka Asal Matlab
- **Open-Weight Models (Llama, Qwen, Mistral, DeepSeek):** Inke trained weights publicly downloadable hote hain — aap unhein apne server par chala sakte ho aur LoRA se fine-tune kar sakte ho.
- **Interview Nuance:** Zyada tar models **open-weight** hain, 100% open-source nahi (unke exact training datasets public nahi hote).

---

## 2. Quantization (8B Model Laptop Par Kaise Chalta Hai?)
Model ka har parameter ek number hota hai. **Quantization** un numbers ki precision kam karke model ka size aur VRAM requirement **75% tak kam** kar deti hai:

- **Quick VRAM Math (`Parameters × Bytes per Weight`):**
  - **FP16 (16-bit = 2 bytes):** `8B × 2 = ~16 GB VRAM` (+ KV cache).
  - **INT8 (8-bit = 1 byte):** `8B × 1 = ~8 GB VRAM` (almost zero quality loss).
  - **4-bit / GGUF (0.5 bytes):** `8B × 0.5 = ~4–5 GB VRAM` — aaram se 8GB/16GB laptop par chal jata hai!
- **Fayda:** Kam VRAM + faster generation speed (kyunke memory se kam data read hota hai), thode se accuracy trade-off ke sath.

---

## 3. Open Models Chalane Ke 3 Tareeqe
1. **`Ollama` / `llama.cpp` (Local Dev):** 1 command (`ollama run llama3.1:8b`) mein laptop par chalta hai. Single-user testing aur offline privacy ke liye best, lekin 50+ concurrent users ke liye nahi.
2. **`vLLM` (Production GPU Server):** Cloud GPUs (AWS/Azure) par chalta hai; **PagedAttention** aur **Continuous Batching** se high concurrent traffic handle karta hai.
3. **Serverless APIs (`Groq`, `Together`):** Managed ultra-fast open models — zero GPU tension, pay-per-token.

---

## 4. OpenAI-Compatible API Standard
`Ollama`, `vLLM`, aur `Groq` sab OpenAI jaisa `/v1/chat/completions` endpoint dete hain — isliye sirf **`base_url`** change karke (`http://localhost:11434/v1`) aapka OpenAI code local model par chal jata hai!

---

## Interview Prep Q&A (Quick Revision)
1. **8B model ko FP16 vs 4-bit mein kitna VRAM chahiye?**
   - FP16 mein ~16 GB (+ KV cache), aur 4-bit quantization mein ~4–5 GB.
2. **Production mein `Ollama` ki jagah `vLLM` kyun use karte hain?**
   - `vLLM` **PagedAttention** aur **Continuous Batching** se multiple concurrent users ko fast serve karta hai.
3. **OpenAI code ko bina rewrite kiye local model par kaise chalate hain?**
   - OpenAI-compatible `base_url` (`http://localhost:11434/v1`) set karke.
