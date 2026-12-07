# Days 93–96 (Module 6): Fine-Tuning (`LoRA` & `QLoRA`) (Easy Study Guide)

---

## 1. Optimization Ladder: Prompting → RAG → Fine-Tuning
Day 1 par kabhi Fine-Tuning mat start karo — hamesha is order mein jao:
1. **Prompting / Few-Shot:** 10 minutes mein ready (70% kaam yahin ho jata hai).
2. **RAG:** Jab naya/private data ya citations chahiye hon.
3. **Fine-Tuning (Jab Zaroorat Ho):**
   - **Style / Format Lock Karne Ke Liye:** Har call par 3,000-token ke few-shot examples bhejne ke bajaye model ko format sikha do (e.g., medical SOAP notes).
   - **Distillation (Paisa Bachane Ke Liye):** `GPT-4o` se 1,000 perfect examples generate karwa kar ek chote **`Llama-8B`** ko fine-tune kar do — ab 8B model bhi **20x saste** mein wahi quality dega!

---

## 2. Full Fine-Tuning vs `LoRA` vs `QLoRA`
1. **Full Fine-Tuning:** Poore 8B/70B model ke saare weights update karta hai.
   - *Masla:* Bohot mehnge GPUs (`60–160+ GB VRAM`) chahiye, aur **Catastrophic Forgetting** (naya seekhne ke chakkar mein purana bhool jana) ho sakta hai!
2. **`LoRA` (Low-Rank Adaptation):**
   - Original model ko **freeze** kar deta hai, aur side mein sirf **1–2% chote adapters** train karta hai!
   - Ek hi base model par 50 clients ke liye **20–50 MB ki alag LoRA files** swap kar sakte ho!
3. **`QLoRA` (Quantized LoRA):**
   - Frozen base model ko **4-bit** mein compress karke uske upar LoRA train karta hai — isse ek **8B model single 16GB GPU (Colab T4)** par bhi fine-tune ho jata hai!

---

## 3. Dataset Quality > Size (`500` Clean > `50,000` Kachra)
- **500–1,000 clean `(Instruction → Ideal Output)` examples** 50,000 noisy examples se behtar hote hain.
- **Overfitting Check:** 10–20% validation set alag rakho; agar validation loss badhne lage to training rok do.
- **Catastrophic Forgetting Se Bachav:** Training data mein 10–15% general Q&A examples bhi mix rakho.

---

## Quick Interview Q&A
1. **Full Fine-Tuning vs LoRA vs QLoRA?** Full = sab weights update; LoRA = base freeze + 1–2% adapters; QLoRA = 4-bit base + LoRA (16GB GPU par chalta hai).
2. **Distillation kya hota hai?** Frontier model (`GPT-4o`) ke outputs se ek chote `8B` model ko fine-tune karke 20x sasta aur fast banana.
3. **Catastrophic Forgetting kya hai aur kaise rokte hain?** Naya task seekh kar purani skills bhool jana — **LoRA** + general examples mix karke rokte hain.
