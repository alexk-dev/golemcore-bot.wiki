# Configuration

Comprehensive guide to configuring GolemCore Bot.

## Configuration Methods

| Method | Priority | Best For |
|--------|----------|----------|
| Environment variables | Highest | Docker, production |
| `application.properties` | Lower | Build-time defaults |

---

## Model Configuration

> **Deep dive:** See [[Model Routing]] for the full end-to-end flow, dynamic tier upgrades, and debugging tips.

### Model Tiers

The bot selects models based on task complexity:

```bash
# Balanced tier (greetings, general questions, summarization — default/fallback)
BOT_ROUTER_DEFAULT_MODEL=openai/gpt-5.1
BOT_ROUTER_DEFAULT_MODEL_REASONING=medium

# Smart tier (complex analysis, architecture decisions)
BOT_ROUTER_SMART_MODEL=openai/gpt-5.1
BOT_ROUTER_SMART_MODEL_REASONING=high

# Coding tier (code generation, debugging, refactoring)
BOT_ROUTER_CODING_MODEL=openai/gpt-5.2
BOT_ROUTER_CODING_MODEL_REASONING=medium

# Deep tier (PhD-level reasoning: proofs, scientific analysis, deep calculations)
BOT_ROUTER_DEEP_MODEL=openai/gpt-5.2
BOT_ROUTER_DEEP_MODEL_REASONING=xhigh
```

### Dynamic Tier Escalation

Automatically upgrade to coding tier when code activity detected:

```bash
BOT_ROUTER_DYNAMIC_TIER_ENABLED=true
```

### Multi-Provider Setup

Mix different LLM providers across tiers:

```bash
OPENAI_API_KEY=sk-proj-...
ANTHROPIC_API_KEY=sk-ant-...
BOT_ROUTER_DEFAULT_MODEL=openai/gpt-5.1
BOT_ROUTER_SMART_MODEL=anthropic/claude-opus-4-6
BOT_ROUTER_CODING_MODEL=openai/gpt-5.2
BOT_ROUTER_DEEP_MODEL=openai/gpt-5.2
```

### Custom Endpoints

```bash
BOT_LLM_PROVIDER=custom
CUSTOM_LLM_API_URL=https://your-llm.com/v1
CUSTOM_LLM_API_KEY=your-key
```

Must be OpenAI-compatible API.

---

## Skill Routing

> **Deep dive:** See [[Model Routing]] for the 3-stage routing pipeline.

```bash
# Enable hybrid routing
SKILL_MATCHER_ENABLED=true

# Semantic search
BOT_ROUTER_SKILL_MATCHER_EMBEDDING_MODEL=text-embedding-3-small
BOT_ROUTER_SKILL_MATCHER_SEMANTIC_SEARCH_TOP_K=5
BOT_ROUTER_SKILL_MATCHER_SEMANTIC_SEARCH_MIN_SCORE=0.6

# LLM classifier
BOT_ROUTER_SKILL_MATCHER_CLASSIFIER_MODEL=openai/gpt-5-mini
BOT_ROUTER_SKILL_MATCHER_SKIP_CLASSIFIER_THRESHOLD=0.95

# Cache
BOT_ROUTER_SKILL_MATCHER_CACHE_TTL_MINUTES=60
```

---

## Storage

### Local Workspace

```bash
STORAGE_PATH=/path/to/workspace  # default: ~/.golemcore/workspace
```

Structure:
```
workspace/
+-- sessions/     # Conversation history
+-- memory/       # Long-term memory
+-- skills/       # Custom skills
+-- usage/        # LLM usage logs
+-- preferences/  # User settings
```

### Sandbox (Tools)

```bash
TOOLS_WORKSPACE=/path/to/sandbox  # default: ~/.golemcore/sandbox
```

FileSystem and Shell tools operate only within this directory.

---

## Security

### Input Sanitization

```bash
BOT_SECURITY_SANITIZE_INPUT=true
BOT_SECURITY_MAX_INPUT_LENGTH=10000
BOT_SECURITY_DETECT_PROMPT_INJECTION=true
BOT_SECURITY_DETECT_COMMAND_INJECTION=true
```

### User Allowlist (Telegram)

```bash
BOT_SECURITY_ALLOWLIST_ENABLED=true
TELEGRAM_ALLOWED_USERS=123456789,987654321
```

### Tool Confirmation

