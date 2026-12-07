# Days 77–83 (Module 5): MCP & Multi-Agent Systems (Easy Detailed Study Guide)

---

## 1. MCP (Model Context Protocol) Kya Hai? — "AI Ka USB-C"
- **Purana Masla ($M \times N$):**
  - Socho aapke paas **3 AI Apps** hain (`Claude`, `Cursor`, `Aapka LangGraph Agent`) aur **4 Tools** hain (`Postgres`, `GitHub`, `Slack`, `Jira`).
  - Pehle aapko $3 \times 4 = 12$ alag-alag custom integrations likhni padti thin!
- **MCP Solution ($M + N$):**
  - Jaise **USB-C** ek universal port hai jo har laptop aur phone mein lagta hai, waise hi **MCP** ek universal protocol hai.
  - Aap **1 baar Postgres MCP Server** banao — ab `Claude`, `Cursor`, aur `LangGraph` teeno bina extra code likhe usay plug-and-play use kar sakte hain!

---

## 2. MCP Architecture & 3 Primitives
- **3 Roles:** **Host** (AI app jaise Cursor) → **MCP Client** (connector) → **MCP Server** (tool/data provider).
- **MCP Server 3 Cheezein Expose Karta Hai:**
  1. **Tools:** Functions jo AI run kar sake (`create_ticket`, `run_sql`).
  2. **Resources:** Read-only data/files (`schema.sql`, `error.log`).
  3. **Prompts:** Reusable prompt templates.
- **2 Transports:** **`stdio`** (local laptop par fast) vs **`Streamable HTTP / SSE`** (remote cloud servers par).

---

## 3. Multi-Agent Patterns (`Supervisor` vs `Handoff`)
1. **Supervisor Pattern:** Ek **Manager Agent** kaam ko specialists (`Researcher`, `SQL Agent`, `Writer`) mein baant'ta hai aur final jawab jod kar deta hai.
2. **Handoff / Swarm Pattern:** Ek agent seedha doosre specialist ko control pass kar deta hai (e.g., `Triage Bot → Billing Bot`).

### Kab Multi-Agent USE NAHI Karna? (Interview Trap!)
- Agar **1 Single Agent + 4–6 clean tools** se kaam ho raha hai, to **Multi-Agent mat lagao!**
- **Kyun?** Multi-agent se LLM calls 3x badhti hain, latency badhti hai, aur ek agent se doosre agent ko context pass karte waqt info loss ho sakti hai. Multi-agent tab lagao jab **10–15+ tools** ek hi agent ko confuse karne lagein ya strict security isolation chahiye ho.

---

## Quick Interview Q&A
1. **MCP kya problem solve karta hai?** $M \times N$ custom integrations ko $M + N$ universal plug-and-play standard ("USB-C for AI") mein badalta hai.
2. **MCP ke 3 primitives aur 2 transports?** Primitives: **Tools, Resources, Prompts**. Transports: **`stdio`** (local) aur **`HTTP/SSE`** (remote).
3. **Single Agent se Multi-Agent par kab shift karein?** Jab tools zyada (`10–15+`) ho jayein aur single agent confuse hone lage, ya strict domain/permission isolation chahiye ho.
