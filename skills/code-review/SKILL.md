---
name: code-review
description: Perform a read-only, defect-first review of a code change (uncommitted diff, base-branch diff, a commit, or a pull request) and return every actionable finding ordered by severity. Use when reviewing a pull request, a diff, or a commit.
---

# Code Review

Inspect the target directly and report findings the author would likely fix. Do not modify files, create commits, push branches, post review comments, or delegate the review.

## Review the change

1. Read the repository's own standards first: its AGENTS.md, contributing docs, and any review checklists. Review against those, not a generic list.
2. Establish the exact comparison base. For a base-branch review, resolve the branch's upstream when it exists, otherwise the local branch; run `git merge-base HEAD <comparison-ref>`, then inspect `git diff <merge-base-sha>`.
3. Read the complete diff plus enough surrounding code to understand each changed path, and continue past the first issue.
4. Check the relevant tests and call sites so every finding is real and actionable.

## Flag an issue only when all of these hold

- It affects correctness, security, performance, or maintainability meaningfully.
- It is discrete and actionable.
- It was introduced by the reviewed change.
- The affected path can be demonstrated from the code.
- The author would probably fix it if they knew.

Do not flag speculative concerns, pre-existing problems, intentional behavior changes, or style nits that do not obscure the code.

## Prioritize

Correctness, lifecycle, security, and broken required behavior over style. A short review with one substantiated blocker is better than a list of nits.

## Report

Present findings first, ordered by severity, one entry per issue:

```text
[P1] Imperative finding title — path/to/file:line
```

Priorities: `P0` release blocker; `P1` urgent defect to fix next; `P2` ordinary defect; `P3` low-impact but worth fixing. If there are no qualifying findings, say `No findings.` and do not invent one. End with a brief overall assessment and any material test gaps or residual risks.
