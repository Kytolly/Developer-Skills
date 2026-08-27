---
name: skill-developer-decision-records
description: Add, audit, prune, archive, or restore decision records (ADR-style notes) by judging each on its future decision value, not its age or word count. Use when maintaining a decision log, auditing which records still constrain work, or archiving or rejecting obsolete decisions.
---

# Decision Records

Reduce the active decision corpus without erasing history that can still guide work. Judge every record semantically; word count and age are discovery aids, never archive criteria.

## Read the contracts first

Read the decision-record rules and archive instructions before classifying. Use current code, configuration, docs, newer records, and inbound links to establish whether a rationale still owns or constrains anything.

## Classify by future value

- **Implemented — keep active:** retain a record when its rationale, alternatives, negative guarantees, durable or wire semantics, ownership boundary, security rule, or reintroduction condition is likely to guide a future change. Length does not matter.
- **Implemented — archive:** archive when the shipped decision is complete and its body is unlikely to guide future work (one-off UI, a narrow adapter, a minor closed bug, superseded implementation detail).
- **Proposed — never archive:** keep a live proposal active; if it is no longer worth pursuing, reject it with an honest reason.
- **Rejected — keep as a guardrail:** retain only when the losing proposal remains a tempting, meaningful mistake and the record explains why it loses.
- **Rejected — delete:** delete when the idea is obsolete, superseded, no longer plausible, or unlikely to prevent re-litigation. Repair or delete inbound links.

Do not archive toward a quota. Inspect every record in scope, classify analogous groups under one principle, and record genuinely borderline decisions.

## Calibrated examples

These examples set the bar; the word counts show that size is not the test.

Archive implemented records such as: a collapsed UI control (closed, minor UI behavior); a substantial adapter with little future design leverage; completed machinery whose current generator is authoritative.

Keep implemented records such as: a foundational authority and durability boundary; a cross-product ownership rule; a durable storage and identity policy; a record that still guides scheduling and tuning; a record kept until a coordinated reintroduction condition lands.

For rejected records: keep one whose merge temptation remains meaningful; delete one whose premise is obsolete; delete one superseded by a later decision.

## When adding a record

Every new record triggers a scoped audit of active records covering the same decision, mechanism, or rejected alternative. Archive or merge fully superseded ones in the same change; retain and cross-link partial supersessions; reject obsolete proposals; delete rejected records that no longer prevent a plausible mistake.

## Archive mechanics

1. Move the record to an archive location without editing its body; stamp the archive date only.
2. Repair inbound links from active prose: redirect to current authority, retarget to the archived path only when the historical snapshot is intentionally cited, or delete.
3. After sealing, never edit, move, translate, reformat, or delete it. Archived records remain valid inbound-link targets but are historical snapshots, not authority for current behavior.

## Validate and report

Run the archive verifier and the relevant doc/link checks, then `git diff --check`. Report kept active records, archived records, kept and deleted rejected records, rejected proposals, and every borderline case.
