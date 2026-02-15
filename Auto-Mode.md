# Auto Mode

Autonomous goal execution (scheduled ticks).

This page is mostly unchanged by the ToolLoop refactor, but note that each tick now benefits from the same **per-turn budgets + deadline** and the same ToolLoop execution model.

---

## Overview

Auto Mode enables the bot to work on goals without direct user input.
A scheduler periodically triggers a synthetic “continue working” message, which is processed by the normal agent pipeline.

---

## Execution model

A single tick runs as a normal turn:
- ToolLoop owns any LLM/tool iteration inside that turn
- `TurnOutcome` captures the canonical result
- `OutgoingResponse` is the transport payload

---

## Configuration (high level)

Auto Mode interval and limits are configured via the auto-mode settings.
Global per-turn guardrails are configured via `bot.turn.*` (see [[Configuration]]).

---

See also: [[Configuration]] and [[Architecture]].
