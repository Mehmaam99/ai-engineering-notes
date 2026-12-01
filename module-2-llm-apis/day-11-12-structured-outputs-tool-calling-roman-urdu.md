# Days 11–12 (Unit 2.4): Structured Outputs & Tool Calling (Roman Urdu + Interview Prep)

---

## 1. LangChain `.with_structured_output(PydanticModel)`
- `json.loads()` se manual parsing karne ke bajaye aap apna **Pydantic Model** directly LLM par bind kar dete ho:
  `structured_llm = llm.with_structured_output(ActionItem)`
- **Fayda:** Jawab seedha validated Python object (`result.owner`, `result.priority`) ban kar aata hai!

---

## 2. Tool / Function Calling Asal Mein Kya Hai? (#1 Misconception)
- **Ghalat Fehmi:** *"LLM khud database ya API call karta hai."*
- **Asal Haqeeqat:** **LLM kabhi khud code run nahi karta!** Wo sirf text/JSON output deta hai.
- Jab aap tools bind karte ho, to LLM sirf ek **request JSON** bhejta hai:
  *"Bhai, `get_order_status(order_id='ORD-123')` function run karke mujhe result batao."*
- **Aapka Python Backend** wo function run karta hai aur result wapas LLM ko `ToolMessage` mein bhejta hai.

---

## 3. Tools Kaise Define Karte Hain (`@tool` + Docstring + Types)
- LLM aapke Python function ke andar ka code **nahi** padhta — wo sirf **function name**, **docstring**, aur **argument types** padhta hai!
- Isliye **clear docstring** likhna bohot zaroori hai, warna LLM ghalat tool ya ghalat arguments bhej dega.

---

## 4. Tool Execution Ke 4 Steps
1. **User Prompt + Tool Schemas:** Backend user ka sawaal + available tools ki list LLM ko bhejta hai.
2. **LLM `tool_calls` Return Karta Hai:** Text jawab ke bajaye model kehta hai: `call get_order_status(order_id="ORD-123")`.
3. **Backend Function Run Karta Hai:** Python code DB/API query chalata hai aur output ko `ToolMessage` mein pack karta hai.
4. **Final Answer:** `[HumanMessage, AIMessage(tool_calls), ToolMessage]` wapas LLM ko jata hai → LLM user ko final clean jawab deta hai!

---

## Interview Prep Q&A (Quick Revision)
1. **Kya Tool Calling mein LLM khud code ya API execute karta hai?**
   - Nahi — LLM sirf JSON mein tool ka naam aur arguments suggest karta hai; **backend application** execute karke `ToolMessage` wapas bhejti hai.
2. **LLM ko kaise pata chalta hai ke kaunsa tool kab call karna hai?**
   - Tool ke **name**, **docstring**, aur **argument schema (type hints/Pydantic)** se.
3. **Raw SQL generate karwane ke muqable Tool Calling zyada safe kyun hai?**
   - Kyunke LLM sirf aapke banaye hue pre-approved, parameterized functions hi call kar sakta hai (arbitrary SQL/code execution nahi ho sakti).
