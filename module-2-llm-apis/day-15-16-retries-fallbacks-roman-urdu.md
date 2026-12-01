# Days 15–16 (Unit 2.6): Error Handling, Retries & Fallbacks (Roman Urdu + Interview Prep)

---

## 1. HTTP Status Codes: Retry vs Fail Fast
- **Retry Karein (Temporary Errors):** `429` (Rate Limit), `500/502/503/504` (Server Overload), aur Network Timeouts.
- **Kabhi Retry Mat Karein (Fail Fast):** `400` (Bad Request / Context Overflow), `401` (Wrong API Key), `403/404` (Wrong Model Name) — ye 100% dubara fail honge!

---

## 2. Exponential Backoff + Jitter (Thundering Herd)
- **Fixed Retry (`1s`) Kyun Fail Hota Hai?** Agar 100 requests ek sath `429` par fail hon aur sab `1s` baad dobara hit karein, to phir ek sath collide ho kar fail hongi (**Thundering Herd**).
- **Exponential Backoff:** Wait double karte jao (`1s → 2s → 4s → 8s`).
- **Jitter:** Random milliseconds add karo taake requests spread ho jayein.
- **`Retry-After` Header:** Agar API bole `Retry-After: 5`, to kam az kam 5 seconds wait zaroor karo.

---

## 3. Connect vs Read Timeouts
- **Connect Timeout (`5s`):** Server se connection banne ka max wait.
- **Read Timeout (`30s`):** Server se response/chunks aane ka max wait (taake hung API worker ko freeze na kare).

---

## 4. Multi-Provider Fallbacks & Circuit Breaker
- **LangChain `.with_fallbacks()`:** `resilient_llm = primary.with_fallbacks([backup])` — agar Groq fail ho to automatically OpenAI par switch!
- **Circuit Breaker:** Agar Groq lagatar 5 baar fail ho jaye, to 60 seconds ke liye seedha OpenAI par bhejo taake har user ko timeout wait na karna pade.

---

## Interview Prep Q&A (Quick Revision)
1. **Kaunse HTTP errors retry karne chahiye aur kaunse nahi?**
   - Retry: `429`, `500–504`, timeouts. Fail Fast: `400`, `401`, `403`, `404`.
2. **Exponential backoff mein Jitter kyun lagate hain?**
   - Thundering Herd rokne ke liye (sab failed requests ek hi millisecond par dobara API ko hit na karein).
3. **Fallback aur Circuit Breaker mein kya farq hai?**
   - Fallback ek failed request ko backup provider par bhejta hai; Circuit Breaker dead primary ko cooldown period ke liye bypass kar deta hai.
