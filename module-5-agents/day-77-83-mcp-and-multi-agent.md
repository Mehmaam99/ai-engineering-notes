# Days 77–83 (Module 5): MCP & Multi-Agent Systems

## 1. What Is MCP (Model Context Protocol)? — "USB-C for AI"
- **The Old $M \times N$ Problem:**
  - If you have $M$ AI apps (Claude Desktop, Cursor, your LangGraph app) and $N$ data sources (PostgreSQL, GitHub, Slack, Jira), teams had to build $M \times N$ custom tool integrations.
- **The MCP Solution ($M + N$):**
  - **MCP** is an open standard (JSON-RPC) that decouples tools from AI apps.
  - Build **one** PostgreSQL MCP Server—and *any* MCP-compatible client (Claude, Cursor, LangGraph) can plug into it immediately without rewriting integration code!

---

## 2. MCP Architecture & 3 Primitives
- **Components:**
  - **Host:** The AI application the user interacts with (e.g., Cursor, Claude Desktop, or your FastAPI app).
  - **MCP Client:** Lives inside the Host; connects 1-to-1 with an MCP Server.
  - **MCP Server:** Lightweight service exposing tools/data (e.g., `github-mcp-server`, `postgres-mcp-server`).
- **3 Primitives Exposed by an MCP Server:**
  1. **Tools (Model-controlled):** Executable actions (`create_ticket`, `run_readonly_sql`).
  2. **Resources (App-controlled):** Read-only files/data (`postgres://schema`, `logs/app.log`).
  3. **Prompts (User-controlled):** Reusable slash-command prompt templates.
- **Transports:**
  - **`stdio`:** Local subprocess communication (fast, for local IDE/CLI tools).
  - **`Streamable HTTP / SSE`:** Remote cloud communication over HTTP (with OAuth/API auth).

---

## 3. Multi-Agent Patterns (`Supervisor` vs `Handoff`)
When one agent grows too complex, you split responsibilities across specialized agents:
1. **Supervisor (Hierarchical) Pattern:**
   - A **Supervisor** agent receives the user goal, delegates sub-tasks to specialists (`Researcher`, `SQL Analyst`, `Writer`), collects their results, and synthesizes the final reply.
2. **Swarm / Handoff (Peer-to-Peer) Pattern:**
   - Agents hand off control directly to another specialist (e.g., `Triage Agent → Billing Agent` or `→ Tech Support Agent`).

### When NOT to Use Multi-Agent (Classic Senior Interview Trap!)
- **Avoid multi-agent** if a **single agent with 3–6 clean tools** can do the job!
- **Why?** Multi-agent systems multiply LLM calls, increase latency, lose context during handoffs (*"telephone game"*), and are harder to debug. Split into multiple agents **only** when a single prompt/toolset exceeds ~10–15 tools or needs strict role/permission isolation.

---

## Key Interview Q&As
1. **What problem does MCP (Model Context Protocol) solve?**
   - It turns the $M \times N$ custom tool-integration problem into $M + N$ by providing a standard protocol ("USB-C for AI") so any MCP client can talk to any MCP server.
2. **What are the 3 primitives an MCP Server can expose, and the 2 transport modes?**
   - Primitives: **Tools** (actions), **Resources** (read-only data), and **Prompts** (templates). Transports: **`stdio`** (local) and **`Streamable HTTP / SSE`** (remote).
3. **When should you upgrade from a Single Agent to a Multi-Agent architecture?**
   - Only when tool count/prompt complexity degrades a single agent's accuracy (e.g., >10–15 tools) or when you need strict isolation between domains/permissions—otherwise a single agent is faster, cheaper, and easier to debug.
