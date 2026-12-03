# Day 8 (Unit 2.2): Open & Local Models (Easy Study Guide)

---

## 1. "Open-Weight" Ka Asal Matlab
- Llama, Qwen, Mistral, DeepSeek ke **trained weights** publicly downloadable hain — aap unhein apne server par chala aur fine-tune kar sakte ho.
- *Interview Note:* Inhein **open-weight** kehte hain (100% open-source nahi, kyunke unke training datasets public nahi hote).

---

## 2. Quantization (Photo Compression Example — 8B Model Laptop Par!)
Socho aapke paas ek **16 MB ki heavy photo** hai. Aap usay **4 MB ki JPEG** bana dete ho — dekhne mein almost wahi lagti hai, lekin **4x kam jagah** leti hai!

**`Llama-3.1-8B` Example:**
- Model ke andar ek weight number hai: `0.38492017`.
- **Bina Quantization (FP16 — 2 bytes/param):** `8 Billion × 2 bytes = 16 GB VRAM` → normal 8GB laptop par **Out of Memory Crash!**
- **4-bit Quantization (`Q4_K_M` — 0.5 bytes/param):** Number round-off hokar `0.38` jaisa chota ho jata hai → `8 Billion × 0.5 bytes = ~4.5 GB VRAM` → **75% memory bach gayi** aur laptop par aaram se chal gaya! *(Bas bohot hard math/coding mein 2–3% accuracy drop aa sakti hai).*

---

## 3. `Ollama` vs `vLLM` (Personal Car vs Metro Bus)
1. **`Ollama` (Laptop / Local Dev):** 1 command (`ollama run llama3.1:8b`) mein laptop par chalta hai. Single user aur offline privacy ke liye best — lekin **100 concurrent users** par slow/crash ho jayega.
2. **`vLLM` (Production Cloud GPUs):** Jab 100+ users ek sath chat karein, to **`vLLM`** lagate hain — ye **`PagedAttention`** aur **`Continuous Batching`** se GPU par high concurrent traffic handle karta hai.
3. **Serverless APIs (`Groq`, `Together`):** Zero GPU tension, ultra-fast open models, pay-per-token.

---

## 4. `base_url` Standard (Universal Charger Plug)
`Ollama`, `vLLM`, aur `Groq` sab OpenAI jaisa `/v1/chat/completions` endpoint dete hain — bas **1 line (`base_url="http://localhost:11434/v1"`)** badlo aur aapka OpenAI code local model par chal jata hai!

---

## Quick Interview Q&A
1. **8B model ko FP16 vs 4-bit mein kitna VRAM chahiye?** ~16 GB vs ~4.5 GB (75% savings).
2. **Production mein `Ollama` ki jagah `vLLM` kyun?** `PagedAttention` + `Continuous Batching` ke zariye concurrent users serve karne ke liye.
3. **Bina code rewrite kiye local model par kaise switch karte hain?** `base_url` change karke.
