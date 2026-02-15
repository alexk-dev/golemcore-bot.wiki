# Plan Mode

Review-before-execute workflow for multi-step tool operations.

This page reflects the ToolLoop refactor in `feat/toolloop-refactor-full` (PR #51).

---

## Overview

When Plan Mode is enabled, LLM-proposed tool calls are **captured into a structured plan** instead of being executed immediately.

Key detail after the ToolLoop refactor: plan interception happens inside **ToolLoopSystem** (the component that owns the full LLM ↔ tools loop), ensuring correctness even if the LLM produces multiple tool-call rounds within a single turn.

---

## How it works

```
1) /plan on smart          User activates plan mode
2) User sends a request
3) LLM proposes tool calls
4) ToolLoopSystem intercepts tool calls into plan steps
5) ToolLoopSystem returns synthetic "[Planned]" tool results to keep the LLM in planning mode
6) LLM produces a final plan summary
7) PlanFinalizationSystem marks the plan READY and triggers approval UI
8) After approval, PlanExecutionService executes steps sequentially
```

---

## Pipeline integration (conceptual)

| System | Role |
|--------|------|
| `ContextBuildingSystem` | Injects plan context and forces plan tier |
| `ToolLoopExecutionSystem` | Runs ToolLoop; when plan mode is active, **intercepts tool calls** and emits synthetic planned results |
| `PlanFinalizationSystem` | Detects when the plan is ready |
| `ResponseRoutingSystem` | Sends plan summary / approval UI |

---

## Commands

| Command | Description |
|---------|-------------|
| `/plan` | Show status |
| `/plan on [tier]` | Enable plan mode |
| `/plan off` | Disable plan mode |
| `/plan approve [id]` | Approve a READY plan |
| `/plan cancel [id]` | Cancel a plan |
| `/plan resume [id]` | Resume a partially completed plan |
| `/plan status [id]` | Show detailed status |
| `/plans` | List plans |

---

## Configuration

```bash
PLAN_MODE_ENABLED=true
BOT_PLAN_MAX_PLANS=5
BOT_PLAN_MAX_STEPS=50
BOT_PLAN_STOP_ON_FAILURE=true
BOT_PLAN_DEFAULT_MODEL_TIER=smart
```

---

## Notes

- While plan mode is active, tools are **not executed during planning**.
- ToolLoop uses synthetic planned tool results to avoid dangling tool calls.
