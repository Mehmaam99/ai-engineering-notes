# Day 5 (Unit 1.5): Where LLMs Fail (Roman Urdu + Interview Prep)

---

## 1. Hallucinations (Model Confidently Jhoot Kyun Bolta Hai?)
- **Asal Wajah:** LLM ko sach bolne ke liye nahi, **plausible next token** predict karne ke liye train kiya gaya hai. RLHF ki wajah se model confident sound karna seekhta hai — isliye jab usay jawab nahi pata hota, wo `"I don't know"` kehne ke bajaye fluently bana deta hai.
- **2 Types (Interview Mein Zaroor Bolna):**
  1. **Intrinsic Hallucination:** Diye gaye **context ke khilaf** bolna (e.g., RAG doc mein `"7 days refund"` likha hai, model `"30 days"` bol de).
  2. **Extrinsic Hallucination:** Aisi baat **invent** kar dena jo context mein hai hi nahi (e.g., fake case law ya fake Python function).
- **Fix:** RAG + Citations, `"If not in context, say I don't know"`, `temperature=0`, aur RAGAS Faithfulness evals.

---

## 2. Knowledge Cutoffs (Purani Knowledge)
- Model ki training jis din khatam hui, uski knowledge wahin **freeze** ho gayi. Aaj ki news, live prices, ya aapki company ke private docs model ko nahi pata.
- **Fix:** Private docs ke liye **RAG**, aur live data ke liye **Tools / Web Search**.

---

## 3. Math, Counting & Symbolic Limits
- **Classic Example:** *"Strawberry mein kitne `r` hain?"* ya *"9.11 bada hai ya 9.9?"*
- **Kyun Fail Hota Hai?** Kyunke LLM letters nahi dekhta — wo **tokens** dekhta hai (`"straw"` + `"berry"` ek number hai). Isliye wo exact character count ya math nahi karta, balki pattern guess karta hai.
- **Fix:** Production mein kabhi bhi LLM se dimaag mein math/counting mat karwao — **Tool Calling (Python / SQL / Calculator)** do!

---

## 4. Sycophancy & Prompt Sensitivity
- **Sycophancy ("Haan Mein Haan Milana"):** Agar aap model se kaho *"Nahi, mujhe lagta hai 2+2=5 hota hai, dobara check karo"*, to RLHF ki politeness ki wajah se model sorry bol kar aapki ghalat baat maan sakta hai!
- **Prompt Sensitivity:** Prompt mein ek comma ya sentence order badalne se output change ho sakta hai.
- **Fix:** Neutral prompts likho, prompts ko Git mein version karo, aur har change par **automated evals (`pytest` / Promptfoo)** chalao.

---

## Interview Prep Q&A (Quick Revision)
1. **Intrinsic vs Extrinsic hallucination mein kya farq hai?**
   - Intrinsic diye gaye context ko contradict karta hai; Extrinsic aisi info invent karta hai jo context mein hai hi nahi.
2. **LLM `"strawberry"` mein `'r'` count karne mein kyun fail hota hai?**
   - Sub-word tokenization (`"straw"` + `"berry"`) ki wajah se model individual letters nahi, numeric token IDs dekhta hai.
3. **Production mein LLM ki math mistakes kaise rokte hain?**
   - Exact calculations **Tool Calling** (Python/SQL/Calculator) par offload karke.
