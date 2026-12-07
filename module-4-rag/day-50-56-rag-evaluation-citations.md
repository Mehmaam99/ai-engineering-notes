# Days 50–56 (Module 4): RAG Evaluation & Production Debugging

## 1. The 4 Core RAGAS Metrics (Retrieval vs Generation)
To measure and improve a RAG system systematically, evaluate **Retrieval** and **Generation** separately:

### A. Retrieval Metrics (Did the Vector DB fetch the right chunks?)
1. **Context Precision (Signal-to-Noise):** Are the retrieved chunks actually relevant and ranked near the top—or are useful chunks buried under junk?
   - *Fix if low:* Add a **Cross-Encoder Reranker**, improve chunking, or tune Top-K.
2. **Context Recall (Did we miss anything?):** Did the retriever find **all** the information needed to answer the ground-truth question?
   - *Fix if low:* Increase Stage-1 Top-K (`20 → 50`), add **Hybrid Search (`BM25 + Vector`)**, or add **Query Rewriting**.

### B. Generation Metrics (Did the LLM answer faithfully?)
3. **Faithfulness (Groundedness — Anti-Hallucination):** Is every claim in the LLM's answer directly supported by the retrieved `<context>`? (No outside/made-up facts!)
   - *Fix if low:* Set `temperature=0`, tighten system prompt (`"Answer ONLY from <context>"`), or use a stronger LLM.
4. **Answer Relevancy:** Did the LLM actually answer the user's question directly instead of dodging or rambling?

---

## 2. Debugging Weak RAG Answers (Retrieval Bug vs Generation Bug)
Never guess why a RAG answer failed—check the retrieved chunks first:
- **Case 1 — Wrong/Missing Chunks Retrieved (Retrieval Failure):**
  - The LLM had no chance because the right paragraph wasn't in Top-K!
  - *Fix:* Chunking, Hybrid Search, Query Rewriting, or Reranking.
- **Case 2 — Right Chunks Retrieved, Wrong Answer (Generation Failure):**
  - The right fact was sitting in `<context>`, yet the LLM ignored it (*Lost in the Middle*) or hallucinated.
  - *Fix:* Reduce Top-K noise, put best chunks at top/bottom, use `temperature=0`, or upgrade the LLM.

---

## 3. Inline Citations & Safe Refusals
- **Citations:** Pass chunk IDs (`[1]`, `[2]`) and metadata (`filename`, `page_number`) in `<context>`, and instruct the LLM to cite `[1]` after each claim. Verify in backend that cited IDs actually exist in the retrieved set!
- **Safe Refusals:** Explicitly instruct: `"If the answer is not in <context>, reply: 'I don't have enough information in the provided documents.'"`.

---

## Key Interview Q&As
1. **How do you debug a RAG system that is hallucinating?**
   - First inspect the retrieved chunks: if the answer is missing from Top-K, it's a **Retrieval bug** (fix chunking, Hybrid Search, or Reranking). If the answer *is* in Top-K but the LLM ignored or contradicted it, it's a **Generation bug** (set `temperature=0`, tighten grounding prompt, reduce context noise).
2. **Explain Context Precision vs Context Recall vs Faithfulness.**
   - **Context Precision:** Quality/ranking of retrieved chunks (no junk). **Context Recall:** Completeness (did we retrieve all needed facts?). **Faithfulness:** Whether the LLM's answer sticks strictly to the retrieved context without hallucinating.
3. **Why is Context Recall the hardest metric to compute automatically in production?**
   - Because measuring Recall requires a **ground-truth reference answer** (Golden Dataset), whereas Faithfulness and Answer Relevancy can be graded reference-free using LLM-as-a-Judge.
