# Days 57–63 (Module 5): Agentic Loops & Planning (Easy Study Guide)

---

## 1. Workflow vs Autonomous Agent (Sabse Important Interview Q!)
- **Workflow (Fixed Train Track):**
  - Rasta code mein pehle se fix hai: `Step 1: Audio Transcribe → Step 2: Summary Nikalo → Step 3: DB mein Save`.
  - **Fayde:** Fast, sasta, 100% predictable, aur debug karna aasan!
- **Autonomous Agent (Self-Driving Car):**
  - Rasta fix nahi — **LLM khud decide karta hai** ke pehle kaunsa tool chalana hai, result dekh kar agla step kya lena hai, aur kab rukna hai.
  - **Nuqsan:** Slow, mehenga, aur kabhi-kabhi galat rasta pakad sakta hai.
- **Golden Rule:** **Jahan simple Workflow kaam kar jaye, wahan kabhi Agent mat lagao!** Agent sirf tab lagao jab task unpredictable ho aur dynamic decisions chahiye hon.

---

## 2. 3 Core Agent Patterns (Examples Ke Sath)
1. **ReAct (`Thought → Action → Observation`):**
   - Ek-ek kadam soch kar tool chalata hai (pehle `check_order()` → result dekha → phir `check_refund()`).
   - *Kab best hai:* Jab agla step pichle tool ke result par depend kare.
2. **Plan-and-Execute:**
   - Pehle ek **Planner LLM** poori to-do list banata hai (`1. Sales nikalo, 2. Growth calculate karo, 3. Report bhejo`), phir **Executor** (sasta model) steps chalata hai!
   - *Fayda:* ReAct ke muqable kam LLM calls aur kam cost.
3. **Reflection (`Draft → Critique → Fix`):**
   - Pehle agent SQL/code likhta hai → phir khud (ya second Critic prompt) usmein bugs check karta hai → phir clean final version deta hai!
   - *Trade-off:* Quality bohot badhti hai, lekin extra LLM call ki wajah se latency badhti hai.

---

## 3. Agent Failure Modes & Guardrails
- **Infinite Loops:** `MAX_STEPS` (e.g., 5–10) + repeated identical tool call detect karke stop karna.
- **Cost Explosion:** Per-run token budget + verbose tool outputs filter karna.
- **Unsafe Actions:** Least-privilege tools + **HITL approval** before delete/email/refund.

---

## Quick Interview Q&A
1. **Workflow vs Agent mein kab kya choose karein?** Fixed/repeatable steps ke liye **Workflow**; unpredictable multi-step reasoning ke liye **Agent**.
2. **ReAct vs Plan-and-Execute?** ReAct step-by-step adaptive hai; Plan-and-Execute pehle poora plan bana kar execute karta hai (fewer planning calls).
3. **Reflection pattern kya hai?** `Draft → Critique → Refine` — accuracy badhata hai, lekin extra latency add karta hai.
