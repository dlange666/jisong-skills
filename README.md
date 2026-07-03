# jisong-skills

Shared Codex skills for repositories that use Jisong's SDD/TDD harness.

## Diagnosis

`investment-analyzer` and `auto-majiang` should share one generic harness because
their operating pattern is the same:

- repository-local control docs are canonical;
- work routes through output-based SDD/TDD loops;
- outputs are mapped by owned artifact rather than by project name;
- artifacts have stable templates for spec, plan, task, evidence, experiments,
  promotion, cleanup, ops approval, and tech debt;
- runtime artifacts stay out of git unless local docs explicitly allow them;
- the agent must read local control docs before changing files.

Project-specific facts stay in each repository. This repo must not encode
project paths, domain rules, secrets, deployment commands, or production policy.

## Skills

- `jisong-workflow`: generic router for repositories with local SDD/TDD control docs.
- `jisong-workflow-execution`: delivery loop for spec, plan, task, code, and evidence.
- `jisong-workflow-experiment`: controlled experiment loop and retained-vs-candidate evidence.
- `jisong-workflow-cleanup`: cleanup and consolidation loop.
- `jisong-workflow-techdebt`: non-urgent follow-up capture without implementation.

## Templates

Templates live inside the owning skill under `templates/`. Use a repository-local
template first when it exists; otherwise use these shared templates for consistent
artifact shape:

- `jisong-workflow/templates/route-decision.md`
- `jisong-workflow-execution/templates/spec.md`
- `jisong-workflow-execution/templates/plan.md`
- `jisong-workflow-execution/templates/task.md`
- `jisong-workflow-execution/templates/eval-test.md`
- `jisong-workflow-execution/templates/ops-gate.md`
- `jisong-workflow-experiment/templates/experiment.md`
- `jisong-workflow-experiment/templates/eval-test.md`
- `jisong-workflow-experiment/templates/promotion.md`
- `jisong-workflow-cleanup/templates/cleanup.md`
- `jisong-workflow-techdebt/templates/techdebt.md`

## Maintenance Rules

- Keep project-specific constraints in each project's `AGENTS.md`, `CLAUDE.md`,
  and docs.
- Keep these skills generic and harness-level only.
- Update project docs first when project governance changes.
- Update these shared skills only when the reusable SDD/TDD harness changes.
