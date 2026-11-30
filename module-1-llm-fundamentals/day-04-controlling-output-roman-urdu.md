# Day 4 (Unit 1.4): Controlling Output (Roman Urdu + Interview Prep)

---

## 1. Sampling Parameters (`Temperature`, `Top-P`, `Seed`)
- **Temperature (`0.0`–`2.0`):** Logits ko scale karta hai (`0.0` = factual/deterministic; `0.7+` = creative).
- **Top-P:** Top probability tokens ko `P` (e.g. `0.90`) tak filter karta hai.
- **Rule:** Dono ek sath tune mat karo — production RAG/JSON ke liye `temperature=0, top_p=1`.
- **`seed`:** Debugging/evals ke liye output ko reproducible rakhne mein madad karta hai.

---

## 2. Length & Stop Controls (`max_tokens`, `stop`, `finish_reason`)
- **`max_tokens`:** Output ki hard limit set karta hai (cost & latency control).
  - **Trap:** Agar `max_tokens` kam ho to JSON beech mein toot sakta hai (`{"name": "Ali`).
- **`stop` Sequences:** Custom words/symbols (e.g. `</answer>`) jin par model turant ruk jaye.
- **`finish_reason` (Production Mein Zaroor Check Karein!):**
  - `"stop"` → Normal complete hua.
  - `"length"` → `max_tokens` par cut ho gaya (**truncated — JSON crash ho sakta hai!**).
  - `"content_filter"` → Safety filter ne block kiya.
  - `"tool_calls"` → Model tool call karna chahta hai.

---

## 3. Structured Outputs: Prompting vs JSON Mode vs Strict Schema (Pydantic)
1. **Sirf Prompting (`"Give me JSON"`):** Aksar ```` ```json ```` markdown ya *"Here is your JSON:"* add kar deta hai → `json.loads()` crash!
2. **JSON Mode:** Valid JSON syntax guarantee karta hai, **lekin exact keys aur data types guarantee nahi karta** (e.g. `age: "twenty"` de sakta hai).
3. **Strict Structured Outputs (`json_schema` / Pydantic v2):**
   - **Constrained Decoding:** Har token step par engine un saare tokens ko **block** kar deta hai jo aapke schema ko todenge — yani **100% exact keys, types, aur enums** aate hain!
   - **Limitation:** Schema valid hone ka matlab ye nahi ke facts sahi hain (hallucination phir bhi ho sakti hai), aur `finish_reason == "length"` par JSON cut sakta hai.

---

## 4. System vs User Role Separation
- **`system`:** Rules, persona, aur output format (high priority).
- **`user`:** Untrusted user input / data. Dono alag rakhne se prompt injection ka risk kam hota hai.

---

## Interview Prep Q&A (Quick Revision)
1. **JSON Mode aur Strict Structured Outputs mein kya farq hai?**
   - JSON Mode sirf valid JSON syntax deta hai; Strict Structured Outputs **Constrained Decoding** se exact keys, types, aur required fields guarantee karta hai.
2. **Strict Schema ke baad bhi JSON parsing kab fail ho sakti hai?**
   - Jab `finish_reason == "length"` ho (output `max_tokens` par beech mein cut jaye) ya `content_filter` trigger ho.
3. **Production mein `finish_reason` check karna kyun zaroori hai?**
   - Taake silent truncation (`"length"`) ya safety refusal (`"content_filter"`) pakda ja sake instead of crashing downstream code.
