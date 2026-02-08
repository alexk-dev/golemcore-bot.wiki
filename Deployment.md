# Deployment

Production deployment guide for GolemCore Bot.

---

## Deployment Options

| Method | Best For |
|--------|----------|
| **Docker** | Containerized deployment (recommended) |
| **Docker Compose** | Multi-container orchestration (production) |
| **JAR + systemd** | Linux service |

---

## Docker Deployment

### Build Image (Jib)

```bash
# Build to local Docker daemon
./mvnw compile jib:dockerBuild

# Or push directly to registry (no Docker daemon needed)
./mvnw compile jib:build -Djib.to.image=ghcr.io/your-org/golemcore-bot:latest
```

### Run Container

```bash
docker run -d \
  --name golemcore-bot \
  -e OPENAI_API_KEY=sk-proj-... \
  -e TELEGRAM_ENABLED=true \
  -e TELEGRAM_BOT_TOKEN=... \
  -e TELEGRAM_ALLOWED_USERS=... \
  -v golemcore-bot-data:/app/workspace \
  -p 8080:8080 \
  --restart unless-stopped \
  golemcore-bot:latest
```

---

## Docker Compose (Production)

```yaml
version: '3.8'
services:
  golemcore-bot:
    image: golemcore-bot:latest
    container_name: golemcore-bot
    restart: unless-stopped
    environment:
      # LLM Provider
      OPENAI_API_KEY: ${OPENAI_API_KEY:-}
      ANTHROPIC_API_KEY: ${ANTHROPIC_API_KEY:-}

      # Telegram
      TELEGRAM_ENABLED: ${TELEGRAM_ENABLED:-false}
      TELEGRAM_BOT_TOKEN: ${TELEGRAM_BOT_TOKEN:-}
      TELEGRAM_ALLOWED_USERS: ${TELEGRAM_ALLOWED_USERS:-}

      # Model routing
      BOT_ROUTER_FAST_MODEL: ${BOT_ROUTER_FAST_MODEL:-openai/gpt-5.1}
      BOT_ROUTER_CODING_MODEL: ${BOT_ROUTER_CODING_MODEL:-openai/gpt-5.2}

      # Security
      BOT_SECURITY_ALLOWLIST_ENABLED: true
      TOOL_CONFIRMATION_ENABLED: true

      # Logging
      LOGGING_LEVEL_ME_GOLEMCORE_BOT: INFO
      LOGGING_LEVEL_DEV_LANGCHAIN4J: WARN
    volumes:
      - ./workspace:/app/workspace
      - ./sandbox:/app/sandbox
    ports:
      - "8080:8080"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  # Optional: LightRAG for long-term memory
  lightrag:
    image: lightrag/lightrag:latest
    restart: unless-stopped
    ports:
      - "9621:9621"
    volumes:
      - lightrag-data:/app/data

volumes:
  lightrag-data:
```

```bash
docker-compose up -d
```

---

## JAR + systemd

### 1. Build

```bash
./mvnw clean package -DskipTests
```

### 2. Create systemd Service

`/etc/systemd/system/golemcore-bot.service`:

```ini
[Unit]
Description=GolemCore Bot
After=network.target

[Service]
Type=simple
User=golemcore
WorkingDirectory=/opt/golemcore-bot
ExecStart=/usr/bin/java -Xmx2G -jar /opt/golemcore-bot/golemcore-bot.jar
Restart=on-failure
RestartSec=10s
EnvironmentFile=/opt/golemcore-bot/.env

[Install]
WantedBy=multi-user.target
```

### 3. Install

```bash
# Create user
sudo useradd -r -s /bin/false golemcore

# Create directories
sudo mkdir -p /opt/golemcore-bot
sudo chown golemcore:golemcore /opt/golemcore-bot

# Copy JAR
sudo cp target/golemcore-bot-0.1.0-SNAPSHOT.jar /opt/golemcore-bot/golemcore-bot.jar

# Create .env file with API keys
sudo nano /opt/golemcore-bot/.env

# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable golemcore-bot
sudo systemctl start golemcore-bot

# Check status
sudo systemctl status golemcore-bot
sudo journalctl -u golemcore-bot -f
```

---

## Production Environment Variables

```bash
# === LLM PROVIDER ===
OPENAI_API_KEY=sk-proj-...
ANTHROPIC_API_KEY=sk-ant-...

# === TELEGRAM ===
TELEGRAM_ENABLED=true
TELEGRAM_BOT_TOKEN=123456:ABC-DEF...
TELEGRAM_ALLOWED_USERS=123456789

# === SECURITY ===
BOT_SECURITY_ALLOWLIST_ENABLED=true
TOOL_CONFIRMATION_ENABLED=true
BOT_RATE_LIMIT_ENABLED=true

# === MODEL ROUTING ===
BOT_ROUTER_FAST_MODEL=openai/gpt-5.1
BOT_ROUTER_CODING_MODEL=openai/gpt-5.2
BOT_ROUTER_DYNAMIC_TIER_ENABLED=true

# === STORAGE ===
STORAGE_PATH=/app/workspace
TOOLS_WORKSPACE=/app/sandbox

# === LOGGING ===
LOGGING_LEVEL_ME_GOLEMCORE_BOT=INFO
LOGGING_LEVEL_DEV_LANGCHAIN4J=WARN

# === PERFORMANCE ===
BOT_AUTO_COMPACT_ENABLED=true
BOT_AUTO_COMPACT_MAX_CONTEXT_TOKENS=50000
```

---

## Monitoring

### Health Check

```bash
curl http://localhost:8080/actuator/health
# {"status": "UP"}
```

### Prometheus Metrics

Add dependencies:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

Enable:
```properties
management.endpoints.web.exposure.include=health,metrics,prometheus
```

Scrape: `curl http://localhost:8080/actuator/prometheus`

### Structured Logging

Add `logstash-logback-encoder` for JSON logs compatible with ELK, Grafana Loki, CloudWatch.

---

## Backup & Recovery

```bash
# Backup Docker volume
docker run --rm -v golemcore-bot-data:/data -v $(pwd):/backup \
  busybox tar czf /backup/backup-$(date +%Y%m%d).tar.gz /data

# Restore
docker run --rm -v golemcore-bot-data:/data -v $(pwd):/backup \
  busybox tar xzf /backup/backup-20260207.tar.gz -C /
```

---

## Troubleshooting

### High Memory Usage

- Lower `BOT_AUTO_COMPACT_MAX_CONTEXT_TOKENS`
- Lower `BOT_AGENT_MAX_ITERATIONS`
- Check: `docker stats golemcore-bot`

### Slow Response Times

- Use faster models for fast tier
- Enable caching: `BOT_ROUTER_SKILL_MATCHER_CACHE_ENABLED=true`
- Disable RAG if not needed

### OOM Errors

```bash
java -Xmx4G -jar golemcore-bot.jar
# Or Docker:
docker run --memory=4g golemcore-bot:latest
```

---

## Production Checklist

- [ ] Logging level: `INFO` (not DEBUG)
- [ ] Allowlist enabled
- [ ] Rate limits configured
- [ ] Tool confirmations enabled
- [ ] API keys rotated regularly
- [ ] Monitoring set up (Prometheus + Grafana)
- [ ] Log aggregation configured
- [ ] Automated backups
- [ ] Disaster recovery tested
- [ ] Alerting configured
