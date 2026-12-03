# Days 13–14 (Unit 2.5): Multi-Turn Tool Loops & Context Management (Easy Study Guide)

---

## 1. Multi-Turn Tool Loops (`MAX_STEPS` Guard)
Socho user poochta hai: *"Ali ki email se latest Order ID nikalo → shipping status dekho → batao refund milega ya nahi."*
- Ye kaam 1 tool call mein nahi hoga! Backend ek `for step in range(MAX_STEPS):` loop chalata hai:
  - Jab tak LLM `tool_calls` bhejta rahe → tool execute karo → `ToolMessage` wapas bhejo.
  - Jaise hi `tool_calls` empty ho → final answer return karke exit!
- **`MAX_STEPS = 5` Kyun Mandatory Hai?** Agar model confuse hokar baar-baar same failing tool call karne lage, to `MAX_STEPS` **infinite loop aur API bill explosion** ko rokta hai!

---

## 2. Parallel Tool Calling
- Agar user pooche *"Lahore aur Karachi ka weather batao"*, to LLM ek hi turn mein 2 tool calls bhejta hai.
- Ek-ek karke chalane ke bajaye **`asyncio.gather()`** se dono **ek sath parallel** run karein (`4s` ke bajaye `2s`!).

---

## 3. Context Management (`tiktoken` & Token Budgets)
- **"Last 10 Messages" Kyun Fail Hota Hai?** Agar ek `ToolMessage` mein `50 KB` ka raw API JSON dump (`25,000 tokens`) aa gaya, to 10 messages bhi context window crash kar denge!
- **2 Production Fixes:**
  1. **Token Count par Trim Karein (`tiktoken` / `trim_messages`):** Message count ke bajaye `max_tokens` budget par trim karein (aur `SystemMessage` hamesha rakhein).
  2. **Tool Output Filter Karein:** 50KB raw JSON LLM ko mat do — sirf zaroori 2–3 fields (`status`, `eta`) return karo!

---

## 4. Tool Error Recovery
- Agar tool crash ho jaye (`Order ORD-999 not found`), to backend crash mat karo!
- Error catch karke **`ToolMessage("Error: Order not found, ask user to verify ID")`** wapas LLM ko do — LLM khud recover karega ya user se sahi ID pooch lega.

---

## Quick Interview Q&A
1. **Tool loop mein `MAX_STEPS` kyun lagate hain?** Infinite loop aur token bill explosion rokne ke liye.
2. **Last 10 messages ke bajaye token count par trim kyun karte hain?** Kyunke ek bada `ToolMessage` hazaron tokens kha sakta hai.
3. **Tool fail ho jaye to kya karein?** Crash karne ke bajaye clear error string `ToolMessage` mein wapas LLM ko dein.
