# Days 20–21 (Unit 3.2): Prompting Patterns

## 1. Zero-Shot vs Few-Shot Prompting
- **Zero-Shot:** Give instructions with **zero examples** (e.g., `"Classify this ticket as Billing, Bug, or Feature."`).
  - *Best for:* Simple, unambiguous tasks on strong models.
- **Few-Shot:** Include **2–5 `(Input → Ideal Output)` examples** inside the prompt before the real input.
  - *Why It Works:* Shows the model your exact tone, edge-case rules, and formatting—far more reliable than long paragraphs of rules.
  - *Tip:* Always include **diverse/edge-case examples** (not 5 identical easy ones), and beware of label bias (don't make all examples the same class).

```text
Classify the support ticket:
Ticket: "I was charged twice this month." -> Category: Billing
Ticket: "App crashes when I upload a PDF." -> Category: Bug
Ticket: "Can you add dark mode?" -> Category:
```

---

## 2. Chain-of-Thought (CoT) Prompting
- **What It Is:** Asking the model to show its intermediate reasoning steps (*"Think step by step before giving the final answer"* or using `<thinking>` tags) instead of jumping straight to the answer.
- **Why It Works (Technical Reason!):**
  - Remember: an LLM spends the exact same compute per token. If it tries to answer a multi-step problem in 1 token, it has to guess!
  - Generating step-by-step **intermediate tokens** gives the model "working memory" in the context window—dramatically boosting accuracy on logic, math, and multi-condition rules.
- **When NOT to Use CoT:** Simple classification, extraction, or latency-sensitive voice chat (extra thinking tokens increase TTFT/cost). Note also that reasoning models (`o3`, `DeepSeek-R1`) already have CoT built in.

---

## 3. Self-Consistency (Majority Voting)
- **What It Is:** Run the exact same CoT prompt **3 to 5 times** at `temperature = 0.7` (to explore different reasoning paths) and pick the **majority-vote final answer**.
- **Trade-off:** Boosts accuracy on high-stakes reasoning tasks, **but multiplies API cost by 3x–5x** (so only use it for critical offline/high-value tasks, not normal chat).

---

## 4. ReAct Pattern (`Thought → Action → Observation`)
- **ReAct = Reasoning + Acting:** Combines Chain-of-Thought with Tool Calling in a loop:
  1. **Thought:** *"I need to check order ORD-123's delivery date first."*
  2. **Action:** Call `get_order("ORD-123")`.
  3. **Observation:** Tool returns `{"status": "delivered", "days_ago": 10}`.
  4. **Thought:** *"10 days is past the 7-day refund policy. I can answer now."*
  5. **Final Answer:** *"Sorry, ORD-123 was delivered 10 days ago and is outside the 7-day window."*
- This exact loop is the foundation of modern **AI Agents**.

---

## Key Interview Q&As
1. **Why does Chain-of-Thought (CoT) improve accuracy on complex tasks?**
   - Because LLMs are autoregressive—each generated reasoning token becomes part of the context for the next token, giving the model explicit intermediate "scratchpad" compute instead of forcing a 1-step guess.
2. **When should you prefer Few-Shot prompting over Zero-Shot?**
   - When the task has strict formatting conventions, domain-specific edge cases, or subtle classification boundaries that are easier to show via 3–5 examples than to describe in prose.
3. **What is the cost/latency trade-off of Self-Consistency?**
   - It improves reliability via majority voting across $N$ runs, but multiplies token cost by $N\times$ (and increases latency unless run concurrently with `asyncio.gather()`).
