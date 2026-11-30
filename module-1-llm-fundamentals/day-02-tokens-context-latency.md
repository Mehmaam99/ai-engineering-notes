# Day 2 (Unit 1.2): Tokens, Context and Latency

## 1. Tokens, Not Words
- Models do not read characters or words directly—they read numeric **tokens** via sub-word tokenizers (like BPE).
- **Rule of Thumb:** `1 token ≈ 4 characters` or `0.75 English words` (`100 tokens ≈ 75 words`).
- **Model Differences:** Different models use different tokenizers and vocabulary sizes, so the **exact same sentence** can split into a different number of tokens across GPT, Claude, and Llama.

---

## 2. Why Some Text Costs More
- **Plain English** is the most token-efficient because tokenizers are trained heavily on English text (common words = 1 token).
- **Hindi, Urdu, Roman Urdu, and mixed languages** split into smaller, unfamiliar sub-words or UTF-8 byte tokens—often costing **2x to 4x more tokens** for the exact same meaning.
- **Code, JSON, and Numbers:** Brackets (`{`, `}`), quotes (`"`), indentation, and arbitrary multi-digit numbers split into extra tokens, increasing both **cost** and **latency**.

---

## 3. Input vs Output Tokens (Why Output Costs More)
You pay for **both** Input (your prompt) and Output (the model's reply)—and **output tokens are typically 3x to 5x more expensive** than input tokens.

- **Why?**
  1. **Prefill (Input):** All input tokens are processed **in parallel** in a single forward pass (compute-bound, very fast on GPUs).
  2. **Decode (Output):** Output tokens are generated **one token at a time** (autoregressive, memory-bandwidth bound). Every new token requires loading the model weights and reading the growing **KV Cache**, keeping the GPU occupied much longer.

---

## 4. Latency You Can Feel (TTFT vs TPOT)
- **TTFT (Time to First Token):** Time from hitting Send until the first token appears (driven by **Prefill** time + network/queue).
- **TPOT (Time Per Output Token) / Generation Speed:** How fast each subsequent token appears (driven by **Decode** speed).
- **Key Engineering Rule:** **Long answers take much longer than long questions.**
  - A 5,000-token prompt with a 50-token answer finishes fast (parallel prefill).
  - A 50-token prompt asking for a 2,000-token essay feels much slower (2,000 sequential decode steps).
- **Streaming:** Does not reduce total generation time, but slashes **TTFT** so the app feels instant.

---

## 5. What Fills the Context Window
The context window is a **single shared budget** for everything in one API call:
1. System instructions / prompt
2. Conversation history
3. Retrieved RAG documents
4. Few-shot examples
5. Tool definitions & tool results
6. **The model's own generated output**

If Input + Output exceeds the context limit, the API either errors out or silently truncates early context.

---

## 6. Context Is Not Knowledge or Memory
- **Context Window = Temporary Scratchpad (RAM):** Once the API call ends, the model forgets everything. Every new turn must re-send relevant history.
- **Training Weights = Fixed Knowledge (ROM):** Frozen at the model's training cutoff; cannot learn new private docs just from prompts.
- **Long-Term Memory = What You Build:** Persisting user facts, chat history, or company knowledge requires external storage (**PostgreSQL**, **`pgvector` / Vector DBs**, **RAG**).

---

## 7. Bigger Windows Aren't Better Windows
Even with 128k–1M+ context models, dumping everything into the prompt fails in production because:
1. **Higher Cost:** You pay per input token on *every single turn*.
2. **Higher Latency:** Longer prefill increases TTFT, and attention scales quadratically ($O(N^2)$).
3. **Lost in the Middle:** LLMs pay strong attention to the **start** and **end** of the prompt, often missing critical facts buried in the middle.

---

## Key Interview Q&As
1. **Why are output tokens priced 3x–5x higher than input tokens?**
   - Input tokens are processed in parallel during Prefill; output tokens are generated sequentially one-by-one during Decode, which is memory-bandwidth bound and holds GPU memory longer.
2. **Which is slower: a 4,000-token question with a 20-token answer, or a 20-token question with a 4,000-token answer?**
   - The 4,000-token answer is much slower because Decode runs 4,000 sequential steps, whereas Prefill processes 4,000 input tokens in parallel.
3. **If a model has a 1M token context window, do we still need RAG?**
   - Yes—for cost efficiency, low TTFT latency, avoiding *Lost in the Middle*, and enforcing access control/freshness over millions of documents.
