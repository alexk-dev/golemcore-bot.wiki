# Quick Start

Get GolemCore Bot running quickly (Docker or JAR) and configure it via the web dashboard.

---

## Prerequisites

- Docker (recommended) OR Java 17+ with Maven 3.x
- At least one LLM API key (OpenAI, Anthropic, or similar)

---

## Method 1: Docker (Recommended)

### 1. Clone & Build

```bash
git clone https://github.com/alexk-dev/golemcore-bot.git
cd golemcore-bot
./mvnw compile jib:dockerBuild
```

### 2. Run (Persist Workspace + Sandbox)

```bash
docker run -d \
  --name golemcore-bot \
  --shm-size=256m \
  --cap-add=SYS_ADMIN \
  -e STORAGE_PATH=/app/workspace \
  -e TOOLS_WORKSPACE=/app/sandbox \
  -v golemcore-bot-data:/app/workspace \
  -v golemcore-bot-sandbox:/app/sandbox \
  -p 8080:8080 \
  --restart unless-stopped \
  golemcore-bot:latest

docker logs -f golemcore-bot
```

Why the extra Docker flags?

- `--shm-size=256m` and `--cap-add=SYS_ADMIN` are needed for the browser tool (Playwright/Chromium) in containers.

### 3. Open Dashboard + Login

- Open `http://localhost:8080/dashboard`
- Username: `admin`
- On first start, the bot prints a temporary admin password in logs.

See [[Dashboard]] for the full dashboard guide.

### 4. Configure LLM Providers

In the dashboard Settings, set at least one provider API key (stored in `preferences/runtime-config.json`).

Example runtime config snippet:

```json
{
  "llm": {
    "providers": {
      "openai": { "apiKey": "sk-proj-..." },
      "anthropic": { "apiKey": "sk-ant-..." }
    }
  }
}
```

---

## First Conversation

Use the dashboard chat UI at `http://localhost:8080/dashboard`.

Slash commands work in chat (e.g. `/help`, `/skills`, `/status`).

| Command | Description |
|---------|-------------|
| `/help` | Show all available commands |
| `/skills` | List available skills |
| `/tools` | List enabled tools |
| `/status` | Show session info + usage stats |
| `/new` or `/reset` | Start new conversation |
| `/compact [N]` | Compact conversation history, keep last N messages |
| `/stop` | Stop the current run (interrupt) |
| `/tier [tier] [force]` | Set model tier (balanced/smart/coding/deep) |

---

## Telegram (Optional)

Enable Telegram in dashboard Settings (stored in runtime config):

- `telegram.enabled=true`
- `telegram.token=<bot token from @BotFather>`
- Add users to the allowlist (or use invite-only mode)

After saving settings, restart Telegram from the dashboard (or restart the container).

Send `/help` to your bot on Telegram to see available commands.

---

## Method 2: JAR (Alternative)

```bash
git clone https://github.com/alexk-dev/golemcore-bot.git
cd golemcore-bot
./mvnw clean package -DskipTests
java -jar target/golemcore-bot-0.1.0-SNAPSHOT.jar
```

Then open the dashboard at `http://localhost:8080/dashboard` and configure providers.

---

## Next Steps

- [[Dashboard]] -- Web UI for configuration and chat
- [[Configuration]] -- All settings explained
- [[Tools]] -- Built-in tools reference
- [[Skills]] -- Create custom skills and workflows
- [[Model Routing]] -- Tier-based model selection
- [[Deployment]] -- Production deployment guide
