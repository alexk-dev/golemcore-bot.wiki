# Architecture

GolemCore Bot uses **Hexagonal Architecture** (Ports & Adapters) combined with an **ECS-inspired agent loop** for message processing.

This page reflects the **ToolLoop/TurnOutcome/OutgoingResponse** refactor currently in the `feat/toolloop-refactor-full` branch (PR #51).

---

## High-Level Overview

```
Inbound message (Telegram, etc.)
   -> AgentLoop
      -> ordered AgentSystem pipeline
         -> ToolLoopExecutionSystem (LLM ↔ tools loop inside one pipeline pass)
         -> OutgoingResponsePreparationSystem (prepare transport payload)
         -> FeedbackGuaranteeSystem (ensure user-visible response)
         -> TurnOutcomeFinalizationSystem (single canonical outcome)
         -> ResponseRoutingSystem (transport only)
      -> session persisted (in finally)
```

---

## Package Structure (selected)

```
me.golemcore.bot
+-- adapter/
|   +-- inbound/
|   |   +-- command/        CommandRouter (slash commands)
|   |   +-- telegram/       TelegramAdapter, TelegramConfig, TelegramVoiceHandler
|   +-- outbound/
|       +-- llm/            Langchain4jAdapter, NoOpLlmAdapter, LlmAdapterFactory
|       +-- storage/        LocalStorageAdapter
|       +-- rag/            LightRagAdapter
|       +-- mcp/            McpClientManager, McpToolAdapter
|       +-- browser/        PlaywrightAdapter
|       +-- voice/          ElevenLabsAdapter
+-- domain/
|   +-- loop/               AgentLoop, AgentContextHolder
|   +-- model/              AgentContext, AgentSession, Message,
|   |                       TurnOutcome, FailureEvent, RoutingOutcome,
|   |                       OutgoingResponse
|   +-- system/             Ordered pipeline systems
|   |   +-- toolloop/       ToolLoopSystem + HistoryWriter + conversation view builder
|   +-- service/            SessionService, PlanService, CompactionService, etc.
+-- port/
|   +-- inbound/            ChannelPort, CommandPort
|   +-- outbound/           LlmPort, StoragePort, SessionPort, RagPort, McpPort, BrowserPort, VoicePort
```

---

## Agent Loop Pipeline (conceptual)

The core message processing is an **ordered pipeline of specialized systems**.

| Order | System | Purpose |
|------:|--------|---------|
| 10 | `InputSanitizationSystem` | Normalize input + injection detection |
| 18 | `AutoCompactionSystem` | Prevent context overflow |
| 20 | `ContextBuildingSystem` | Assemble system prompt + tools + tier resolution |
| 25 | `DynamicTierSystem` | Optional tier escalation |
| 30 | `ToolLoopExecutionSystem` | Runs ToolLoop (LLM → tools → … → final) |
| 55 | `OutgoingResponsePreparationSystem` | Prepares `OutgoingResponse` (transport SSOT) |
| 59 | `FeedbackGuaranteeSystem` | Ensures some response is available |
| 65 | `TurnOutcomeFinalizationSystem` | Finalizes canonical `TurnOutcome` |
| 70 | `MemoryPersistSystem` | Persists conversation to daily notes |
| 75 | `RagIndexingSystem` | Indexes conversation in RAG (fire-and-forget) |
| 90 | `ResponseRoutingSystem` | Sends `OutgoingResponse` (transport-only) |

> Exact order values may vary slightly; the intended dependency order is as above.

### Loop continuation

The outer `AgentLoop` can run multiple pipeline iterations **only** when a system requests a continuation (e.g. skill transition). The **LLM tool-call iteration happens inside ToolLoopSystem** within a single pipeline pass.

---

## Tool loop: single-turn internal loop

**ToolLoopSystem** owns iterative execution within one pipeline pass:

1. Build request-time conversation view from raw history.
2. Call LLM.
3. If tool calls exist:
   - execute tools (or intercept into plan mode)
   - append tool results to raw history
   - repeat.
4. If no tool calls: append final assistant message and complete the turn.

Stop conditions (deadline / budgets / denials) produce **synthetic tool results** so the conversation never has dangling tool calls without corresponding tool messages.

### Request-time transformations

- Raw history is preserved in `AgentSession.messages`.
- Any masking/flattening/truncation is applied when building the LLM request view.
- Model-switch “flattening” is performed in the view builder (non-destructive).

---

## Transport purity: OutgoingResponse as SSOT

- `OutgoingResponse` is the **single source of truth** for what gets delivered to the channel (text + attachments).
- `ResponseRoutingSystem` is **transport-only**: it should not infer or mutate domain state.

---

## Persistence reliability

`AgentLoop.processMessage()` persists the session in a `finally` block to reduce the chance of losing the last inbound message on unexpected failures.
