# Days 30–35 (Module 4): Document Parsing & Chunking Strategies

## 1. Why Chunking Matters (Too Small vs Too Big)
Before storing documents in a Vector DB, we split them into **chunks**. Bad chunking is the #1 reason RAG pipelines return weak answers:
- **Chunks Too Small (e.g., 50 tokens):** Lose surrounding context (*"It costs $50"* — what is *"It"*?).
- **Chunks Too Big (e.g., 3,000 tokens):** Mix multiple unrelated topics into one vector, blurring the embedding and wasting LLM context/cost.
- **Sweet Spot:** Typically `300–800` tokens depending on the domain, with `10–20%` overlap.

---

## 2. Four Core Chunking Strategies

1. **Fixed-Size Chunking + Overlap:**
   - Splits every $N$ tokens (e.g., `500` tokens) with an overlap (`50–100` tokens).
   - *Why Overlap?* Prevents cutting a crucial sentence or fact cleanly in half at the chunk boundary.
2. **Recursive Character Splitting (`RecursiveCharacterTextSplitter`):**
   - Tries to split at natural boundaries in priority order: `\n\n` (paragraphs) → `\n` (lines) → `. ` (sentences) → ` ` (words).
   - **Default Production Choice:** Fast, free, and keeps paragraphs/sentences intact.
3. **Semantic Chunking:**
   - Embeds consecutive sentences and splits whenever the **Cosine Similarity** between adjacent sentences drops sharply (indicating a topic change).
   - *Trade-off:* Cleaner topic boundaries, but slower and more expensive during ingestion (requires embedding every sentence).
4. **Parent-Child (Small-to-Big) Retrieval:**
   - **Problem:** Small chunks (`150` tokens) match search queries very precisely, but lack enough surrounding context for the LLM to answer well.
   - **Solution:** Embed and search on **small Child chunks** (`150` tokens), but store a `parent_id` pointing to the **larger Parent chunk** (`800` tokens). At query time, retrieve the Child match, then fetch and inject its **Parent** into the LLM prompt!

---

## 3. Metadata Enrichment & Contextual Headers
Never store raw text chunks alone—attach structured **metadata** to every chunk in PostgreSQL/`pgvector`:
- `doc_id`, `filename`, `page_number`, `section_title` → enables **source citations**.
- `created_at`, `department`, `user_id` → enables **pre-filtering** (security & freshness).
- **Contextual Header Trick:** Prepend `[Doc: HR Policy 2026 | Section: Leave Rules]` to the chunk text before embedding so the vector knows *which document/section* it belongs to (fixes orphaned pronouns like *"this policy"*).

---

## Key Interview Q&As
1. **Why do we add overlap between chunks?**
   - So facts or sentences spanning a chunk boundary aren't split in half and lost during retrieval.
2. **How does Parent-Child (Small-to-Big) chunking improve RAG?**
   - It gives you the **precision** of searching small chunks (`150` tokens) combined with the **rich surrounding context** of passing the larger parent chunk (`800` tokens) to the LLM.
3. **Why prepend document/section headers to chunks before embedding?**
   - Without a header, a chunk like *"Employees get 15 days"* has no context about which country, year, or policy it belongs to—prepending `[HR Policy 2026 - Pakistan]` fixes both retrieval and LLM grounding.
