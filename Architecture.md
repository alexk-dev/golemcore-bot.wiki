# Architecture

GolemCore Bot uses **Hexagonal Architecture** (Ports & Adapters) combined with an **ECS-inspired agent loop** for message processing.

---

## High-Level Overview

```
+---------------------------------------------------------+
|                       Input Layer                        |
|  +------------+  +--------------+                        |
|  |  Telegram  |  | CommandRouter|                        |
|  +-----+------+  +------+------+                        |
+---------+----------------+-------------------------------+
          |                |
          +-------+--------+
                  v
  +---------------------------------------------+
  |         Agent Processing Loop               |
  |  +----------+  +----------+  +------------+ |
  |  |  Skill   |  | Context  |  |   Tool     | |
  |  | Routing  |  | Building |  | Execution  | |
  |  +----------+  +----------+  +------------+ |
  +---------------------------------------------+
          |                |               |
+---------+----------------+---------------+---+
|         v                v               v   |
|  +-------------+ +-----------+ +-----------+ |
|  |     LLM     | |  Storage  | | Embedding | |
|  | (Langchain4j)| |  (Local)  | | (OpenAI)  | |
|  +-------------+ +-----------+ +-----------+ |
|                  Service Layer                |
+----------------------------------------------+
```

---

## Package Structure

```
me.golemcore.bot
+-- adapter/
|   +-- inbound/
|   |   +-- command/        CommandRouter (slash commands)
|   |   +-- telegram/       TelegramAdapter, TelegramConfig, TelegramVoiceHandler
|   +-- outbound/
|       +-- browser/        PlaywrightAdapter
|       +-- confirmation/   TelegramConfirmationAdapter
|       +-- plan/           TelegramPlanApprovalAdapter
|       +-- embedding/      Langchain4jEmbeddingAdapter
|       +-- llm/            Langchain4jAdapter, CustomLlmAdapter, NoOpLlmAdapter, LlmAdapterFactory
|       +-- mcp/            McpClient, McpClientManager, McpToolAdapter
|       +-- rag/            LightRagAdapter
|       +-- storage/        LocalStorageAdapter
|       +-- voice/          ElevenLabsAdapter (STT + TTS via ElevenLabs API)
+-- domain/
|   +-- component/          SkillComponent, ToolComponent, MemoryComponent, LlmComponent, etc.
|   +-- loop/               AgentLoop, AgentLoopConfig, AgentContextHolder
|   +-- model/              AgentContext, AgentSession, Message, Skill, ToolDefinition, etc.
|   +-- service/            SessionService, SkillService, MemoryService, CompactionService, PlanService, PlanExecutionService, VoiceResponseHandler, etc.
|   +-- system/             Systems (ordered pipeline)
+-- infrastructure/
|   +-- config/             BotProperties, AutoConfiguration, ModelConfigService
|   +-- event/              SpringEventBus
|   +-- http/               FeignClientFactory, OkHttpConfig
|   +-- i18n/               MessageService (en, ru)
+-- port/
|   +-- inbound/            ChannelPort, CommandPort
|   +-- outbound/           LlmPort, StoragePort, EmbeddingPort, BrowserPort, VoicePort, McpPort, SessionPort, RagPort, ConfirmationPort
+-- routing/                HybridSkillMatcher, LlmSkillClassifier, SkillEmbeddingStore
+-- security/               InjectionGuard, InputSanitizer, AllowlistValidator, ContentPolicy
+-- tools/                  FileSystemTool, ShellTool, BrowserTool, SkillManagementTool, VoiceResponseTool, etc.
+-- usage/                  LlmUsageTracker
```

---

## Agent Loop Pipeline

The core message processing is an **ordered pipeline of specialized systems**. Each system implements `AgentSystem` with `process(AgentContext)` and runs in order:

| Order | System | Purpose |
|-------|--------|---------|
| 10 | `InputSanitizationSystem` | Unicode normalization, input length check, injection detection |
| 15 | `SkillRoutingSystem` | Fragmented input aggregation, semantic search, LLM classifier; sets activeSkill and modelTier |
| 18 | `AutoCompactionSystem` | Context overflow prevention -- estimates tokens and compacts if needed |
| 20 | `ContextBuildingSystem` | Assembles system prompt from memory, active skill, available tools; starts MCP servers |
| 25 | `DynamicTierSystem` | Detects coding activity and upgrades model tier mid-conversation |
| 30 | `LlmExecutionSystem` | Selects model by tier, calls LLM, tracks usage, handles context overflow |
| 35 | `PlanInterceptSystem` | Plan mode: intercepts tool calls into plan steps, inserts synthetic results |
| 40 | `ToolExecutionSystem` | Executes tool calls from LLM, adds results to history, handles attachments |
| 50 | `MemoryPersistSystem` | Persists conversation to daily notes |
| 55 | `RagIndexingSystem` | Indexes conversation in LightRAG (fire-and-forget) |
| 55 | `SkillPipelineSystem` | Auto-transitions to next skill if pipeline defined |
| 58 | `PlanFinalizationSystem` | Plan mode: detects plan completion, publishes approval event |
| 60 | `ResponseRoutingSystem` | Sends final response and attachments back to channel |

The loop iterates (max 20) while the LLM requests tool calls.

### AgentLoop Flow

```
processMessage(Message)
  +-- Check rate limit
  +-- Get or create AgentSession
  +-- Show typing indicator (async, every 4 seconds)
  +-- Build AgentContext
  +-- runLoop(context)
       +-- For each iteration (0 to max):
       |  +-- Execute all enabled systems in order
       |  +-- Check if should continue (tools executed?)
       |  +-- Clear iteration state
       +-- Save session
```

