# Day 7 (Unit 2.1): LangChain Basics & Conversations (Roman Urdu + Interview Prep)

---

## 1. Unified Model Interface (`ChatModels` vs Raw SDKs)
- **Masla:** Har company ka raw SDK alag hota hai (OpenAI ka syntax alag, Anthropic ka alag, Gemini ka alag).
- **LangChain ka Fayda:** `ChatOpenAI`, `ChatGroq`, `ChatAnthropic` sab **ek hi interface** dete hain:
  - `.invoke()` / `await .ainvoke()` (single reply)
  - `.stream()` / `.astream()` (word-by-word streaming)
  - `.batch()` / `.abatch()` (multiple prompts ek sath)
- **Interview Tip:** Jab **provider portability, RAG/LangGraph orchestration, aur tracing** chahiye ho to LangChain use karein; jab ultra-minimal code ya day-1 beta feature chahiye ho to Raw SDK use karein.

---

## 2. Message Roles & Objects
LangChain mein chat ek list hoti hai:
- **`SystemMessage`:** Rules, persona, format (highest priority).
- **`HumanMessage`:** User ka sawaal.
- **`AIMessage`:** Model ke pichle jawab (history mein bhejne ke liye).

---

## 3. Stateless APIs & History Management
- **Stateless ka Matlab:** LLM API ko pichli call ka kuch yaad nahi rehta! Har naye message par aapka backend poori zaroori history (`[System, Human1, AI1, Human2]`) wapas bhejta hai.
- **Trap:** Agar 50-turn ki poori chat har baar bhejo to **token cost explode** hogi aur context window bhar jayegi!
- **2 Production Fixes:**
  1. **Sliding Window:** `SystemMessage` + sirf aakhri $K$ messages (e.g., last 6–10 turns) bhejo.
  2. **Summarization:** Purani chat ko summarize karke chote summary block mein rakho aur recent messages verbatim bhejo.

---

## 4. `ChatPromptTemplate` & Response Metadata
- **`ChatPromptTemplate`:** Reusable templates jin mein `{domain}` ya `{question}` jaise placeholders daal sakte hain (clean code, no string f-string mess).
- **Production Rule:** Sirf `res.content` mat dekho — ye 2 fields zaroor log/check karo:
  - `res.usage_metadata` → `input_tokens`, `output_tokens` (cost tracking!).
  - `res.response_metadata["finish_reason"]` → `"stop"` vs `"length"` (truncation pakadne ke liye!).

---

## Interview Prep Q&A (Quick Revision)
1. **Har API call par chat history dobara kyun bhejni padti hai?**
   - Kyunke LLM APIs **stateless** hain — server par session save nahi hota; backend (PostgreSQL/Redis) se history utha kar bhejni padti hai.
2. **Long chats mein token cost aur context overflow kaise rokte hain?**
   - **Sliding Window** (`SystemMessage` + last $K$ turns) aur **Summarization** of older turns se.
3. **`res.content` ke ilawa `usage_metadata` aur `finish_reason` kyun check karte hain?**
   - Cost/token monitoring aur truncation (`"length"`) ya safety blocks pakadne ke liye.
