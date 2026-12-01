# Days 9–10 (Unit 2.3): Streaming (SSE) & Cancellation (Roman Urdu + Interview Prep)

---

## 1. Polling vs WebSockets vs SSE
- **Polling:** Browser har 500ms poochta hai *"jawab aaya?"* — slow aur bandwidth waste.
- **WebSockets (`ws://`):** Two-way persistent pipe — tab chahiye jab **dono sides** continuous data bhej rahi hon (jaise live mic audio).
- **SSE (`text/event-stream`):** One-way **server → browser** stream over plain HTTP (`data: <payload>\n\n` format).
  - **Text Chat mein SSE kyun jeet'ta hai?** Plain HTTP par chalta hai, load balancers/proxies ke peeche easily scale hota hai, aur WebSocket jitni complexity nahi hoti.

---

## 2. FastAPI + LangChain Streaming (`StreamingResponse` + `.astream()`)
- `async def` generator + `llm.astream()` + `StreamingResponse(..., media_type="text/event-stream")` se tokens live browser tak aate hain bina event loop block kiye.

---

## 3. Stream Cancellation (`asyncio.CancelledError` & `is_disconnected`)
- **Cost Leak:** Agar user mid-response **"Stop Generating"** dabaye ya tab band kare, aur backend stream close na kare, to LLM tokens banata rahega aur **aapka bill kat'ta rahega**!
- **Fix:**
  1. Frontend `fetch()` par `AbortController.abort()` call karta hai.
  2. Backend loop mein `await request.is_disconnected()` check karta hai aur `finally:` block mein `await stream.aclose()` call karke upstream LLM stream turant band kar deta hai.
  3. `asyncio.CancelledError` ko kabhi silently swallow mat karo — cleanup karke re-raise karo.

---

## 4. Mid-Stream Errors Kaise Handle Karein?
- Jab stream shuru ho jaye, to **HTTP `200 OK` headers already ja chuke hote hain** — aap beech mein HTTP `500` return nahi kar sakte!
- **Fix:** `except Exception:` mein ek SSE error event yield karo (`event: error\ndata: {"error": "..."}\n\n`), taake UI clean "Retry" button dikha sake.

---

## Interview Prep Q&A (Quick Revision)
1. **Text chat ke liye SSE WebSockets se behtar kyun hai?**
   - Kyunke chat mein one-way server-to-client stream hoti hai; SSE plain HTTP par chalta hai aur load balancers ke peeche easily scale hota hai.
2. **User "Stop Generating" dabaye to backend par token billing kaise rokte hain?**
   - `request.is_disconnected()` / `asyncio.CancelledError` detect karke `finally:` mein upstream LLM stream (`stream.aclose()`) close kar dete hain.
3. **Stream beech mein fail ho to HTTP `500` kyun nahi bhej sakte?**
   - Kyunke `200 OK` headers already send ho chuke hote hain — isliye SSE `event: error` bhejte hain.
