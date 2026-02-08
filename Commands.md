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
| `/settings` | Language selection (Telegram only, inline keyboards) |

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
