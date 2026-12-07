# Days 71–76 (Module 5): Agent Memory & Human-in-the-Loop (HITL)

## 1. Short-Term vs Long-Term Memory
- **Short-Term Memory (Thread-Scoped):**
  - Lives inside a single conversation (`thread_id`) via LangGraph's `PostgresSaver` checkpointer.
  - Remembers messages and tool results *within* Chat #1—but when the user opens Chat #2 (`new thread_id`), short-term memory starts empty.
- **Long-Term Memory (Cross-Thread / User-Scoped):**
  - Stored in PostgreSQL / `pgvector` keyed by `user_id` (or `org_id`), **across all chats**.
  - Example: In Chat #1, the user says *"I only use FastAPI and PostgreSQL."* Two weeks later in Chat #15, the agent automatically retrieves that preference without asking again!

---

## 2. Three Types of Long-Term Agent Memory
1. **Semantic Memory (Facts & Preferences):**
   - Structured facts about the user or domain (`{"user_id": "u1", "preferred_language": "Python", "timezone": "PKT"}`).
2. **Episodic Memory (Past Experiences / Examples):**
   - Remembering *what worked or failed* in past runs (e.g., *"Last time we queried the billing table, `status = 'paid'` was required"*). Retrieved via vector similarity as dynamic few-shot examples.
3. **Procedural Memory (Rules & System Instructions):**
   - Updating the agent's own rules/prompts over time based on user corrections (e.g., *"Always return SQL keywords in uppercase"*).

---

## 3. Human-in-the-Loop (HITL — `interrupt()` & Approval Gates)
Autonomous agents should **never** execute irreversible or high-stakes actions (`issue_refund($500)`, `send_email()`, `delete_user()`) without human verification.

**How `interrupt()` Works in LangGraph:**
1. The agent prepares the tool call: `issue_refund(order_id="ORD-123", amount=500)`.
2. Before executing the tool, the node calls `decision = interrupt({"action": "issue_refund", "amount": 500})`.
3. LangGraph **pauses** execution, saves the exact state to PostgreSQL (`PostgresSaver`), and returns the pending action to the React/FastAPI UI.
4. The UI shows **Approve / Edit / Reject** buttons.
5. Hours later, when a human clicks **Approve** (or edits `amount=250`), FastAPI calls `graph.invoke(Command(resume={"approved": True}), config={"configurable": {"thread_id": ...}})`, and the agent resumes from that exact line!

---

## Key Interview Q&As
1. **What is the difference between Short-Term and Long-Term Agent Memory?**
   - Short-Term memory is scoped to one `thread_id` (current conversation via checkpointer); Long-Term memory is scoped to `user_id` across all threads in PostgreSQL/`pgvector`.
2. **Explain Semantic, Episodic, and Procedural memory in AI Agents.**
   - **Semantic** = facts/preferences; **Episodic** = past run experiences/examples; **Procedural** = rules/instructions refined over time.
3. **How does LangGraph implement Human-in-the-Loop without blocking server threads?**
   - Via `interrupt()` + a persistent checkpointer (`PostgresSaver`): the graph snapshots state to Postgres and exits the HTTP request cleanly, then resumes later via `Command(resume=...)` when the user submits approval.
