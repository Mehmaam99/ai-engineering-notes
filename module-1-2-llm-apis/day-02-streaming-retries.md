# Day 2: Live Streaming (SSE), Cancellation, Rate Limits & Retries (27 Nov 2026)

## 1. How LLM Streaming Works: Polling vs WebSockets vs SSE
- **Polling:** Client keeps asking `"Is it ready yet?"` every 500ms. Wastes bandwidth, adds latency, and hits server limits.
- **WebSockets (`ws://`):** Full-duplex (two-way) persistent connection. Best when **both** client and server send continuous streams (e.g., live microphone audio streaming in Voice Copilots).
- **SSE — Server-Sent Events (`text/event-stream`):** One-way server-to-client stream over standard HTTP.
  - **Wire Format:** Each chunk is sent as `data: <payload>\n\n` (the double newline `\n\n` marks the end of an event).
  - **Why SSE wins for AI Chat:** Standard HTTP/HTTPS (works through proxies/CDNs/load balancers), built-in auto-reconnect in browsers (`EventSource`), and much simpler than WebSockets when the user sends one prompt and receives a stream of tokens.
- **Interview Q:** *Why use SSE instead of WebSockets for a ChatGPT-style text chat?*
  - **Answer:** Text chat is request-response with a one-way token stream. SSE uses plain HTTP, requires no WebSocket upgrade/stateful connection management, and scales cleanly behind standard load balancers. (Use WebSockets when you need bidirectional streaming, like live audio.)

---

## 2. Stream Cancellation & Backpressure (`asyncio.CancelledError`)
- **The Problem:** If a user clicks **"Stop Generating"** or closes their browser tab mid-response, a naive backend keeps reading tokens from OpenAI/Groq until completion—wasting **money (token billing)** and **compute**.
- **How FastAPI + `asyncio` Solves It:**
  1. Check `await request.is_disconnected()` inside the `async for chunk in stream:` loop (or handle `asyncio.CancelledError` when FastAPI/Uvicorn cancels the task).
  2. Immediately `break` and **close** the upstream LLM HTTP stream (`await stream.close()`), inside a `try ... finally:` block so cleanup always runs.
- **Backpressure:** If the client reads slowly over a bad mobile network while the LLM generates fast, the server's memory buffer can grow. `async` generators naturally pause reading from the LLM socket when the client TCP buffer is full.
- **Interview Q:** *What happens if you catch `asyncio.CancelledError` and forget to re-raise or exit?*
  - **Answer:** The task refuses to cancel cleanly, leaking connections and continuing to burn LLM tokens in the background. Always clean up resources in `finally:` and let cancellation propagate.

---

## 3. Rate Limits (`429`) & Exponential Backoff with Jitter
LLM APIs enforce **RPM** (Requests Per Minute) and **TPM** (Tokens Per Minute). Exceeding either returns HTTP `429 Too Many Requests` (or `503` / `529` overload).

- **Why Fixed Retries Fail (Thundering Herd):**
  - If 100 requests fail at the same second and all retry after `1.0s`, all 100 hit the API together again at `t + 1.0s` and fail again!
- **Exponential Backoff + Jitter:**
  - Wait time grows exponentially: $1\text{s} \rightarrow 2\text{s} \rightarrow 4\text{s} \rightarrow 8\text{s}$ (capped at `max_delay`, e.g., `30s`).
  - **Jitter:** Add a small random offset (`random.uniform(0, delay)` or `±20%`) so retried requests spread out over time instead of colliding.
  - **Respect `Retry-After`:** If the API header includes `Retry-After: 5`, wait at least 5 seconds before retrying.
- **Which Errors to Retry vs Fail Fast:**
  - **Retry:** `429` (Rate Limit), `500`, `502`, `503`, `504`, network timeouts.
  - **Do NOT Retry (Fail Fast):** `400` (Bad Request), `401` (Invalid API Key), `403` (Forbidden), `404` (Model not found)—retrying these wastes time and quota.

```python
import asyncio
import random

async def call_with_backoff(fn, max_retries: int = 3):
    for attempt in range(max_retries + 1):
        try:
            return await fn()
        except Exception as exc:
            if attempt == max_retries:
                raise
            base_delay = min(2 ** attempt, 16)
            jitter = random.uniform(0, 0.5 * base_delay)
            await asyncio.sleep(base_delay + jitter)
```

---

## 4. Timeouts & Multi-Provider Fallbacks
- **Why Timeouts Are Mandatory:** An LLM API can hang silently without returning an error. Without a timeout, your FastAPI worker stays stuck waiting.
  - **Connect Timeout (e.g., `5s`):** Max time to establish the TCP/TLS connection.
  - **Read Timeout (e.g., `30s`):** Max time to wait between chunks/bytes from the server.
- **Multi-Provider Fallback:**
  - If Primary (`Groq — llama-3.3-70b-versatile`) fails after retries or times out, automatically route to Secondary (`OpenAI — gpt-4o-mini` or another region/model).
  - **Circuit Breaker Pattern:** If Primary fails $N$ times in a row (e.g., 5 failures in 60s), "open" the circuit and send traffic straight to Secondary for 30–60s instead of making every user wait through Primary timeouts first.
- **Interview Q:** *How do you handle a fallback if a stream fails **halfway** through generating a response?*
  - **Answer:** You usually cannot seamlessly switch models mid-sentence because context/style diverges. Either (a) send a structured SSE error event (`event: error`) so the UI shows a clean "Retry" button, or (b) buffer/retry only if failure happened **before** the first token (TTFT).
