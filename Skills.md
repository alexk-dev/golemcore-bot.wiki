# Skills

How to create, configure, and orchestrate skills.

A **skill** is a markdown file with YAML frontmatter that can:
- extend/override the system prompt
- declare required variables
- start MCP servers (tool extensions)
- request transitions to other skills

---

## Skill format

`workspace/skills/<name>/SKILL.md`

```markdown
---
name: my-skill
description: What this skill does
model_tier: coding   # optional
mcp:                 # optional
  command: npx -y @modelcontextprotocol/server-github
  env:
    GITHUB_PERSONAL_ACCESS_TOKEN: ${GITHUB_TOKEN}
---

Skill instructions…
```

---

## Model tier preference

Skills may declare a preferred tier via `model_tier`.
The final tier is resolved by the routing rules (see [[Model Routing]]).

---

## MCP integration

MCP servers are the preferred way to add large tool surfaces without adding Java code.
When a skill activates, its MCP server can be started and its tools become available to the model.

---

## Skill transitions

Skills can request a transition using `skill_transition`.
Pipelines can be implemented via:
- `next_skill`
- `conditional_next_skills`

---

See also: [[Tools]] and [[Architecture]].
