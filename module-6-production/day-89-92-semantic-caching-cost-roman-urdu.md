# Days 89–92 (Module 6): Cost, Latency & Semantic Caching (Easy Study Guide)

---

## 1. Exact Cache vs Semantic Cache (Redis)
- **Exact Cache:** Sirf tab hit hota hai jab 2 log **bilkul same words** type karein (`"How to reset password?"`). Agar koi likhe `"Forgot password"`, to miss ho jata hai!
- **Semantic Cache (Redis + Embeddings):**
  - Query ko embed karke Redis mein dekhta hai ke kya isse milta-julta sawaal (`Cosine >= 0.95`) pehle poocha gaya hai?
  - Agar User A ne poocha `"How to reset password?"` aur User B pooche `"Forgot login password"`, to User B ko **20ms mein cached jawab** mil jata hai — **zero LLM call, zero token cost!**

---

## 2. Semantic Cache Ke 2 Bade Traps (Kab Cache NAHI Lagana!)
1. **Private / Personalized Queries:**
   - Agar User A pooche *"Mera order status kya hai?"* aur wo cache ho jaye — to User B ke poochne par usay **User A ka order dikh jayega** (security leak!).
   - *Rule:* Shared cache sirf **public FAQs** par lagayein; tool-calling / user-specific queries par bypass karein.
2. **Real-Time Data:** *"Aaj dollar rate kya hai?"* — chota TTL (`60s`) rakhein ya cache bypass karein.

---

## 3. Provider Prompt Caching (Prefix Caching — 50%–90% Discount!)
Agar aapka `System Prompt + Rules + Tools` (e.g. 5,000 tokens) har call mein same rehta hai, to OpenAI/Anthropic/Gemini us **static shuruati hisse (prefix)** ka KV Cache server par save kar lete hain:
- **Fayda:** Input tokens par **50%–90% discount** + faster TTFT!
- **Golden Rule (Order Matters!):**
  - Static rules hamesha **shuru** mein rakho, aur dynamic user input **aakhir** mein!
  - Agar aapne System Prompt ki line 1 par `Current time: 13:33:12` daal diya, to har second prefix badal jayega aur **Prompt Cache kabhi hit nahi hoga**!

---

## 4. Token & Cost Observability
Har API call par log karein: `model`, `input_tokens`, `output_tokens`, `cached_tokens`, `cost_usd`, `cache_hit`, aur `latency_ms`.

---

## Quick Interview Q&A
1. **Exact Cache vs Semantic Cache?** Exact = same string; Semantic = similar meaning (`Cosine >= 0.95`), paraphrases par bhi hit hota hai!
2. **Shared Semantic Cache kab use NAHI karna chahiye?** Private user queries (`"my order"`) aur real-time data par.
3. **System Prompt ke start mein `datetime.now()` kyun nahi daalna chahiye?** Prefix badalne se Provider Prompt Caching break ho jati hai!
