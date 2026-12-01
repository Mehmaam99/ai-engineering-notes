# Days 13–14 (Unit 2.5): Multi-Turn Tool Loops & Context Management

## 1. Multi-Turn Tool Loops (The Foundation of Agents)
Real tasks often need multiple sequential tool calls (e.g., *"Find Ali's latest order → check its shipping status → check if it qualifies for a refund"*).

```python
MAX_STEPS = 5
for step in range(MAX_STEPS):
    ai_msg = await llm_with_tools.ainvoke(messages)
    messages.append(ai_msg)

    if not ai_msg.tool_calls:
        # Model has the final answer—exit loop!
        return ai_msg.content

    for call in ai_msg.tool_calls:
        result = await execute_tool(call)
        messages.append(ToolMessage(content=str(result), tool_call_id=call["id"]))

raise RuntimeError("Max tool iterations reached—stopping to prevent infinite loop.")
```

- **Why `MAX_STEPS` Is Mandatory:** Without a step cap, a confused model can keep calling the same failing tool forever—burning your API budget and hanging the request.

---

## 2. Parallel Tool Calling
- Modern LLMs can return **multiple** entries in `ai_msg.tool_calls` in a single turn (e.g., `get_weather("Lahore")` and `get_weather("Karachi")`).
- **Naive:** Run them one by one in a `for` loop (`2s + 2s = 4s`).
- **Production (`asyncio.gather`):** Execute independent tool calls **concurrently** (`max(2s, 2s) = 2s`) and append all `ToolMessage`s before calling the LLM again.

---

## 3. Context Window Management (`tiktoken` & Token Budgets)
- **Why "Last 10 Messages" Fails:** If one message contains a 20,000-token PDF chunk or a huge `ToolMessage` API dump, 10 messages can still overflow your context window!
- **Production Fixes:**
  1. **Count Tokens, Not Messages:** Use `tiktoken` (or LangChain `trim_messages(..., max_tokens=4000)`) to trim history by **token budget**, always keeping the `SystemMessage`.
  2. **Truncate Huge Tool Outputs:** Never dump a 50KB raw JSON API response into a `ToolMessage`. Filter to only the needed fields (`status`, `eta`) before returning it to the LLM.
  3. **Summarization:** Compress older turns when conversation exceeds a token threshold.

---

## 4. Tool Error Recovery (Never Crash on a Bad Tool Call)
- If a tool raises an exception (e.g., `OrderNotFound` or `Timeout`), **do not crash the API**!
- Catch the exception inside your tool runner and return a helpful message in `ToolMessage`:
  `ToolMessage(content="Error: Order ORD-999 not found. Ask the user to double-check the order ID.", tool_call_id=...)`
- The LLM reads the error and either retries with corrected arguments or politely asks the user for clarification.

---

## Key Interview Q&As
1. **Why must every multi-turn tool loop have a `max_steps` limit?**
   - To prevent infinite tool-calling loops when a model gets stuck or a tool repeatedly fails—protecting both latency and token budget.
2. **Why is trimming chat history by "last $N$ messages" risky compared to trimming by token count?**
   - A single message (like a pasted document or large tool output) can contain thousands of tokens. Token-based trimming (`tiktoken` / `trim_messages`) guarantees you stay within the model's context budget.
3. **How should your backend handle a tool failure (e.g., DB timeout or invalid ID) during an agent loop?**
   - Catch the exception, return a clear error string inside `ToolMessage`, and let the LLM self-correct or ask the user instead of crashing the entire request.
