# Days 11–12 (Unit 2.4): Structured Outputs & Tool Calling

## 1. LangChain `.with_structured_output(PydanticModel)`
Instead of writing fragile `json.loads()` and manual `try/except` parsing, LangChain binds your Pydantic v2 schema directly to the model:

```python
from pydantic import BaseModel, Field
from langchain_groq import ChatGroq

class ActionItem(BaseModel):
    task: str = Field(description="Clear description of the action item")
    owner: str = Field(description="Person responsible")
    priority: str = Field(description="high, medium, or low")

llm = ChatGroq(model="llama-3.3-70b-versatile", temperature=0)
structured_llm = llm.with_structured_output(ActionItem)

result: ActionItem = structured_llm.invoke("Ali needs to deploy the API today, urgent!")
print(result.owner, result.priority)  # Validated Pydantic object!
```

- **Why It Matters:** Your backend receives a validated Python object (`ActionItem`) instead of a raw string.
- **Note:** Always wrap with error handling for rare edge cases (e.g., `finish_reason == "length"` or provider refusal).

---

## 2. What Is Tool / Function Calling? (The #1 Misconception)
- **Misconception:** *"The LLM calls my database or weather API directly."*
- **Reality:** **LLMs NEVER execute code or call external APIs.** An LLM only outputs text/JSON!
- When you bind tools (`llm.bind_tools([...])`), the LLM simply returns a structured **request** saying:
  > *"Please run function `get_order_status` with argument `order_id="ORD-123"` and tell me the result."*
- **Your Python backend** executes `get_order_status("ORD-123")`, catches any errors, and sends the result back to the LLM as a `ToolMessage`.

---

## 3. Defining Tools Cleanly (`@tool` + Docstrings + Type Hints)
The LLM only sees your tool's **name**, **docstring**, and **argument types/descriptions**—it never reads the Python code inside the function!

```python
from langchain_core.tools import tool

@tool
def get_order_status(order_id: str) -> str:
    """Look up the shipping status of a customer order by its order ID (e.g., ORD-123)."""
    # Your DB / API call runs here on your backend
    return f"Order {order_id} is out for delivery."
```

- **Why Docstrings Are Critical:** A vague docstring (`"""Gets order."""`) causes the LLM to pick the wrong tool or pass bad arguments. Clear docstrings = reliable tool calling.

---

## 4. The 4-Step Tool Execution Flow
1. **User Prompt + Tool Schemas:** Backend sends `[HumanMessage("Where is order ORD-123?")]` along with tool definitions (`llm.bind_tools([get_order_status])`).
2. **Model Decides (`AIMessage` with `tool_calls`):** Instead of replying with text, the model returns `tool_calls=[{"name": "get_order_status", "args": {"order_id": "ORD-123"}, "id": "call_1"}]`.
3. **Backend Executes Tool:** Your code runs `get_order_status("ORD-123")` and wraps the output in `ToolMessage(content=..., tool_call_id="call_1")`.
4. **Final Answer:** Backend sends `[HumanMessage, AIMessage(tool_calls), ToolMessage]` back to the LLM, which generates the final natural-language answer: *"Your order ORD-123 is out for delivery."*

---

## Key Interview Q&As
1. **Does an LLM execute Python functions or API calls itself during Tool Calling?**
   - No—the LLM only outputs a structured JSON request (`tool_name` + `arguments`). The **host application/backend** executes the function, enforces permissions/validation, and feeds the result back via `ToolMessage`.
2. **How does the LLM know *when* to call a tool and *what* arguments to pass?**
   - From the tool's **name**, **docstring**, and **Pydantic/type-hint argument schema** sent in the API request.
3. **Why is Tool Calling safer than letting an LLM generate raw SQL or Python `eval()`?**
   - With Tool Calling, the LLM can only invoke pre-approved, parameterized functions you wrote—preventing arbitrary code execution or destructive SQL injection.
