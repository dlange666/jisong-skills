---
name: jisong-workflow-experiment
description: Run an evidence-driven experiment flow in a repository with local SDD/TDD docs. Use when testing hypotheses, model or policy candidates, tuning, simulations, replay comparisons, retained-versus-candidate decisions, or promotion triggers when a candidate version beats the current retained version.
---

# Jisong Workflow Experiment

Use for exploratory or candidate work that needs a controlled comparison before
normal delivery or promotion.

## Read

Load local control docs, experiment docs, evaluation docs, relevant specs, and
the source paths under test.

## Templates

When creating experiment artifacts, use repo-local templates first. If none
exist, load only the needed shared template:

- `templates/experiment.md` for the experiment brief.
- `templates/eval-test.md` for retained-vs-candidate evidence.
- `templates/promotion.md` for the promotion trigger when a candidate wins.

## Flow

1. Hypothesis: state the candidate change and measurable expected effect.
2. Setup: isolate inputs, environment, data snapshots, seeds, and control arm.
3. Feedback: define the test/harness/replay that decides the experiment.
4. Execution: run candidate logic without mutating the retained production path
   or shared state unless local docs explicitly allow it through an approval gate.
5. Artifact: write retained-vs-candidate evidence using the local metric format.
6. Decision: record Green/Red/Blocked and why.
7. Promotion: if the candidate version qualifies by beating the current retained
   version on the predeclared criteria, create a promotion artifact and route it
   through the local promotion or execution flow.
8. Closure: promote accepted work through that flow, or remove rejected candidate
   code and artifacts from production paths.

## Promotion Trigger

Track both versions explicitly, for example `current=v1` and
`candidate=v2_YYYYMMDD`. A Green experiment does not silently mutate the
retained baseline.

A candidate qualifies for promotion when:

- the candidate beats the current retained version on the declared comparison
  scope and metrics;
- the reproduction commands and artifacts are recorded;
- rollback or revert expectations are stated.

Promotion is completed only after the promotion artifact passes local review,
approval, delivery, and optional ops gates.

## Ops Gate

Experiments should prefer isolated data, temp artifacts, isolated local
environments, or read-only replay. If any experiment setup, candidate run, or
promotion step must mutate production or shared state, pause before the mutation
and route that mutation through the local execution or promotion flow. If no
repo-local ops template exists, use `jisong-workflow-execution`'s
`templates/ops-gate.md` structure there. Do not count the approval wait as an
experiment failure.

## Guardrails

- Use the same input scope for control and candidate.
- Keep temporary data and generated reports out of git unless local docs require
  retaining them as evidence.
- Do not let rejected experiment code survive in a production path.
- Do not replace the retained version directly from the experiment loop.
- Do not mutate production or shared state without an explicit approval gate.
- Send reports or notifications only when local docs require them.
