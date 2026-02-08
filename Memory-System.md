# Memory System

How the bot persists and recalls conversation context across sessions.

---

## Overview

The bot has a multi-layered memory system:

```
+------------------------------------------------------------+
|                      System Prompt                          |
|                                                             |
|  # Memory                    <-- MemoryService              |
|  ## Long-term Memory         <-- MEMORY.md (persistent)     |
|  ## Today's Notes            <-- 2026-02-07.md (daily log)  |
|  ## Recent Context           <-- last 7 days of notes       |
|                                                             |
|  # Relevant Memory           <-- RAG (see RAG Integration)  |
|                                                             |
|  [conversation messages]     <-- SessionService (in-memory) |
+------------------------------------------------------------+
```

| Layer | Storage | Survives `/new`? | Written By |
|-------|---------|-----------------|------------|
| **Session messages** | `sessions/{id}.json` | No | `SessionService` |
| **Daily notes** | `memory/YYYY-MM-DD.md` | Yes | `MemoryPersistSystem` |
| **Long-term memory** | `memory/MEMORY.md` | Yes | LLM (via tools) or user |
| **RAG** | LightRAG knowledge graph | Yes | `RagIndexingSystem` |

---

## Session Messages

The full conversation history within the current session.

### AgentSession

| Field | Description |
|-------|-------------|
| `id` | Format: `{channelType}:{chatId}` |
| `messages` | Full conversation history |
| `state` | `ACTIVE`, `PAUSED`, `TERMINATED` |

Sessions are cached in `ConcurrentHashMap` with disk persistence on every `save()`.

### Compaction

When conversation grows too large:

**Manual:** `/compact [N]` -- summarize old messages via LLM, keep last N.

**Automatic:** `AutoCompactionSystem` (order=18) estimates tokens and triggers compaction at 80% of model's context window.

**Summary format:**
```
[Conversation summary]
User discussed deploying a Spring Boot app with Docker.
Key decisions: Jib for builds, Docker Compose for orchestration.
```

The summary is stored as a `system` role message at the start of history.

**CompactionService details:**
- Model: fast tier (low reasoning)
- Max output: 500 tokens
- Filters out tool result messages
- Falls back to simple truncation if LLM unavailable

See [[Model Routing]] for the full 3-layer context overflow protection.

---

## Daily Notes

`MemoryPersistSystem` (order=50) automatically logs each exchange as a timestamped note.

**Format:** `[HH:mm] User: {text} | Assistant: {text}`

**Example** (`memory/2026-02-07.md`):
```
[14:15] User: How do I configure Docker health checks? | Assistant: Add a healthcheck section...
[14:30] User: What about restart policies? | Assistant: Use restart: unless-stopped...
```

Truncation: user to 200 chars, assistant to 300 chars. Newlines replaced with spaces.

Memory persistence is fail-safe -- errors are logged as warnings and never block responses.

---

## Long-Term Memory

`MEMORY.md` is a persistent file containing curated knowledge.

**Path:** `~/.golemcore/workspace/memory/MEMORY.md`

**How it's used:** On every request, `ContextBuildingSystem` loads content and includes it under `## Long-term Memory` in the system prompt.

**How it's written:**
1. **By the LLM** -- using the `filesystem` tool
2. **By the user** -- manually editing the file

---

## Memory Context Format

All memory layers formatted as markdown for the system prompt:

```markdown
## Long-term Memory
User prefers concise responses.
Project uses Spring Boot 3.4.2 with Java 17.

## Today's Notes
[14:15] User: How do I configure health checks? | Assistant: Add healthcheck section...
[14:30] User: What about restart? | Assistant: Use restart: unless-stopped...

## Recent Context
### 2026-02-06
[10:00] User: Set up CI/CD pipeline | Assistant: Created GitHub Actions workflow...

### 2026-02-05
[16:00] User: Initialize project | Assistant: Created Spring Boot project with...
```

If all sections are empty, the `# Memory` header is not included.

---

## Storage Layout

```
~/.golemcore/workspace/
+-- memory/
|   +-- MEMORY.md              # Long-term persistent memory
|   +-- 2026-02-07.md          # Today's notes
|   +-- 2026-02-06.md          # Yesterday's notes
|   +-- ...
|
+-- sessions/
    +-- telegram:12345.json    # Session with messages
```

---

## Pipeline Integration

| Order | System | Memory Behavior |
|-------|--------|----------------|
| 18 | `AutoCompactionSystem` | Compacts session messages if context too large |
| 20 | `ContextBuildingSystem` | **Reads** memory (MEMORY.md + daily notes) into system prompt |
| 40 | `ToolExecutionSystem` | LLM can write to `MEMORY.md` via filesystem tool |
| 50 | `MemoryPersistSystem` | **Writes** today's notes |
| 55 | `RagIndexingSystem` | Indexes to LightRAG (separate system) |

Read path (order=20) runs **before** write path (order=50), so the LLM sees memory state **before** the current exchange is recorded.

---

## Configuration

```bash
BOT_MEMORY_ENABLED=true
BOT_MEMORY_DIRECTORY=memory
BOT_MEMORY_RECENT_DAYS=7

BOT_AUTO_COMPACT_ENABLED=true
BOT_AUTO_COMPACT_MAX_CONTEXT_TOKENS=128000
BOT_AUTO_COMPACT_KEEP_LAST_MESSAGES=10
```

---

## Debugging

```
[Context] Memory context: 1250 chars
[MemoryPersist] Appended memory entry (85 chars)
[AutoCompact] Context too large: ~150000 tokens. Compacting...
[AutoCompact] Compacted: removed 35 messages, kept 10
```

| Command | What It Shows |
|---------|--------------|
| `/status` | Session message count, memory state |
| `/compact [N]` | Manually compact, keep last N |
| `/new` | Clear session (memory files preserved) |
