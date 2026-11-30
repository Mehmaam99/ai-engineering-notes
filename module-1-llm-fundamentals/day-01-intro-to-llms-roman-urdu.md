# Day 1: Introduction to LLMs, Evolution & Self-Attention (Roman Urdu + Interview Prep)

---

## 1. Traditional NLP → RNNs/LSTMs → Transformers (Evolution)

Imagine karein ek sentence hai:
> *"The **river** was overflowing because **it** rained all night."*

1. **Purana NLP (Bag-of-Words / TF-IDF):**
   - Ye sirf words ki ginti karta tha (`river: 1, rained: 1...`). Isko ye bilkul nahi pata hota tha ke `"dog bites man"` aur `"man bites dog"` ka matlab alag hai.

2. **RNNs & LSTMs (Sequential Reading):**
   - RNN is sentence ko **ek-ek word karke** (left-to-right) padhta tha: pehle `"The"` → phir `"river"` → phir `"was"`...
   - Har step par wo pichli saari baat ko ek chote se memory box (**hidden state**) mein daba kar aage bhejta tha.
   - **2 Bade Masle:**
     - **No Parallelism:** Jab tak Word #5 process na ho, Word #6 start hi nahi ho sakta! Isliye GPU ke thousands of cores ko ek sath parallel use nahi kar sakte the.
     - **Forgetting Long Context:** Paragraph ke end tak pahunchte-pahunchte shuru ki baat (`"river"`) fade ho jati thi.

3. **Transformers (2017 — *"Attention Is All You Need"*):**
   - Transformer ne kaha: *"ek-ek word karke mat padho — poore sentence ko ek sath table par rakho!"*
   - **Self-Attention** ki madad se har word seedha baaki har word ko dekh sakta hai (`"it"` directly `"river"` se connect hota hai).
   - Saare words **ek sath parallel** process hote hain, isliye GPUs par trillion-token training aur modern LLMs possible hue.

---

## 2. Autoregressive Next-Token Prediction & 3 Training Stages

1. **Autoregressive Generation:**
   - Aap dete ho: `"The sky is"` → Model apni vocabulary par probability nikalta hai → `"blue"` pick karta hai → usay wapas input mein jodta hai (`"The sky is blue"`) → agla token predict karta hai → `<EOS>` (End-of-Sequence) par ruk jata hai.
   - Isi *"apna output wapas input mein daal kar agla word nikalna"* ko **Autoregressive Generation** kehte hain.

2. **Base Model se ChatGPT/Claude Kaise Banta Hai? (3 Stages):**
   - **Stage 1 — Pre-training (Base Model):** Internet ke trillions of tokens par sirf text complete karna seekhta hai. Agar Base Model se poocho *"Write an email to my boss"*, to wo jawab dene ke bajaye tutorial complete kar sakta hai (*"Step 1: Open Gmail..."*).
   - **Stage 2 — SFT (Supervised Fine-Tuning):** Lakhon `(Question → Ideal Answer)` examples dikha kar model ko **assistant** ki tarah jawab dena sikhaya jata hai.
   - **Stage 3 — Alignment (RLHF / DPO):** Humans 2 answers compare karke rank karte hain (*"Answer A zyada accurate aur safe hai"*), jisse model helpful, polite, aur safe banta hai.

---

## 3. Proprietary (Closed) vs Open-Weight Models

- **Proprietary / Closed-Weight (OpenAI GPT, Anthropic Claude, Google Gemini):**
  - Weights private servers par hote hain; aap API call karke per-token pay karte ho.
  - **Kab use karein:** Jab best reasoning quality chahiye, zero GPU setup chahiye, aur data cloud par bhejne mein masla na ho.
- **Open-Weight (Meta Llama, Alibaba Qwen, Mistral, DeepSeek):**
  - Weights downloadable hote hain; aap apne server/VPC (`vLLM`, `Ollama`) par run kar sakte ho ya fast APIs (`Groq`) par chala sakte ho.
  - **Kab use karein:** Jab **data privacy** strict ho (healthcare/banking), ya **LoRA fine-tuning** karni ho, ya high volume par **cost control** karni ho.

---

## 4. Attention Mechanism & Self-Attention ($Q, K, V$)

### Attention vs Self-Attention
- **Attention Mechanism:** Translation models mein har output word banate waqt input ke sirf relevant words par focus (weight) dena.
- **Self-Attention:** Jab **ek hi sentence** ke words aapas mein ek doosre ko dekhein taake sahi context samajh aaye.
  - *Example:* `"The animal didn't cross the street because it was too tired."` → `"it"` = `"animal"` (agar `"tired"` ko `"wide"` kar dein to `"it"` = `"street"`).

### $Q, K, V$ (Query, Key, Value) — Search Analogy
- **Query ($Q$):** *"Mujhe kya chahiye?"* (`"it"` poochta hai: *"Main kis noun ki baat kar raha hoon?"*)
- **Key ($K$):** *"Mere paas kya label hai?"* (`"animal"` = *"living noun"*, `"street"` = *"place noun"*)
- **Value ($V$):** *"Agar match ho jaye to mera asal meaning le lo."*

**Formula:**
$$\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{Q K^T}{\sqrt{d_k}}\right) V$$

1. **$Q \cdot K^T$:** Query aur Key ka dot product (match score).
2. **$\div \sqrt{d_k}$:** Scaling — taake bade numbers ki wajah se Softmax ke gradients zero na hon.
3. **Softmax:** Scores ko probabilities mein badalna (sum = `1.0`).
4. **$\times V$:** Weighted sum — `"it"` ke vector mein `"animal"` ka meaning mix ho jata hai.

- **Multi-Head Attention:** 8–32 heads ek sath parallel chalte hain (ek head pronouns, ek verbs, ek adjectives track karta hai).
- **Causal Masking (GPT/Llama):** Training ke waqt future tokens par $-\infty$ mask lagate hain taake model agla word dekh kar cheating na kare.
- **Complexity:** $O(N^2)$ — context length double karne par attention compute **4x** badhta hai.

---

## Interview Prep Q&A (Quick Revision)

1. **Why did Transformers replace RNNs/LSTMs?**
   - Transformers Self-Attention ke zariye poore input ko **parallel** process karte hain (GPU scale ho jata hai) aur long-range context nahi bhoolte.
2. **Base Model vs Instruct/Chat Model mein kya farq hai?**
   - Base Model sirf next-token completion karta hai (Pre-training). Instruct Model par **SFT + RLHF/DPO** hota hai taake wo instructions follow kare.
3. **LLM generation ko "autoregressive" kyun kehte hain?**
   - Kyunke har naya generated token wapas input mein ja kar agla token predict karta hai.
4. **$\sqrt{d_k}$ se divide kyun karte hain?**
   - Agar vector dimension $d_k$ bada ho to $QK^T$ bohot bada ho jata hai aur Softmax saturate (vanishing gradient) ho jata hai — $\sqrt{d_k}$ variance ko stable rakhta hai.
5. **Self-Attention ki complexity kya hai?**
   - $O(N^2)$ with respect to sequence length $N$ (har token har token se compare hota hai).
