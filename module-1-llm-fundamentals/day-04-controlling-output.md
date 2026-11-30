# Day 4 (Unit 1.4): Controlling Output

## 1. Sampling Parameters (`Temperature`, `Top-P`, `Seed`, Penalties)
- **Logits → Temperature → Softmax → Top-P:**
  - **Temperature (`0.0`–`2.0`):** Scales logits before Softmax (`logit / T`). `0.0` = deterministic/greedy (best for RAG, SQL, JSON). `0.7+` = creative.
  - **Top-P (Nucleus Sampling):** Keeps only the smallest set of top tokens whose cumulative probability is `<= P` (e.g., `0.90`).
  - **Rule:** Tune **either** Temperature or Top-P, not both. For production extraction/RAG: `temperature=0, top_p=1`.
- **`seed` Parameter:** Helps make sampling more reproducible across runs (useful for debugging/evals), though minor GPU floating-point non-determinism can still occur.
- **`presence_penalty` & `frequency_penalty`:** Discourage repeating the same words/topics (useful in creative writing, avoid in strict JSON/code).

---

## 2. Length & Stop Controls (`max_tokens`, `stop`, `finish_reason`)
- **`max_tokens`:** Hard cap on the **output** length (protects latency and cost).
  - **Trap:** Setting `max_tokens` too low can cut off JSON mid-bracket (`{"name": "Ali`), causing `json.loads()` to crash!
- **`stop` Sequences:** Custom strings (e.g., `["\nUser:", "</answer>"]`) that force the model to stop generating immediately when matched.
- **`finish_reason` (Always Check This in Production!):**
  - `"stop"` → Model finished naturally (or hit a stop sequence). **Good.**
  - `"length"` → Hit `max_tokens` and got **truncated**. **Danger for JSON/code!**
  - `"content_filter"` → Blocked by safety filter.
  - `"tool_calls"` → Model wants to invoke a function/tool.

---

## 3. Structured Outputs: Prompting vs JSON Mode vs Strict Schema (Pydantic v2)
1. **Prompting Only (`"Reply in JSON"`):** Unreliable—LLMs often wrap JSON in markdown fences (```` ```json ... ``` ````) or add conversational text (`"Here is your JSON:"`), breaking `json.loads()`.
2. **JSON Mode (`response_format={"type": "json_object"}`):** Guarantees valid JSON syntax, **but does NOT guarantee your exact keys or types** (e.g., it might return `{"user_name": "Ali"}` instead of `{"name": "Ali"}`, or `"age": "twenty"` instead of an integer).
3. **Strict Structured Outputs (`json_schema` / Pydantic v2):**
   - **How It Works (Constrained Decoding):** At each token step, the inference engine **masks out** any vocabulary token that would violate your JSON Schema—making it mathematically impossible to output invalid keys, wrong types, or extra prose.
   - **Limitation:** Does not guarantee *factual truth* (the model can still hallucinate values that fit the schema!), and if `finish_reason == "length"`, the JSON will still be cut off.

---

## 4. System Prompts & Role Separation
- **`system` role:** Defines persona, rules, tone, and output format (higher priority).
- **`user` role:** Contains the untrusted user input or task data.
- **Why Separate Them?** Keeps instructions clean and helps defend against prompt injection when user text contains conflicting commands.

---

## Key Interview Q&As
1. **What is the difference between JSON Mode and Strict Structured Outputs?**
   - JSON Mode guarantees valid JSON syntax only; Strict Structured Outputs enforce your exact **schema** (keys, types, enums, required fields) via constrained decoding.
2. **If you use Strict Structured Outputs with Pydantic, can your backend still fail to parse JSON?**
   - Yes—if the response hits `max_tokens` (`finish_reason == "length"`), the output is truncated mid-JSON, or if the safety filter triggers (`content_filter`). Always check `finish_reason` before parsing!
3. **Why shouldn't you rely on `temperature=0` alone for deterministic production extraction?**
   - Even at `temperature=0`, small floating-point differences or prompt variations can alter formatting; combining `temperature=0` with **Strict JSON Schema** guarantees structural reliability.
