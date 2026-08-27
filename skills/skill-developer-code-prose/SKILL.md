---
name: skill-developer-code-prose
description: Write, review, restore, trim, or audit prose across Markdown, JSDoc, code and test comments, prompts, descriptions, diagnostics, and CLI/UI strings. Use when writing comments or docs, or when asked to trim, audit, or improve prose or documentation structure.
---

# Code Prose Standard

Write enough to preserve the contract, then remove reasoning transcripts, repetition, and decoration. A contract is an obligation, invariant, precondition, postcondition, or compatibility promise that a caller, callee, implementer, producer, or consumer relies on.

## Core rules

- **Comments state non-obvious contracts or rationale** that code cannot express; they do not restate what the code implies.
- **One fact, one home.** Explain once at the owning place and link; essential contract facts may repeat locally.
- **Document current state, not change history.** Avoid "used to", "no longer", "renamed", PRs, commits, and stack positions in durable prose. Put change stories in commits or decision records.
- **Preserve the complete proposition** before editing: actor, action, condition, timing, modality (must/may/never), negative guarantee, exception, ownership, side effect, failure mode, consequence. Remove adjectives, repetition, and narration only when every factual clause survives.
- **Keep non-obvious rationale** when omitting it could plausibly cause misuse or an incorrect simplification; otherwise state the consequence and link the rationale home.

## Inputs and exclusions

Require an explicit scope. If it is missing, report the required input and stop; do not infer a repository-wide scope. Accept `mode: automatic | interactive`; default to automatic, and enter interactive only when the user explicitly requests questions. Mode controls questions, not write authority — review and audit report findings without editing; only explicitly requested write, fix, or trim tasks apply changes.

Always exclude vendored third-party code from discovery, review, and edits, even when the scope is the whole repository. Put exclusions after inclusion globs so a later include cannot re-admit them. Treat generated artifacts, snapshots, and fixtures as derivative: edit the owning source first, then regenerate.

## Required coverage by prose location

- **Public JSDoc:** caller-visible return distinctions, throws or rejections, side effects, ownership, timing, cancellation, durability.
- **Internal comments:** non-local and complicated-local structure — invariants, race ordering, ownership, security boundaries, surprising failure behavior. Delete control-flow narration and code restatement.
- **Module comments:** role, dependencies, responsibilities, non-obvious architecture choices.
- **Tests:** only non-obvious test design — why a fixture, assertion, platform accommodation, real entry path, or indirect observation is necessary. Delete walkthroughs and inventories.
- **READMEs:** the consumer contract — configuration, semantics, failures, limitations, extension points, and model-visible effects.
- **Prompts and visible strings:** wording is behavior; verify against snapshots or real runs.
- **Diagnostics:** name the failing subject or path, violated rule, and correction when non-obvious.

## Trim chain-of-thought leakage

Chain-of-thought leakage is prose whose vantage is the authoring session rather than the repository. The one test: **could a reader at HEAD, with no session transcript, PR thread, or uncommitted draft, resolve every reference and verify every claim?** If not, restate the surviving facts from the repository's vantage and delete the rest.

Taxonomy to hunt:
1. Dead design-session citations (decision numbers, audit codes, phase labels) — cite a committed owner or restate the fact.
2. Stack and PR vantage ("a later PR in this stack", "this PR adds") — state the shipped mechanism.
3. Change narration ("used to", "no longer") — state the present behavior.
4. Review choreography ("rejected in review") — keep the surviving decision, drop who said it.
5. Reviewer-addressed justification ("this is correct because...") — state the invariant that makes it safe, or delete.
6. Restatement and derivation transcripts (control-flow narration, test walkthroughs) — delete; keep only a non-obvious contract.
7. Hedges and planning residue ("probably fine for now") — promote to TODO/FIXME or state the actual bound.
8. Authoring-language slips — translate or delete.

Keep, never delete: issue references; merged-PR citations inside decision records and postmortems; suppression justifications (lint-disable reasons); counterfactual-present regression pins ("without X, Y happens"); measured bounds; runtime old/new states; external references that resolve outside the repo.

## Documentation structure

Before prose, apply the authoring order to every human-facing document:
1. Locate the document in the repository and navigation; state its subject and direct children.
2. Set the permitted detail: full detail about the subject, summarize children, move deeper explanations to their owners.
3. Classify as tutorial (ordered path to an outcome) or reference (lookup within a scope), from its use, not its title.
4. For a tutorial, classify reader and concepts as beginner/intermediate/advanced, order by prerequisites, move optional advanced material out.
5. Split substantial mixed forms.

Then audit the corpus for: the same rule stated in more than one home; narrated history; duplicated catalogs; reasoning transcripts; paragraph walls; emphasis inflation.

## Workflow

1. Confirm the scope, mode, current branch or PR base, and the applicable standards files.
2. Read the owning code or document before judging a passage.
3. Classify each candidate as keep, add, trim, restore, restructure, or defer; apply edits only when authorized.
4. Update the owner before derivative artifacts; re-check analogous passages after learning a new rule.
5. Run the narrow relevant checks and `git diff --check`. Report the inspected scope, clear changes, deliberate keeps, deferred cases, and checks run.
