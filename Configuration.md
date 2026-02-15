# Configuration

Comprehensive guide to configuring GolemCore Bot.

## Configuration Methods

| Method | Priority | Best For |
|--------|----------|----------|
| Environment variables | Highest | Docker, production |
| `application.properties` | Lower | Build-time defaults |

---

## Model Routing (tiers)

> See [[Model Routing]] for the end-to-end flow.

```bash
BOT_ROUTER_BALANCED_MODEL=openai/gpt-5.1
BOT_ROUTER_BALANCED_MODEL_REASONING=medium

BOT_ROUTER_SMART_MODEL=openai/gpt-5.1
BOT_ROUTER_SMART_MODEL_REASONING=high

BOT_ROUTER_CODING_MODEL=openai/gpt-5.2
BOT_ROUTER_CODING_MODEL_REASONING=medium

BOT_ROUTER_DEEP_MODEL=openai/gpt-5.2
BOT_ROUTER_DEEP_MODEL_REASONING=xhigh
```

Dynamic escalation:

```bash
BOT_ROUTER_DYNAMIC_TIER_ENABLED=true
```

---

## Canonical LLM request timeout

The canonical per-request timeout is:

```bash
BOT_LLM_REQUEST_TIMEOUT=PT300S
```

- ISO-8601 duration (`PT30S`, `PT5M`, `PT1H`).
- Applied to LLM requests (model-level timeout).

---

## Turn budget (single-turn autonomy)

These guardrails bound how long/large a single inbound message processing turn can run.

```bash
BOT_TURN_DEADLINE=PT1H
BOT_TURN_MAX_LLM_CALLS=200
BOT_TURN_MAX_TOOL_EXECUTIONS=2000
```

Notes:
- Defaults are intended to allow **~1 hour** of autonomous work within a single turn (assuming external services respond).
- When the budget/deadline is hit, ToolLoop stops safely and produces a final response.

---

## Storage

```bash
STORAGE_PATH=/path/to/workspace  # default: ~/.golemcore/workspace
TOOLS_WORKSPACE=/path/to/sandbox  # default: ~/.golemcore/sandbox
```

---

## Plan Mode

```bash
PLAN_MODE_ENABLED=true
BOT_PLAN_MAX_PLANS=5
BOT_PLAN_MAX_STEPS=50
BOT_PLAN_STOP_ON_FAILURE=true
BOT_PLAN_DEFAULT_MODEL_TIER=smart
```

See [[Plan Mode]] for details.
