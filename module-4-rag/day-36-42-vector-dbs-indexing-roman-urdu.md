# Days 36–42 (Module 4): Vector Databases & Indexing (Easy Study Guide)

---

## 1. Exact Search (`Flat`) vs Approximate Search (`ANN`)
- **Exact Search (`Flat`):** Aapke query vector ko database ke **har ek vector** se compare karta hai.
  - 10,000 docs tak fast hai, lekin **10 Million vectors** par har query mein kai seconds lag jayenge!
- **ANN (Approximate Nearest Neighbor):** Smart index use karke 99% irrelevant vectors skip kar deta hai — aur **< 20ms mein 98–99% accurate results** de deta hai!

---

## 2. HNSW vs IVF-Flat (Sabse Common Senior RAG Question)
1. **HNSW (Graph / Highway Index):**
   - Vectors ke beech **multi-layer expressways** bana deta hai — upar wali layer se fast jump karke target area mein aata hai, phir neeche zoom-in karta hai.
   - **Fayda:** Bohot fast + **high accuracy (98–99% recall)** + bina training ke naye docs add ho jate hain.
   - **Nuqsan:** **RAM bohot zyada khata hai**!
2. **IVF-Flat (Buckets / Clusters Index):**
   - Vectors ko $N$ buckets (clusters) mein divide kar deta hai. Query aane par sirf sabse qareeb ke 2–3 buckets check karta hai.
   - **Fayda:** **Kam RAM** lagti hai (tight memory mein best).
   - **Nuqsan:** Pehle clusters train karne padte hain aur recall thodi kam hoti hai.

---

## 3. PostgreSQL + `pgvector` Kyun Best Hai? (vs Pinecone/Qdrant)
- **`pgvector`** aapko PostgreSQL ke andar hi `vector(1536)` column aur HNSW index de deta hai.
- **Sabse Bada Fayda:** Aapke `users`, `permissions`, aur `embeddings` **ek hi PostgreSQL DB** mein rehte hain! Agar koi document delete ho to vector bhi usi transaction mein delete hota hai — koi alag DB sync bug nahi!
- **Pinecone/Qdrant kab chahiye?** Jab vectors **50 Million – 1 Billion+** ho jayein aur distributed sharding chahiye ho.

---

## 4. Pre-Filtering vs Post-Filtering Trap (Empty Results Bug!)
Socho user poochta hai: `WHERE department = 'HR'` aur aap `Top-5` results mangte ho:
- **Post-Filtering (Ghalat!):** Pehle poore DB se Top-5 vectors nikale (paanchon `Engineering` ke nikle), phir `HR` filter lagaya → **0 results bache!**
- **Pre-Filtering (Sahi!):** Pehle `department = 'HR'` filter lagao (ya `pgvector`/Qdrant ka filtered scan use karo), phir unmein se Top-5 nikalo!

---

## Quick Interview Q&A
1. **HNSW vs IVF-Flat?** HNSW graph hai (fast + high recall + high RAM); IVF-Flat clusters/buckets hai (kam RAM + training chahiye).
2. **`pgvector` vs separate Vector DB?** Single ACID database (metadata + permissions + vectors ek sath, zero sync bugs) — jab tak 50M+ scale na ho.
3. **Post-Filtering trap kya hai?** Top-K nikalne ke baad filter lagane se 0 results bach sakte hain — hamesha Pre-Filtering use karein.
