# Model Routing

How the bot selects the right LLM model for each request through tier-based routing.

---

## Overview

The bot uses a **4-tier model selection** strategy that picks the most appropriate model based on task complexity. The tier is determined from multiple sources with clear priority:

1. **User preference** -- set via `/tier` command or `set_tier` tool
2. **Skill override** -- `model_tier` field in skill YAML frontmatter
3. **Dynamic upgrade** -- `DynamicTierSystem` promotes to `coding` when code activity is detected mid-conversation
4. **Per-user model override** -- `/model` command customizes which model each tier uses
5. **Fallback** -- `"balanced"` when no tier is explicitly set

```
User Message
    |
    v
[ContextBuildingSystem]  --- Resolves tier from user prefs / active skill
    |                        Priority: force+user > skill > user pref > balanced
    v
[DynamicTierSystem]      --- May upgrade to "coding" if code activity detected
    |                        (only on iteration > 0, never downgrades)
    v
[ToolLoopExecutionSystem] --- ModelSelectionService resolves model + reasoning
    |                         (user override > router config > default)
    v
LLM API Call
```

---

## Model Tiers

Four tiers map task complexity to model capabilities:

| Tier | Reasoning | Typical Use Cases | Default Model |
|------|-----------|-------------------|---------------|
| **balanced** | `medium` | Greetings, general questions, summarization (default/fallback) | `openai/gpt-5.1` |
| **smart** | `high` | Complex analysis, architecture decisions, multi-step planning | `openai/gpt-5.1` |
| **coding** | `medium` | Code generation, debugging, refactoring, code review | `openai/gpt-5.2` |
| **deep** | `xhigh` | PhD-level reasoning: proofs, scientific analysis, deep calculations | `openai/gpt-5.2` |

Each tier is independently configurable. You can assign any model from any supported provider to any tier.

### Configuration

```bash
# Balanced tier (default/fallback)
BOT_ROUTER_BALANCED_MODEL=openai/gpt-5.1
BOT_ROUTER_BALANCED_MODEL_REASONING=medium

# Smart tier
BOT_ROUTER_SMART_MODEL=openai/gpt-5.1
BOT_ROUTER_SMART_MODEL_REASONING=high

# Coding tier
BOT_ROUTER_CODING_MODEL=openai/gpt-5.2
BOT_ROUTER_CODING_MODEL_REASONING=medium

# Deep tier (PhD-level reasoning)
BOT_ROUTER_DEEP_MODEL=openai/gpt-5.2
BOT_ROUTER_DEEP_MODEL_REASONING=xhigh

# Temperature (used only by models that support it)
BOT_ROUTER_TEMPERATURE=0.7
```

---

## How Tier Assignment Works

### Tier Priority

The tier is resolved in `ContextBuildingSystem` (order=20) on iteration 0:

| Priority | Source | Condition |
|----------|--------|-----------|
| 1 (highest) | **User preference + force** | `tierForce=true` and `modelTier` set |
| 2 | **Skill `model_tier`** | Active skill has `model_tier` in YAML frontmatter |
| 3 | **User preference** | `modelTier` set (without force) |
| 4 (lowest) | **Fallback** | `"balanced"` |

**Force mode** locks the tier, preventing both skill overrides and DynamicTierSystem upgrades.

### `/tier` Command

```
/tier                    # Show current tier and force status
/tier coding             # Set tier to coding, clears force
/tier smart force        # Lock tier to smart
```

### Per-User Model Override (`/model` command)

Users can override the default model for any tier:

```
/model                           # Show current model+reasoning for all tiers
/model list                      # List available models (filtered by allowed providers)
/model <tier> <provider/model>   # Set model override for a tier
/model <tier> reasoning <level>  # Set reasoning level
/model <tier> reset              # Remove override, revert to default
```

**Key behavior:**
- Overrides are stored in `UserPreferences.tierOverrides` and persist across conversations
- When a model is set, the default reasoning level from `models.json` is auto-applied
- The model's provider must be in the allowed providers list (`BOT_MODEL_SELECTION_ALLOWED_PROVIDERS`)
- `/tier` selects which tier is active, `/model` customizes what model each tier uses

### `set_tier` Tool

The LLM can switch tiers mid-conversation:

```json
{ "tier": "coding" }
```

- If user has `tierForce=true`, returns error
- Session-only (does not persist)

### Skill `model_tier` Override

```yaml
---
name: code-review
description: Review code changes
model_tier: coding
---
```

When active: skill tier takes precedence over user preference (unless `tierForce=true`).

### Dynamic Tier Upgrade

`DynamicTierSystem` (order=25) runs on subsequent iterations. Scans only current run messages.

**Upgrade signals:**
- File operations on code files (`.py`, `.js`, `.java`, `.go`, etc.)
- Code-related shell commands (`python`, `node`, `mvn`, `cargo`, etc.)
- Stack traces in tool results

**Rules:** Only upgrades to `coding`, never downgrades. Skips if `tierForce=true`.

---

## Model Selection

