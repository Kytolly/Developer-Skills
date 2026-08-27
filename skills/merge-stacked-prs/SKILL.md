---
name: merge-stacked-prs
description: Land a stack of dependent GitHub PRs through GitHub's native stack object and gh stack merge, instead of merging and retargeting individual PRs by hand. Use when merging a stack, a PR whose base is another open PR's branch, or several related PRs in sequence.
---

# Landing a GitHub PR Stack

Use the native GitHub stack object and gh stack merge; do not reproduce stack semantics with per-PR merge plus retarget.

## Requirements

- Every head branch lives in the same repository (cross-fork chains are unsupported).
- The native gh stack feature is available; hard-stop if it is not.

## Establish the stack

Fetch current PR metadata and exact head OIDs; never trust branch names. Confirm one bottom-to-top dependency chain and the official stack order.

## Merge

Submit the whole stack (or an explicitly bounded prefix) through gh stack merge --yes --merge. Do not pass --delete-branch, retarget dependents, or issue per-PR merge commands. If the merge reports a blocker, resolve it or stop and report; never fall back to gh pr merge.

## Verify

Wait for every selected PR to report MERGED; a queued request is not a landing. Delete branches only after each PR reports MERGED and GitHub reports no open PR using it as a base.
