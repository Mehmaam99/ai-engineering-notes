# Days 84–88 (Module 6): Guardrails, Security & PII Redaction (Easy Study Guide)

---

## 1. Input Guardrails vs Output Guardrails
Production mein user ka message seedha LLM ko nahi bhejte, aur na LLM ka jawab bina check kiye user ko dikhate hain:
1. **Input Guardrails (LLM Se Pehle):**
   - Prompt injection, jailbreak, gali-galoch, aur **off-topic queries** rokna (e.g., koi aapke free support bot se Python homework karwane lage!).
   - **Rule:** Pehle fast aur saste checks lagao (regex ya chota 8B/Llama-Guard model), main LLM par paise waste mat karo.
2. **Output Guardrails (LLM Ke Baad):**
   - Pydantic schema check, koi secret/internal URL leak to nahi hua, aur high-stakes answers par policy/disclaimer check.

---

## 2. PII Redaction & Masking (`Mask → LLM → Unmask`)
Healthcare (HIPAA) ya Banking apps mein user ka **Name, Phone, Email, CNIC/SSN, Credit Card** external LLM API par **nahi** jana chahiye!

**3-Step Solution (Microsoft Presidio / Regex):**
1. **Mask (API Se Pehle):** `"Call Ali at 0300-1234567"` → **`"Call <PERSON_1> at <PHONE_1>"`**. Mapping sirf aapke backend RAM mein rehti hai.
2. **LLM Safe Text Padhta Hai:** Model jawab deta hai: `"Callback scheduled for <PERSON_1> at <PHONE_1>."`
3. **Unmask (User Ko Dikhane Se Pehle):** Backend `<PERSON_1>` ko wapas `"Ali"` se replace karke user ko clean jawab dikha deta hai!

---

## 3. Guardrails Ko Fast Kaise Rakhein? (Parallel Execution!)
- **Sequential (Slow):** `Input Guardrail (300ms) → Main LLM (800ms)` = `1,100ms` wait!
- **Parallel (`asyncio.gather()` — Fast):**
  - **Input Guardrail** aur **Main LLM** dono ko **ek sath parallel** chalao!
  - Agar `300ms` mein Input Guardrail pakad le ke ye attack hai → Main LLM task turant **cancel** kar do!
  - Agar input clean nikle → Main LLM already aadha kaam kar chuka hoga (**zero extra latency**)!

---

## Quick Interview Q&A
1. **Customer ka PII (email/phone/CNIC) OpenAI/Groq par jaane se kaise rokte hain?** **Mask → LLM → Unmask** pattern (Presidio/regex) se.
2. **Guardrails se latency kaise bachate hain?** Fast/small guardrail model + **`asyncio.gather()`** se main LLM ke sath **parallel** chala kar!
3. **Input Guardrail par GPT-4o kyun nahi lagate?** 100% traffic par chalne se cost aur latency double ho jayegi — regex + small classifier fast aur sasta hai.
