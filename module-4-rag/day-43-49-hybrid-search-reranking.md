# Days 43–49 (Module 4): Hybrid Search & Reranking

## 1. Why Dense Vector Search Alone Fails
Dense embeddings excel at **meaning** (*"forgot login"* → *"reset password"*), **but fail on exact tokens**:
- Exact error codes (`ERR-4042`), product SKUs (`SKU-9981`), invoice numbers, or rare medical drug names.
- A vector embedding may treat `ERR-4042` and `ERR-4043` as almost identical because they look semantically similar—returning the wrong troubleshooting guide!

---

## 2. Hybrid Search (`BM25` + `Dense Vectors` + `RRF`)
**Hybrid Search** runs **two** searches in parallel and merges them:
1. **BM25 (Sparse / Keyword Search):** Classic exact-word + TF-IDF style matching (catches `ERR-4042` and exact names).
2. **Dense Vector Search:** Semantic meaning matching (catches synonyms and paraphrased questions).
3. **RRF (Reciprocal Rank Fusion):** Combines both ranked lists cleanly without needing to calibrate incompatible raw scores (BM25 scores like `14.2` vs Cosine scores like `0.83`):
   $$\text{RRF Score}(d) = \sum \frac{1}{k + \text{rank}(d)}$$
   *(Typically $k = 60$; documents ranked high in **both** lists float to the top!)*

---

## 3. Two-Stage Retrieval & Cross-Encoder Reranking
Why can't we use a Reranker on 10 million docs directly?
- **Bi-Encoder (Fast — Used in Stage 1):** Embeds Query and Document **separately** into vectors, then compares with fast Cosine/Dot Product. Scales to millions of docs in `< 20ms`, but misses deep word-by-word interaction.
- **Cross-Encoder Reranker (Accurate — Used in Stage 2):** Feeds `[Query + Document]` **together** into a Transformer so Self-Attention compares every query word against every doc word. Far more accurate, **but too slow for 10M docs**!

**Production Two-Stage Pipeline:**
1. **Stage 1 (Recall):** Hybrid Search (`BM25 + Vector + RRF`) grabs **Top-50** candidates in ~20ms.
2. **Stage 2 (Precision):** Cross-Encoder Reranker (e.g., Cohere Rerank / `bge-reranker`) re-scores only those 50 and passes the **best Top-5** to the LLM!

---

## 4. Query Rewriting (Fixing Follow-Up & Vague Queries)
If a user asks in Turn 2: *"What about its pricing?"*, embedding `"What about its pricing?"` alone returns garbage because `"its"` has no context!
- **Fix (Query Rewriting):** Use a fast, cheap LLM before search to rewrite `"What about its pricing?"` + chat history into a standalone search query: **`"Enterprise plan pricing for Product X"`**.

---

## Key Interview Q&As
1. **Why use Hybrid Search instead of Vector Search alone?**
   - Vector search captures semantic meaning; BM25 captures exact keywords, SKUs, error codes (`ERR-4042`), and rare names. Combining them via **RRF** gives the best of both.
2. **Explain Bi-Encoder vs Cross-Encoder in RAG.**
   - A **Bi-Encoder** embeds query and doc separately (fast, scalable for Stage 1 retrieval over millions of docs). A **Cross-Encoder** processes `[query, doc]` jointly with full Self-Attention (slower, far more accurate for Stage 2 reranking of Top-50 → Top-5).
3. **Why does RRF (Reciprocal Rank Fusion) use ranks instead of raw scores?**
   - Because BM25 scores (`0–30+`) and Cosine scores (`0–1`) are on completely different scales; rank-based fusion combines them cleanly without normalization hacks.
