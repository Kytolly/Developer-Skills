---
name: pre-push-checks
description: Run the smallest set of tests and checks that cover the outgoing (or just-published) diff before pushing, instead of reflexively running the full suite. Use before pushing, force-pushing, marking ready for review, or claiming checks pass.
---

# Pre-Push Checks

Run relevant local evidence once before a push. Git hooks and CI own the exhaustive matrix; this skill selects the narrowest checks that cover the diff.

## Inspect the change

Confirm the branch, verify the live base, and inspect the full scope against it. Never guess the base ref.

## Select relevant evidence

- Package or script behavior: run the owning focused test.
- Documentation: run the doc and link checks.
- Model-, editor-, CLI-, or terminal-visible output: run the owning snapshot or runnable-example scenario.
- Manifests, exports, build config, worker/bin entries: build plus the owning built-artifact smoke.
- Real provider behavior: the relevant end-to-end target (never print secrets).

Do not repeat a passing check merely because a commit or push follows.

## Protect history-rewriting pushes

Record the exact remote OID before a standalone rewrite and push with --force-with-lease. For stacked PRs, use the native stack tooling (see merge-stacked-prs). Raw --force is never allowed.

## Handle failures

If a relevant check fails before an ordinary push, stop and fix or explain it - do not push and hope CI differs. After a push, verify the remote ref matches local HEAD and inspect CI.
