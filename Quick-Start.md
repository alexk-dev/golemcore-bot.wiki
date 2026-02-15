# Quick Start

Get GolemCore Bot running in 5 minutes.

## Prerequisites

- Docker (recommended) OR Java 17+ with Maven 3.x
- At least one LLM API key (OpenAI, Anthropic, or Google)

---

## Installation

### Method 1: Docker (Recommended)

#### 1. Clone & Build Image

```bash
git clone https://github.com/your-org/golemcore-bot.git
cd golemcore-bot

# Build Docker image with Jib (no Docker daemon needed)
./mvnw compile jib:dockerBuild
```

#### 2. Configure LLM Provider

Choose any provider:

```bash
# OpenAI
export OPENAI_API_KEY=sk-proj-your-key-here

# OR Anthropic
export ANTHROPIC_API_KEY=sk-ant-your-key-here

# OR Google
export GOOGLE_API_KEY=your-key-here
```

#### 3. Run Container

```bash
docker run -d \
  --name golemcore-bot \
  -e OPENAI_API_KEY \
  -v golemcore-bot-data:/app/workspace \
  -p 8080:8080 \
  --restart unless-stopped \
  golemcore-bot:latest

# Check logs
docker logs -f golemcore-bot
```

### Method 2: JAR (Alternative)

```bash
# Clone & Build
git clone https://github.com/your-org/golemcore-bot.git
cd golemcore-bot
./mvnw clean package -DskipTests

# Configure LLM
export OPENAI_API_KEY=sk-proj-...

# Run
java -jar target/golemcore-bot-0.1.0-SNAPSHOT.jar
```

---

## Your First Conversation

### Telegram Mode

```bash
# Get bot token from @BotFather on Telegram
docker run -d \
  --name golemcore-bot \
  -e OPENAI_API_KEY=sk-... \
  -e TELEGRAM_ENABLED=true \
  -e TELEGRAM_BOT_TOKEN=123456:ABC-DEF... \
  -e TELEGRAM_ALLOWED_USERS=123456789 \
  -v golemcore-bot-data:/app/workspace \
  golemcore-bot:latest
```

Send `/help` to your bot on Telegram to see available commands.

---

## Essential Commands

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
| `/settings` | Change language (Telegram only) |

See [[Commands]] for the full list including auto mode commands.

---

## Enable Advanced Features

### Model Tier Management

Control which model handles your requests. See [[Model Routing]] for tier priority and skill overrides.

```bash
# In chat:
/tier coding             # Switch to coding-optimized model
/tier smart force        # Lock to smart model (ignores skill overrides)
```

Skills can also declare a preferred tier via `model_tier` in their YAML frontmatter.

### Web Search (Brave)

```bash
docker run -d \
  -e OPENAI_API_KEY=sk-... \
  -e BRAVE_SEARCH_ENABLED=true \
  -e BRAVE_SEARCH_API_KEY=your-brave-api-key \
  -v golemcore-bot-data:/app/workspace \
  golemcore-bot:latest
```

Get free API key: https://brave.com/search/api/ (2000 queries/month)

### Auto Mode (Autonomous Goals)

Enables the bot to work independently on long-term goals. See [[Auto Mode]] for the full tick cycle and goal management.

```bash
docker run -d \
  -e OPENAI_API_KEY=sk-... \
  -e AUTO_MODE_ENABLED=true \
  -e AUTO_MODE_INTERVAL=15 \
  -v golemcore-bot-data:/app/workspace \
  golemcore-bot:latest
```

---

## Docker Compose (All Features)

```yaml
version: '3.8'
services:
  golemcore-bot:
    image: golemcore-bot:latest
    container_name: golemcore-bot
    restart: unless-stopped
    environment:
      OPENAI_API_KEY: ${OPENAI_API_KEY}
      TELEGRAM_ENABLED: true
      TELEGRAM_BOT_TOKEN: ${TELEGRAM_BOT_TOKEN}
      TELEGRAM_ALLOWED_USERS: ${TELEGRAM_ALLOWED_USERS}
      BRAVE_SEARCH_ENABLED: true
      BRAVE_SEARCH_API_KEY: ${BRAVE_SEARCH_API_KEY}
      AUTO_MODE_ENABLED: true
      AUTO_MODE_INTERVAL: 15
    volumes:
      - ./workspace:/app/workspace
      - ./sandbox:/app/sandbox
    ports:
      - "8080:8080"
```

```bash
docker-compose up -d
```

---

## Troubleshooting

### "LLM provider not configured"

Set any LLM provider API key:
```bash
docker run -e OPENAI_API_KEY=sk-... golemcore-bot:latest
```

### "Rate limit exceeded"

Adjust limits:
```bash
docker run -e BOT_RATE_LIMIT_USER_REQUESTS_PER_MINUTE=10 ...
```

### Container won't start

Check logs:
```bash
docker logs golemcore-bot
```

Common issues: missing API key, port 8080 already in use, volume permission issues.

---

## Next Steps

- [[Configuration]] -- All settings explained
- [[Skills]] -- Create custom skills
- [[Tools]] -- Use built-in tools
- [[Deployment]] -- Production deployment
