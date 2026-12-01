# Days 15–16 (Unit 2.6): Error Handling, Rate Limits, Retries & Fallbacks

## 1. HTTP Status Codes: Retry vs Fail Fast
LLM providers enforce **RPM** (Requests Per Minute) and **TPM** (Tokens Per Minute). Not all errors should be retried:

- **Retryable Errors (Transient):**
  - `429 Too Many Requests` (Rate limit exceeded)
  - `500`, `502`, `503`, `504` (Provider server overload / temporary outage)
  - Network timeouts / connection drops
- **Non-Retryable Errors (Fail Fast — NEVER Retry!):**
  - `400 Bad Request` (e.g., prompt exceeds context window, invalid JSON schema)
  - `401 Unauthorized` (Invalid API key)
  - `403 Forbidden` / `404 Not Found` (Wrong model name)
  - *Why?* Retrying a `400` or `401` wastes latency and burns quota—it will fail 100% of the time.

---

## 2. Exponential Backoff + Jitter (Solving Thundering Herd)
- **Why Fixed Retries (`sleep(1)`) Fail:**
  - Suppose 100 users hit a `429` rate limit at `12:00:00`. If every worker waits exactly `1.0s`, all 100 slam the API together again at `12:00:01` and fail again (**Thundering Herd Problem**).
- **Exponential Backoff:** Double the wait after each failure: `1s → 2s → 4s → 8s` (capped at `max_delay`).
- **Jitter:** Add a random offset (`random.uniform(0, 0.5 * delay)`) so the 100 requests spread out smoothly over time instead of colliding.
- **Respect `Retry-After`:** If the `429` response includes a `Retry-After: 5` header, wait at least that many seconds before retrying.

---

## 3. Connect vs Read Timeouts
An LLM API can hang silently without returning an error—freezing your FastAPI worker:
- **Connect Timeout (e.g., `5s`):** Max time to establish the TCP/TLS handshake.
- **Read Timeout (e.g., `30s`):** Max time to wait between bytes/chunks from the provider.

---

## 4. Multi-Provider Fallbacks & Circuit Breaker
- **LangChain `.with_fallbacks()`:** If Primary (`ChatGroq`) fails after retries or times out, automatically route the request to Secondary (`ChatOpenAI`):

```python
from langchain_groq import ChatGroq
from langchain_openai import ChatOpenAI

primary = ChatGroq(model="llama-3.3-70b-versatile", timeout=15, max_retries=2)
backup = ChatOpenAI(model="gpt-4o-mini", timeout=20, max_retries=2)

resilient_llm = primary.with_fallbacks([backup])
response = await resilient_llm.ainvoke("Summarize this ticket.")
```

- **Circuit Breaker Pattern:** If Primary fails $N$ times in a row (e.g., 5 failures in 60s), "open" the circuit and send traffic straight to Secondary for 30–60s so users don't wait through Primary timeouts on every request.

---

## Key Interview Q&As
1. **Which HTTP status codes should you retry vs fail fast on?**
   - Retry `429`, `500–504`, and timeouts; fail fast on `400`, `401`, `403`, `404`.
2. **Why add "jitter" to exponential backoff?**
   - Without jitter, concurrent requests that failed at the same time retry at the exact same millisecond (**Thundering Herd**), triggering another `429` spike.
3. **How do `.with_fallbacks()` and a Circuit Breaker work together?**
   - `.with_fallbacks()` handles per-request failover to a backup provider; a Circuit Breaker stops wasting time trying a dead primary provider for a cooldown window.
