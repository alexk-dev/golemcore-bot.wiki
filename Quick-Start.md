# Quick Start

Get GolemCore Bot running quickly (Docker or JAR) and configure it via the web dashboard.

## Prerequisites

- Docker (recommended) OR Java 25+ with Maven 3.x
- At least one LLM API key (OpenAI, Anthropic, Google, or compatible)
- Optional for local dashboard frontend development: Node.js 20.19+ and npm 10+

## Method 1: Docker (Recommended)

### 1. Clone and Build

```bash
git clone https://github.com/alexk-dev/golemcore-bot.git
cd golemcore-bot
./mvnw compile jib:dockerBuild
```

### 2. Run (Persist Workspace and Sandbox)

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

Why `--shm-size` and `--cap-add`?

- Browser tool (Playwright/Chromium) in containers needs `--shm-size=256m` and `--cap-add=SYS_ADMIN`.

### 3. Open Dashboard and Login

- Open `http://localhost:8080/dashboard`
- Username: `admin`
- On first start, temporary admin password is printed in logs
- Optional: preset password via `BOT_DASHBOARD_ADMIN_PASSWORD`

Useful routes after login:

- Chat: `http://localhost:8080/dashboard/chat`
- Embedded IDE: `http://localhost:8080/dashboard/ide`
- Sessions: `http://localhost:8080/dashboard/sessions`
- Logs: `http://localhost:8080/dashboard/logs`

See [[Dashboard]] for full details.

### 4. Configure LLM Providers

In Settings, configure provider API keys and API types (persisted to `preferences/runtime-config.json`).

Note: chat is locked until startup setup is complete; the dashboard will guide you via `/dashboard/setup`.

Example:

```json
{
  "llm": {
    "providers": {
      "openai": { "apiKey": "sk-proj-...", "apiType": "openai" },
      "anthropic": { "apiKey": "sk-ant-...", "apiType": "anthropic" },
      "google": { "apiKey": "AIza...", "apiType": "gemini" }
    }
  }
}
```

## First Conversation

Use the dashboard chat UI and try `/help`.

Common commands:

- `/help`
- `/skills`
- `/tools`
- `/status`
- `/new` or `/reset`
- `/compact [N]`
- `/stop`
- `/tier [tier] [force]`

## Telegram (Optional)

Enable Telegram in dashboard settings:

- `telegram.enabled=true`
- `telegram.token=<bot token>`
- Configure allowlist or invite-only mode

After saving, restart Telegram from dashboard (or restart container).

## Method 2: JAR (Alternative)

```bash
git clone https://github.com/alexk-dev/golemcore-bot.git
cd golemcore-bot
./mvnw clean package -DskipTests
java -jar target/*.jar
```

Then open `http://localhost:8080/dashboard` and configure providers.

## Optional: Run Dashboard Frontend Locally

Use this mode when you work on dashboard UI code.

```bash
cd dashboard
npm install
npm run dev
```

Vite runs with API proxying to `http://localhost:8080` (backend should be running).

## Next Steps

- [[Dashboard]]
- [[Configuration]]
- [[Tools]]
- [[Skills]]
- [[Model Routing]]
- [[Deployment]]
