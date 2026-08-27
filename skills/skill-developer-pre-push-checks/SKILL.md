---
name: skill-developer-pre-push-checks
description: Run the smallest set of tests and checks that cover the outgoing (or just-published) diff before pushing, instead of reflexively running the full suite. Use before pushing, force-pushing, marking ready for review, or claiming checks pass.
---

# Pre-Push Checks

Run relevant local evidence once before a push. Git hooks are narrow (staged lint, whitespace, vendored-source metadata); CI owns exhaustive coverage and the platform matrix. This skill selects the narrowest checks that cover the diff.

## Inspect the outgoing change

1. Confirm the checkout and branch (`git status --short --branch`, `git rev-parse --show-toplevel`).
2. Verify the live PR base or stack parent, fetch that ref, and inspect the complete scope against it (`git diff <base>` or your repo's scope command). Never guess the base. After a base merge, recompute and rerun only checks invalidated by the merge.

## Select relevant evidence

- Package or script behavior: run the owning focused test.
- Documentation: run the doc and link checks.
- Model-, editor-, CLI-, or terminal-visible output: run the owning snapshot or runnable-example scenario.
- Manifests, exports, build config, worker/bin entries: build plus the owning built-artifact smoke.
- Real provider behavior: the relevant end-to-end target (never print secrets).

Do not repeat a passing check merely because a commit or push follows. Do not run typecheck right before push solely to duplicate the pre-push hook.

## Protect history-rewriting pushes

Record the exact remote OID before a standalone rewrite and push with `--force-with-lease=<branch>:<observed-oid>`. Stacked-PR tooling supplies lease protection for managed branches (see merge-stacked-prs). Raw `--force` is never allowed. After a rewritten push, fetch live heads and re-audit review threads, approvals, mergeability, and checks.

## Handle failures

If a relevant check fails before an ordinary push, stop and fix or explain the blocker - do not push and hope CI differs. If a failure looks environment-specific, prove it: record the exact command and mismatch, confirm non-platform evidence, and bypass a hook only when the user explicitly agrees.

## Push procedure

1. Run the selected relevant checks once. 2. Commit and inspect files the pre-commit fixer changed. 3. Push normally (or with the exact lease for an authorized rewrite). 4. Verify the remote ref matches local HEAD. 5. Inspect remote CI after the push and report pending checks as pending.
