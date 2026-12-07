# Days 89–92 (Module 6): Cost, Latency & Semantic Caching

## 1. Exact Cache vs Semantic Cache (Redis)
- **Exact Cache (Hash/Key Lookup):**
  - Only hits when two users type the **exact same string** (`"How to reset password?"`). Misses `"Forgot my password"`.
- **Semantic Cache (Redis + Embeddings):**
  - Embeds the incoming query and searches Redis for previously answered queries with **high similarity (e.g., `Cosine >= 0.95`)**.
  - If User A asked `"How do I reset my password?"` and User B asks `"Forgot login password"`, User B gets the cached answer in **~20ms** with **zero LLM token cost**!

---

## 2. The 2 Dangerous Semantic Cache Traps
Never enable Semantic Caching blindly:
1. **Personalized / User-Specific Queries:**
   - If User A asks *"What is my order status?"* and it caches, User B asking *"Where is my order?"* could get **User A's private order**!
   - *Rule:* Only cache **public/shared knowledge** (FAQs, docs), or scope the cache key by `user_id` / bypass cache for tool-calling queries.
2. **Time-Sensitive Queries:**
   - *"Today's USD rate"* or *"Current server status"* should have a short TTL (e.g., `60s`) or bypass cache.

---

## 3. Provider Prompt Caching (Prefix Caching)
When your app sends a huge **static prefix** on every request (e.g., a 5,000-token `System Prompt + Few-Shot Examples + Tools`), OpenAI, Anthropic, and Gemini automatically cache the **KV Cache** of that static prefix on their servers:
- **Benefit:** **50%–90% discount** on cached input tokens + significantly faster **TTFT**!
- **Golden Rule (Prefix Order Matters!):**
  - Always put **static content FIRST** (`System Prompt → Tools → Static Docs`) and **dynamic content LAST** (`Chat History → Current User Query`).
  - If you put a dynamic timestamp (`Current time: 13:33:12`) at line 1 of your system prompt, it **breaks the prefix cache on every single request**!

---

## 4. Token & Cost Observability
Log structured metrics for every LLM call in PostgreSQL / LangSmith:
- `request_id`, `user_id`, `model`, `input_tokens`, `output_tokens`, `cached_tokens`, `cost_usd`, `ttft_ms`, `total_latency_ms`, `cache_hit`.

---

## Key Interview Q&As
1. **What is the difference between Exact Caching and Semantic Caching?**
   - Exact caching requires identical text strings; Semantic caching embeds queries and returns cached answers when `Cosine Similarity >= 0.95`, handling paraphrased FAQs in ~20ms at zero LLM cost.
2. **When must you NEVER use a shared Semantic Cache?**
   - For personalized/private queries (`"my order"`, `"my balance"`), tool-using agent calls, or real-time data—otherwise you leak another user's private data or serve stale facts.
3. **Why can putting `datetime.now()` at the top of a System Prompt hurt your AI bill?**
   - Because Provider **Prompt/Prefix Caching** only hits when the leading tokens are identical; putting dynamic timestamps at the start invalidates the prefix cache on every single call!
