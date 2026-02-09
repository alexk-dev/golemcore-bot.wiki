# Tools

Built-in tools and MCP integrations available to the LLM.

---

## Overview

All tools implement `ToolComponent` with `getDefinition()` (JSON Schema), `execute(params)`, and `isEnabled()`. Tools auto-register via Spring component scanning.

---

## Built-in Tools (10)

| Tool | Operations | Requires | Sandbox |
|------|------------|----------|---------|
| **FileSystem** | read, write, list, mkdir, delete, send_file | -- | `~/.golemcore/sandbox` |
| **Shell** | execute | -- | `~/.golemcore/sandbox` |
| **SkillManagement** | create_skill, list_skills, get_skill, delete_skill | -- | skills workspace |
| **SkillTransition** | transition_to_skill | -- | -- |
| **GoalManagement** | create_goal, list_goals, plan_tasks, update_task_status, write_diary, complete_goal | -- | -- |
| **Browser** | browse (text, html, screenshot modes) | Playwright | -- |
| **BraveSearch** | search | `BRAVE_SEARCH_API_KEY` | -- |
| **Weather** | get_weather | -- | -- |
| **DateTime** | current_time, convert_timezone, date_math | -- | -- |
| **VoiceResponse** | send_voice | `ELEVENLABS_API_KEY` | -- |

---

## FileSystem Tool

Sandboxed file operations within `~/.golemcore/sandbox`.

**Operations:**
- `read_file` -- Read file contents
- `write_file` -- Write content to file
- `list_directory` -- List directory contents
- `mkdir` -- Create directory
- `delete` -- Delete file or directory
- `send_file` -- Read binary file and send as attachment (up to 50MB)

**Security:**
- Path traversal blocked by `InjectionGuard`
- Cannot access files outside sandbox directory
- MIME type detection from file extension

---

## Shell Tool

Execute shell commands within the sandbox directory.

**Limits:**
- Default timeout: 30 seconds
- Maximum timeout: 300 seconds
- Working directory: `~/.golemcore/sandbox`

**Blocked commands:**
- `rm -rf /`, `rm -rf ~`
- `sudo su`, `su -`
- `mkfs`, `dd if=/dev/zero`
- `chmod -R 777 /`

**Security:** Commands filtered against blocklist. Path traversal detection prevents escaping sandbox.

---

## Browser Tool

Headless web browsing via Playwright.

**Modes:**
- `text` -- Extract page text content
- `html` -- Get rendered HTML
- `screenshot` -- Take page screenshot (returned as attachment)

**Features:**
- JavaScript rendering
- 30-second timeout (configurable)
- Screenshots sent as Telegram photos

**Enable:**
```bash
BROWSER_ENABLED=true
```

---

## BraveSearch Tool

Web search via Brave Search API.

**Enable:**
```bash
BRAVE_SEARCH_ENABLED=true
BRAVE_SEARCH_API_KEY=your-api-key
```

Free tier: 2000 queries/month at https://brave.com/search/api/

---

## Skill Management Tool

Create and manage skills dynamically via LLM tool calls.

**Operations:**
- `create_skill` -- Create with name, description, content
- `list_skills` -- List all available skills
- `get_skill` -- Get full skill content
- `delete_skill` -- Delete a skill

See [[Skills]] for details.

---

## Goal Management Tool

Manage autonomous goals and tasks. Used by [[Auto Mode]].

**Operations:**
- `create_goal` -- Create new goal
- `list_goals` -- List all goals with status
- `plan_tasks` -- Add tasks to a goal
- `update_task_status` -- Update task progress
- `write_diary` -- Write diary entry
- `complete_goal` -- Mark goal as completed

---

## DateTime Tool

Time and date operations.

**Operations:**
- `current_time` -- Get current time in any timezone
- `convert_timezone` -- Convert between timezones
- `date_math` -- Add/subtract days, hours, etc.

---

## Weather Tool

Weather data via Open-Meteo API (free, no API key needed).

---

## VoiceResponse Tool

LLM-initiated voice synthesis. Lets the LLM request that a response be delivered as voice audio.

**Operation:**
- `send_voice` -- Synthesize text to speech and send as voice message

**Enable:**
```bash
VOICE_ENABLED=true
ELEVENLABS_API_KEY=your-key
```

This is the secondary voice response mechanism. The primary mechanism is the voice prefix -- the LLM starts a response with a special prefix, which is auto-detected by `ResponseRoutingSystem`, stripped, and synthesized via TTS.

---

## MCP Integrations

MCP (Model Context Protocol) extends tools via external stdio-based servers. Configure via skill YAML frontmatter:

```yaml
mcp:
  command: npx -y @modelcontextprotocol/server-github
  env:
    GITHUB_PERSONAL_ACCESS_TOKEN: ${GITHUB_TOKEN}
```

**Popular MCP servers:**
- `@modelcontextprotocol/server-github` -- GitHub
- `@modelcontextprotocol/server-slack` -- Slack
- `@modelcontextprotocol/server-google-drive` -- Google Drive
- `@modelcontextprotocol/server-filesystem` -- Filesystem (advanced)

Tool discovery is automatic -- MCP server tools appear as native tools to the LLM.

See [[Skills]] for MCP configuration details.

---

## Tool Confirmation

Destructive operations can require user approval:

```bash
TOOL_CONFIRMATION_ENABLED=true
TOOL_CONFIRMATION_TIMEOUT=60  # seconds
```

`ToolConfirmationPolicy` determines which calls need confirmation. Fail-open: auto-approves if Telegram unavailable; timeout denies after 60s.

---

## Adding a New Tool

1. Create class in `tools/` implementing `ToolComponent`
2. Implement `getDefinition()` with JSON Schema, `execute()`, `isEnabled()`
3. Add config flag `bot.tools.<name>.enabled` in `application.properties`
4. Add tests
5. The tool auto-registers via Spring component scanning

```java
@Component
@RequiredArgsConstructor
public class MyTool implements ToolComponent {

    private final BotProperties properties;

    @Override
    public ToolDefinition getDefinition() {
        return ToolDefinition.builder()
            .name("my_tool")
            .description("What it does")
            .inputSchema(/* JSON Schema */)
            .build();
    }

    @Override
    public CompletableFuture<ToolResult> execute(Map<String, Object> params) {
        // Implementation
        return CompletableFuture.completedFuture(ToolResult.success(result));
    }

    @Override
    public boolean isEnabled() {
        return properties.getTools().getMyTool().isEnabled();
    }
}
```

---

## Tool Result Handling

- Results > 100K chars are truncated with a hint to "try a more specific query"
- Attachments (images, files) detected from tool results and sent as Telegram photos/documents
- Tool results added to conversation history as `role=tool` messages
