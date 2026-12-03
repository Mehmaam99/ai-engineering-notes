# Day 4 (Unit 1.4): Controlling Output (Easy Study Guide)

---

## 1. Sampling Parameters (Next Word Kaise Pick Hota Hai?)
Socho prompt hai `"The sky is ___"`. Model har word ke raw scores (**Logits**) nikalta hai (`"blue": 5.0`, `"clear": 3.0`, `"green": 1.0`).
- **`temperature` (`0.0` se `2.0`):**
  - `temperature=0.0`: Safe & factual — hamesha #1 word pick karta hai (**RAG, SQL, JSON** ke liye best).
  - `temperature=0.7+`: Creative — #2 aur #3 words ko bhi chance deta hai (**stories, brainstorming**).
- **`top_p` (`0.0` se `1.0`):** Neeche ke weak words ko cut kar deta hai. Agar `top_p=0.90` ho aur `"blue" (84%) + "clear" (11%) = 95%`, to `"green" (5%)` delete ho jayega!
  - **Rule:** Ek waqt par **ya** `temperature` tune karo **ya** `top_p` — production RAG/JSON ke liye **`temperature=0, top_p=1`**.
- **`seed` (`seed=42`):** Jab `temperature > 0` ho, to `seed` random generator ko lock karta hai taake bugs reproduce aur A/B tests fair ho sakein.

---

## 2. Length & Stop Controls (`max_tokens`, `stop`, `finish_reason`)
- **`max_tokens`:** Output ki hard limit (cost/latency control). Agar JSON 120 tokens ka ho aur `max_tokens=100` ho, to JSON beech mein cut jayega (`{"name": "Ali`) aur code crash hoga!
- **`stop` Sequences:** Custom string (e.g., `</answer>`) jis par model turant ruk jaye.
- **`finish_reason` (Production Mein Zaroor Check Karein!):**
  - `"stop"` → Poora jawab aa gaya ✅
  - `"length"` → `max_tokens` par cut gaya ⚠️ (Parse mat karo!)
  - `"content_filter"` → Safety filter ne block kiya.

---

## 3. Structured Outputs: Prompting vs JSON Mode vs Strict Schema (Pydantic)
1. **Sirf Prompting (`"Give JSON"`):** Aksar ```` ```json ```` ya extra text daal kar `json.loads()` tod deta hai.
2. **JSON Mode:** Valid JSON syntax deta hai, **lekin exact keys aur types guarantee nahi karta** (e.g., `age: "twenty"` de sakta hai).
3. **Strict Schema / Pydantic (`Constrained Decoding`):** Har token step par invalid tokens ko **block** kar deta hai → **100% exact keys aur data types!** *(Bas yaad rakhein: structure valid hone ka matlab ye nahi ke facts sach hain — hallucination phir bhi check karni hai).*

---

## 4. `system` vs `user` Roles
- **`system` = Boss ki Rulebook (High Priority):** Rules, persona, format.
- **`user` = Customer ka Input (Untrusted):** Dono alag rakhne se prompt injection ka risk kam hota hai.

---

## Quick Interview Q&A
1. **JSON Mode aur Strict Schema (Pydantic) mein kya farq hai?** JSON Mode sirf syntax deta hai; Pydantic **Constrained Decoding** se exact keys aur data types guarantee karta hai.
2. **Pydantic use karne ke baad bhi JSON kab fail ho sakta hai?** Jab `finish_reason == "length"` par output cut jaye.
3. **`seed` ka kya kaam hai?** `temperature > 0` par outputs ko reproducible banana (debugging/evals ke liye).
