# Plan Mode

Review-before-execute workflow for multi-step tool operations.

---

## Overview

Plan Mode adds an "observe before act" pattern to the agent loop. When enabled, LLM-proposed tool calls are **intercepted into a structured plan** instead of being executed immediately. The user reviews the plan and approves or cancels via Telegram inline buttons. Only after approval does the plan execute step-by-step.

This gives users control over destructive multi-step operations and enables plan persistence, status tracking, model tier forcing, and resumable execution.

---

## How It Works

```
1. /plan on smart          User activates plan mode
2. "Refactor the auth"     User sends request
3. LLM proposes tools      Tool calls intercepted by PlanInterceptSystem
4. [Planned] responses     Synthetic results keep LLM planning
5. LLM sends summary       PlanFinalizationSystem detects completion
6. Telegram buttons         [Approve] [Cancel] sent to user
7. User clicks Approve     PlanExecutionService runs steps sequentially
8. Completion summary       Results sent back to user
```

### Pipeline Integration

| Order | System | Role in Plan Mode |
|-------|--------|-------------------|
| 20 | `ContextBuildingSystem` | Injects plan context into system prompt, forces model tier |
| 30 | `LlmExecutionSystem` | LLM proposes tool calls as normal |
| **35** | **`PlanInterceptSystem`** | Intercepts tool calls, stores as plan steps, inserts synthetic `[Planned]` results |
| 40 | `ToolExecutionSystem` | Sees null toolCalls, skips execution |
| **58** | **`PlanFinalizationSystem`** | Detects when LLM stops proposing tools, publishes `PlanReadyEvent` |
| 60 | `ResponseRoutingSystem` | Sends plan summary to user |

---

## Plan Lifecycle

```
COLLECTING  -->  READY  -->  APPROVED  -->  EXECUTING  -->  COMPLETED
    |              |                            |
    v              v                            v
 CANCELLED     CANCELLED               PARTIALLY_COMPLETED
                                               |
                                          /plan resume
                                               |
                                           APPROVED --> EXECUTING --> ...
```

| Status | Description |
|--------|-------------|
| `COLLECTING` | Plan mode active, LLM tool calls being intercepted |
| `READY` | LLM finished proposing, waiting for user approval |
| `APPROVED` | User approved, about to execute |
| `EXECUTING` | Steps running sequentially |
| `COMPLETED` | All steps finished successfully |
| `PARTIALLY_COMPLETED` | Execution stopped on failure (resumable) |
| `CANCELLED` | User cancelled the plan |

---

## Commands

| Command | Description |
|---------|-------------|
| `/plan` | Show current plan mode status |
| `/plan on [tier]` | Activate plan mode with optional tier (smart/coding/deep) |
| `/plan off` | Deactivate, finalize if steps collected or cancel if empty |
| `/plan approve [id]` | Approve most recent READY plan (or by ID) |
| `/plan cancel [id]` | Cancel a plan |
| `/plan resume [id]` | Resume PARTIALLY_COMPLETED plan from failed step |
| `/plan status [id]` | Show detailed plan status with step list |
| `/plans` | List all plans with status and step counts |

---

## Configuration

```bash
# Enable plan mode
PLAN_MODE_ENABLED=true

# Limits
BOT_PLAN_MAX_PLANS=5              # Max concurrent active plans
BOT_PLAN_MAX_STEPS=50             # Max steps per plan

# Execution behavior
BOT_PLAN_STOP_ON_FAILURE=true     # Stop on step failure (enables resume)
BOT_PLAN_DEFAULT_MODEL_TIER=smart # Default model tier for plan context
```

---

## Telegram Approval UI

When a plan is finalized (COLLECTING --> READY), `TelegramPlanApprovalAdapter` sends an inline keyboard message:

```
Plan Ready for Approval

Steps (3):
1. filesystem -- Read auth module files
2. filesystem -- Write refactored auth service
3. shell -- Run tests

Tier: smart

[Approve]  [Cancel]
```

Callback data format: `plan:{planId}:approve` / `plan:{planId}:cancel`

After execution, a summary is sent:

```
Plan Execution Complete

[ok] filesystem -- Read auth module files
   Done: read 3 files
[ok] filesystem -- Write refactored auth service
   Done: wrote AuthService.java
[ok] shell -- Run tests
   Done: 42 tests passed

3/3 completed
```

---

## Execution Details

`PlanExecutionService` runs approved plans asynchronously:

1. Iterates steps in order
2. Calls `tool.execute(args)` with 30-second timeout per step
3. Records step results (COMPLETED/FAILED)
4. If `stopOnFailure=true` and a step fails, marks plan PARTIALLY_COMPLETED
5. Publishes `PlanExecutionCompletedEvent` with summary for channel adapters

**Resume:** `/plan resume` re-approves a PARTIALLY_COMPLETED plan and continues from the first PENDING step, skipping already COMPLETED steps.

---

## Architecture

### Domain Models

- `Plan` -- Plan entity with status lifecycle, steps list, model tier, chat ID
- `PlanStep` -- Individual step with tool name, arguments, order, status, result

### Spring Events (Decoupling)

| Event | Publisher | Listener |
|-------|-----------|----------|
| `PlanReadyEvent` | `PlanFinalizationSystem` | `TelegramPlanApprovalAdapter` |
| `PlanApprovalCallbackEvent` | `TelegramAdapter` | `TelegramPlanApprovalAdapter` |
| `PlanExecutionCompletedEvent` | `PlanExecutionService` | `TelegramPlanApprovalAdapter` |

### Storage

Plans are persisted to `auto/plans.json` (same pattern as `auto/goals.json`).

---

## See Also

- [[Commands]] -- Plan slash commands
- [[Configuration]] -- Plan mode settings
- [[Architecture]] -- Pipeline system order
- [[Auto Mode]] -- Complementary autonomous execution feature
