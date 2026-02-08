# Model Routing

How the bot selects the right LLM model for each request through intelligent tier-based routing.

---

## Overview

The bot uses a **4-tier model selection** strategy that automatically picks the most appropriate model based on task complexity:

1. **Initial assignment** (iteration 0) -- `SkillRoutingSystem` uses hybrid semantic + LLM classification
2. **Dynamic upgrade** (iteration > 0) -- `DynamicTierSystem` can promote to `coding` tier when code activity detected

```
User Message
    |
    v
[SkillRoutingSystem]  --- Sets initial modelTier (fast/default/smart/coding)
    |                      via semantic search + LLM classifier
    v
[ContextBuildingSystem]
    |
    v
[DynamicTierSystem]   --- May upgrade to "coding" if code activity detected
    |                      (only on iteration > 0, never downgrades)
    v
[LlmExecutionSystem]  --- Selects model + reasoning level based on modelTier
    |
    v
LLM API Call
```

---

## Model Tiers

| Tier | Reasoning | Use Cases | Default Model |
|------|-----------|-----------|---------------|
| **fast** | `low` | Greetings, simple Q&A, translations | `openai/gpt-5.1` |
| **default** | `medium` | General questions, summarization | `openai/gpt-5.1` |
| **smart** | `high` | Complex analysis, architecture decisions | `openai/gpt-5.1` |
| **coding** | `medium` | Code generation, debugging, refactoring | `openai/gpt-5.2` |

Each tier is independently configurable -- you can assign any model from any supported provider.

---

## How Tier Assignment Works

### Phase 1: Skill Routing (Iteration 0)

`SkillRoutingSystem` (order=15) runs a 3-stage hybrid approach:

```
User Message
    |
    v
[Stage 0: Fragmented Input Detection]
    |  MessageContextAggregator aggregates split messages
    |  6 signals: too_short, back_reference, time_window,
    |  continuation, lowercase_start, previous_incomplete
    |  Threshold: >= 2 signals = fragmented
    v
[Stage 1: Semantic Pre-filter] (~5ms)
    |  Embedding via EmbeddingPort (text-embedding-3-small)
    |  Cosine similarity against indexed skill embeddings
    |  Returns top-K candidates (K=5, min_score=0.6)
    v
    +-- Score >= 0.95? --> Skip LLM, use semantic result
    |
    +-- Score < 0.95?
        |
        v
[Stage 2: LLM Classifier] (~200-400ms)
        |  Fast model receives candidates + conversation context
        |  Returns: {"skill", "confidence", "model_tier", "reason"}
        v
    SkillMatchResult with selectedSkill + modelTier
```

**LLM classifier tier guidelines:**

| Tier | Criteria |
|------|----------|
| `fast` | Simple tasks, greetings, quick answers, translations |
| `balanced` | Standard tasks, summarization, general questions |
| `coding` | Programming: code generation, debugging, refactoring, tests |
| `smart` | Complex reasoning, architecture decisions, security analysis |

**Fallback behavior:**
- No semantic candidates + classifier disabled: tier defaults to `fast`
- LLM classifier fails: falls back to semantic top candidate with tier `balanced`
- Skill matcher entirely disabled: tier is `null`, maps to `default`

### Phase 2: Dynamic Tier Upgrade (Iteration > 0)

`DynamicTierSystem` (order=25) scans **only messages from the current loop run** to detect coding activity.

**Upgrade signals:**

| Signal | Detection |
|--------|-----------|
| File operations on code files | `filesystem` tool with `.py`, `.js`, `.java`, `.go`, `.rs`, etc. |
| Code-related shell commands | `shell` tool with `python`, `node`, `npm`, `mvn`, `cargo`, etc. |
| Stack traces in tool results | `Traceback`, `NullPointerException`, `panic:`, etc. |

**Rules:**
- Only **upgrades** to `coding` -- never downgrades (prevents oscillation)
- Only runs when `bot.router.dynamic-tier-enabled=true`

---

## Multi-Provider Setup

Mix providers across tiers for cost optimization:

```bash
# Fast/cheap for simple tasks
BOT_ROUTER_FAST_MODEL=openai/gpt-5.1
BOT_ROUTER_FAST_MODEL_REASONING=low

# Anthropic for complex reasoning
BOT_ROUTER_SMART_MODEL=anthropic/claude-opus-4-6

# Dedicated coding model
BOT_ROUTER_CODING_MODEL=openai/gpt-5.2
```

