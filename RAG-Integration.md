# RAG Integration

How the bot uses LightRAG for long-term semantic memory via knowledge graphs.

---

## Overview

RAG gives the bot **long-term semantic memory** that survives conversation resets. Conversations are indexed into a knowledge graph, and relevant context is retrieved before each LLM call.

The bot uses [LightRAG](https://github.com/HKUDS/LightRAG) -- a graph-based RAG system that builds knowledge graphs and supports entity-centric, community-summary, and hybrid retrieval.

```
            INDEXING (write path)
User + Assistant exchange
        |
        v
[RagIndexingSystem] (order=55)
        |
        +-- Trivial? (greeting, short) --> skip
        |
        +-- Format document + POST /documents/text
        v
[LightRAG Server] --> Knowledge graph


            RETRIEVAL (read path)
User message
        |
        v
[ContextBuildingSystem] (order=20)
        |
        +-- POST /query {"query": "...", "mode": "hybrid"}
        v
System prompt: # Relevant Memory
```

---

## Indexing (Write Path)

`RagIndexingSystem` (order=55) runs after `MemoryPersistSystem` (order=50).

### What Gets Indexed

Each exchange formatted as:
```
Date: 2026-02-07 14:30
Skill: coding-assistant
User: Write a Python function for CSV parsing
Assistant: Here's a function with error handling...
```

### What Gets Filtered

- **Greetings:** hi, hello, bye, thanks, etc. (en + ru)
- **Short exchanges:** `user.length + assistant.length < 50` chars
- **Empty responses**

### Fire-and-Forget

Indexing is async and non-blocking. Failures logged as warnings.

---

## Retrieval (Read Path)

`ContextBuildingSystem` (order=20) queries RAG before building the system prompt.

1. Extract last user message
2. Call `ragPort.query(userText, queryMode)`
3. Inject result under `# Relevant Memory` in system prompt

**System prompt placement:**
```
[Prompt sections: IDENTITY.md, RULES.md, ...]
# Memory                    <-- short-term (daily notes)
# Relevant Memory           <-- RAG context
# Active Skill              <-- skill content
# Available Tools           <-- tool definitions
```

If RAG query fails, the bot continues without RAG context.

---

## Query Modes

| Mode | Description | Best For |
|------|-------------|----------|
| `local` | Entity-centric search | "What port did we configure for Redis?" |
| `global` | Community-summary search | "What patterns do we use for error handling?" |
| `hybrid` | Both combined **(recommended)** | General use |
| `naive` | Simple vector similarity | Fallback if graph is small |

---

## LightRAG Server Setup

### Docker Compose

```yaml
services:
  lightrag:
    image: ghcr.io/hkuds/lightrag:latest
    ports:
      - "9621:9621"
    volumes:
      - ./data/rag_storage:/app/data/rag_storage
      - ./data/inputs:/app/data/inputs
    env_file:
      - .env
    restart: unless-stopped
```

### LightRAG Configuration (.env)

```bash
# Server
HOST=0.0.0.0
PORT=9621

# LLM (entity extraction)
LLM_BINDING=openai
LLM_MODEL=gpt-5.1
LLM_BINDING_API_KEY=sk-...

# Embedding
EMBEDDING_BINDING=openai
EMBEDDING_MODEL=text-embedding-3-large
EMBEDDING_DIM=3072
EMBEDDING_BINDING_API_KEY=sk-...

# Storage (file-based)
LIGHTRAG_KV_STORAGE=JsonKVStorage
LIGHTRAG_VECTOR_STORAGE=NanoVectorDBStorage
LIGHTRAG_GRAPH_STORAGE=NetworkXStorage
```

### REST API

| Endpoint | Method | Used By |
|----------|--------|---------|
| `/query` | POST | `ContextBuildingSystem` |
| `/documents/text` | POST | `RagIndexingSystem` |
| `/health` | GET | Health checks |

---

## How RAG Complements Short-Term Memory

| Layer | Scope | Survives `/new`? |
|-------|-------|-----------------|
| **Short-term** ([[Memory System]]) | Recent N days | Yes |
| **Long-term** (RAG) | All indexed conversations | Yes |

Short-term memory provides recent context. RAG provides semantically relevant context from any past conversation. Both are injected into the system prompt.

---

## Configuration

```bash
RAG_ENABLED=false
RAG_URL=http://localhost:9621
RAG_API_KEY=                             # optional
BOT_RAG_QUERY_MODE=hybrid               # local/global/hybrid/naive
BOT_RAG_MAX_CONTEXT_TOKENS=2000
BOT_RAG_TIMEOUT_SECONDS=10
BOT_RAG_INDEX_MIN_LENGTH=50
```

---

## Verifying RAG Works

1. Start LightRAG: `cd lightrag && docker compose up -d`
2. Enable: `RAG_ENABLED=true RAG_URL=http://localhost:9621`
3. Have a conversation about a specific topic
4. Start new session: `/new`
5. Ask about the previous topic -- answer should reference past context

---

## Debugging

```
[Context] RAG context: 450 chars
[RagIndexing] Indexed 380 chars
[RagIndexing] Skipping trivial exchange
[RAG] Query failed: HTTP 503
```
