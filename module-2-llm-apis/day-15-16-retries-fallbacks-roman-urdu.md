# Days 15–16 (Unit 2.6): Error Handling, Retries & Fallbacks (Easy Study Guide)

---

## 1. Kaunse Errors Retry Karein vs Fail Fast?
- **Retry Karein (Temporary Errors):**
  - `429` (Rate Limit — RPM/TPM exceed), `500/502/503/504` (Server overload), aur Network Timeouts.
- **Kabhi Retry Mat Karein (Fail Fast):**
  - `400` (Bad Request / Context Overflow), `401` (Invalid API Key), `403/404` (Wrong Model Name) — inhein retry karne se sirf time aur quota waste hota hai (100% dubara fail honge!).

---

## 2. Exponential Backoff + Jitter (Thundering Herd Example)
- **Masla:** Subah 9 baje **200 users** ek sath `429` par fail hote hain. Agar sab `time.sleep(1)` lagayein, to **exact 1 second baad sab 200 dubara ek sath API ko takrayenge** aur phir fail honge — isay **Thundering Herd** kehte hain!
- **Solution:**
  1. **Exponential Backoff:** Har failure par wait double karo (`1s → 2s → 4s → 8s`).
  2. **Jitter:** Thode random milliseconds add karo taake 200 requests alag-alag time par spread ho jayein.
  3. **`Retry-After` Header:** Agar API bole `Retry-After: 5`, to kam az kam 5s wait zaroor karo.

---

## 3. Timeouts & Multi-Provider Fallbacks + Circuit Breaker
- **Connect (`5s`) & Read (`30s`) Timeouts:** Hung LLM API ko worker freeze karne se rokte hain.
- **`.with_fallbacks([backup_llm])`:** Agar Groq fail ho to automatically OpenAI par fallback!
- **Circuit Breaker:** Agar Groq lagatar 5 baar fail ho jaye, to 60 seconds ke liye seedha OpenAI par bhejo — aur cooldown ke baad wapas Groq check karo!

---

## Quick Interview Q&A
1. **Kaunse HTTP errors retry karte hain aur kaunse nahi?** Retry: `429`, `500–504`, timeouts. Fail Fast: `400`, `401`, `403`, `404`.
2. **Jitter kyun add karte hain?** Thundering Herd rokne ke liye (sab retries ek hi millisecond par collide na hon).
3. **Fallback aur Circuit Breaker mein kya farq hai?** Fallback failed request ko backup par bhejta hai; Circuit Breaker dead primary ko cooldown period ke liye bypass kar deta hai.
