# Quick Start

Get GolemCore Bot running quickly and configure it through the web dashboard.

## Prerequisites

- Docker
- at least one LLM API key
- optional for local builds or contributor workflows: Java 25+ and Maven 3.x
- optional for dashboard frontend development: Node.js 20.19+ and npm 10+

## Method 1: Run the published image

### 1. Run

```bash
docker pull ghcr.io/alexk-dev/golemcore-bot:latest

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
  ghcr.io/alexk-dev/golemcore-bot:latest

docker logs -f golemcore-bot
```

Why the extra Docker flags?

- `--shm-size=256m` and `--cap-add=SYS_ADMIN` are needed for the browser tool and Playwright inside containers.

### 2. Open Dashboard and Login

- Open `http://localhost:8080/dashboard`
- Username: `admin`
- On first start, the bot prints a temporary admin password in logs

Useful routes after login:

- Chat: `http://localhost:8080/dashboard/chat`
- Setup: `http://localhost:8080/dashboard/setup`
- Settings: `http://localhost:8080/dashboard/settings`
- Scheduler: `http://localhost:8080/dashboard/scheduler`
- Embedded IDE: `http://localhost:8080/dashboard/ide`
- Sessions: `http://localhost:8080/dashboard/sessions`
- Logs: `http://localhost:8080/dashboard/logs`

See [[Dashboard]] for full details.

### 3. Configure LLM Providers

Open `http://localhost:8080/dashboard/setup` or go directly to `Settings -> LLM Providers`.

Set at least one provider API key and API type in `preferences/runtime-config.json`.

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

Then finish the routing flow:

1. `Settings -> Model Catalog` if you want to edit or discover model definitions from a provider API
2. `Settings -> Model Router` to assign the routing and tier models the bot will actually use

Optional next steps:

- `Plugin Marketplace` to install official integrations such as browser, search, mail, weather, LightRAG, and voice providers
- `Auto Mode` plus `/dashboard/scheduler` to create cron-based autonomous runs for goals and tasks
- `Hive` to join the GolemCore control plane for inspection and control flows
- skills with MCP-backed tooling for GitHub or custom integrations

## First Conversation

Use the dashboard chat UI.

Common commands:

- `/help`
- `/skills`
- `/tools`
- `/status`
- `/new`
- `/compact`
- `/tier`
- `/model`

## Telegram

Enable Telegram in dashboard settings:

- `telegram.enabled=true`
- `telegram.token=<bot token>`
- configure allowlist or invite-only mode

After saving, restart Telegram from the dashboard or restart the container.

## Method 2: Build the Docker image locally

```bash
git clone https://github.com/alexk-dev/golemcore-bot.git
cd golemcore-bot
./mvnw compile jib:dockerBuild
```

Then run the same Docker command from Method 1, replacing the image reference with `golemcore-bot:latest`.

## Method 3: Run as a JAR

```bash
git clone https://github.com/alexk-dev/golemcore-bot.git
cd golemcore-bot
./mvnw clean package -DskipTests
java -jar target/*.jar
```

Then open `http://localhost:8080/dashboard` and complete setup.

## Optional: Run Dashboard Frontend Locally

```bash
cd dashboard
npm install
npm run dev
```

Vite proxies API requests to `http://localhost:8080`.

## Next Steps

- [[Dashboard]]
- [[Configuration]]
- [[Tools]]
- [[Skills]]
- [[Model Routing]]
- [[Hive Integration]]
- [[Deployment]]
