---
name: decision-records
description: Add, audit, prune, archive, or restore decision records (ADR-style notes) by judging each on its future decision value, not its age or word count. Use when maintaining a decision log, auditing which records still constrain work, or archiving or rejecting obsolete decisions.
---

# Decision Records

Keep the active decision corpus small without erasing history that can still guide work. Judge every record semantically; word count and age are discovery aids, never archive criteria.

## Classify by future value

- **Keep active**: the decision's rationale, alternatives, negative guarantees, ownership boundary, or reintroduction condition is likely to guide a future change.
- **Archive**: the decision is shipped and complete and its body is unlikely to guide future work.
- **Rejected — keep as a guardrail**: the losing idea is still a tempting, meaningful mistake and the record explains why it loses.
- **Rejected — delete**: the idea is obsolete or no longer prevents re-litigation. Repair or delete inbound links.

Do not archive toward a quota. Inspect every record in scope, classify analogous groups under one principle, and record genuinely borderline cases.

## When adding a record

Audit existing records covering the same decision, mechanism, or rejected alternative. Archive or merge fully superseded ones in the same change; retain and cross-link partial supersessions.

## Archive mechanics

- Move the record to an archive location without editing its body; stamp the archive date only.
- Repair inbound links from active prose: redirect to current authority, or retarget only when the historical snapshot is intentionally cited.
- Archived records are frozen snapshots, not current authority; never edit them.
