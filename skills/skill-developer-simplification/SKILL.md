---
name: skill-developer-simplification
description: Find and prove non-obvious simplification candidates - dead, duplicated, speculative, over-built, or hand-rolled-where-a-dependency-exists code - and turn them into evidence-backed proposals. Use when asked to find things to simplify, remove dead code, or audit complexity.
---

# Finding Simplifications

Turn a broad "find things to simplify" request into evidence-backed proposals. Prefer a few well-proven candidates over a pile of thin guesses.

## Strong candidates

A strong candidate removes, folds, or demotes something real with evidence the current design costs more than it buys:
- A public method, event, config knob, registry notification, helper, package, durable event, or test artifact has no production consumer.
- Tests or docs are the only consumers, and the behavior they pin is not load-bearing.
- Two representations mirror the same fact.
- A seam has methods every implementation must support but no consumer uses.
- A separate package exists only for test, demo, or support code.
- A feature implements speculative generality with no product owner.
- An invariant, rollback path, or special-case test exists only to protect an unused API.
- Hand-rolled code reimplements what a maintained dependency or a runtime builtin already provides, and the swap deletes the implementation plus its tests.

Thin candidates are not enough: deleting a typo, running a linter once, or flagging "this looks complex" without call-site proof is not a proposal.

## Survey broadly

Use parallel subagents when breadth is wanted. Give each a domain and require evidence: the core loop and session log; automation and UI APIs; model/tool/prompt surfaces; process execution; packages/examples/scripts/tests. Start with the largest production-code deltas; a survey that stops after obvious unused symbols misses where duplicated lifecycle or defensive machinery carries the cost.

## Prove or reject

1. Classify consumers: production, non-production, or ambiguous (inspect before classifying).
2. Search the exact symbol, config key, method name, and wire strings; then read the call sites.
3. Reject or downgrade when: a production caller exists and the change would be a feature decision; the API is explicitly justified by a decision record and new evidence does not beat it; removal forces unrelated churn; or the idea is correct but tiny (use a TODO instead).

## Hand-rolled code versus a dependency

A dependency swap is a valid simplification, not a policy exception. Prove it like any other candidate, plus: name the exact surface the dependency covers; check its health honestly; weigh net deletion (implementation plus tests plus docs minus glue). A wrapper that relocates the same complexity is not a win.

## Write the proposal

Record one proposal per durable change: the problem (current API and files), the evidence (consumers), and the recommended change. State what was given up and any reintroduction condition.
