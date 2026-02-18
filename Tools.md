# Tools

Built-in tools that the agent can call (via function/tool calling).

> **See also:** [[Configuration]] for runtime config, [[Skills]] for skill-specific tools, [[MCP]] for external tool servers.

---

## Tool Safety Model

- Most tools can be enabled/disabled at runtime in `preferences/runtime-config.json` (dashboard: Settings).
- File and shell access are sandboxed to the tool workspace (`bot.tools.*.workspace`).
- Destructive actions may require user confirmation when tool confirmations are enabled.

---

## Runtime Configuration

Tools are primarily controlled via `runtime-config.json` under `tools` and `security`:

```json
{
  "tools": {
    "filesystemEnabled": true,
    "shellEnabled": true,
    "browserEnabled": true,
    "braveSearchEnabled": false,
    "braveSearchApiKey": "...",
    "skillManagementEnabled": true,
    "skillTransitionEnabled": true,
    "tierEnabled": true,
    "goalManagementEnabled": true
  },
  "security": {
    "toolConfirmationEnabled": false,
    "toolConfirmationTimeoutSeconds": 60
  }
}
```

---

## Workspace Sandboxing (FileSystem/Shell)

File and shell tools operate only inside the configured workspace:

- `bot.tools.filesystem.workspace`
- `bot.tools.shell.workspace`

In Docker, set these via env and mount volumes:

```bash
docker run -d \
  -e STORAGE_PATH=/app/workspace \
  -e TOOLS_WORKSPACE=/app/sandbox \
  -v golemcore-bot-data:/app/workspace \
  -v golemcore-bot-sandbox:/app/sandbox \
  -p 8080:8080 \
  golemcore-bot:latest
```

---

## Built-in Tools

### `filesystem`

Sandboxed file operations (read/write/list/create/delete/send) under the tool workspace.

**Operations:**

| Operation | Description |
|-----------|-------------|
| `read_file` | Read file content by path |
| `write_file` | Write or overwrite file content |
| `list_directory` | List files and directories at a path |
| `create_directory` | Create a new directory (with parents) |
| `delete` | Delete a file or empty directory |
| `file_info` | Get file metadata (size, modified time, etc.) |
| `send_file` | Send a file as an attachment to the user |

All paths are resolved relative to the tool workspace. Path traversal attempts (e.g., `../../../etc/passwd`) are rejected.

---

### `shell`

Sandboxed command execution under the tool workspace.

**Input fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `command` | string | Yes | The command to execute |
| `timeout` | int | No | Timeout in seconds (default/max enforced by config) |
| `workdir` | string | No | Working directory relative to tool workspace |

Commands run with the tool workspace as the default working directory. The shell tool enforces command injection detection when security settings are enabled.

---

### `browse`

Headless browsing (Playwright) to extract page content or capture screenshots.

**Input fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `url` | string | Yes | The URL to browse |
| `mode` | string | No | `text` (default), `html`, or `screenshot` |

**Docker requirements** for the browser tool (Chromium sandbox):

```bash
docker run -d \
  --shm-size=256m \
  --cap-add=SYS_ADMIN \
  ...
```

---

### `brave_search`

Web search via Brave Search API.

Requires `tools.braveSearchEnabled=true` and `tools.braveSearchApiKey` in runtime config.

Get a free API key at [https://brave.com/search/api/](https://brave.com/search/api/) (2000 queries/month).

---

### `skill_management`

Create, list, get, and delete skills at runtime. Writes under `workspace/skills/` in the storage workspace.

**Operations:**

| Operation | Description |
|-----------|-------------|
| `create_skill` | Create a new skill with name, description, and content |
| `list_skills` | List all available skills |
| `get_skill` | Get full content of a specific skill |
| `delete_skill` | Delete a skill |

See [[Skills]] for skill format and validation rules.

---

### `skill_transition`

Switch the active skill or pipeline step.

**Input fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `target_skill` | string | Yes | Name of the skill to transition to |
| `reason` | string | No | Why the transition is needed (logged) |

See [[Skills]] for pipeline transitions and conditional routing.

---

### `set_tier`

Switch model tier mid-conversation (`balanced`, `smart`, `coding`, `deep`).

**Input fields:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `tier` | string | Yes | Target tier name |

- If the user has `tierForce=true`, the tool returns an error
- Session-only (does not persist to user preferences)

See [[Model Routing]] for tier priority and selection logic.

---

### `goal_management`

Auto Mode goal, task, and diary management. Provides operations for creating goals, planning tasks, updating statuses, and writing diary entries.

**Operations:** `create_goal`, `list_goals`, `plan_tasks`, `update_task_status`, `write_diary`, `complete_goal`

See [[Auto Mode]] for the full operations reference and lifecycle.

---

### `imap` / `smtp`

Email tools for reading (IMAP) and sending (SMTP) email.

Configured in runtime config under `tools.imap` and `tools.smtp`:

```json
{
  "tools": {
    "imap": {
      "enabled": false,
      "host": "imap.example.com",
      "port": 993,
      "username": "user@example.com",
      "password": "...",
      "security": "ssl",
      "sslTrust": "",
      "connectTimeout": 10000,
      "readTimeout": 30000,
      "maxBodyLength": 50000,
      "defaultMessageLimit": 20
    },
    "smtp": {
      "enabled": false,
      "host": "smtp.example.com",
      "port": 587,
      "username": "user@example.com",
      "password": "...",
      "security": "starttls",
      "sslTrust": "",
      "connectTimeout": 10000,
      "readTimeout": 30000
    }
  }
}
```

Credentials are hidden from the LLM (single-account design). The LLM can read/send email but never sees the raw credentials.

**SSL Trust options:**
- `""` (default) -- strict certificate verification
- `"*"` -- trust all certificates (useful for self-signed certs)
- `"host1 host2"` -- trust only specific hosts (space-separated)

---

### `send_voice`

Synthesize and send voice responses via ElevenLabs TTS. Available when voice is enabled and configured.

This is a secondary voice mechanism -- the primary mechanism is the LLM voice prefix (auto-detected by `ResponseRoutingSystem`).

---

### `datetime` / `weather`

Utility tools for getting current date/time and weather information.

---

## See Also

- [[Configuration]] -- Full runtime config reference
- [[Skills]] -- Skill-based tool extensions and MCP servers
- [[MCP]] -- Model Context Protocol for external tool servers
