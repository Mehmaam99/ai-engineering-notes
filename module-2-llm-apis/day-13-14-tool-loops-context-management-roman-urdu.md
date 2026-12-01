# Days 13–14 (Unit 2.5): Multi-Turn Tool Loops & Context Management (Roman Urdu + Interview Prep)

---

## 1. Multi-Turn Tool Loops (Agents Ki Buniyaad)
- Aksar ek kaam 1 tool call mein nahi hota (e.g., *"Ali ki email se Order ID nikalo → phir shipping status dekho → phir refund rule check karo"*).
- **Solution:** Ek `for step in range(MAX_STEPS):` loop chalao:
  - Jab tak `ai_msg.tool_calls` aate rahein → tool execute karo → `ToolMessage` wapas bhejo.
  - Jaise hi `ai_msg.tool_calls` empty ho → final answer return karke loop exit!
- **`MAX_STEPS` (e.g., 5) Kyun Zaroori Hai?** Agar model stuck ho jaye aur baar-baar same tool call kare, to `MAX_STEPS` infinite loop aur bill explosion rokta hai.

---

## 2. Parallel Tool Calling
- Jab LLM ek hi turn mein 2–3 independent tools maange (e.g., `weather("Lahore")` + `weather("Karachi")`), to unhein `for` loop mein ek-ek karke chalane ke bajaye **`asyncio.gather()`** se **ek sath parallel** run karein!

---

## 3. Context Management (`tiktoken` & Token Budgets)
- **Trap:** *"Last 10 messages rakho"* fail ho sakta hai agar ek `ToolMessage` mein 30,000 tokens ka raw JSON dump aa gaya!
- **Production Fixes:**
  1. **Token Count par Trim Karein (`tiktoken` / `trim_messages`):** Message count ke bajaye `max_tokens` budget par trim karein (aur `SystemMessage` hamesha preserve rakhein).
  2. **Tool Output Filter Karein:** Tool se 50KB raw JSON LLM ko mat bhejo — sirf zaroori 3–4 fields (`status`, `eta`) return karo.

---

## 4. Tool Error Recovery
- Agar tool fail ho jaye (`Order ID not found` ya `API timeout`), to backend crash mat karo!
- Error catch karke **`ToolMessage("Error: Order not found, ask user to verify ID")`** wapas LLM ko do — LLM khud recover karega ya user se sahi ID pooch lega.

---

## Interview Prep Q&A (Quick Revision)
1. **Tool loop mein `max_steps` limit kyun lagate hain?**
   - Infinite loop, high latency, aur token bill explosion rokne ke liye.
2. **Last $N$ messages ke bajaye token count par history trim kyun karte hain?**
   - Kyunke ek bada `ToolMessage` ya pasted doc hazaron tokens kha sakta hai; `tiktoken` / `trim_messages` exact token budget enforce karta hai.
3. **Tool fail ho jaye to kya karna chahiye?**
   - Crash karne ke bajaye clear error message `ToolMessage` mein wapas LLM ko bhejna chahiye taake wo self-correct kar sake.
