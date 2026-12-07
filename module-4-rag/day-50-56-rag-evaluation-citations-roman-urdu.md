# Days 50–56 (Module 4): RAG Evaluation & Citations (Easy Study Guide)

---

## 1. RAGAS Ke 4 Core Metrics (Retrieval vs Generation)
RAG mein 2 hisse hote hain: **Retriever** (DB se chunks lana) aur **Generator** (LLM ka jawab likhna). Dono ko alag-alag measure karte hain:

### A. Retrieval Metrics (Kya DB Sahi Chunks Laya?)
1. **Context Precision (Kachra Kam, Kaam Ki Baat Upar):**
   - Jo 5 chunks DB se aaye, kya wo sach mein relevant hain ya unmein 3 chunks faltu kachra hain?
   - *Low ho to fix:* **Cross-Encoder Reranker** lagayein ya chunk size theek karein.
2. **Context Recall (Kya Koi Zaroori Chunk Miss Hua?):**
   - Sahi jawab ke liye jitni info chahiye thi, kya retriever wo **sab** dhoondh kar laya?
   - *Low ho to fix:* Stage-1 Top-K badhayein (`20 → 50`), **Hybrid Search (`BM25 + Vector`)** lagayein, ya **Query Rewriting** use karein.

### B. Generation Metrics (Kya LLM Ne Sahi Jawab Likha?)
3. **Faithfulness (Hallucination Check):**
   - Kya LLM ka jawab **100% retrieved `<context>`** par based hai, ya usne apni taraf se kuch jhoot/bahar ki baat mila di?
   - *Low ho to fix:* `temperature=0` rakhein aur prompt strict karein (`"Answer ONLY from <context>"`).
4. **Answer Relevancy:**
   - Kya LLM ne user ke asal sawaal ka seedha jawab diya, ya ghumaya?

---

## 2. Ghalat RAG Jawab Debug Kaise Karein?
Jab RAG ghalat jawab de, to sabse pehle **retrieved chunks** dekho:
- **Case 1 — Sahi Chunk Aaya Hi Nahi (Retrieval Bug):**
  - LLM ki ghalti nahi! Chunking, Hybrid Search, ya Reranking fix karein.
- **Case 2 — Sahi Chunk Aaya Tha, Phir Bhi LLM Ne Ghalat Likha (Generation Bug):**
  - Shayad **Lost in the Middle** hua ya LLM hallucinate kar gaya! Faltu chunks kam karein (`Top-5`), `temperature=0` rakhein.

---

## 3. Inline Citations & Safe Refusal
- **Citations:** Har chunk ko `[1]`, `[2]` ID + `page_number` dein, aur LLM se kahein har claim ke aage `[1]` likhe.
- **Safe Refusal:** `"Agar jawab <context> mein na ho, to seedha bolo: 'Provided documents mein ye info nahi hai.'"`

---

## Quick Interview Q&A
1. **RAG hallucinate kare to kaise debug karte hain?** Pehle retrieved chunks dekho — chunk missing = **Retrieval bug**; chunk present but ignored = **Generation bug**.
2. **Context Precision vs Recall vs Faithfulness?** Precision = retrieved chunks mein noise kam; Recall = koi zaroori chunk miss na ho; Faithfulness = jawab sirf context par based ho.
3. **Production mein Context Recall measure karna mushkil kyun hai?** Kyunke Recall ke liye **Golden Dataset (ground-truth answer)** chahiye hota hai, jabke Faithfulness bina reference ke LLM-as-a-Judge se check ho sakti hai.