```bash
TOOL_CONFIRMATION_ENABLED=true
TOOL_CONFIRMATION_TIMEOUT=60  # seconds
```

User must approve destructive operations.

---

## Rate Limiting

```bash
# Request Limits
BOT_RATE_LIMIT_USER_REQUESTS_PER_MINUTE=20
BOT_RATE_LIMIT_USER_REQUESTS_PER_HOUR=100
BOT_RATE_LIMIT_USER_REQUESTS_PER_DAY=500

# Per-Channel
BOT_RATE_LIMIT_CHANNEL_MESSAGES_PER_SECOND=30

# Per-LLM
BOT_RATE_LIMIT_LLM_REQUESTS_PER_MINUTE=60
```

---

## Auto-Compaction

Prevents context overflow:

```bash
BOT_AUTO_COMPACT_ENABLED=true
BOT_AUTO_COMPACT_MAX_CONTEXT_TOKENS=50000
BOT_AUTO_COMPACT_KEEP_LAST_MESSAGES=20
BOT_AUTO_COMPACT_SYSTEM_PROMPT_OVERHEAD_TOKENS=8000
BOT_AUTO_COMPACT_CHARS_PER_TOKEN=3.5
BOT_AUTO_COMPACT_MAX_TOOL_RESULT_CHARS=100000
```

---

## MCP (Model Context Protocol)

```bash
MCP_ENABLED=true
BOT_MCP_DEFAULT_STARTUP_TIMEOUT=30   # seconds
BOT_MCP_DEFAULT_IDLE_TIMEOUT=5       # minutes
```

Per-skill configuration in SKILL.md:

```yaml
mcp:
  command: npx -y @modelcontextprotocol/server-github
  env:
    GITHUB_PERSONAL_ACCESS_TOKEN: ${GITHUB_TOKEN}
  startup_timeout: 30
  idle_timeout: 10
```

---

## RAG (Long-term Memory)

> **Deep dive:** See [[RAG Integration]] for the indexing/retrieval pipeline and LightRAG server setup.

```bash
RAG_ENABLED=true
RAG_URL=http://localhost:9621
RAG_API_KEY=your-api-key                 # optional
BOT_RAG_QUERY_MODE=hybrid               # local/global/hybrid/naive
BOT_RAG_MAX_CONTEXT_TOKENS=2000
BOT_RAG_TIMEOUT_SECONDS=10
BOT_RAG_INDEX_MIN_LENGTH=50
```

---

## Plan Mode

Review-before-execute workflow. LLM tool calls are intercepted into a structured plan for user approval.

```bash
PLAN_MODE_ENABLED=true
BOT_PLAN_MAX_PLANS=5                       # Max concurrent active plans
BOT_PLAN_MAX_STEPS=50                      # Max steps per plan
BOT_PLAN_STOP_ON_FAILURE=true              # Stop execution on step failure
BOT_PLAN_DEFAULT_MODEL_TIER=smart          # Default model tier for plans
```

**Usage:** `/plan on smart` → send request → LLM proposes tool calls (intercepted) → approve via Telegram buttons → plan executes.

See [[Plan Mode]] for details.

---

## Auto Mode

> **Deep dive:** See [[Auto Mode]] for the tick cycle, goal/task lifecycle, and diary.

```bash
AUTO_MODE_ENABLED=true
AUTO_MODE_INTERVAL=15                    # minutes
BOT_AUTO_MAX_GOALS=3
BOT_AUTO_MODEL_TIER=default
BOT_AUTO_NOTIFY_MILESTONES=true
```

---

## Voice (ElevenLabs STT + TTS)

ElevenLabs provides both speech-to-text and text-to-speech. No FFmpeg needed.

```bash
VOICE_ENABLED=true
ELEVENLABS_API_KEY=your-key-here
ELEVENLABS_VOICE_ID=21m00Tcm4TlvDq8ikWAM        # Default voice
ELEVENLABS_TTS_MODEL=eleven_multilingual_v2       # TTS model (29+ languages)
ELEVENLABS_STT_MODEL=scribe_v1                    # STT model
ELEVENLABS_SPEED=1.0                              # Speech speed

# Telegram
BOT_VOICE_TELEGRAM_RESPOND_WITH_VOICE=true
BOT_VOICE_TELEGRAM_TRANSCRIBE_INCOMING=true
```

**Voice response mechanisms:**
- **Primary:** LLM starts response with voice prefix -- auto-detected, stripped, synthesized
- **Secondary:** `send_voice` tool for explicit voice output

