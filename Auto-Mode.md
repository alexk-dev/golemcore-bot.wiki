# Auto Mode

How the bot works autonomously on long-term goals without user input.

---

## Overview

Auto Mode enables the bot to work independently on long-term goals. The user defines goals, the LLM breaks them into tasks, and a background scheduler periodically triggers the agent loop to make progress.

```
User: /auto on
User: /goal "Research and summarize latest AI news"

        +-------------------------------+
        |     AutoModeScheduler         |
        |   (daemon, every N minutes)   |
        +---------------+---------------+
                        | tick()
                        v
        +-------------------------------+
        |   Has active goals + pending  |-- No --> skip
        |   tasks?                      |
        +---------------+---------------+
                        | Yes
                        v
        +-------------------------------+
        |   Create synthetic message    |
        |   metadata: {auto.mode: true} |
        +---------------+---------------+
                        |
                        v
        +-------------------------------+
        |         AgentLoop             |
        |   (normal pipeline execution) |
        |   System prompt includes:     |
        |   - Active goals + progress   |
        |   - Current task details      |
        |   - Recent diary entries      |
        +---------------+---------------+
                        |
                        v
        +-------------------------------+
        |   LLM uses tools to work      |
        |   Milestone notifications     |
        +-------------------------------+
```

---

## Core Concepts

### Goals

A high-level objective the bot works towards autonomously.

| Field | Description |
|-------|-------------|
| `id` | UUID |
| `title` | Short description |
| `description` | Optional details |
| `status` | `ACTIVE`, `COMPLETED`, `PAUSED`, `CANCELLED` |
| `tasks` | Ordered list of AutoTask objects |

Maximum concurrent active goals: 3 (configurable).

### Tasks

Concrete work items within a goal.

| Field | Description |
|-------|-------------|
| `id` | UUID |
| `title` | What needs to be done |
| `status` | `PENDING`, `IN_PROGRESS`, `COMPLETED`, `FAILED`, `SKIPPED` |
| `result` | Completion notes |
| `order` | Execution priority (lower = first) |

Maximum tasks per goal: 20.

### Diary

Chronological log of autonomous work -- thoughts, decisions, progress, errors. Provides continuity across ticks.

| Field | Description |
|-------|-------------|
| `timestamp` | Entry time |
| `type` | `THOUGHT`, `PROGRESS`, `OBSERVATION`, `DECISION`, `ERROR` |
| `content` | Entry text |
| `goalId` | Optional reference to goal |

Storage: JSONL files, one per UTC date (`auto/diary/2026-02-07.jsonl`).

---

## The Tick Cycle

Every N minutes (default 15), the scheduler runs a tick:

```
tick()
  |
  +-- Is auto mode enabled? -- No --> return
  |
  +-- Get active goals
  |     |
  |     +-- No goals? --> return
  |     |
  |     +-- Has pending tasks?
  |           |
  |           +-- Yes: "[AUTO] Continue working on task: {title}"
  |           |
  |           +-- No: Goal without tasks?
  |                 |
  |                 +-- Yes: "[AUTO] Plan tasks for goal: {title}"
  |                 |
  |                 +-- No: return (all done)
  |
  +-- Create synthetic Message (metadata: auto.mode=true)
  |
  +-- agentLoop.processMessage(syntheticMessage)
```

**Timeout:** Each tick has a 5-minute timeout. If exceeded, the tick is cancelled and logged.

---

## Goal Management Tool

The LLM interacts with auto mode via the `goal_management` tool:

| Operation | Parameters | Description |
|-----------|-----------|-------------|
| `create_goal` | `title`, `description` | Create new goal |
| `list_goals` | -- | List all goals with status |
| `plan_tasks` | `goal_id`, `tasks[]` | Add tasks to a goal |
| `update_task_status` | `goal_id`, `task_id`, `status` | Update task; triggers milestone |
| `write_diary` | `content`, `diary_type` | Write diary entry |
| `complete_goal` | `goal_id` | Mark goal as completed |

