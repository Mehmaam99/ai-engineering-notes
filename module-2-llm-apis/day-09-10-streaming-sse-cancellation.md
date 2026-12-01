# Days 9–10 (Unit 2.3): Streaming Responses (SSE) & Cancellation

## 1. Polling vs WebSockets vs SSE (Server-Sent Events)
- **Polling:** Browser asks `"Ready yet?"` every 500ms—wastes bandwidth and adds delay.
- **WebSockets (`ws://`):** Full-duplex (two-way) persistent connection. Needed when **both** client and server send continuous streams (e.g., live microphone audio in a Voice Copilot).
- **SSE (`text/event-stream`):** One-way **server → client** stream over standard HTTP.
  - **Wire Format:** Each chunk is formatted as `data: <payload>\n\n` (the double newline `\n\n` ends the event).
  - **Why SSE Wins for AI Text Chat:** Standard HTTP/HTTPS (works through CDNs, proxies, and load balancers), built-in browser support, and zero stateful WebSocket management when the user sends one prompt and receives a token stream.

---

## 2. FastAPI + LangChain Async Streaming (`StreamingResponse`)
To stream tokens in real time without blocking other users, combine `async def` generator + `llm.astream()` + FastAPI's `StreamingResponse(media_type="text/event-stream")`.

```python
import asyncio
import json
from fastapi import FastAPI, Request
from fastapi.responses import StreamingResponse
from langchain_groq import ChatGroq

app = FastAPI()
llm = ChatGroq(model="llama-3.3-70b-versatile", temperature=0)

@app.post("/chat/stream")
async def stream_chat(prompt: str, request: Request):
    async def event_generator():
        stream = llm.astream(prompt)
        try:
            async for chunk in stream:
                if await request.is_disconnected():
                    break  # Stop reading upstream tokens if user closed tab
                if chunk.content:
                    yield f"data: {json.dumps({'token': chunk.content})}\n\n"
            yield "data: [DONE]\n\n"
        except asyncio.CancelledError:
            # Let cancellation propagate after cleanup
            raise
        except Exception as exc:
            # HTTP 200 is already sent, so send an explicit SSE error event
            yield f"event: error\ndata: {json.dumps({'error': str(exc)})}\n\n"
        finally:
            await stream.aclose()

    return StreamingResponse(event_generator(), media_type="text/event-stream")
```

---

## 3. Stream Cancellation & Backpressure (`asyncio.CancelledError`)
- **The Cost Leak:** If a user clicks **"Stop Generating"** or closes their browser tab mid-stream, a naive server keeps reading tokens from Groq/OpenAI until completion—burning **money (token billing)** and **compute**.
- **The Fix:**
  1. Check `await request.is_disconnected()` inside the loop (or use `AbortController` on the frontend `fetch` to drop the connection).
  2. Close the upstream async stream inside `finally:` (`await stream.aclose()`) so the provider stops generating immediately.
  3. Never swallow `asyncio.CancelledError` silently—clean up and re-raise.
- **Backpressure:** If a client on slow 3G reads slowly, `async` generators naturally pause pulling from the LLM socket when the TCP send buffer fills up, preventing server RAM spikes.

---

## 4. Handling Mid-Stream Errors
- Once `StreamingResponse` starts yielding chunks, **HTTP `200 OK` headers are already sent**—you cannot change the HTTP status code to `500` halfway through!
- **Production Pattern:** Catch exceptions inside the generator and yield a structured SSE error event (`event: error\ndata: {"error": "..."}\n\n`) so the frontend UI cleanly displays `"Connection interrupted — Retry"` instead of hanging forever.

---

## Key Interview Q&As
1. **Why use SSE instead of WebSockets for a ChatGPT-style text chat?**
   - Text chat is one prompt in, one token stream out. SSE runs over standard HTTP, works effortlessly behind load balancers/proxies, and avoids WebSocket statefulness. (Use WebSockets for bidirectional streams like live audio.)
2. **How do you stop token billing when a user clicks "Stop Generating"?**
   - Frontend calls `AbortController.abort()` to close the HTTP connection; backend detects `request.is_disconnected()` / `asyncio.CancelledError` and closes the upstream LLM stream in a `finally:` block.
3. **Why can't you return an HTTP `500` status code if an LLM stream fails halfway through?**
   - Because HTTP `200 OK` headers were already flushed when the stream started. Instead, emit an SSE `event: error` payload so the client handles it gracefully.
