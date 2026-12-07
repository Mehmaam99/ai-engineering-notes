# Days 84–88 (Module 6): Guardrails, Security & PII Redaction

## 1. Input Guardrails vs Output Guardrails
In production, you never send raw user input straight to an LLM or return raw LLM output straight to the user:

1. **Input Guardrails (Before LLM):**
   - Block prompt injections, jailbreaks, profanity/toxicity, and **off-topic queries** (e.g., someone trying to use your company's paid customer-support bot as a free coding tutor).
   - Run **fast, cheap** checks first (regex, keyword/topic classifier, or a tiny 8B/Llama-Guard model) before spending tokens on your main LLM.
2. **Output Guardrails (After LLM, Before User):**
   - Verify Pydantic schema, block leaked internal URLs/secrets, check for competitor mentions or medical/legal disclaimers, and validate **Faithfulness** on high-stakes answers.

---

## 2. PII Redaction & Masking (`Presidio` / Regex)
For healthcare (HIPAA), banking, or GDPR apps, **Personally Identifiable Information (PII)**—names, emails, phone numbers, SSNs/CNICs, credit cards—must **never** reach external LLM APIs:

**The Mask → LLM → Unmask Pattern:**
1. **Mask (Before API Call):** Scan text with regex + **Microsoft Presidio** (NER) and replace PII with placeholders:
   - `"Call Ali at 0300-1234567"` → `"Call <PERSON_1> at <PHONE_1>"`
   - Store mapping `{ "<PERSON_1>": "Ali", "<PHONE_1>": "0300-1234567" }` in backend memory for this request.
2. **LLM Processes Safe Text:** Model generates `"I have scheduled a callback for <PERSON_1> at <PHONE_1>."`
3. **Unmask (Before Returning to User):** Backend swaps placeholders back to real values!

---

## 3. Latency Trade-Off: Sequential vs Parallel Guardrails
- **Sequential (Slow):** `Input Guardrail (300ms) → Main LLM (800ms) → Output Guardrail (300ms) = 1,400ms`!
- **Parallel (`asyncio.gather()` — Fast):**
  - Run **Input Guardrail** and **Main LLM** **at the exact same time**!
  - If the Input Guardrail flags an attack in `300ms`, **cancel** the Main LLM task immediately and return `"I can't help with that."`
  - If Input Guardrail passes, the Main LLM is already almost done—zero extra input-guardrail latency!

---

## Key Interview Q&As
1. **How do you prevent sensitive customer PII from leaking to OpenAI/Groq APIs?**
   - Use a **Mask → LLM → Unmask** pipeline (regex + Microsoft Presidio) to replace names, emails, phones, and IDs with placeholders like `<PERSON_1>` before the API call, then restore them on the backend.
2. **How do you run Input Guardrails without adding 300–500ms of extra latency to every request?**
   - Run lightweight Input Guardrails **in parallel** with the main LLM call using `asyncio.gather()` (or `asyncio.TaskGroup`), cancelling the main LLM stream immediately if the guardrail trips.
3. **Why use a small classifier or regex for Input Guardrails instead of GPT-4o?**
   - Guardrails run on 100% of traffic—using a frontier model doubles cost and latency, whereas regex + a small fast classifier/Llama-Guard runs in ~20–100ms at a fraction of the cost.
