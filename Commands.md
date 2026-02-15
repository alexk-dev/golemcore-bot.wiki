# Commands

Slash commands handled by `CommandRouter`.

---

## Basic Commands

| Command | Description |
|---------|-------------|
| `/help` | Show all available commands |
| `/skills` | List available skills with descriptions |
| `/tools` | List enabled tools with operations |
| `/status` | Session info, active model tier, 24h usage stats |
| `/new` | Start new conversation (clears session messages, preserves memory) |
| `/reset` | Alias for `/new` |
| `/compact [N]` | Summarize old messages via LLM, keep last N (default: 10) |
| `/stop` | Stop the current run (interrupt). Messages sent while the bot is running are queued and flushed into history on your next message. |
| `/settings` | Language selection (Telegram only, inline keyboards) |

---

## Tier Commands

| Command | Description |
|---------|-------------|
| `/tier` | Show current model tier and force status |
| `/tier <tier>` | Set tier (balanced/smart/coding/deep), clears force |
| `/tier <tier> force` | Lock tier (ignores skill overrides and dynamic upgrades) |

### Examples

```
/tier                    → "Tier: balanced, Force: off"
/tier coding             → switches to coding tier
/tier smart force        → locks to smart tier
/tier balanced           → clears force, sets balanced
```

---

## Auto Mode Commands

Available when `AUTO_MODE_ENABLED=true`:

| Command | Description |
|---------|-------------|
| `/auto` | Show current auto mode status (ON/OFF) |
| `/auto on` | Enable auto mode, register channel for notifications |
| `/auto off` | Disable auto mode |
| `/goals` | List all goals with status icons and task progress |
| `/goal <description>` | Create a new goal with the given description |
| `/tasks` | List all goals with their tasks and statuses |
| `/diary [N]` | Show last N diary entries (default: 10, max: 50) |

### Status Icons

**Goals:**

| Icon | Status |
|------|--------|
| `>` | ACTIVE |
| `v` | COMPLETED |
| `||` | PAUSED |
| `x` | CANCELLED |

**Tasks:**

| Icon | Status |
|------|--------|
| `[ ]` | PENDING |
| `[>]` | IN_PROGRESS |
| `[x]` | COMPLETED |
| `[!]` | FAILED |
| `[-]` | SKIPPED |

---

## Plan Mode Commands

Available when `PLAN_MODE_ENABLED=true`:

| Command | Description |
|---------|-------------|
| `/plan` | Show current plan mode status (ON/OFF) |
| `/plan on [tier]` | Enable plan mode, optional model tier override (smart/coding/deep) |
| `/plan off` | Disable plan mode, finalize if steps collected |
| `/plan approve [id]` | Approve the most recent READY plan (or by ID) |
| `/plan cancel [id]` | Cancel a plan |
| `/plan resume [id]` | Resume a PARTIALLY_COMPLETED plan from failed step |
| `/plan status [id]` | Show detailed plan with step list and statuses |
| `/plans` | List all plans with status and step counts |

### Plan Lifecycle

```
/plan on smart     →  Plan mode active (COLLECTING)
User sends request →  LLM proposes tool calls → intercepted as plan steps
LLM stops          →  Plan finalized (READY)
                   →  Telegram inline buttons: [Approve] [Cancel]
Approve            →  Plan executes (EXECUTING → COMPLETED)
                       or (EXECUTING → PARTIALLY_COMPLETED) on failure
/plan resume       →  Resume from first failed step
```

### Status Icons

| Icon | Plan Status |
|------|------------|
| `📋` | COLLECTING |
| `✅` | READY |
| `▶️` | EXECUTING |
| `✔️` | COMPLETED |
| `⚠️` | PARTIALLY_COMPLETED |
| `❌` | CANCELLED |

---

## Command Routing

Commands are handled by `CommandRouter` implementing `CommandPort`. In Telegram, `TelegramAdapter` routes commands before the AgentLoop via `commandRouter.hasCommand()`.

The `/settings` command is special-cased in `TelegramAdapter` to show inline keyboards for language selection.

---

## i18n Support

All command responses are localized via `MessageService`:
- `messages_en.properties` -- English
- `messages_ru.properties` -- Russian

User language stored in `UserPreferences` (persisted to storage). Change language via `/settings`.

---

## `/status` Output

Shows:
- Session message count
- Active model tier
- Enabled tools count
- Active skill (if any)
- Auto mode state and active goals (if enabled)
- Last 24h LLM usage by model (tokens, estimated cost)

---

## `/compact` Details

1. `CompactionService.summarize()` sends old messages to a fast LLM
2. LLM produces a concise summary
3. `SessionService.compactWithSummary()` replaces old messages with summary + last N

Falls back to simple truncation if LLM unavailable.

See [[Memory System]] for details.
