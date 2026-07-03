---
name: jisong-workflow-execution
description: Run the SDD/TDD delivery loop in a repository with local control docs. Use when implementing or validating product behavior, code, tests, docs, or task records through Spec/Plan/Task/Implement/Verify with evidence, review gates, ops approval gates, and bounded iteration.
---

# Jisong Workflow Execution

Use for normal delivery work after `jisong-workflow` routes the task here. This
skill is an autonomous delivery loop: classify the entry point, produce or update
the missing artifacts, implement through feedback, verify with evidence, then
stop at the locally defined delivery boundary.

## Read

Load local control docs, then the relevant long-lived spec, plan, task, evidence,
and affected source paths. Do not assume every repository uses the same docs
directory shape. Extract hard rules, delivery mode, branch policy, review policy,
test commands, artifact directories, and any manual approval gates before editing.

## Hard Rules

- Read and obey local control docs before editing.
- Create or use the locally required branch before file edits.
- Do not bypass an earlier stage whose artifact is missing or fails its gate.
- Update specs before downstream work when boundaries or contracts change.
- Record current feedback evidence for code-producing work.
- Record quality loops in the task; if no task exists, record them in eval-test.
- Run review before PR, merge, or completion; failed review blocks delivery.
- Ask before any `+ops-gate` action that mutates production or shared state.
- Route pure stale-code cleanup, pruning, naming audits, or hygiene-only work to
  `jisong-workflow-cleanup` instead of this execution loop.
- Mark complete only after the route-specific evidence, review, and local
  delivery gates are satisfied.

## Step 0

Report the entry decision in one concise line, then proceed:

`task=<kind>[+flag] | slug=<slug> | entry=<stage> | terminal=<terminal>`

Use local task codes when defined. Otherwise classify conservatively:

| Kind | Entry | Terminal | Evidence Rule |
|---|---|---|---|
| `feat` | Spec, unless artifacts already pass | Local delivery | Red-green evidence |
| `design` | Spec or Plan | Planning boundary | Measurable acceptance evidence |
| `fix` | Implement after reproduction | Local delivery | Reproduction is red evidence |
| `rollback` | Revert flow | Local delivery | Revert reason and verification |
| `refactor` | Implement | Local delivery | Before/after green evidence |
| `perf` | Implement | Local delivery | Before/after metric and green evidence |
| `adapt` | Earliest affected stage | Local delivery | Config, build, or environment evidence |
| `verify` | Verify | Evidence boundary | Current reproducible evidence |

Pure cleanup, stale-code pruning, archive maintenance, naming audits, and
hygiene-only consolidation belong to `jisong-workflow-cleanup`. Keep only
implementation-internal cleanup that is necessary to complete the current
execution slice here.

Flags:

| Flag | Applies When | Gate |
|---|---|---|
| `+lightweight` | trivial behavior-preserving edit | Branch, review, summary, and minimal check |
| `+ops-gate` | action mutates production or shared state | Ask before mutation; record rollback and output |

## Templates

When creating or normalizing artifacts, use repo-local templates first. If none
exist, load only the needed shared template:

- `templates/spec.md` for durable behavior or architecture specs.
- `templates/plan.md` for execution plans.
- `templates/task.md` for atomic implementation tasks.
- `templates/eval-test.md` for validation evidence.
- `templates/ops-gate.md` for shared or production state-change approval.

## Loop

Move through stages in order, starting at the Step 0 entry point. Do not bypass
an earlier stage whose artifact is missing or fails its gate.

| Stage | Output | Gate |
|---|---|---|
| Spec | durable behavior contract | measurable AC, clear boundaries, hard-rule check |
| Plan | implementation approach | ordered slices, risks, verification plan, hard-rule check |
| Task | atomic work record | DoD traces to AC, feedback loop named, loop log ready |
| Implement | code or docs change | TDD red-green-refactor, or documented substitute |
| Verify | eval evidence | every AC has reproducible green evidence |

If a later stage reveals an upstream error, return to the earliest wrong stage,
update downstream artifacts, and record the deviation or loop entry. Quality
defects iterate automatically up to the local cap; if no cap exists, use 5
attempts. Missing requirements, credentials, irreversible choices, or production
actions are not quality loops; ask the user before proceeding.

Loop count resumes from the existing artifact. Use the task `Loop Log` when a
task exists. If the route has no task artifact, use the eval-test `Loop Log`.

## Feedback Rules

- Feature or fix work needs a red signal before the change and green evidence
  after it. A bug reproduction is valid red evidence.
- Refactor, implementation-internal cleanup, and performance work that preserves
  behavior use before and after green evidence instead of forced red.
- Pure docs or design work defines measurable acceptance evidence but does not
  invent code tests.
- Record commands and outputs in eval evidence, not only in chat.
- Keep acceptance criterion IDs stable from spec through plan, task, and
  eval-test. Add new IDs instead of renaming downstream IDs.

## Lightweight Path

Use `+lightweight` only for trivial behavior-preserving edits such as typo fixes,
formatting, broken links, comments, or small copy changes. It skips shared
spec/plan/task/eval-test templates unless local docs require them.

Required lightweight gates:

- branch or worktree policy from local docs;
- smallest reasonable check, such as link check, formatting check, or smoke test;
- review before PR, merge, or completion;
- short delivery summary with changed files, check result, and residual risk.

## Ops Gate

`+ops-gate` is not a task kind. It is a flag for any command that would mutate
production or shared environment state: deploy, restart, config switch, feature
flag, schema change, data migration, shared data deletion, scheduled job change,
or another side-effectful operation.

If an ops mutation is discovered after Step 0, pause, update the entry decision
to include `+ops-gate`, and add the ops artifact before any mutation. Before the
mutating command, record the command, target, impact, rollback plan,
verification plan, and approval state in `templates/ops-gate.md` or the
repo-local equivalent. Read-only checks, dry runs, status reads, and local tests
may run before approval. The mutating command must wait for user confirmation,
and its output must be copied into eval evidence.

## Delivery

1. Check `git status`. If unrelated user changes exist, list them and ask before
   branching or editing.
2. Create or use the branch required by local docs before file edits. Do not work
   directly on a protected main branch unless local docs explicitly allow it.
3. Keep implementation inside the local ownership boundary. Update specs before
   code when boundaries or contracts change.
4. Run focused checks first, then broader checks when risk warrants it.
5. Run review before PR, merge, or completion. If review fails, do not deliver;
   summarize completed work, failing checks, files, impact, loop count, and the
   proposed next fix, then wait for confirmation.
6. Mark work complete only after the route-specific completion gate is satisfied:
   code-producing routes need green eval evidence; design-only routes need the
   spec/plan gate and review; lightweight routes need summary, minimal check,
   review, and local delivery.

## Review Checklist

- Local hard rules and artifact lifecycle are followed.
- All acceptance criteria trace to evidence.
- AC IDs stay stable across spec, plan, task, and eval-test.
- Current verification was rerun; stale historical output is not the only proof.
- Review result is recorded in eval evidence or the local review artifact.
- Branch, commit, PR, or direct-merge naming follows local docs.
- No runtime artifacts or generated files are included unless local docs require
  them as durable artifacts.
- Follow-up that is not part of this slice is recorded as tech debt.

## Guardrails

- Do not change unrelated scope without user approval.
- Do not silently skip task-state or evidence requirements.
- Do not commit runtime artifacts unless local docs explicitly classify them as
  durable source artifacts.
- Do not create PRs, merge, deploy, migrate, or change production state when local
  docs require manual confirmation and it has not been granted.
