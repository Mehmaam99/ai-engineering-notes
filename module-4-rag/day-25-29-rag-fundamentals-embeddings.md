# Days 25–29 (Module 4): RAG Fundamentals & Embeddings

## 1. Why RAG? (RAG vs Long Context vs Fine-Tuning)
- **What is RAG (Retrieval-Augmented Generation)?** Instead of relying only on frozen training weights or dumping 1,000 pages into a prompt, RAG **retrieves only the most relevant snippets** at query time and injects them into the LLM's context.
- **RAG vs Fine-Tuning (Classic Interview Question!):**
  - **Use RAG for Knowledge/Facts:** When data changes frequently (policies, docs, tickets), requires **source citations**, or needs **per-user access control** (User A cannot see User B's files).
  - **Use Fine-Tuning (LoRA) for Behavior/Style:** When you want to teach a model a specific tone, domain jargon, or structured output format without passing huge instructions every time.
  - **In Production:** You often combine both (e.g., fine-tuned model + RAG for up-to-date facts).

---

## 2. Dense Embeddings (Meaning as Vectors)
- **What is an Embedding?** An embedding model (e.g., `text-embedding-3-small`, `bge-large`) converts a piece of text into a fixed-length array of floating-point numbers (e.g., `1536` dimensions).
- **Semantic Meaning:** Texts with similar **meaning** sit close together in vector space—even if they share **zero exact words**!
  - *"How do I reset my password?"* and *"Forgot login credentials"* have high vector similarity.
  - *Rule:* You **must** use the exact same embedding model for indexing documents and embedding user queries!

---

## 3. Similarity Metrics (`Cosine` vs `Dot Product` vs `L2`)
- **Cosine Similarity (`-1` to `1`):** Measures the **angle** between two vectors (ignores vector length/magnitude). Most popular for text embeddings.
- **Dot Product (Inner Product):** Multiplies and sums matching dimensions. **Note:** When embeddings are unit-normalized (length = `1`, like OpenAI embeddings), Cosine Similarity and Dot Product produce the **exact same ranking**—and Dot Product is faster to compute!
- **Euclidean Distance (`L2`):** Measures straight-line distance between vector tips (smaller = closer).

---

## 4. End-to-End RAG Architecture (2 Pipelines)
1. **Offline Ingestion Pipeline (Runs when docs are uploaded/updated):**
   `Load (PDF/Audio/Web) → Clean & Chunk → Embed (Vector) → Store in Vector DB (e.g., pgvector)`
2. **Online Retrieval + Generation Pipeline (Runs on every user query):**
   `User Query → Embed Query → Top-K Similarity Search → Inject Chunks into Prompt (<context>) → LLM Generates Answer with Citations`

---

## Key Interview Q&As
1. **When should you choose RAG over Fine-Tuning?**
   - Choose RAG when the knowledge base changes often, needs verifiable citations, or requires user-level access control. Choose Fine-Tuning to teach style, format, or specialized behavior—not to memorize rapidly changing facts.
2. **Why must you use the same embedding model for documents and queries?**
   - Different embedding models map text into completely incompatible vector spaces and dimensions; comparing vectors from two different models produces meaningless similarity scores.
3. **When do Cosine Similarity and Dot Product give identical rankings?**
   - When all vectors are L2-normalized (unit length = 1), Cosine Similarity equals the Dot Product, and Dot Product is faster to compute.
