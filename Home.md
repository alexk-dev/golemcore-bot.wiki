# GolemCore Bot

> AI-native runtime for the GolemCore ecosystem — build, run, extend, and inspect channel-connected agents with skills, plugins, MCP, memory, and Hive.

**GolemCore Bot** is the runtime layer for the GolemCore ecosystem.

Use it to run channel-connected agents, extend them with skills, plugins, and MCP servers, and operate them with memory, delayed follow-ups, trace inspection, and Hive-connected control flows. Most setup happens through the built-in **web dashboard**, with deeper behavior defined through runtime config, skills, plugins, and docs.

---

## What you can do with it

| Area | What it gives you |
|------|--------------------|
| **Runtime and channels** | Dashboard chat, Telegram, and webhook-driven agent execution with model routing and sandboxed tools |
| **Extensibility** | Skills, plugin marketplace, plugin-backed integrations, MCP servers, and dynamic tool discovery |
| **Long-running work** | Auto mode, delayed follow-ups, progressive memory orchestration, and recovery paths |
| **Control and observability** | Session traces, waterfall views, exported snapshots, and Hive-connected inspection and control |
| **Operational safety** | Workspace sandboxing, tool confirmations, user allowlists, and layered security checks |

---

## Quick links

### Getting started
- [[Quick Start]] — Run the published image and configure the runtime
- [[Dashboard]] — Web UI for setup, chat, traces, and operations
- [[Configuration]] — Runtime config, environment variables, and storage layout
- [[Deployment]] — Docker, local build, and production setup

### Core concepts
- [[Architecture]] — System design, pipeline, and boundaries
- [[Model Routing]] — Tiers, dynamic upgrades, and context handling
- [[Skills]] — Create, configure, and orchestrate skills
- [[Tools]] — Built-in tools, plugin-backed tools, and sandboxing
- [[MCP]] — Model Context Protocol integration

### Runtime features
- [[Plan Mode]] — Review-before-execute workflow
- [[Auto Mode]] — Autonomous goal-driven execution
- [[Memory System]] — Session continuity and persistent memory layers
- [[RAG Integration]] — Semantic retrieval and graph-backed context
- [[Hive Integration]] — Hive join, control commands, inspection, and lifecycle signals
- [[Webhooks]] — Inbound HTTP triggers and external callbacks
- [[Security]] — Hardening, allowlists, and tool safety

### Development
- [[Coding Guide]] — Code style, conventions, and commit messages
- [[Contributing]] — Local workflow and PR process
- [[Commands]] — Slash commands reference
- [[FAQ]] — Common questions and troubleshooting

---

## Getting started (quick reference)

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

Then:

1. open `http://localhost:8080/dashboard`
2. sign in with the temporary admin password from the logs
3. add at least one LLM provider in `Settings`
4. optionally install plugins, connect MCP-backed skills, or join Hive

See [[Quick Start]] for the fuller setup flow.

---

## Configuration notes

- runtime config is stored in `preferences/runtime-config.json`
- plugin-specific settings live under `preferences/plugins/<owner>/<plugin>.json`
- Hive machine state is stored separately from editable runtime config

See [[Configuration]], [[Dashboard]], and [[Hive Integration]] for the detailed behavior and storage layout.

---

## License

Apache License 2.0 — commercial use allowed, patent protection for contributors. See [LICENSE](https://github.com/alexk-dev/golemcore-bot/blob/main/LICENSE).
