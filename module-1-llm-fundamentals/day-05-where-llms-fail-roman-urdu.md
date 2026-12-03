# Day 5 (Unit 1.5): Where LLMs Fail (Easy Study Guide)

---

## 1. Hallucinations (Confidently Jhoot Bolna)
- **Wajah:** LLM sach check karne ke liye nahi, **plausible next word** guess karne ke liye bana hai. RLHF ki wajah se wo confident sound karta hai — isliye jab jawab nahi pata hota, wo `"I don't know"` ke bajaye fluently bana deta hai!
- **2 Types (Interview Mein Zaroor Bolna):**
  1. **Intrinsic Hallucination:** Diye gaye **context ke khilaf** bolna (e.g., doc mein `"7 days refund"` likha hai, model `"30 days"` bol de).
  2. **Extrinsic Hallucination:** Aisi baat **invent** kar dena jo context mein hai hi nahi (e.g., fake citation ya fake Python library method).
- **Fix:** RAG + Citations, `"If not in context, say I don't know"`, `temperature=0`, aur RAGAS Faithfulness evals.

---

## 2. Knowledge Cutoffs (Purani Knowledge)
- Model ki training jis din ruki, uski duniya wahin **freeze** ho gayi. Aaj ki news, live prices, ya company ke private docs model ko nahi pata.
- **Fix:** Private docs ke liye **RAG**, live data ke liye **Tools / Web Search**.

---

## 3. Math & Counting Limits (`"strawberry"` aur `9.11 vs 9.9`)
- Agar aap poocho *"Strawberry mein kitne `r` hain?"* — aksar model `2` bol deta hai `3` ke bajaye!
- **Kyun?** Kyunke LLM individual letters nahi dekhta — wo **Token IDs** dekhta hai (`"straw"` + `"berry"` sirf 2 numbers hain!). Wo exact math/ginti nahi karta, bas pattern guess karta hai.
- **Fix:** Financial math, dates, ya exact counting hamesha **Tool Calling (Python / SQL / Calculator)** par offload karo!

---

## 4. Sycophancy & Prompt Sensitivity
- **Sycophancy (Haan Mein Haan Milana):** Agar aap user ban kar kaho *"Nahi, mujhe lagta hai 2+2=5 hai, dobara check karo"*, to RLHF ki politeness ki wajah se model sorry bol kar aapki ghalat baat maan leta hai!
- **Prompt Sensitivity:** Prompt mein minor comma/order change se output badal sakta hai.
- **Fix:** Neutral prompts likho, Git mein prompts version karo, aur **`pytest` evals** chalao.

---

## Quick Interview Q&A
1. **Intrinsic vs Extrinsic hallucination?** Intrinsic = context ke khilaf bolna; Extrinsic = context ke bahar se fake info invent karna.
2. **LLM `"strawberry"` mein `'r'` count karne mein kyun fail hota hai?** Sub-word tokenization (`"straw"` + `"berry"`) ki wajah se individual letters nahi dikhte.
3. **Production mein math mistakes kaise rokte hain?** Tool Calling (Python/SQL/Calculator) se.
