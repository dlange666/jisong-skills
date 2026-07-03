---
name: jisong-workflow-cleanup
description: Run repository cleanup under a local SDD/TDD control plane. Use when removing stale code, pruning runtime artifacts, consolidating duplicate implementations, auditing names, or recording cleanup work.
---

# Jisong Workflow Cleanup

Use for hygiene work after `jisong-workflow` routes the task here.

## Read

Load local control docs, cleanup logs or trackers if present, and affected source
paths. Treat archive or legacy directories according to local rules.

## Hard Rules

- Check local git/worktree status before editing or deleting files.
- Preserve unrelated user changes.
- Use the locally required branch, review, and delivery gates.
- Prove the surviving path still works with focused evidence.
- Do not remove archive, runtime, or generated data unless local docs allow it.
- Record residual follow-up as tech debt instead of expanding cleanup scope.

## Templates

When recording cleanup and no repo-local cleanup format exists, read
`templates/cleanup.md`. Do not load cleanup templates unless producing that
artifact.

## Flow

1. Scan the smallest relevant subtree first.
2. Identify stale files, duplicate implementations, generic names, old wrappers,
   and runtime artifacts.
3. Preserve active work and user changes.
4. Consolidate surviving logic into the maintained path.
5. Remove stale artifacts only when local rules permit it.
6. Update docs or cleanup logs when boundaries or responsibilities changed.
7. Keep non-urgent follow-up in tech debt instead of expanding cleanup scope.

## Completion Gate

Cleanup is complete only when the maintained path is identified, stale paths are
removed or explicitly retained, focused verification passes, review passes, and
the local delivery condition is satisfied.

## Guardrails

- Do not convert cleanup into feature work without explicit approval.
- Do not keep old and new implementations alive without a current transition plan.
- Do not remove archive or runtime data unless local docs allow it.
