# GolemCore Bot

> AI assistant framework with intelligent skill routing, multi-LLM support, and autonomous execution capabilities

**GolemCore Bot** is an extensible AI assistant built with **Spring Boot 4.0.2** (Java 17). It processes messages through an ordered pipeline of specialized systems, supports multiple LLM providers, and offers powerful tool integrations including MCP protocol support.

---

## Key Features

| Category | Highlights |
|----------|-----------|
| **Intelligent Processing** | Hybrid skill routing (semantic + LLM), dynamic model tier selection, context overflow protection, fragmented input detection |
| **Tools** | 12 built-in tools (incl. IMAP/SMTP email), MCP protocol support, sandboxed execution, tool confirmation workflow |
| **Advanced Capabilities** | Plan mode (review-before-execute), auto mode (autonomous goals), skill pipelines, RAG integration, LLM-powered compaction, modular system prompt |
| **Multi-LLM & Channels** | OpenAI, Anthropic, Google, custom endpoints; Telegram channel with voice support |
| **Security** | 5 security layers, rate limiting, user allowlists, tool confirmation |

---

## Quick Links

### Getting Started
- [[Quick Start]] -- Get running in 5 minutes
- [[Configuration]] -- All settings and environment variables
- [[Deployment]] -- Docker, systemd, production setup

### Core Concepts
- [[Architecture]] -- System design, pipeline, patterns
- [[Model Routing]] -- Tier selection, dynamic upgrades, context overflow
- [[Skills]] -- Create, configure, and orchestrate skills
- [[Tools]] -- Built-in tools and MCP integrations

### Features
- [[Plan Mode]] -- Review-before-execute workflow
- [[Auto Mode]] -- Autonomous goal-driven execution
- [[Memory System]] -- Sessions, daily notes, long-term memory
- [[RAG Integration]] -- LightRAG for semantic memory
- [[Security]] -- Security layers and hardening

### Development
- [[Coding Guide]] -- Code style, conventions, commit messages
- [[Contributing]] -- Development workflow, PR process
- [[Commands]] -- Slash commands reference
- [[FAQ]] -- Common questions and troubleshooting

---

## Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| Language | Java | 17+ |
| Framework | Spring Boot | 4.0.2 |
| LLM Integration | LangChain4j | 1.0.0-beta1 |
| Messaging | Telegram Bots | 8.2.0 |
| Browser | Playwright | 1.49.0 |
| HTTP Client | Feign + OkHttp | 13.5 + 4.12 |
| Voice | ElevenLabs (STT + TTS) | API v1 |
| Testing | JUnit 5 + Mockito | -- |
| Code Quality | SpotBugs + PMD + JaCoCo | -- |

---

## Environment Variables (Quick Reference)

### Required: LLM Provider (Choose At Least One)

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | OpenAI API key (GPT-5.x, o1, o3) |
| `ANTHROPIC_API_KEY` | Anthropic API key (Claude Opus/Sonnet) |

### Feature Toggles

| Variable | Default | Description |
|----------|---------|-------------|
| `TELEGRAM_ENABLED` | `false` | Enable Telegram integration |
| `SKILL_MATCHER_ENABLED` | `false` | Hybrid skill routing |
| `RAG_ENABLED` | `false` | LightRAG long-term memory |
| `PLAN_MODE_ENABLED` | `false` | Plan mode (review-before-execute) |
| `AUTO_MODE_ENABLED` | `false` | Autonomous goal execution |
| `MCP_ENABLED` | `true` | Model Context Protocol client |
| `IMAP_TOOL_ENABLED` | `false` | IMAP email reading |
| `SMTP_TOOL_ENABLED` | `false` | SMTP email sending |
| `VOICE_ENABLED` | `false` | Voice processing (ElevenLabs STT/TTS) |

See [[Configuration]] for the complete list of 90+ environment variables.

---

## License

Apache License 2.0 -- commercial use allowed, patent protection for contributors. See [LICENSE](https://github.com/your-org/golemcore-bot/blob/main/LICENSE).
