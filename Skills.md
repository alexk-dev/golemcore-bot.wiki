# Skills

How to create, configure, and orchestrate skills for the bot.

---

## Overview

A **skill** is a markdown file with YAML frontmatter that defines the bot's behavior for a specific task. Skills control the system prompt, required variables, tool integrations (including MCP servers), and pipeline transitions.

```
workspace/skills/
+-- greeting/
|   +-- SKILL.md
+-- code-review/
|   +-- SKILL.md
|   +-- vars.json          # per-skill variables
+-- research/
|   +-- SKILL.md
+-- variables.json          # global variables
```

When a skill is activated (via `skill_transition` tool or pipeline), its content becomes part of the system prompt sent to the LLM.

---

## Quick Start

### Minimal Skill

Create `workspace/skills/greeting/SKILL.md`:

```markdown
---
name: greeting
description: Handle greetings and casual conversation
---

You are a friendly assistant. When the user greets you,
respond warmly and ask how you can help today.
```

The bot automatically discovers this skill on reload or restart.

---

## SKILL.md Format

```markdown
---
# YAML frontmatter (configuration)
name: my-skill
description: What this skill does
---

# Skill content (markdown)

Instructions for the LLM when this skill is active...
```

---

## Frontmatter Reference

### Core Fields

```yaml
name: my-skill              # Unique identifier
description: Brief summary   # Used for /skills list
model_tier: coding           # Optional: preferred model tier (balanced/smart/coding/deep)
```

The `model_tier` field sets the preferred model tier when this skill is active. It is overridden if the user has force enabled via `/tier <tier> force`. See [[Model Routing]].

### Requirements

```yaml
requires:
  env:                       # Required environment variables
    - OPENAI_API_KEY
    - GITHUB_TOKEN
  binary:                    # Required binaries on PATH
    - node
    - npx
  skills:                    # Dependencies on other skills
    - base-assistant
```

If any requirement is unmet, the skill is marked as **unavailable**.

### Variables

```yaml
vars:
  API_KEY:
    description: "API key for the service"
    default: ""
    required: true           # Skill unavailable if not resolved
    secret: true             # Masked in logs

  ENDPOINT: "https://api.example.com"   # Shorthand
```

**Resolution priority** (first match wins):

| Priority | Source |
|----------|--------|
| 1 | Per-skill file: `skills/{name}/vars.json` |
| 2 | Global file (skill section): `variables.json` -> `{"my-skill": {"VAR": "value"}}` |
| 3 | Global file (shared): `variables.json` -> `{"_global": {"VAR": "value"}}` |
| 4 | Environment variable: `System.getenv("VAR")` |
| 5 | Default from frontmatter |

Use `{{VAR_NAME}}` placeholders in skill content:

```markdown
---
vars:
  ENDPOINT:
    default: "https://api.example.com"
---

Call the API at {{ENDPOINT}}.
```

---

## MCP Server Integration

