---
name: jisong-workflow-techdebt
description: Record non-urgent follow-up without starting implementation. Use when the user asks to capture tech debt, backlog items, deferred cleanup, known gaps, or follow-up work under a local SDD/TDD workflow.
---

# Jisong Workflow Tech Debt

Use when the work should be recorded for later rather than implemented now.

## Read

Load local control docs and the spec, plan, task, or evidence that revealed the
gap.

## Templates

When recording deferred work and no repo-local tracker format exists, read
`templates/techdebt.md`. Do not load tech-debt templates unless producing that
artifact.

## Flow

1. Describe the gap and why it matters.
2. Record the owner/surface, trigger, and acceptance shape in the local tracker.
3. Keep it out of active plans and code unless the user explicitly promotes it.
4. If promoted, return to `jisong-workflow` for routing with a scoped task.

## Guardrails

- Do not smuggle implementation into a debt-recording task.
- Keep entries concise and actionable.
- Prefer local tracker formats over inventing a new one.
