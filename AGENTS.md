# Agent Guidelines

Stripe Expert Skills follow the [Agent Skills](https://agentskills.io) open standard.

## Structure

```
skills/<name>/SKILL.md     — Skill instructions (required, <500 lines)
tools/integrations/        — Stripe MCP integration guide
tools/REGISTRY.md          — Skill → MCP tool mapping
```

Compatible directories: `.cursor/skills/`, `.agents/skills/`, `.claude/skills/`

## SKILL.md Format

```yaml
---
name: skill-name
description: Trigger phrases + scope boundaries
metadata:
  version: 1.0.0
---
```

## Stripe MCP Rules

1. Call `GetMcpTools` before `CallMcpTool`
2. Paginate all subscription lists (`limit: 100`, `starting_after`)
3. Never trust `search_stripe_resources` alone for totals — 100 result cap
4. Amounts in cents; normalize annual → monthly for MRR
5. Read-only by default; confirm before writes

## Writing Style

- Direct, actionable, second person
- Tables for metrics; numbered workflows for MCP calls
- Output templates in every skill
