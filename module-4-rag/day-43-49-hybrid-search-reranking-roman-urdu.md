# Days 43–49 (Module 4): Hybrid Search & Reranking (Easy Study Guide)

---

## 1. Sirf Vector Search Kyun Fail Ho Sakta Hai? (`ERR-4042` Example)
Vector search **meaning** samajhta hai, lekin **exact codes/names** par maar kha jata hai!
- Socho user search karta hai: **`"Error ERR-4042"`**.
- Vector model ke liye `ERR-4042` aur `ERR-4043` dono lagbhag ek jaise vectors banenge — aur wo ghalat error code ka page utha sakta hai!

---

## 2. Hybrid Search (`BM25` + `Dense Vector` + `RRF`)
Isliye production RAG mein **2 searches ek sath** chalate hain:
1. **BM25 (Exact Keyword Search):** Exact word match (`ERR-4042`, SKU, dawai ka naam) pakadta hai.
2. **Dense Vector Search:** Meaning aur synonyms pakadta hai (*"forgot login"* → *"reset password"*).
3. **RRF (Reciprocal Rank Fusion):** Dono lists ko merge karta hai! Raw scores merge karna mushkil hota (BM25 score `14.2` hota hai, Cosine `0.85`), isliye RRF **ranks (1st, 2nd, 3rd)** dekh kar merge karta hai — jo chunk dono lists mein upar ho, wo #1 ban jata hai!

---

## 3. Two-Stage Retrieval & Cross-Encoder Reranking (Most Asked Interview Q!)

**Bi-Encoder vs Cross-Encoder:**
- **Bi-Encoder (Stage 1 — Fast):** Query aur Document ko **alag-alag** embed karta hai aur fast compare karta hai. 1 Crore docs par 20ms mein chalta hai, lekin deep comparison miss ho sakta hai.
- **Cross-Encoder Reranker (Stage 2 — Accurate):** `[Query + Document]` ko **ek sath** Transformer mein daalta hai — har word har word se compare hota hai! Bohot accurate hai, **lekin 1 Crore docs par chalana bohot slow hai**.

**Production Formula (Best of Both Worlds):**
1. **Stage 1:** Hybrid Search se **Top-50** chunks nikalo (`20ms`).
2. **Stage 2:** Cross-Encoder Reranker (Cohere Rerank / `bge-reranker`) se sirf un 50 ko re-score karke **best Top-5** LLM ko do!

---

## 4. Query Rewriting (Follow-Up Questions Fix Karna)
Agar user Turn 2 mein pooche: *"What about its pricing?"* — to `"its"` akela search karne par garbage results aayenge!
- **Fix:** Search se pehle ek fast/cheap LLM se pichli chat dekh kar query rewrite karwao → **`"Enterprise plan pricing for Product X"`**, phir search karo!

---

## Quick Interview Q&A
1. **Vector Search ke sath BM25 (Hybrid Search) kyun lagate hain?** Exact codes (`ERR-4042`), SKUs, aur rare names pakadne ke liye.
2. **Bi-Encoder vs Cross-Encoder?** Bi-Encoder fast hai (Stage 1: Top-50 nikalne ke liye); Cross-Encoder deep & accurate hai (Stage 2: Top-50 ko rerank karke Top-5 nikalne ke liye).
3. **RRF raw scores ki jagah ranks kyun use karta hai?** Kyunke BM25 aur Cosine ke scores alag scales par hote hain.
