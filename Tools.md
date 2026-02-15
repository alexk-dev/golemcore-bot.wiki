# Tools

Built-in tools and MCP integrations available to the agent.

This page reflects the **ToolLoop + OutgoingResponse + TurnOutcome** architecture.

---

## How tools are used (execution model)

Tools are executed inside **`ToolLoopSystem`**, which owns the internal loop:

**LLM → tool calls → tool execution → tool results → LLM → … → final**

Key invariants:
- Raw conversation history is preserved.
- When the loop stops (budget/deadline/denial), the bot emits **synthetic tool results** so the model has closure for any pending tool calls.
- The final user-facing payload is represented by **`OutgoingResponse`** (single source of truth for transport).

---

## Built-in tools

Tool names and operations are exposed to the model via tool definitions.

Common built-ins:
- **filesystem** — read/write/list/create/delete files, send file attachments
- **shell** — execute commands (time-limited)
- **brave_search** — web search
- **browse** — web browsing / extraction
- **imap / smtp** — email read/send
- **goal_management** — auto mode goals/tasks/diary
- **skill_management** — create/list/get/delete skills
- **skill_transition** — transition to another skill
- **datetime / weather** — utilities

(Exact availability depends on configuration.)

---

## Safety & policies

### Timeouts / budgets
- Tool execution count is limited by the per-turn budget (see [[Configuration]]: `bot.turn.*`).
- Tool execution is time-bounded indirectly by the per-turn **deadline**.

### Confirmation / policy denials
Some tools (or specific operations) may require confirmation or be denied by policy.
In those cases ToolLoop will:
- produce a tool result with a **machine-readable failure kind** (e.g. `CONFIRMATION_DENIED`, `POLICY_DENIED`), and
- follow the configured stop policy (usually stop early with a safe user-facing message).

---

## MCP integrations (via Skills)

MCP (Model Context Protocol) extends tool availability by launching external stdio-based servers.
MCP servers are configured **per skill** (see [[Skills]]).

At runtime:
1. Skill activates
2. MCP server starts (stdio)
3. Tools are discovered and exposed to the model
4. Tool calls are executed by the MCP adapter like normal tools

---

## Adding a new tool

If you are adding a native tool (Java):
1. Implement the tool interface used by the tool registry
2. Provide a JSON schema input definition
3. Ensure outputs are bounded (truncate very large outputs)
4. Add tests for:
   - successful execution
   - failure policy mapping
   - large output handling

If you are adding an MCP tool: prefer an MCP server + skill configuration over new Java code.
