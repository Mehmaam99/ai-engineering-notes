# Modules 1–3 Quick-Reference Glossary & Short Terms

A fast-revision cheat sheet of every key term from **Modules 1–3** with 1-line meanings and memory hooks.

| Term / Acronym | Short Meaning (English) | Easy Memory Hook (Roman Urdu) |
| :--- | :--- | :--- |
| **BPE** | Byte Pair Encoding — splits text into sub-word tokens. | Words ko chote numeric tukdon mein todna. |
| **TTFT** | Time to First Token — wait until the **1st output word** appears. | Send dabane ke baad pehla word dikhne ka wait. |
| **TPOT** | Time Per Output Token — speed of each next generated word. | Pehle word ke baad baaki words aane ki speed. |
| **Prefill** | Parallel GPU processing of all **input** tokens at once. | Poora sawaal ek sath parallel padhna (fast). |
| **Decode** | Sequential 1-by-1 generation of **output** tokens. | Jawab ek-ek word karke likhna (slow & 3x–5x costly). |
| **KV Cache** | Stores past attention keys/values so they aren't recomputed. | Pichle words ki calculation save rakhna. |
| **Causal Masking** | Hides future tokens (`-∞`) during training so GPT can't peek. | Agla word dekh kar cheating karne se rokna. |
| **SFT** | Supervised Fine-Tuning — `(Question → Answer)` training. | Model ko Q&A assistant banana. |
| **RLHF / DPO** | Alignment using human preference rankings (`A > B`). | Model ko polite, helpful aur safe banana. |
| **Quantization** | Compressing weights (`FP16 → 4-bit`) to cut VRAM by ~75%. | Heavy model ko compress karke laptop par fit karna. |
| **vLLM** | High-throughput GPU server (`PagedAttention` + batching). | 100+ concurrent users ke liye production bus. |
| **SSE** | Server-Sent Events — 1-way HTTP stream (`data: ...\n\n`). | ChatGPT ki tarah server → browser word streaming. |
| **Constrained Decoding** | Masks invalid tokens so output 100% matches Pydantic schema. | Ghalat JSON key/type aane hi na dena. |
| **`finish_reason`** | `"stop"` (complete) vs `"length"` (cut off at `max_tokens`). | Check karna ke jawab poora aaya ya beech mein kata. |
| **Intrinsic Hallucination** | Contradicts the source context you provided. | Diye gaye doc ke khilaf jhoot bolna. |
| **Extrinsic Hallucination** | Invents fake facts not in the context at all. | Bahar se fake citation/fact bana dena. |
| **Sycophancy** | Agreeing with a wrong user due to RLHF politeness. | User ki ghalat baat par "haan mein haan milana". |
| **Model Routing** | Classifier sends simple tasks to small LLM, hard to frontier. | 80% easy kaam saste model par bhej kar cost bachana. |
| **Model Cascading** | Try cheap model first; escalate to frontier only if needed. | Pehle sasta try karo, fail ho to mehenga model. |
| **Thundering Herd** | 100 failed calls retrying at the exact same second (`sleep(1)`). | Sab ka ek sath dobara takra kar phir `429` khana. |
| **Jitter** | Adding random ms to exponential backoff (`1s, 2s, 4s + rand`). | Retries ko alag-alag time par spread karna. |
| **Circuit Breaker** | Temporarily bypasses a dead primary provider for a cooldown. | Dead API ko 60s bypass karke seedha backup par bhejna. |
| **Delimiters** | XML tags (`<document>`) separating rules from untrusted data. | Instructions aur user data ke beech deewar banana. |
| **Indirect Injection** | Malicious prompt hidden inside an external PDF/email/webpage. | PDF/resume ke andar chhupa hua attack. |
| **CoT** | Chain-of-Thought — *"Think step by step"* scratchpad tokens. | Jawab se pehle rough work likhna. |
| **Self-Consistency** | Run CoT $N$ times and pick the majority-vote answer. | 3–5 runs mein se sabse zyada aane wala jawab lena. |
| **ReAct** | `Thought → Action (Tool) → Observation` agent loop. | Sochna → Tool chalana → Result dekh kar jawab dena. |
| **HITL** | Human-in-the-Loop — human approval before risky actions. | Refund/delete se pehle insaan se "Yes/No" poochhna. |
| **LLM-as-a-Judge** | Using a strong LLM + rubric to grade outputs in evals. | Quality check karne ke liye AI ko examiner banana. |