Requires API keys for all providers used.

---

## models.json Reference

Model capabilities defined in `models.json`:

| Field | Type | Description |
|-------|------|-------------|
| `provider` | string | `openai`, `anthropic`, `zhipu`, `qwen`, etc. |
| `reasoningRequired` | boolean | Uses `reasoning` parameter instead of `temperature` |
| `supportsTemperature` | boolean | Whether to send `temperature` parameter |
| `maxInputTokens` | integer | Maximum input context window (used for truncation) |

```json
{
  "models": {
    "gpt-5.1": {
      "provider": "openai",
      "reasoningRequired": true,
      "supportsTemperature": false,
      "maxInputTokens": 1000000
    },
    "claude-sonnet-4-20250514": {
      "provider": "anthropic",
      "reasoningRequired": false,
      "supportsTemperature": true,
      "maxInputTokens": 200000
    }
  },
  "defaults": {
    "provider": "openai",
    "reasoningRequired": false,
    "supportsTemperature": true,
    "maxInputTokens": 128000
  }
}
```

**Model name resolution** in `ModelConfigService`:
1. Exact match (`gpt-5.1`)
2. Strip provider prefix (`openai/gpt-5.1` becomes `gpt-5.1`)
3. Prefix match (`gpt-5.1-preview` matches `gpt-5.1`)
4. Fall back to `defaults`

---

## Tool Call ID Remapping

When models switch mid-conversation (e.g., tier change), stored tool call IDs may be incompatible with the new provider. `Langchain4jAdapter` handles this transparently:

- **Function name sanitization:** Replaces non-`[a-zA-Z0-9_-]` characters with `_`
- **ID remapping:** IDs exceeding 40 characters or containing invalid characters are remapped to UUID-based IDs
- Applied consistently to both assistant messages and tool result messages

---

## Context Overflow Protection

3-layer defense against context window overflow:

### Layer 1: Auto-Compaction (Preventive)

`AutoCompactionSystem` (order=18) runs before the LLM call:
- Estimates tokens: `sum(message.length) / 3.5 + 8000`
- Threshold: `min(model_max * 0.8, config_max)`
- Strategy: LLM summary + keep last N messages
- Fallback: simple truncation if LLM unavailable

### Layer 2: Tool Result Truncation (Per-Result)

`ToolExecutionSystem` (order=40) truncates results > 100K characters:
```
[truncated output...]
[OUTPUT TRUNCATED: Try a more specific query]
```

### Layer 3: Emergency Truncation (Error Recovery)

`LlmExecutionSystem` (order=30) catches `context_length_exceeded`:
- Per-message limit: `maxInputTokens * 3.5 * 0.25` (min 10K chars)
- Truncates + retries once
- Persists truncation in session history

```
Layer 1: AutoCompaction (preventive, order=18)
    |
    v
Layer 2: Tool Result Truncation (per-result, order=40)
    |
    v
Layer 3: Emergency Truncation (error recovery, order=30 retry)
```

---

## Debugging

### Log Messages

```
[SkillRouting] Routing query: 'write a Python function for sorting'
[SkillMatcher] Semantic search returned 3 candidates
[SkillMatcher] Top candidate: coding-assistant (score: 0.870)
[Classifier] LLM responded in 285ms
[SkillRouting] MATCHED: skill=coding-assistant, tier=coding
[LLM] Model tier: coding, selected model: openai/gpt-5.2, reasoning: medium
```

Dynamic upgrade:
```
[DynamicTier] Detected coding activity, upgrading tier: balanced -> coding
```

### Examples

**Greeting (fast tier):**
```
User: "Hi, how are you?"
-> Classifier: tier=fast -> gpt-5.1 (reasoning: low)
```

**Code generation (coding tier):**
```
User: "Write a Python CSV parser"
-> Semantic: coding-assistant (0.87)
-> Classifier: tier=coding -> gpt-5.2 (reasoning: medium)
```

**Dynamic upgrade (default -> coding):**
```
User: "Help me with this project"
-> Iteration 0: tier=balanced -> gpt-5.1
-> LLM calls filesystem.write_file("app.py")
-> Iteration 1: DynamicTier upgrades to coding -> gpt-5.2
```
