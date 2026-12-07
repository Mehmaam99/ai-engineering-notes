# Days 57–63 (Module 5): Agentic Loops, Planning & Workflows vs Agents

## 1. Workflows vs Autonomous Agents (Top Senior Interview Question)
- **Workflow (Deterministic Code Orchestration):**
  - Predefined steps written in code (`Step 1: Transcribe → Step 2: Summarize → Step 3: Save to DB`).
  - The LLM is called *inside* fixed steps, not to decide the control flow.
  - **Pros:** Predictable, fast, easy to debug, low cost.
- **Autonomous Agent (Dynamic LLM Control Flow):**
  - The LLM itself decides which tools to call, in what order, whether to retry, and when the goal is complete.
  - **Pros:** Handles open-ended, unpredictable tasks where you cannot hardcode every branch.
  - **Cons:** Higher latency, higher token cost, and non-deterministic failure modes.
- **Golden Engineering Rule:** **Never build an autonomous agent when a deterministic workflow can solve the problem.** Use agents only when dynamic tool selection or multi-step reasoning is genuinely required.

---

## 2. Three Core Agentic Patterns
1. **ReAct (`Thought → Action → Observation`):**
   - Thinks one step at a time, calls a tool, observes the output, and decides the next step.
   - *Best for:* Dynamic tasks where step 2 depends heavily on what step 1 returned.
2. **Plan-and-Execute:**
   - First, a **Planner LLM** creates a full multi-step checklist (`[1. Fetch sales, 2. Compute growth, 3. Email report]`). Then an **Executor** runs the steps (often with a smaller/cheaper model), re-planning only if a step fails.
   - *Best for:* Complex multi-step tasks—cuts LLM planning calls and cost compared to pure ReAct.
3. **Reflection (`Generate → Critique → Refine`):**
   - One pass drafts an answer/code, a second **Critic** pass checks for bugs/policy violations, and the agent refines the output before returning it to the user.
   - *Best for:* Code generation, SQL writing, and high-stakes reports (not real-time chat due to extra latency).

---

## 3. Agent Failure Modes & Guardrails
- **Infinite Loops:** Model repeats the same failing tool call → enforce **`MAX_STEPS`** (e.g., 5–10) and detect repeated identical tool calls.
- **Cost & Latency Explosion:** Each agent step re-sends growing history → set **token/cost budgets** per run and trim verbose tool outputs.
- **Runaway / Unsafe Actions:** Enforce **Least-Privilege Tools** + **HITL approval** before destructive/external writes.

---

## Key Interview Q&As
1. **When should you use a Workflow instead of an Autonomous Agent?**
   - Whenever the steps are known and repeatable (e.g., `Audio → Whisper → Extract JSON → Save`). Workflows are cheaper, faster, and far more reliable in production than open-ended agents.
2. **Compare ReAct vs Plan-and-Execute.**
   - **ReAct** reasons step-by-step (adaptive, but more LLM round-trips). **Plan-and-Execute** drafts the full plan upfront and executes steps with cheaper models, reducing cost and latency on structured multi-step tasks.
3. **What is the Reflection pattern and its main trade-off?**
   - The agent critiques and refines its own draft before replying—improving quality on coding/writing, at the cost of extra LLM calls and higher latency.
