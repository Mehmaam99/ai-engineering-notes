# Days 64–70 (Module 5): LangGraph & Stateful Orchestration

## 1. Why LangGraph? (DAGs vs Cyclic State Machines)
- **Standard LangChain Chains (LCEL — DAGs):** Move strictly forward (`Step A → Step B → Step C`). They cannot loop backward when a tool fails or a critic asks for a retry.
- **LangGraph (Cyclic State Machine):** Models your agent as a **Graph** that supports **cycles/loops** (e.g., `Agent → Tool → Agent → Tool → END`), branching, and durable state.

---

## 2. The 3 Core Building Blocks (`State`, `Nodes`, `Edges`)
1. **`State` (`TypedDict` / Pydantic):**
   - The shared memory object passed through every step of the graph.
   - Use **Reducers** like `Annotated[list[AnyMessage], add_messages]` so new messages are **appended** to history instead of overwriting old ones!
2. **`Nodes`:**
   - Plain Python functions (sync or `async def`) that read `state`, call an LLM or tool, and return a **partial dictionary update** (e.g., `{"messages": [response]}`).
3. **`Edges` & `Conditional Edges`:**
   - **Normal Edge (`add_edge("tools", "agent")`):** Always goes from A to B.
   - **Conditional Edge (`add_conditional_edges("agent", route_fn)`):** A Python routing function inspects `state` (e.g., *"Does `last_message` have `tool_calls`?"*) and dynamically routes to `"tools"` or `END`.

```python
from typing import Annotated, TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.graph.message import add_messages

class AgentState(TypedDict):
    messages: Annotated[list, add_messages]

def route_after_agent(state: AgentState):
    last = state["messages"][-1]
    return "tools" if last.tool_calls else END

graph = StateGraph(AgentState)
graph.add_node("agent", call_model)
graph.add_node("tools", run_tools)
graph.add_edge(START, "agent")
graph.add_conditional_edges("agent", route_after_agent, {"tools": "tools", END: END})
graph.add_edge("tools", "agent")  # Cycle back to agent!
```

---

## 3. Checkpointing & Persistence (`thread_id` + `PostgresSaver`)
- **What Is a Checkpointer?** After **every single node** finishes, LangGraph automatically saves a snapshot of `State` (e.g., in PostgreSQL via `PostgresSaver`), keyed by `thread_id`.
- **3 Production Superpowers:**
  1. **Multi-Turn Conversation:** Pass `config={"configurable": {"thread_id": "user-123"}}`—LangGraph automatically loads past state.
  2. **Fault Tolerance (Crash Recovery):** If step 4 crashes on a network error, you resume from step 3's checkpoint instead of re-running steps 1–3!
  3. **Human-in-the-Loop (`interrupt`):** Pause the graph before a risky tool call, wait hours for human approval, and resume seamlessly from the saved checkpoint.

---

## Key Interview Q&As
1. **Why do we need LangGraph instead of plain LangChain LCEL chains?**
   - LCEL chains are Directed Acyclic Graphs (forward-only), whereas real agents require **cycles/loops** (tool → LLM → retry), **explicit shared state**, and **checkpointing** for crash recovery and Human-in-the-Loop pauses.
2. **What is the role of `add_messages` reducer in LangGraph `State`?**
   - Without a reducer, returning `{"messages": [new_msg]}` would overwrite the list; `add_messages` appends new messages (and updates by ID) to preserve full conversation state.
3. **How does `PostgresSaver` enable fault tolerance and HITL?**
   - It snapshots `State` at every node under a `thread_id`, allowing the graph to pause indefinitely for human approval or resume from the last successful node after a crash.
