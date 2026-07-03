---
name: jisong-workflow
description: Route work in repositories that use a local SDD/TDD harness and AGENTS.md-style control docs. Use when a task mentions Jisong workflow, SDD, TDD, output-based delivery, local control docs, or when working in a repo whose local rules should be read before acting.
---

# Jisong Workflow

Use this as the generic entry skill for repositories with a local SDD/TDD
control plane. It must not encode project-specific policy; repository docs stay
canonical.

## First Read

Load local control docs in this order, skipping files that do not exist:

1. `CLAUDE.md`
2. `AGENTS.md`
3. `WORKFLOW.md`
4. `README.md`
5. task-specific docs named by the user or local control docs

## Hard-Rule Gate

Before editing files, extract hard rules from the local control docs. Look for
absolute language such as `must`, `must not`, `never`, `forbidden`,
`prohibited`, `disallowed`, and local-language equivalents.

For each relevant hard rule:

1. state the rule;
2. confirm the planned approach complies;
3. stop or reroute if it would violate the rule.

## Route The Work

Choose one route before implementation:

- Execution: Spec/Design/Plan -> Task -> TDD/Implement -> Evidence.
- Experiment: Hypothesis -> Setup -> Execution -> Artifact -> Decision.
- Cleanup: remove stale code/artifacts, consolidate maintained paths, record cleanup.
- Tech debt: record non-urgent follow-up without implementation.

Use local route names if the repository defines different terms.

## Templates

If a route decision or hard-rule audit needs to be written down and no
repo-local template exists, read `templates/route-decision.md` and use that
shape. Do not load route templates unless producing that artifact.

## Output Mapping

Map by owned output, not by title text:

- Scope or design output: spec, architecture, plan, task decomposition.
- Implementation output: tests, code, task-state update.
- Evidence output: validation, acceptance evidence, pass/fail decision.
- Cleanup output: stale-code cleanup, naming, consolidation, hygiene logs.

## Defaults

- Treat repository-local files as canonical. Skills are execution guides only.
- Prefer the local SDD/TDD harness, test commands, docs taxonomy, and task format.
- Keep implementation inside local domain/module boundaries.
- Keep runtime artifacts, logs, screenshots, model files, DBs, and generated
  reports out of git unless local docs explicitly allow them.
