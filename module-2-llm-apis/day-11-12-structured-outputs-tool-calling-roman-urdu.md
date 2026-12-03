# Days 11–12 (Unit 2.4): Structured Outputs & Tool Calling (Easy Study Guide)

---

## 1. Pydantic `.with_structured_output()` (Regex / `json.loads()` Chhodo!)
- Raw LLM text par `json.loads()` lagane se code crash hota hai (markdown backticks, missing keys, wrong data types).
- LangChain mein `llm.with_structured_output(ActionItem)` use karne se jawab seedha **validated Python/Pydantic object** (`result.owner`, `result.priority`) ban kar aata hai!

---

## 2. Sabse Bada Misconception: LLM Code Run NAHI Karta!
- **Ghalat Fehmi:** *"Tool Calling mein LLM khud database ya weather API call karta hai."*
- **Asal Haqeeqat (ChatGPT / Hermes Agent Example):**
  - Jab aap ChatGPT se poochte ho *"Aaj gold price kya hai?"*, to **GPT model khud Google par nahi jata!**
  - **LLM sirf dimagh (brain) hai** jo JSON mein order deta hai: `call search_web(query="gold price today")`.
  - **Aapka Python Backend (ya Hermes Agent / FastAPI)** us function ko run karta hai aur result wapas LLM ko deta hai!

---

## 3. `@tool` + Docstrings (LLM Ka Manual)
- LLM aapke Python function ke andar ka code **kabhi nahi padhta** — wo sirf **function name**, **docstring**, aur **argument types** padhta hai!
- Agar docstring vague hogi (`"""Gets data."""`), to LLM ghalat tool call karega. Clear docstring = accurate tool calling.

---

## 4. Tool Execution Ke 4 Steps
1. **Prompt + Tool Schemas:** Backend sawaal (`"Where is ORD-123?"`) + tools ki list LLM ko bhejta hai.
2. **LLM Returns `tool_calls`:** LLM text ke bajaye JSON bhejta hai: `get_order_status(order_id="ORD-123")`.
3. **Backend Executes:** Python code DB/API run karta hai aur output `ToolMessage` mein pack karta hai.
4. **Final Answer:** `[Question, tool_calls, ToolMessage]` wapas LLM ko jata hai → LLM user ko clean jawab deta hai!

---

## Quick Interview Q&A
1. **Kya LLM khud Python ya API run karta hai?** Nahi — LLM sirf JSON request (`tool_calls`) deta hai; **backend** execute karke `ToolMessage` wapas bhejta hai.
2. **LLM ko kaise pata chalta hai ke kaunsa tool call karna hai?** Tool ke name, **docstring**, aur argument schema se.
3. **Raw SQL generate karwane se Tool Calling zyada safe kyun hai?** Kyunke LLM sirf pre-approved, parameterized functions hi call kar sakta hai (no SQL injection / `DROP TABLE`).
