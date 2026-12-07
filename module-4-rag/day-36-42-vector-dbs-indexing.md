# Days 36–42 (Module 4): Vector Databases & Indexing

## 1. Exact Search (`Flat`) vs Approximate Nearest Neighbor (`ANN`)
- **Exact Search (`Flat`):** Compares the query vector against **every single vector** in the database (`O(N)`).
  - *Best for:* `< 50,000` vectors (100% exact, zero index memory).
  - *Fails at scale:* Comparing against `10,000,000` vectors on every query takes seconds instead of milliseconds!
- **ANN (Approximate Nearest Neighbor):** Uses smart index structures (`HNSW`, `IVF-Flat`) to skip 99% of irrelevant vectors—returning **98–99% accurate Top-K matches in < 20ms**.

---

## 2. HNSW vs IVF-Flat (Classic Senior RAG Question)
1. **HNSW (Hierarchical Navigable Small World — Graph Index):**
   - Builds multi-layered navigation highways between similar vectors. Starts on the top "express layer" to jump near the target, then zooms in on the bottom layer.
   - **Pros:** Ultra-fast query latency, **high recall (98–99%)**, works incrementally without retraining.
   - **Cons:** **High RAM usage** (stores the full graph + vectors in memory).
2. **IVF-Flat (Inverted File — Cluster/Bucket Index):**
   - Uses K-Means clustering to group vectors into $N$ buckets (centroids). At query time, it searches only the closest few buckets (`nprobe`).
   - **Pros:** **Low RAM usage**, good for massive datasets when memory is tight.
   - **Cons:** Requires an initial training step on data, and slightly lower recall if `nprobe` is too small.

---

## 3. Why PostgreSQL + `pgvector` (vs Dedicated Vector DBs)
- **PostgreSQL (`pgvector`):** Adds a `vector(1536)` column and HNSW/IVF indexes directly inside PostgreSQL.
  - **Why Teams Love It:** Your relational data (`users`, `permissions`, `doc_metadata`) and embeddings live in **one ACID database**—no dual-write sync bugs between Postgres and an external vector store!
  - **When to Use Dedicated Vector DBs (Qdrant / Pinecone / Milvus):** At **50M–1B+ vectors** where you need distributed sharding across many nodes.

---

## 4. Pre-Filtering vs Post-Filtering (The Empty Results Trap!)
Suppose a user asks a question with a metadata filter: `WHERE department = 'HR'`, and you ask for `Top-5` results:
- **Post-Filtering (Bad!):** First search Top-5 vectors across the **entire** DB (all 5 happen to be `Engineering` docs), *then* filter `department = 'HR'` → **0 results left!**
- **Pre-Filtering (Good!):** Filter to `department = 'HR'` **first** (or use HNSW iterative/filtered scan in `pgvector` 0.8+ / Qdrant), then return the Top-5 `HR` matches!

---

## Key Interview Q&As
1. **Compare HNSW vs IVF-Flat.**
   - **HNSW** uses a multi-layer graph for ultra-fast queries and ~99% recall without training, at the cost of higher RAM. **IVF-Flat** clusters vectors into buckets to save RAM, but requires training and has slightly lower recall.
2. **Why choose `pgvector` over Pinecone/Qdrant for most startups & mid-scale apps?**
   - Keeps relational metadata, user permissions, and vectors in one ACID database—eliminating sync bugs and extra infra until you hit tens of millions of vectors.
3. **What is the Post-Filtering trap in Vector Search?**
   - Applying metadata filters *after* retrieving Top-K vectors can leave you with 0 matching results if the top global matches don't satisfy the filter. Always pre-filter or use filtered index scans.
