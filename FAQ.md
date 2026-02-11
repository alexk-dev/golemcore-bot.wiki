# FAQ

Frequently asked questions about GolemCore Bot.

---

## General

### What is GolemCore Bot?

An AI assistant framework with intelligent skill routing, multi-LLM support, and autonomous execution capabilities. Built with Spring Boot, designed for extensibility and production use.

### Who is this for?

- **Developers** building AI-powered applications
- **Teams** needing a customizable AI assistant
- **Enterprises** requiring multi-LLM support with security controls
- **Researchers** experimenting with agentic AI architectures

### What makes it different?

1. **Manual Tier Management** -- `/tier` command, `set_tier` tool, skill `model_tier` override
2. **Dynamic Model Tier Selection** -- Automatic escalation based on task
3. **Plan Mode** -- Review-before-execute workflow with Telegram approval UI
4. **MCP Protocol Support** -- Connect stdio-based tool servers
5. **Auto Mode** -- Autonomous goal-driven execution
6. **Context Overflow Protection** -- Smart truncation for 50K+ token conversations
7. **Production-ready** -- Security layers, rate limiting, monitoring

---

## Installation & Setup

### Do I need Docker?

**Recommended but not required.** With Jib, you can build Docker images without a Docker daemon:

```bash
./mvnw compile jib:dockerBuild
```

Without Docker, use Java 17+ directly:
```bash
java -jar target/golemcore-bot-0.1.0-SNAPSHOT.jar
```

### Which LLM provider should I use?

**Supported:** OpenAI, Anthropic, Google, custom OpenAI-compatible endpoints.

You can mix providers across tiers:
```bash
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
BOT_ROUTER_SMART_MODEL=anthropic/claude-opus-4-6
```

### Can I run without Telegram?

**Yes** -- CLI mode is default. No Telegram token needed.

### How much does it cost?

- **LLM API calls** -- Pay-per-token (varies by provider)
- **GolemCore Bot** -- Free (Apache 2.0)
- **Most tools** -- Free (filesystem, shell, datetime, weather)
- **Optional paid:** Brave Search (free tier: 2000/month), ElevenLabs TTS

**Cost control:** Rate limits, auto-compaction, tier-based routing, `/status` monitoring.

---

## Features

### How does model tier selection work?

The bot has 4 model tiers (balanced, smart, coding, deep) with different models and reasoning levels. Tier is set via:
1. `/tier <tier> [force]` -- user command
2. `set_tier` -- LLM-initiated tool call
3. Skill `model_tier` -- active skill preference
4. `DynamicTierSystem` -- automatic upgrade to coding on code activity

Priority: force+user > skill model_tier > user preference > balanced. See [[Model Routing]].

### What is "plan mode"?

Review-before-execute workflow. LLM proposes tool calls, they're intercepted into a structured plan, user reviews and approves via Telegram inline buttons, then the plan executes step-by-step. Useful for controlling destructive multi-step operations. See [[Plan Mode]].

### What is "auto mode"?

Autonomous goal execution. User creates goals, bot plans tasks, works on them every N minutes. See [[Auto Mode]].

### What is MCP?

Model Context Protocol -- connects AI to external tools via stdio (GitHub, Slack, Google Drive, etc.). See [[Skills]] and [[Tools]].

### Does it support voice?

**Yes** (experimental): ElevenLabs for both STT (Scribe) and TTS. No FFmpeg needed.

### Can it browse the web?

**Yes** via `BrowserTool` with Playwright. Modes: text, html, screenshot.

---

## Usage

### How do I create custom skills?

**Via LLM:**
```
You: Create a skill called "code-reviewer" for reviewing Python code
```

**Manual:** Create `workspace/skills/code-reviewer/SKILL.md`. See [[Skills]].

### Can the bot execute shell commands?

**Yes**, sandboxed to `~/.golemcore/sandbox`. Dangerous commands blocked, timeouts enforced, user confirmation for risky operations. See [[Security]].

### How do I reset the conversation?

```
/new
```

Clears session messages. Memory files preserved.

### How do I check LLM usage?

```
/status
```

Shows tokens, costs, models used in last 24h.

---

## Troubleshooting

### "Rate limit exceeded"

Adjust limits:
```bash
BOT_RATE_LIMIT_USER_REQUESTS_PER_MINUTE=10
```

### "Context too long"

Enable auto-compaction (on by default):
```bash
BOT_AUTO_COMPACT_ENABLED=true
BOT_AUTO_COMPACT_MAX_CONTEXT_TOKENS=50000
```

Manual fix: `/compact 10`

### Tool confirmation timeout

Increase timeout:
```bash
TOOL_CONFIRMATION_TIMEOUT=120
```

### Skills not loading

1. Check directory: `ls ~/.golemcore/workspace/skills/`
2. Verify SKILL.md format (YAML frontmatter between `---`)
3. Enable: `BOT_SKILLS_ENABLED=true`
4. Debug: `LOGGING_LEVEL_ME_GOLEMCORE_BOT=DEBUG`

### MCP server won't start

1. Test command: `npx -y @modelcontextprotocol/server-github --version`
2. Check env vars in skill frontmatter
3. Increase timeout: `BOT_MCP_DEFAULT_STARTUP_TIMEOUT=60`
4. Debug logs: `LOGGING_LEVEL_ME_GOLEMCORE_BOT=DEBUG`

---

## Security

### Is my data stored locally?

**Yes** -- sessions, memory, skills all stored locally. Sent to LLM providers: message content, tool results, system prompts. See [[Security]].

### Can I use this in production?

**Yes** -- designed for production with security layers, rate limiting, monitoring. See [[Deployment]] and [[Security]].

### How do I restrict access?

```bash
BOT_SECURITY_ALLOWLIST_ENABLED=true
TELEGRAM_ALLOWED_USERS=123456789
```

---

## Performance

### Typical response times

- **Balanced tier:** 1s - 3s
- **Deep tier:** 5s - 15s
- **Coding tier:** 3s - 10s
- **With tools:** +1-5s per tool call

### Can I disable features for speed?

```bash
RAG_ENABLED=false
MCP_ENABLED=false
BOT_AGENT_MAX_ITERATIONS=10
```

---

## Development

### How do I add a new tool?

1. Create class implementing `ToolComponent` in `tools/`
2. Add config: `bot.tools.<name>.enabled`
3. Add tests

See [[Tools]] and [[Coding Guide]].

### How do I add a new LLM provider?

1. Implement `LlmProviderAdapter`
2. Register in `LlmAdapterFactory`
3. Add config

See [[Contributing]].

---

## Licensing

### Can I use this commercially?

**Yes** -- Apache 2.0 allows commercial use, modification, distribution. Must include LICENSE and NOTICE files.

### Do I need to open-source my modifications?

**No** -- Apache 2.0 does not require sharing modifications.
