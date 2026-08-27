---
name: simplification
description: Find and prove non-obvious simplification candidates - dead, duplicated, speculative, over-built, or hand-rolled-where-a-dependency-exists code - and turn them into evidence-backed proposals. Use when asked to find things to simplify, remove dead code, or audit complexity.
---

# Finding Simplifications

Turn a broad "find things to simplify" request into a few well-proven candidates. Prefer evidence over guesses.

## Strong candidates

A strong candidate removes, folds, or demotes something real with evidence the current design costs more than it buys:

- A public method, event, config knob, helper, package, or test artifact has no production consumer.
- Tests or docs are the only consumers and the behavior they pin is not load-bearing.
- Two representations mirror the same fact.
- A separate package exists only for test, demo, or support code.
- A feature implements speculative generality with no product owner.
- Hand-rolled code reimplements what a well-maintained dependency or a runtime builtin already provides, and the swap deletes the implementation plus its tests.

Thin candidates are not enough: "this looks complex" without call-site proof is not a proposal.

## Prove or reject

1. Classify consumers: production, non-production, or ambiguous (inspect before classifying).
2. Search the exact symbol, config key, method name, and wire strings; then read the call sites.
3. Reject or downgrade when a production caller exists, the API is explicitly justified, removal forces unrelated churn, or the idea is correct but tiny (use a TODO instead).

## Write the proposal

Record each durable proposal with the problem (current API and files), the evidence (consumers), and the recommended change. State what was given up and any reintroduction condition.