`ModelSelectionService` centralizes tier-to-model resolution:

```
ModelSelectionService.resolveForTier(tier)
  1. Check UserPreferences.tierOverrides for the tier
  2. If override exists -> use override model + reasoning
  3. Otherwise -> use router config (BOT_ROUTER_*_MODEL)
  4. For reasoning models -> auto-fill default reasoning from models.json
```

**Allowed providers:**
```bash
BOT_MODEL_SELECTION_ALLOWED_PROVIDERS=openai,anthropic   # default
```

---

## Multi-Provider Setup

Mix different LLM providers across tiers:

```bash
BOT_ROUTER_BALANCED_MODEL=openai/gpt-5.1
BOT_ROUTER_SMART_MODEL=anthropic/claude-opus-4-6
BOT_ROUTER_CODING_MODEL=openai/gpt-5.2
```

Requires API keys for all providers used.

---

## models.json Reference

Model capabilities defined in `models.json` at the project root:

| Field | Type | Description |
|-------|------|-------------|
| `provider` | string | Provider name: `openai`, `anthropic`, `zhipu`, `qwen`, `cerebras`, `deepinfra` |
| `displayName` | string | Human-readable name for UI display (in `/model list`) |
| `supportsTemperature` | boolean | Whether to send `temperature` parameter |
| `maxInputTokens` | integer | Max input tokens for non-reasoning models |
| `reasoning` | object | Reasoning config (null for non-reasoning models) |
| `reasoning.default` | string | Default reasoning level (e.g., `"medium"`) |
| `reasoning.levels` | object | Map of level name to `{ "maxInputTokens": N }` |

```json
{
  "models": {
    "gpt-5.1": {
      "provider": "openai",
      "displayName": "GPT-5.1",
      "supportsTemperature": false,
      "reasoning": {
        "default": "medium",
        "levels": {
          "low":    { "maxInputTokens": 1000000 },
          "medium": { "maxInputTokens": 1000000 },
          "high":   { "maxInputTokens": 500000 },
          "xhigh":  { "maxInputTokens": 250000 }
        }
      }
    },
    "gpt-4o": {
      "provider": "openai",
      "displayName": "GPT-4o",
      "supportsTemperature": true,
      "maxInputTokens": 128000
    }
  },
  "defaults": {
    "supportsTemperature": true,
    "maxInputTokens": 128000
  }
}
```

**Resolution order** in `ModelConfigService`:
1. Exact match (`gpt-5.1`)
2. Strip provider prefix (`openai/gpt-5.1` becomes `gpt-5.1`)
3. Prefix match (`gpt-5.1-preview` matches `gpt-5.1`)
4. Fall back to `defaults`

---

## Context Overflow Protection

3-layer defense against context window overflow:

### Layer 1: Auto-Compaction (Preventive)

`AutoCompactionSystem` (order=18) runs before the LLM call:
- Estimates tokens: `sum(message.length) / 3.5 + 8000`
- Threshold: `min(model_max * 0.8, config_max)` (uses per-level limit when available)
- Strategy: LLM summary + keep last N messages
- Fallback: simple truncation if LLM unavailable

### Layer 2: Tool Result Truncation (Per-Result)

`DefaultToolLoopSystem` truncates results > 100K characters with a hint to retry with a more specific query.

### Layer 3: Emergency Truncation (Error Recovery)

`ToolLoopExecutionSystem` catches `context_length_exceeded`:
- Per-message limit: `maxInputTokens * 3.5 * 0.25` (min 10K chars)
- Truncates + retries once
- Persists truncation in session history

---

## Tool Call ID Remapping

When models switch mid-conversation, stored tool call IDs may be incompatible with the new provider. `Langchain4jAdapter` handles this:

- **Function name sanitization:** Replaces non-`[a-zA-Z0-9_-]` characters with `_`
- **ID remapping:** IDs exceeding 40 chars or with invalid chars are remapped to UUID-based IDs

---

## Debugging

### Log Messages

```
[ContextBuilding] Resolved tier: coding (source: skill 'code-review')
[LLM] Model tier: coding, selected model: openai/gpt-5.2, reasoning: medium
```

Dynamic upgrade:
```
[DynamicTier] Detected coding activity, upgrading tier: balanced -> coding
```

### Examples

**Greeting (balanced tier):**
```
User: "Hi" -> tier=balanced -> gpt-5.1 (reasoning: medium)
```

**Code generation (coding tier from skill):**
```
Skill code-review has model_tier: coding
User: "Review this PR" -> tier=coding -> gpt-5.2 (reasoning: medium)
```

**User override via /model:**
```
User ran: /model coding anthropic/claude-sonnet-4-20250514
User: "Fix this bug" -> tier=coding -> claude-sonnet-4-20250514 (reasoning: none)
```

**Dynamic upgrade (balanced -> coding):**
```
Iteration 0: tier=balanced -> gpt-5.1
LLM writes app.py via filesystem tool
Iteration 1: DynamicTier upgrades to coding -> gpt-5.2
```