---

## Email (IMAP + SMTP)

Read and send email via IMAP/SMTP. Credentials are hidden from the LLM (single-account design).

### IMAP (Reading)

```bash
IMAP_TOOL_ENABLED=true
MAIL_IMAP_HOST=imap.example.com
MAIL_IMAP_PORT=993
MAIL_IMAP_USERNAME=user@example.com
MAIL_IMAP_PASSWORD=app-password
MAIL_IMAP_SECURITY=ssl              # ssl | starttls | none
MAIL_IMAP_SSL_TRUST=                # "" = strict, "*" = trust all, "host1 host2" = specific
MAIL_IMAP_CONNECT_TIMEOUT=10000     # ms
MAIL_IMAP_READ_TIMEOUT=30000        # ms
MAIL_IMAP_MAX_BODY_LENGTH=50000     # chars
MAIL_IMAP_DEFAULT_MESSAGE_LIMIT=20
```

### SMTP (Sending)

```bash
SMTP_TOOL_ENABLED=true
MAIL_SMTP_HOST=smtp.example.com
MAIL_SMTP_PORT=587
MAIL_SMTP_USERNAME=user@example.com
MAIL_SMTP_PASSWORD=app-password
MAIL_SMTP_SECURITY=starttls         # ssl | starttls | none
MAIL_SMTP_SSL_TRUST=                # "" = strict, "*" = trust all, "host1 host2" = specific
MAIL_SMTP_CONNECT_TIMEOUT=10000     # ms
MAIL_SMTP_READ_TIMEOUT=30000        # ms
```

### SSL Trust

The `ssl-trust` property maps directly to Jakarta Mail's `ssl.trust` setting:
- `""` (default) -- strict certificate verification
- `"*"` -- trust all certificates (useful for mail bridges with self-signed certs)
- `"localhost"` or `"host1 host2"` -- trust only specific hosts (space-separated)

---

## Streaming

```bash
BOT_STREAMING_ENABLED=true
BOT_STREAMING_CHUNK_DELAY_MS=50
BOT_STREAMING_TYPING_INDICATOR=true
```

---

## Logging

```bash
LOGGING_LEVEL_ME_GOLEMCORE_BOT=INFO      # DEBUG, INFO, WARN, ERROR
LOGGING_LEVEL_DEV_LANGCHAIN4J=DEBUG
```

Production recommendation: `INFO` for bot, `WARN` for LangChain4j.

---

## Performance Tuning

### HTTP Client

```bash
BOT_HTTP_CONNECT_TIMEOUT=10000           # ms
BOT_HTTP_READ_TIMEOUT=60000              # ms
BOT_HTTP_WRITE_TIMEOUT=60000             # ms
BOT_HTTP_MAX_IDLE_CONNECTIONS=5
BOT_HTTP_KEEP_ALIVE_DURATION=300000      # 5 minutes
```

### Agent Loop

```bash
BOT_AGENT_MAX_ITERATIONS=20
```

Lower = faster but may not complete complex tasks. Higher = more capable but slower.

---

## Environment-Specific Configs

### Development

```bash
BOT_SECURITY_ALLOWLIST_ENABLED=false
BOT_RATE_LIMIT_ENABLED=false
LOGGING_LEVEL_ME_GOLEMCORE_BOT=DEBUG
```

### Production

```bash
BOT_SECURITY_ALLOWLIST_ENABLED=true
BOT_RATE_LIMIT_ENABLED=true
TOOL_CONFIRMATION_ENABLED=true
LOGGING_LEVEL_ME_GOLEMCORE_BOT=INFO
```

### Testing

```bash
SKILL_MATCHER_ENABLED=false
RAG_ENABLED=false
AUTO_MODE_ENABLED=false
MCP_ENABLED=false
```

---

## Advanced: models.json

Edit `models.json` in working directory to add custom models:

```json
{
  "models": {
    "custom/my-model": {
      "provider": "custom",
      "reasoningRequired": false,
      "supportsTemperature": true,
      "maxInputTokens": 32000
    }
  }
}
```

Then reference in config:
```bash
BOT_ROUTER_DEFAULT_MODEL=custom/my-model
```

See [[Model Routing]] for the full models.json reference.

---

## Configuration Validation

Check active configuration:
```
/status
```

Shows active model tier, enabled tools, rate limit status, and LLM usage (24h).
