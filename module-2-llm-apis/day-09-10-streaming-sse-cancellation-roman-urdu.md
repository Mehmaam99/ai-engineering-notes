# Days 9–10 (Unit 2.3): Streaming (SSE) & Cancellation (Easy Study Guide)

---

## 1. Polling vs SSE vs WebSockets (ChatGPT + WhatsApp Example)
- **Polling:** Browser har 1 second baad FastAPI ko call karta hai: *"Jawab ready? No. Ready? No."* — faltu API calls aur slow.
- **SSE (Server-Sent Events):** Browser **1 baar** `POST /chat/stream` call karta hai, aur FastAPI ussi ek open HTTP connection par ek-ek word bhejta hai (`data: "Hello"\n\n`).
  - **One-way (Server → Browser):** ChatGPT text chat isi par chalta hai — simple hai aur load balancers ke peeche easily scale hota hai.
- **WebSockets (`ws://`):** Jaise **WhatsApp / Zoom Call** — aap bhi lagatar mic audio bhej rahe ho aur server bhi lagatar audio bhej raha hai (**Two-way**). Text chat mein WebSocket overkill hai; Live Voice AI mein use hota hai.

---

## 2. Stream Cancellation (User Ne "Stop ■" Dabaya — Paisa Bachana!)
- Socho aapne ChatGPT ko kaha: *"Write a 1,000-line script."* 50 lines ke baad aapne **Stop (■)** daba diya.
- Browser connection kaat deta hai.
- **Cost Leak:** Agar aapke FastAPI loop mein check nahi hoga, to FastAPI Groq/OpenAI se baaki **950 lines** mangwata rahega aur **aapke paise kat'te rahenge**!
- **Fix:** Loop mein `if await request.is_disconnected(): break` check karein aur `finally:` block mein `await stream.aclose()` call karke upstream LLM connection turant band karein.

---

## 3. Mid-Stream Error (100 MB File Download Example)
- Socho aap 100 MB ki file download kar rahe ho: server ne shuru mein **`HTTP 200 OK`** bol kar download start kar diya.
- **60 MB** aane ke baad server crash ho gaya. Kya ab wapas ja kar `HTTP 500` bhej sakte hain? **Nahi!** Kyunke `200 OK` pehle hi ja chuka hai!
- Bilkul aise hi SSE mein jab 50 words screen par aa chuke hon aur Groq/OpenAI fail ho jaye, to FastAPI stream ke andar ek signal bhejta hai:
  `event: error` + `data: {"error": "..."}` → Frontend dekh kar user ko **"Retry"** button dikha deta hai!

---

## Quick Interview Q&A
1. **Text chat mein SSE WebSockets se behtar kyun hai?** One-way stream ke liye plain HTTP par chalta hai aur load balancers ke peeche easily scale hota hai.
2. **"Stop" dabane par token billing kaise rokte hain?** `request.is_disconnected()` check karke `break` + `finally: await stream.aclose()`.
3. **Stream beech mein fail ho to `HTTP 500` kyun nahi bhej sakte?** Kyunke `200 OK` headers already ja chuke hote hain — isliye `event: error` bhejte hain.
