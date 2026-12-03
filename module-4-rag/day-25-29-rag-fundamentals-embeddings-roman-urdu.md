# Days 25–29 (Module 4): RAG Fundamentals & Embeddings (Easy Study Guide)

---

## 1. RAG Kya Hai, aur Fine-Tuning Se Alag Kyun Hai?

Socho aapne ek AI assistant banana hai jo aapki **company ki HR policies** par sawalon ke jawab de. Aapke paas 2 options hain:

- **Option A — Fine-Tuning:** Model ko company ki policies par train kar do.
  - **Masla:** Kal agar HR ne chutti (leave) policy change kar di, to kya aap roz model ko dubara train karoge? Nahi! Aur model aapko **page number / source citation** bhi nahi de payega, aur na ye rok payega ke User A ko User B ki salary file na dikhe.
- **Option B — RAG (Retrieval-Augmented Generation):**
  - Jab user sawaal pooche (*"Mujhe kitni annual leaves milti hain?"*), to pehle aapka backend database mein se **sirf wo 2–3 relevant paragraphs** dhoondh kar nikalta hai, aur phir LLM ko kehta hai:
    > *"Sirf in 3 paragraphs ko padh kar jawab do, aur source bhi batao."*

**Simple Interview Rule:**
- **RAG:** Fresh / roz badalne wale facts, private company docs, **citations**, aur **user permissions** ke liye.
- **Fine-Tuning (LoRA):** Model ko naya **tone, style, ya format** sikhane ke liye (roz badalne wale facts yaad karwane ke liye nahi!).

---

## 2. Dense Embeddings (Meaning Ko Numbers Mein Badalna)

Normal keyword search (Ctrl+F) sirf **exact word** dhoondhta hai.
- Agar user likhe: *"I forgot my login credentials"*
- Aur aapke doc mein likha ho: *"How to reset your password"*
- Ctrl+F **fail** ho jayega — kyunke ek bhi word match nahi hota!

**Embeddings** isay solve karti hain:
- Embedding model (jaise `text-embedding-3-small`) har sentence ko numbers ki ek list (e.g. `1536` numbers) mein badal deta hai.
- Jinka **matlab (meaning)** same hota hai, unke numbers vector space mein **paas-paas** hote hain — chahe words bilkul alag hon!

> **Golden Rule:** Document save karte waqt aur user ka sawaal search karte waqt **exact same embedding model** use karna padta hai. Alag models ke numbers aapas mein match nahi karte!

---

## 3. Similarity Metrics (`Cosine` vs `Dot Product` vs `L2`)

Jab aapke paas 2 sentences ke number vectors aa gaye, to computer kaise check karta hai ke wo kitne similar hain?

1. **Cosine Similarity (`-1` se `1`):** Do vectors ke beech ka **angle** dekhta hai (`1.0` = bilkul same meaning). Text search mein sabse zyada use hota hai.
2. **Dot Product:** Jab vectors normalized (length = `1`) hon (jaise OpenAI embeddings), to Cosine aur Dot Product **exact same ranking** dete hain — aur Dot Product fast compute hota hai!
3. **Euclidean Distance (`L2`):** Do points ke beech seedhi distance (jitna chota number, utna paas).

---

## 4. End-to-End RAG Kaise Chalta Hai? (2 Pipelines)

1. **Offline Ingestion (Jab PDF / Doc upload ho):**
   `Load (PDF/Audio) → Chote Chunks Banao → Embed (Numbers) → pgvector DB mein Save`
2. **Online Query (Jab User sawaal pooche):**
   `User Question → Embed Question → DB se Top-K Chunks Nikalo → <context> mein daalo → LLM Answer + Citations`

---

## Quick Interview Q&A
1. **RAG vs Fine-Tuning mein kab kya choose karein?**
   - Roz badalne wale data, citations, aur user permissions ke liye **RAG**; style/tone/format ke liye **Fine-Tuning**.
2. **Documents aur query ke liye same embedding model kyun zaroori hai?**
   - Alag models ke vector spaces incompatible hote hain — compare karne par random scores aayenge.
3. **Cosine Similarity aur Dot Product kab same result dete hain?**
   - Jab vectors normalized (unit length = 1) hon.
