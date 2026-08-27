---
name: code-prose
description: Write, review, restore, trim, or audit prose across Markdown, JSDoc, code and test comments, prompts, descriptions, diagnostics, and CLI/UI strings. Use when writing comments or docs, or when asked to trim, audit, or improve prose; keep enough to preserve the contract, remove reasoning transcripts, repetition, and decoration.
whenToUse: Use when the task is about how to phrase comments, JSDoc, docs, prompts, or visible strings.
---

# Code Prose Standard

Write enough to preserve the contract, then remove reasoning transcripts, repetition, and decoration. A contract is an obligation, invariant, precondition, postcondition, or compatibility promise that a caller, callee, implementer, producer, or consumer relies on.

## Core rules

- **Comments state non-obvious contracts or rationale** that code cannot express; they do not restate what the code implies.
- **One fact, one home.** Explain once at the owning place and link; essential contract facts may repeat locally.
- **Document current state, not change history.** Avoid "used to", "no longer", "renamed", PRs, commits, and stack positions in durable prose. Put change stories in commits or decision records.
- **Preserve the complete proposition** before editing: actor, action, condition, timing, modality (must/may/never), negative guarantee, exception, ownership, side effect, failure mode, consequence.
- **Trim chain-of-thought leakage**: prose whose vantage is the authoring session (decision ids, "this PR adds", "rejected in review", control-flow narration, hedges). Restate the surviving fact so it stands on its own; delete the transcript around it. Never delete a passage that carries factual clauses — restate, do not erase.

## Required coverage by location

- Public JSDoc: return distinctions, throws/rejections, side effects, ownership, timing, cancellation, durability.
- Internal comments: invariants, race ordering, ownership, security boundaries, surprising failures. Delete control-flow narration and restatement.
- Module comments: role, dependencies, responsibilities, non-obvious architecture.
- Tests: explain only non-obvious test design (why a fixture, platform accommodation, real entry path).
- READMEs: configuration, semantics, failures, limitations, extension points, model-visible effects.
- Prompts, diagnostics, and visible strings: wording is behavior — verify against snapshots or real runs.

## Workflow

1. Require an explicit scope; report and stop if missing.
2. Read the owning code or document before judging a passage.
3. Classify each candidate as keep, add, trim, restore, or defer; apply edits only when authorized.
4. Run the narrow relevant checks and `git diff --check` after edits.
5. Report the inspected scope, changes, deliberate keeps, deferred cases, and checks run.
