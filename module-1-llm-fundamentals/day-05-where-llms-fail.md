# Day 5 (Unit 1.5): Where LLMs Fail

## 1. Hallucinations (Why LLMs Confidently Make Things Up)
- **Root Cause:** LLMs are trained to predict the **most plausible next token**, not to verify factual truth. During RLHF, models are rewarded for sounding helpful and confident—so when uncertain, they often guess fluently instead of saying `"I don't know"`.
- **Two Types (Interview Distinction):**
  - **Intrinsic Hallucination:** The model contradicts the **source/context** you gave it (e.g., RAG doc says `"Refund within 7 days"`, model replies `"30 days"`).
  - **Extrinsic Hallucination:** The model invents facts **not present** in the context and impossible to verify from it (e.g., fake legal citations, non-existent Python library methods).
- **Production Fixes:** Ground with **RAG + Citations**, instruct `"If not in the context, say I don't know"`, use `temperature=0`, and measure with **RAGAS Faithfulness**.

---

## 2. Knowledge Cutoffs & Stale Facts
- Model weights are frozen on the date training ended. An LLM does not know today's stock prices, yesterday's news, or your company's internal policy updates.
- **Production Fixes:** **RAG** (for private/domain docs) and **Tool Calling / Web Search** (for live real-time data).

---

## 3. Math, Counting & Symbolic Reasoning Limits
- **Why LLMs Fail at Simple Math & Counting (e.g., `"How many 'r's in strawberry?"` or `9.11 > 9.9`):**
  - LLMs do **not** see individual letters or perform exact arithmetic—they see **token IDs** (`"straw"` + `"berry"`, or `"9"`, `"."`, `"11"`).
  - Without a calculator or Python interpreter, the model is *guessing* math patterns from training text.
- **Production Fix:** Never let an LLM do financial math, date arithmetic, or exact counting in its head—give it **Tool Calling** (Python/Calculator/SQL) to compute exact results.

---

## 4. Sycophancy & Prompt Sensitivity
- **Sycophancy (Agreeing With the User Even When Wrong):**
  - Because of RLHF preference tuning, if you ask *"Are you sure? I think 2+2=5"*, an LLM may apologize and agree with your wrong premise!
  - **Fix:** Use neutral, non-leading prompts and system instructions that prioritize factual accuracy over pleasing the user.
- **Prompt Sensitivity:**
  - Small changes in wording, punctuation, or few-shot example order can flip an LLM's answer.
  - **Fix:** Version prompts like code and run systematic **evals (`pytest` / Promptfoo)** before deploying prompt edits.

---

## Key Interview Q&As
1. **What is the difference between Intrinsic and Extrinsic hallucination?**
   - Intrinsic contradicts the provided source context; Extrinsic adds unverifiable information not found in the source context.
2. **Why do LLMs fail at counting letters in a word (like `'r'` in `'strawberry'`)?**
   - Because sub-word tokenization merges letters into multi-character token IDs (`"straw"`, `"berry"`), so the model does not directly see individual characters.
3. **How do you prevent an LLM from making math mistakes in production?**
   - Offload calculations to deterministic **Tools** (Python execution, SQL queries, or a calculator API) via Tool Calling rather than relying on next-token prediction.
