# Day 7 (Unit 2.1): LangChain Basics & Conversations (Easy Study Guide)

---

## 1. SDK Kya Hai aur Unified Model Interface Kyun Chahiye?
- **SDK (Software Development Kit):** Kisi company ka diya hua ready-made Python package (`pip install openai`, `pip install groq`) taake hamein raw HTTP requests na likhni padein.
- **Masla:** Har company ke SDK ka syntax alag hota hai (`OpenAI` mein `completions.create()`, `Anthropic` mein `messages.create()`, `Gemini` mein `generate_content()`). Kal provider badalna ho to poora code badalna padta hai!
- **Unified Interface (LangChain `ChatModels`):** `ChatOpenAI`, `ChatGroq`, `ChatAnthropic` sab **ek hi interface** dete hain (`.invoke()`, `.stream()`, `.batch()`). Sirf 1 line badlo aur poori app naye model par chal jati hai!

---

## 2. Message Objects (`SystemMessage`, `HumanMessage`, `AIMessage`)
LangChain mein chat ek list hoti hai:
- **`SystemMessage`:** Boss ki rulebook (rules, persona, output format).
- **`HumanMessage`:** User ka message.
- **`AIMessage`:** Bot ke pichle replies (history mein bhejne ke liye).

---

## 3. Stateless APIs & Chat Memory (Sliding Window vs Summarization)
- **Stateless ka Matlab:** LLM API ko pichli call ka kuch yaad nahi rehta! Request #1 mein `"My name is Ali"` aur Request #2 mein `"What's my name?"` bhejo (bina history ke), to model bolega `"I don't know"`.
- **Kaise Kaam Karta Hai:** Aapka backend (PostgreSQL/Redis) har turn par `[System, Human1, AI1, Human2]` wapas bhejta hai.
- **Cost & Overflow Control (2 Fixes):**
  1. **Sliding Window:** `SystemMessage` + sirf aakhri 6–10 messages bhejo.
  2. **Summarization:** Purane turns ko summarize karke chote block mein rakho aur recent turns verbatim bhejo.

---

## 4. `ChatPromptTemplate` & Response Metadata
- **`ChatPromptTemplate`:** Reusable prompt variables ke sath (`{domain}`, `{question}`).
- **Response Metadata (Sirf `res.content` Mat Dekho!):**
  - `res.usage_metadata` → `input_tokens`, `output_tokens` (**cost & billing track karne ke liye**).
  - `res.response_metadata["finish_reason"]` → `"stop"` vs `"length"` (**truncation pakadne ke liye**).

---

## Quick Interview Q&A
1. **Har call par history dobara kyun bhejte hain?** Kyunke LLM APIs **stateless** hain.
2. **LangChain vs Raw SDK?** Provider switching aur RAG/LangGraph orchestration ke liye LangChain; minimal deps ke liye Raw SDK.
3. **`usage_metadata` aur `finish_reason` kyun check karte hain?** Cost tracking aur incomplete/truncated outputs pakadne ke liye.
