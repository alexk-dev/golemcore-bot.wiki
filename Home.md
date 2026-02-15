# GolemCore Bot

> Autonomous agent framework (Java) built around **ToolLoop**, **typed turn outcomes**, and a transport-only routing layer.

**GolemCore Bot** is an extensible AI assistant framework built with **Spring Boot 3.x** (Java 17). Messages are processed through an ordered pipeline of small systems. The core execution model is a **single-turn internal loop**:

**LLM → tools → LLM → … → final**

…owned by `ToolLoopSystem` (rather than being spread across multiple pipeline passes).

---

## Key Features

| Category | Highlights |
|----------|-----------|
| **ToolLoop (single-turn autonomy)** | Multi-step internal loop with budgets + deadline; synthetic tool results on stop; request-time conversation views (masking/flattening/truncation) without mutating raw history |
| **Clean transport contract** | `OutgoingResponse` is the **single source of truth** for what gets delivered; `ResponseRoutingSystem` is transport-only |
| **Typed outcomes / reliability** | `TurnOutcome` + `FailureEvent` + `RoutingOutcome` make failures explicit; `FeedbackGuaranteeSystem` ensures the user gets a response even on upstream errors |
| **Model routing** | Tier-based multi-LLM routing (balanced/smart/coding/deep) with request-time safeguards for provider/tool-call compatibility |
| **Tools & MCP** | Built-in tools + MCP skill integrations; optional confirmation policies |
| **Plan mode** | Review-before-execute: tool calls are intercepted into plan steps (tools are not executed while planning) |
| **Auto mode** | Goal/task runner that triggers autonomous work on a schedule |
| **Memory** | Local sessions + daily notes + optional RAG indexing |

---

## Quick Links

### Getting Started
- [[Quick Start]] — Get running quickly
- [[Configuration]] — Settings and environment variables
- [[Deployment]] — Docker / production setup

### Core Concepts
- [[Architecture]] — Pipeline, responsibilities, invariants
- [[Model Routing]] — Tiers and model selection
- [[Tools]] — Built-in tools and MCP integrations
- [[Skills]] — Skills, variables, and MCP config

### Features
- [[Plan Mode]]
- [[Auto Mode]]
- [[Memory System]]
- [[RAG Integration]]
- [[Security]]

### Development
- [[Contributing]]
- [[Commands]]
- [[FAQ]]

---

## Configuration (quick reference)

The current configuration defaults are designed to allow **long-running autonomous work (≥ 1 hour) per turn** (subject to external service availability).

Key knobs:
- `bot.llm.request-timeout` — per-request LLM timeout (ISO-8601 duration)
- `bot.turn.deadline` — per-turn wall-clock deadline (ISO-8601 duration)
- `bot.turn.max-llm-calls` / `bot.turn.max-tool-executions` — per-turn budgets

See [[Configuration]] for the authoritative list.
