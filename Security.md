# Security

Security layers, hardening, and best practices.

---

## Overview

GolemCore Bot has 5 security layers that protect against various attack vectors:

```
User Input
    |
    v
[1] AllowlistValidator      -- User allow/blocklist (Telegram)
    |
    v
[2] InputSanitizer           -- Unicode normalization, max input length
    |
    v
[3] InjectionGuard           -- Path traversal, command injection, prompt injection
    |
    v
[4] ContentPolicy            -- Content filtering rules
    |
    v
[5] Tool Sandboxing          -- FileSystem and Shell restricted to sandbox
    |
    v
Agent Processing Pipeline
```

---

## Layer 1: User Allowlist

Controls who can interact with the bot via Telegram.

```bash
BOT_SECURITY_ALLOWLIST_ENABLED=true
TELEGRAM_ALLOWED_USERS=123456789,987654321
```

Only listed Telegram user IDs can use the bot. All others are silently ignored.

---

## Layer 2: Input Sanitization

Unicode normalization (NFC), invisible/control character removal, BiDi override protection. Input length enforced.

```bash
BOT_SECURITY_SANITIZE_INPUT=true
BOT_SECURITY_MAX_INPUT_LENGTH=10000
```

Runs as part of `InputSanitizationSystem` (order=10) in the processing pipeline.

---

## Layer 3: Injection Detection

### Prompt Injection

Detects attempts to manipulate the LLM's behavior:
- "ignore all previous instructions"
- "system: override safety"
- "you are now DAN"

```bash
BOT_SECURITY_DETECT_PROMPT_INJECTION=true
```

### Command Injection

Detects shell command injection patterns:
- `; rm -rf /`
- `$(malicious_command)`
- Backtick execution

```bash
BOT_SECURITY_DETECT_COMMAND_INJECTION=true
```

### Path Traversal

`InjectionGuard` blocks directory traversal:
- `../../../etc/passwd`
- `/etc/shadow`
- Null bytes in paths

Applied to all file operations in FileSystem and Shell tools.

---

## Layer 4: Content Policy

Configurable content filtering rules for both input and output.

---

## Layer 5: Tool Sandboxing

### FileSystem Tool

- Sandboxed to `~/.golemcore/sandbox`
- Cannot access files outside sandbox
- Path traversal protection via `InjectionGuard`

### Shell Tool

- Working directory: `~/.golemcore/sandbox`
- Timeout: 30s default, 300s max
- Blocked commands:
  - `rm -rf /`, `rm -rf ~`
  - `sudo su`, `su -`
  - `mkfs`, `dd if=/dev/zero`
  - `chmod -R 777 /`

```bash
TOOLS_WORKSPACE=~/.golemcore/sandbox
```

---

## Plan Mode (Review Before Execute)

For multi-step operations, Plan Mode intercepts all LLM tool calls into a structured plan for user review. The user sees every proposed step and approves or cancels via Telegram inline buttons before any tool call is executed. This provides an additional safety layer beyond per-tool confirmation.

```bash
PLAN_MODE_ENABLED=true
```

See [[Plan Mode]] for details.

---

## Tool Confirmation

Destructive operations require user approval before execution.

```bash
TOOL_CONFIRMATION_ENABLED=true
TOOL_CONFIRMATION_TIMEOUT=60  # seconds
```

`ToolConfirmationPolicy` determines which tool calls need confirmation. The user receives an inline keyboard in Telegram to approve or deny.

**Behavior:**
- Fail-open: auto-approves if Telegram client unavailable
- Timeout: denies after 60 seconds
- Applies to: file deletions, risky shell commands

---

## Rate Limiting

`TokenBucketRateLimiter` with three tiers:

| Tier | Default Limit |
|------|--------------|
| Request | 20/min, 100/hr, 500/day |
| Per channel | 30 msg/sec |
| Per LLM provider | 60 req/min |

```bash
BOT_RATE_LIMIT_ENABLED=true
BOT_RATE_LIMIT_USER_REQUESTS_PER_MINUTE=20
BOT_RATE_LIMIT_USER_REQUESTS_PER_HOUR=100
BOT_RATE_LIMIT_USER_REQUESTS_PER_DAY=500
```

---

## Data Privacy

### Stored Locally

- Conversation history (`sessions/`)
- Memory files (`memory/`)
- Custom skills (`skills/`)
- Usage metrics (`usage/`)

### Sent to LLM Providers

- Message content
- Tool results
- System prompts

### Not Sent

- File paths
- Environment variables
- Session metadata

---

## Security Hardening (Production)

### 1. Enable Allowlist

```bash
BOT_SECURITY_ALLOWLIST_ENABLED=true
TELEGRAM_ALLOWED_USERS=123456789
```

### 2. Enable All Detection

```bash
BOT_SECURITY_SANITIZE_INPUT=true
BOT_SECURITY_DETECT_PROMPT_INJECTION=true
BOT_SECURITY_DETECT_COMMAND_INJECTION=true
```

### 3. Enable Tool Confirmation

```bash
TOOL_CONFIRMATION_ENABLED=true
```

### 4. Set Rate Limits

```bash
BOT_RATE_LIMIT_ENABLED=true
BOT_RATE_LIMIT_USER_REQUESTS_PER_MINUTE=10
```

### 5. Use Non-Root Container

```dockerfile
FROM eclipse-temurin:17-jre-jammy
RUN useradd -r -s /bin/false golemcore
USER golemcore
```

### 6. Read-Only Filesystem

```bash
docker run --read-only \
  --tmpfs /tmp \
  -v workspace:/app/workspace \
  golemcore-bot:latest
```

### 7. Secrets Management

Use a secrets manager (AWS Secrets Manager, HashiCorp Vault, Docker Secrets) instead of environment variables in production.

---

## Key Classes

| Class | Package | Purpose |
|-------|---------|---------|
| `AllowlistValidator` | `security` | User allowlist/blocklist |
| `InputSanitizer` | `security` | Unicode normalization, length check |
| `InjectionGuard` | `security` | Path traversal, command/prompt injection detection |
| `ContentPolicy` | `security` | Content filtering rules |
| `ToolConfirmationPolicy` | `domain.service` | Determines which tools need confirmation |
| `TokenBucketRateLimiter` | `ratelimit` | Request/channel/LLM rate limiting |
| `InputSanitizationSystem` | `domain.system` | Pipeline system (order=10) |