---

## Port Interfaces (Hexagonal Architecture)

### Inbound Ports

| Port | Purpose | Implementation |
|------|---------|---------------|
| `ChannelPort` | Bidirectional communication (send/receive messages, photos, documents, typing indicators) | `TelegramAdapter` |
| `CommandPort` | Slash command handling | `CommandRouter` |

### Outbound Ports

| Port | Purpose | Implementation |
|------|---------|---------------|
| `LlmPort` | LLM chat completions with function calling | `LlmAdapterFactory` (delegates to active adapter) |
| `StoragePort` | Local filesystem operations (read, write, list, delete) | `LocalStorageAdapter` |
| `SessionPort` | Session management (get, create, save) | `SessionService` |
| `EmbeddingPort` | Text embeddings for semantic search | `Langchain4jEmbeddingAdapter` |
| `McpPort` | MCP client lifecycle (start, stop, tool discovery) | `McpClientManager` |
| `BrowserPort` | Headless browser operations | `PlaywrightAdapter` |
| `RagPort` | LightRAG query and indexing | `LightRagAdapter` |
| `ConfirmationPort` | Tool confirmation requests | `TelegramConfirmationAdapter` |
| `VoicePort` | Speech-to-text and text-to-speech | `ElevenLabsAdapter` |

---

## Key Design Patterns

### All Beans Always Exist

No `@ConditionalOnProperty` -- runtime checks via `isEnabled()`. This avoids `NoSuchBeanDefinitionException` and makes the dependency graph predictable.

```java
@Component
public class BraveSearchTool implements ToolComponent {
    @Override
    public boolean isEnabled() {
        return properties.getTools().getBraveSearch().isEnabled()
                && properties.getTools().getBraveSearch().getApiKey() != null;
    }
}
```

### LLM Adapter Factory

`LlmAdapterFactory` implements `LlmPort` and delegates to the active adapter based on `bot.llm.provider`:
- `langchain4j` -- `Langchain4jAdapter` (OpenAI, Anthropic)
- `custom` -- `CustomLlmAdapter` (OpenAI-compatible endpoints)
- fallback -- `NoOpLlmAdapter`

Domain services depend on `LlmPort`, not the factory directly.

### Model Tiers

4 tiers map task complexity to model capabilities:

| Tier | Reasoning | Use Cases | Default Model |
|------|-----------|-----------|---------------|
| fast | low | Greetings, simple Q&A | gpt-5.1 |
| default | medium | General questions | gpt-5.1 |
| smart | high | Complex analysis | gpt-5.1 |
| coding | medium | Code generation | gpt-5.2 |

See [[Model Routing]] for the full routing flow.

### Hybrid Skill Routing (2-stage)

1. **Stage 0:** Fragmented input detection via `MessageContextAggregator`
2. **Stage 1:** Semantic pre-filter via embeddings
3. **Stage 2:** LLM classifier for final selection
4. Skip classifier if semantic score > 0.95

See [[Model Routing]] and [[Skills]] for details.

### Function Calling

`Langchain4jAdapter` converts `ToolDefinition` to langchain4j `ToolSpecification`. Tool calls from LLM are parsed, executed by `ToolExecutionSystem`, and results added to history as `role=tool` messages.

### ThreadLocal for Context Access

`AgentContextHolder` (ThreadLocal) allows tools to access current `AgentContext`. Tools must NOT use `CompletableFuture.supplyAsync()` as ThreadLocal is not propagated to ForkJoinPool.

---

## Key Domain Models

### AgentContext

Execution context flowing through the pipeline:
- `session` -- AgentSession
- `messages` -- Conversation history
- `systemPrompt` -- Assembled system message
- `activeSkill` -- Selected skill from routing
- `modelTier` -- Recommended tier (fast/default/smart/coding)
- `availableTools` -- List of ToolDefinition objects
- `toolResults` -- Map of tool call ID to ToolResult
- `attributes` -- Transient context data (not persisted)
- `currentIteration` / `maxIterations` -- Loop control

### Message

Single conversation turn:
- `role` -- "user", "assistant", "system", "tool"
- `content` -- Message text
- `toolCalls` -- List of ToolCall objects (from LLM)
- `toolCallId` / `toolName` -- For tool result messages
- `metadata` -- Custom attributes (auto.mode flag, etc.)

### AgentSession

Active conversation:
- `id` -- Format: `{channelType}:{chatId}`
- `messages` -- Full conversation history
- `state` -- `ACTIVE`, `PAUSED`, `TERMINATED`

---

## Storage

**Local filesystem only** (no S3/cloud storage).

| Directory | Content |
|-----------|---------|
| `sessions/` | Conversation history JSON |
| `memory/` | Long-term memory + daily notes |
| `skills/` | Skill definitions (SKILL.md files) |
| `usage/` | LLM usage metrics (JSONL) |
| `preferences/` | User settings |
| `auto/` | Auto mode goals and diary |
| `prompts/` | System prompt sections |

Base path: `~/.golemcore/workspace` (configurable via `STORAGE_PATH`).

---

## Architecture Rules

### Port/Adapter Boundaries

```
domain/ --> port/         (allowed)
domain/ --> adapter/      (PROHIBITED)
adapter/ --> port/        (allowed)
adapter/ --> domain/      (allowed for models and services)
```

Domain code depends only on port interfaces, never on adapter implementations.
