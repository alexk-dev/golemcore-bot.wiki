# Memory System

How the bot persists conversation state and why raw history preservation matters for ToolLoop.

---

## Layers

- **Session (raw message history)** — persisted per chat/session
- **Daily notes** — lightweight diary-style log
- **Long-term memory file** — curated facts
- **Optional RAG index** — semantic retrieval

---

## Raw session history (canonical)

The session message list is the canonical source for:
- future LLM context
- debugging and auditing
- tool-call / tool-result pairing

### Reliability guarantee
Session saving is performed in a **`finally` path** of the main loop so the last inbound message and intermediate steps are not lost on failures/timeouts.

---

## Request-time conversation views

ToolLoop (and other systems) build a **request-time view** of the conversation to satisfy provider constraints without mutating raw history.

Typical transformations:
- masking/normalizing tool-call IDs and function names
- flattening on model/provider switch
- truncation / compaction (when enabled)

The view builder can emit diagnostics to explain why a transformation occurred.

---

## Compaction

Compaction reduces the effective history for context-window reasons.
Depending on configuration, compaction may replace older content with a system summary.

---

## Where memory is written

- Session persistence: session storage service
- Daily notes: memory persist system
- Long-term memory: filesystem writes (explicit)

---

See also: [[Architecture]] and [[Configuration]].
