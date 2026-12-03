# Day 1 (Unit 1.1): Introduction to LLMs, Evolution & Self-Attention (Easy Study Guide)

---

## 1. Purana NLP → RNNs → Transformers (Asal Kahani)

Imagine karein ek sentence hai:
> *"The **river** was overflowing because **it** rained all night."*

1. **Purana NLP (Bag-of-Words / TF-IDF):**
   - Ye sirf words ki ginti karta tha (`river: 1, rained: 1`). Isko ye bilkul nahi pata hota tha ke `"dog bites man"` aur `"man bites dog"` ka matlab alag hai.

2. **RNNs & LSTMs (Ek-Ek Word Padhna):**
   - RNN is sentence ko **ek-ek word karke** (left-to-right) padhta tha: pehle `"The"` → phir `"river"` → phir `"was"`...
   - **2 Bade Masle:**
     - **No Parallelism (Slow Training):** Jab tak Word #5 process na ho, Word #6 start hi nahi ho sakta! Isliye GPU ke hazaron cores ek sath use nahi ho sakte the.
     - **Long Context Bhool Jana:** Paragraph ke end tak pahunchte-pahunchte shuru ki baat (`"river"`) memory box mein fade ho jati thi.

3. **Transformers (2017 — Game Changer):**
   - Transformer ne kaha: *"ek-ek word karke mat padho — poore sentence ko ek sath table par rakho!"*
   - **Self-Attention** ki wajah se `"it"` directly `"river"` se connect ho jata hai, aur saare words **ek sath parallel** process hote hain — isi se GPT aur Claude jaise LLMs bane!

---

## 2. Autoregressive Next-Token Prediction & 3 Training Stages

- **Autoregressive ka Matlab:** Model ek word predict karta hai → usay wapas input mein jodta hai → agla word predict karta hai (`"The sky is"` → `"blue"` → `"The sky is blue"` → `"."` → `<EOS>`).
- **Base Model se ChatGPT Kaise Banta Hai? (3 Stages):**
  1. **Pre-training (Base Model):** Internet par sirf agla word guess karna seekha. Agar Base Model se poocho *"Write an email to my boss"*, to wo jawab dene ke bajaye blog tutorial complete karne lagega (*"Step 1: Open Gmail..."*).
  2. **SFT (Supervised Fine-Tuning):** Lakhon `(Question → Ideal Answer)` examples dikha kar usay **assistant** ki tarah jawab dena sikhaya jata hai.
  3. **Alignment (RLHF / DPO):** Humans 2 answers rank karte hain (*"Answer A zyada helpful aur safe hai"*), jisse model polite aur safe banta hai.

---

## 3. Proprietary (Closed) vs Open-Weight Models

- **Proprietary (`GPT`, `Claude`, `Gemini`):** API call karo, zero GPU tension, best reasoning — lekin per-token cost aur data company ke server par jata hai.
- **Open-Weight (`Llama`, `Qwen`, `Mistral`):** Weights download karke apne server (`vLLM`/`Ollama`) par chalao — **full privacy + LoRA fine-tuning**, lekin self-host karne par GPUs manage karne padte hain.

---

## 4. Self-Attention ($Q, K, V$) — YouTube Search Example

Sentence: *"The **animal** didn't cross the street because **it** was too **tired**."*

- **Query ($Q$):** `"it"` poochta hai: *"Main kis noun ki baat kar raha hoon?"*
- **Key ($K$):** `"animal"` kehta hai *"Main living noun hoon"*, `"street"` kehta hai *"Main jagah hoon."*
- **Value ($V$):** Match hone par `"animal"` apna asal meaning `"it"` ko de deta hai.

**Formula:** `Attention(Q, K, V) = softmax((Q * K^T) / sqrt(d_k)) * V`
- **`sqrt(d_k)` se divide kyun karte hain?** Taake bade dot-product numbers Softmax ke gradients ko zero (*vanishing gradient*) na kar dein.
- **Causal Masking:** Training ke waqt future words par `-∞` mask lagate hain taake GPT agla word dekh kar cheating na kare.
- **Complexity:** `O(N^2)` — context double karne par compute **4x** badhta hai!

---

## Quick Interview Q&A
1. **RNN sequential tha ya parallel?** RNN **sequential** tha; **Transformer parallel** hai.
2. **Base Model aur Instruct Model mein kya farq hai?** Base sirf pre-trained hai; Instruct par **SFT + RLHF/DPO** hua hai.
3. **GPT training mein future token dekhne se kaise rokte hain?** **Causal Masking** se.
