# Day 7 (Unit 2.1): LangChain Basics & Conversations

## 1. Unified Model Interface (`ChatModels` vs Raw SDKs)
- **Why an Abstraction Layer?**
  - Every provider has a different raw SDK: OpenAI uses `client.chat.completions.create()`, Anthropic uses `client.messages.create()`, and Gemini has its own SDK.
  - **LangChain `ChatModels`** (`ChatOpenAI`, `ChatGroq`, `ChatAnthropic`) wrap all of them behind **one unified interface**:
    - `.invoke(messages)` — single synchronous call (or `await llm.ainvoke(messages)` for async).
    - `.stream(messages)` / `.astream(messages)` — word-by-word streaming.
    - `.batch(list_of_prompts)` / `.abatch(...)` — run multiple prompts concurrently.
- **Interview Nuance (When Raw SDK vs LangChain?):**
  - Use **LangChain / LangGraph** when you want provider portability, structured pipelines, RAG/Agent orchestration, and LangSmith tracing.
  - Use **Raw Provider SDKs** when you need ultra-minimal dependencies or provider-specific beta features on day one.

---

## 2. Message Roles & Objects
In LangChain, conversations are lists of typed message objects:
- **`SystemMessage`:** Sets persona, rules, and output format (highest priority).
- **`HumanMessage`:** The user's input/query.
- **`AIMessage`:** The model's previous replies (included when sending conversation history).

```python
from langchain_groq import ChatGroq
from langchain_core.messages import SystemMessage, HumanMessage

llm = ChatGroq(model="llama-3.3-70b-versatile", temperature=0)

messages = [
    SystemMessage(content="You are a concise AI tutor. Answer in 2 lines."),
    HumanMessage(content="Why are LLM APIs stateless?"),
]

response = llm.invoke(messages)
print(response.content)
```

---

## 3. Stateless APIs & Conversation History Management
- **Stateless by Design:** HTTP LLM APIs have **zero memory** between requests. If you send `"My name is Ali"` in request #1 and `"What is my name?"` in request #2 without history, the model has no idea.
- **How Multi-Turn Works:** Your backend stores the message list (in memory, Redis, or PostgreSQL) and re-sends `[System, Human1, AI1, Human2]` on every turn.
- **The Cost & Context Trap:** Sending 100% of a 50-turn chat on every request explodes token cost and hits context limits.
  - **Fix 1 — Sliding Window:** Keep only the `SystemMessage` + last $K$ turns (e.g., last 6–10 messages).
  - **Fix 2 — Summarization:** Periodically summarize older turns into a compact summary and keep recent turns verbatim.

---

## 4. Prompt Templates & Inspecting Response Metadata
- **`ChatPromptTemplate`:** Separates prompt structure from dynamic runtime variables (keeps prompts reusable and clean).
- **Inspecting `AIMessage` Metadata:** Never just read `response.content` in production—always inspect:
  - `response.usage_metadata` → `input_tokens`, `output_tokens`, `total_tokens` (for cost tracking & billing).
  - `response.response_metadata["finish_reason"]` → `"stop"` vs `"length"` (detect truncation!).

```python
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "You are an expert in {domain}."),
    ("human", "{question}"),
])

chain = prompt | llm
res = chain.invoke({"domain": "FastAPI", "question": "What is async def?"})
print(res.usage_metadata)       # {'input_tokens': ..., 'output_tokens': ...}
print(res.response_metadata)    # finish_reason, model_name, etc.
```

---

## Key Interview Q&As
1. **Why do we have to re-send conversation history on every LLM API call?**
   - Because LLM APIs are **stateless**—the server does not retain your session state between HTTP calls. Your backend manages history (e.g., in PostgreSQL/Redis) and passes it in each request.
2. **How do you prevent chat history from overflowing the context window or blowing up costs?**
   - Combine a **Sliding Window** (keep `SystemMessage` + last $K$ messages) with **Conversation Summarization** (compress older turns) and trim by token count.
3. **Why inspect `usage_metadata` and `response_metadata` instead of only `response.content`?**
   - `usage_metadata` tracks token consumption and API cost per request, while `response_metadata["finish_reason"]` catches silent truncation (`"length"`) or safety blocks.