Skills can declare an [MCP (Model Context Protocol)](https://modelcontextprotocol.io/) server. When the skill is activated, the bot starts the MCP server process, discovers its tools, and makes them available to the LLM.

```yaml
mcp:
  command: npx -y @modelcontextprotocol/server-github
  env:
    GITHUB_PERSONAL_ACCESS_TOKEN: ${GITHUB_TOKEN}
  startup_timeout: 30        # seconds (default: 30)
  idle_timeout: 10            # minutes (default: 5)
```

| Field | Default | Description |
|-------|---------|-------------|
| `command` | -- | **Required.** Command to start the MCP server (stdio) |
| `env` | `{}` | Environment variables passed to the process |
| `startup_timeout` | 30 | Seconds to wait for initialization |
| `idle_timeout` | 5 | Minutes of inactivity before stop |

### MCP Lifecycle

1. User message arrives, routing selects this skill
2. `ContextBuildingSystem` detects `skill.hasMcp()`
3. `McpClientManager.getOrStartClient(skill)` starts server process
4. MCP handshake: `initialize` -> `tools/list`
5. Each MCP tool wrapped as `McpToolAdapter` and registered for LLM
6. LLM calls MCP tools just like native tools
7. After `idle_timeout`, server process is stopped

### Example: GitHub Skill with MCP

```markdown
---
name: github-assistant
description: Work with GitHub repos, issues, and PRs
requires:
  env: [GITHUB_TOKEN]
  binary: [npx]
vars:
  GITHUB_TOKEN:
    required: true
    secret: true
mcp:
  command: npx -y @modelcontextprotocol/server-github
  env:
    GITHUB_PERSONAL_ACCESS_TOKEN: ${GITHUB_TOKEN}
  startup_timeout: 45
  idle_timeout: 10
---

You are a GitHub assistant. Use the available MCP tools to:
- Search repositories
- Read and create issues
- Review pull requests
```

---

## Skill Pipelines

Pipelines allow skills to **chain together** for multi-step workflows.

### Automatic Transitions (`next_skill`)

After the LLM finishes responding, automatically activate the next skill:

```yaml
---
name: gather-requirements
next_skill: write-spec
---
Ask the user about their requirements...
```

```yaml
---
name: write-spec
next_skill: code-generator
---
Write a technical specification...
```

Creates: **gather-requirements** -> **write-spec** -> **code-generator**

### Conditional Transitions (`conditional_next_skills`)

The LLM decides which path to take using the `skill_transition` tool:

```yaml
---
name: triage
conditional_next_skills:
  bug_report: bug-handler
  feature_request: feature-planner
  question: knowledge-base
---
Classify the user's message and route to the appropriate handler.
```

### Pipeline Depth Limit

Maximum **5 transitions** to prevent infinite loops.

### Combining Both

A skill can have both `next_skill` (fallback) and `conditional_next_skills` (explicit transitions take priority).

---

## Skill Activation

Skills are activated through explicit mechanisms:

- **LLM-initiated transition:** The LLM calls the `skill_transition` tool to activate a skill
- **Pipeline transitions:** `next_skill` (automatic) or `conditional_next_skills` (conditional)
- **No active skill:** Bot runs with base system prompt and includes a summary of all available skills

There is no automatic skill routing. The main LLM sees skill summaries in the system prompt and decides when to transition.

---

## Progressive Loading

- **No skill selected:** System prompt includes brief summary of all skills (name + description)
- **Skill selected:** Full skill content included in system prompt

Prevents context bloat with many skills.

---

## Creating Skills at Runtime

The LLM can create skills via the `skill_management` tool:

| Operation | Description |
|-----------|-------------|
| `create_skill` | Create new skill with name, description, content |
| `list_skills` | List all available skills |
| `get_skill` | Get full content of a skill |
| `delete_skill` | Delete a skill |

**Validation:**
- Name: `^[a-z0-9][a-z0-9-]*$`, max 50 chars
- Description: max 200 chars
- Content: max 50,000 chars
- Cannot overwrite existing skills

---

## Full Example

```markdown
---
name: code-review
description: Review code changes and suggest improvements
requires:
  env: [GITHUB_TOKEN]
  binary: [npx]
vars:
  GITHUB_TOKEN:
    required: true
    secret: true
  REVIEW_STYLE:
    default: "balanced"
  MAX_FILES:
    default: "20"
mcp:
  command: npx -y @modelcontextprotocol/server-github
  env:
    GITHUB_PERSONAL_ACCESS_TOKEN: ${GITHUB_TOKEN}
  idle_timeout: 15
next_skill: review-summary
conditional_next_skills:
  critical_issues: security-audit
  needs_tests: test-generator
---

# Code Review Assistant

Review style: **{{REVIEW_STYLE}}** | Max files: {{MAX_FILES}}

Analyze code for bugs, security issues, performance, and style.

- If critical security issues found -> transition to `security-audit`
- If code lacks tests -> transition to `test-generator`
- Otherwise -> automatic transition to `review-summary`
```

---

## Configuration

```bash
# Skills
BOT_SKILLS_ENABLED=true
BOT_SKILLS_DIRECTORY=skills

# Tier management
BOT_TOOLS_TIER_ENABLED=true

# Skill tools
BOT_TOOLS_SKILL_MANAGEMENT_ENABLED=true
BOT_TOOLS_SKILL_TRANSITION_ENABLED=true

# MCP
MCP_ENABLED=true
BOT_MCP_DEFAULT_STARTUP_TIMEOUT=30
BOT_MCP_DEFAULT_IDLE_TIMEOUT=5
```