### Milestone Notifications

On task/goal completion, notifications are sent to the user:

```
Task completed: Configure Docker Compose for production
(Goal: Deploy bot to production -- 3/5 done)
```

Disable with `BOT_AUTO_NOTIFY_MILESTONES=false`.

---

## Slash Commands

| Command | Description |
|---------|-------------|
| `/auto` | Show auto mode status |
| `/auto on` | Enable auto mode, register channel |
| `/auto off` | Disable auto mode |
| `/goals` | List all goals with progress |
| `/goal <description>` | Create new goal |
| `/tasks` | List all goals with tasks |
| `/diary [N]` | Show last N diary entries (default: 10) |

---

## Storage Layout

```
auto/
+-- state.json              # {"enabled": true}
+-- goals.json              # JSON array of Goal objects with tasks
+-- diary/
    +-- 2026-02-07.jsonl    # Today's diary entries
    +-- 2026-02-06.jsonl    # Yesterday's entries
```

Goals are cached in memory and lazy-loaded. All mutations write through to disk.

---

## Pipeline Integration

| Order | System | Auto Mode Behavior |
|-------|--------|-------------------|
| 15 | `SkillRoutingSystem` | **Skips** routing for auto messages |
| 20 | `ContextBuildingSystem` | **Sets tier** from config; **injects** goals, tasks, diary into prompt |
| 25 | `DynamicTierSystem` | Can upgrade to `coding` if auto work triggers code activity |
| 40 | `ToolExecutionSystem` | Executes `goal_management` tool calls normally |

---

## Lifecycle Example

### 1. User enables auto mode

```
User: /auto on
Bot: "Auto mode enabled. Working autonomously every 15 minutes."
```

### 2. User creates a goal

```
User: /goal "Research AI news"
Bot: "Goal created: Research AI news"
```

### 3. First tick -- task planning

```
Scheduler: "[AUTO] Plan tasks for goal: Research AI news"
LLM calls goal_management(plan_tasks):
  - Search for recent AI papers
  - Summarize key findings
  - Write report
```

### 4. Second tick -- task execution

```
Scheduler: "[AUTO] Continue working on task: Search for recent AI papers"
LLM calls brave_search, filesystem tools
LLM calls goal_management(update_task_status: COMPLETED)
Notification: "Task completed: Search for recent AI papers (1/3 done)"
```

### 5. User checks progress

```
/tasks
  Goal: Research AI news [ACTIVE]
    [x] Search for recent AI papers
    [ ] Summarize key findings
    [ ] Write report

/diary 5
  [14:45] PROGRESS: Completed task: Search -- Found 5 papers
  [14:40] OBSERVATION: ArXiv has 3 relevant papers on LLM routing
  [14:35] THOUGHT: Should focus on papers from last 7 days
```

---

## Configuration

```bash
AUTO_MODE_ENABLED=false                    # default: false
AUTO_MODE_INTERVAL=15                      # minutes between ticks
BOT_AUTO_MAX_GOALS=3                       # max concurrent active goals
BOT_AUTO_MAX_TASKS_PER_GOAL=20             # max tasks per goal
BOT_AUTO_MODEL_TIER=default                # fast/default/smart/coding
BOT_AUTO_NOTIFY_MILESTONES=true            # send completion notifications
BOT_AUTO_MAX_DIARY_ENTRIES_IN_CONTEXT=10   # diary entries in system prompt
```

---

## Debugging

```
[AutoScheduler] Started with interval: 15 minutes
[AutoScheduler] Tick: processing auto mode
[AutoMode] Created goal 'Research AI news'
[AutoMode] Added task 'Search for papers' to goal
[AutoScheduler] Sent milestone notification: Task completed
```

When idle:
```
[AutoScheduler] No active goals, skipping
```

Useful commands: `/status`, `/goals`, `/tasks`, `/diary 20`
