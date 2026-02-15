# Model Routing

How the bot selects the right model **per request** and how routing interacts with ToolLoop.

This page reflects the post-refactor architecture where ToolLoop owns the internal loop and **request-time conversation views** handle masking/flattening.

---

## Overview

The bot routes each LLM request using a **tier** (balanced / smart / coding / deep). Tier can come from:
1. **User preference** (e.g. `/tier`)
2. **Active skill** (`model_tier` in skill frontmatter)
3. **Dynamic upgrades** (e.g. detecting code activity)
4. Fallback: `balanced`

Model routing is applied for **every LLM request**, including requests performed inside ToolLoop iterations.

---

## ToolLoop implications

### Routing must work inside the loop
ToolLoop calls the LLM multiple times inside a single turn. Each request still goes through the same routing rules.

### Provider/tool-call compatibility (request-time view)
When switching models/providers mid-turn, provider-specific tool-call IDs/names can become incompatible.
The bot solves this using a **request-time conversation view builder**:
- raw history stays intact
- the outgoing request view may apply:
  - **flattening on model switch**
  - **tool-call ID/name normalization**
  - **explainable truncation** (with diagnostics)

The view builder records diagnostics so logs can explain *why* a transformation happened.

---

## Configuration

Each tier maps to a concrete model name (provider-prefixed strings are allowed):

```bash
BOT_ROUTER_BALANCED_MODEL=openai/...
BOT_ROUTER_SMART_MODEL=anthropic/...
BOT_ROUTER_CODING_MODEL=openai/...
BOT_ROUTER_DEEP_MODEL=openai/...
```

If a tier is not set anywhere, `balanced` is used.

---

## Debugging

Useful things to inspect:
- resolved tier source (user vs skill vs dynamic)
- selected model for the current request
- view-builder diagnostics (flattened/truncated/masked)

See also: [[Configuration]] and [[Architecture]].
