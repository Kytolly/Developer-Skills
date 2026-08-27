---
name: skill-developer-code-review
description: Perform a read-only, defect-first review of a code change (uncommitted diff, base-branch diff, a commit, or a pull request) and return every actionable finding ordered by severity. Use when reviewing a pull request, a diff, or a commit.
---

# Code Review

**This skill is guidance, not a complete checklist.** Verify and fetch the PR's live base and exact head, then compute the exact diff scope before reading the diff and enough surrounding code to understand the design. Re-establish the base and recompute after a retarget or merge. Prioritize correctness, lifecycle, security, and broken required behavior over style; a short review with one substantiated blocker is better than a list of nits.

## Sources of truth

Read the repository's own standards, not a generic checklist:
- The root and package `AGENTS.md`: standing repository and package authoring rules.
- The documented defensive patterns: subprocess, callback, async-state, and disposal bug classes.
- The documentation standard: placement and prose discipline.
- The testing docs and quality gates: required test tiers and gates.
- Decision records: design rationale. Treat disagreement with a decision record as a design discussion, not an automatic veto.

## Blocking requirements

1. **New prose receives semantic review.** Critically review every added or changed Markdown passage, JSDoc, comment, prompt, description, diagnostic, and visible string (see the code-prose skill). Automated checks do not establish prose quality.
2. **Docs match the code.** Config, defaults, errors, wire fields, events, and public behavior update the README and JSDoc in the same diff. Comments state non-obvious contracts; flag implementation narration, test walkthroughs, review history, and duplicated rationale.
3. **Registrations clean up.** Verify each new registry contribution passes the required disposal test.
4. **Required evidence exists.** Verify the author ran the relevant local checks for the diff (see the pre-push-checks skill) and that CI covers the exhaustive matrix; review the semantic gaps neither can detect.

## Manual checks

- **Intent and interface contracts:** trace both sides of every changed interface. Confirm the implementation matches the PR and any decision record, including errors, cancellation, ownership, and disposal.
- **Lifecycle and concurrency:** for async setup, callbacks, processes, or teardown, apply the defensive patterns. Check races before publication, cancellation during awaits, independent error reporting, callback containment, ownership before reentry, complete detach cleanup, and quiescent disposal.
- **Capability and consumer fit:** trace every current consumer, then flag consumer-specific behavior leaking into the interface. Flag the inverse too: a new public method on a generic service whose only caller is one internal consumer is an unnecessary API expansion.
- **Scope, ownership, and necessity:** map each abstraction, state machine, option, defensive copy, and compatibility path to its current contract and owning plugin or service. Challenge unrelated features and speculative generality.
- **Configuration and public choices:** ask what current-consumer evidence or prior art supports each default, public operation set, format, or imported external concept. Require an explicit choice or deferral when that evidence is absent.
- **Model perspective:** inspect the exact prompts, tool schemas, results, and diagnostics the model receives. Flag concepts outside the model's task; verify stable text verbatim and dynamic behavior through snapshots or end-to-end coverage.
- **Enforcement:** follow every denial path to the operation that executes it; exercise direct and alternate callers that can bypass schemas, prompts, facades, wrappers, or listener ordering.
- **Borrowed and derived state:** determine whether each retained value is borrowed or owned, then trace notifications and every cache, prompt, UI echo, replay, and query view to the documented success point and authoritative source.
- **Bounds cover the final operation:** locate the owner of the complete emitted or retained result, including wrappers and metadata. Probe tiny and exact limits, oversized single chunks, and multibyte limits.
- **Real entry path:** tests exercise the shipped loader, bin, worker, or subprocess where relevant. A hand-mounted unit does not catch invalid entry-point exports.
- **Test strength:** assertions fail on the intended regression and verify external state, logs, events, or disposal rather than restating the implementation. Coverage is necessary but not evidence the scenario is correct.
- **Transcript changes:** editor-visible or model-visible changes update snapshots or explain why none applies. Review expected-output diffs as behavior changes, not formatting noise.

## Reporting findings

State the defect, location, impact, and evidence. Place a localized defect inline on the tightest relevant diff range; use a PR-level comment for cross-cutting architecture, scope, or review-wide synthesis. Separate blockers from suggestions and omit issues already enforced by a green gate. When receiving review, verify each claim and fix or rebut it on technical grounds.
