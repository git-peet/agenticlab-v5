# RC0.2-T3 — Does grep already answer the consumer question?

- **Date:** 2026-12-01
- **Status:** completed; **C18's premise fails for renames**.
- **Source candidate:** [`../../backlog/candidates/C18-contract-change-surface-check.md`](../../backlog/candidates/C18-contract-change-surface-check.md)
- **Method:** deterministic comparison, no model calls, scratch copy only.

## Question

C18's premise is that tests enumerate one break site at a time, so a consumer list is needed before a
contract-breaking change. But before adding any mechanism, a simpler question has to be answered:

> Can `grep` already produce that consumer list?

If yes, C18's value is convenience at most, and the mechanism does not deserve a place.

## Method

Four symbols with different shapes, in a scratch copy of AlphaProject at HEAD:

| Symbol | Definition | Shape |
|---|---|---|
| `random_lower_string` | `backend/tests/utils/utils.py` | widely called test helper |
| `normalize_tag_names` | `backend/app/tags.py` | production helper |
| `ConversationSummary` | `backend/app/models.py` | model class |
| `get_current_user` | `backend/app/api/deps.py` | dependency, used via a type alias |

For each, three sets were computed independently:

- **break set** — files referencing the symbol in code, comments excluded, definition file excluded;
- **grep set** — what `grep -rlE '\bSYM\b'` returns over the repo;
- **graph set** — `graphify affected "<SYM>" --depth 2` on a code-only graph.

## Results

| Symbol | Break files | grep | graph | **grep recall** | graph recall |
|---|---:|---:|---:|---:|---:|
| `random_lower_string` | 13 | 13 | 17 | **1.000** | 1.000 |
| `normalize_tag_names` | 1 | 1 | 6 | **1.000** | 1.000 |
| `ConversationSummary` | 1 | 1 | ambiguous | **1.000** | n/a |
| `get_current_user` | 0 | 0 | 0 | — | — |

Two observations:

1. **grep found every break site, for every symbol.** Recall 1.000 across the set, at no setup cost.
2. **The graph is a superset where it works at all** — 17 vs 13, and 6 vs 1 — but the extra files are
   *indirect* consumers (they reach the symbol through a helper). On a rename those files need no edit,
   which is consistent with RC0.1-P4's finding of four indirect consumers that did not break.

`ConversationSummary` produced `Ambiguous: matches 2 nodes in different files`, repeating the label
uniqueness limitation recorded in P4.

## What this means for C18

The premise needs correcting, and the correction is sharp:

| Change type | Is the name known? | Does grep suffice? | Does the graph add? |
|---|---|---|---|
| **Rename / move / delete** | yes | **yes, completely** | no — only speed |
| **Behavioural change** (semantics, required field, ordering, side effects) | yes | for *direct* callers only | **yes** — transitive dependents |

So "verify consumers before a contract-breaking change" is already served by grep for the rename case,
which was the case C18 was framed around. C18's residual value is narrower than its framing: **finding
incidental dependents when behaviour changes rather than names.**

That is a real capability, but it is a different one, it is rarer, and it has no evidence yet. The
procedure as framed would mostly duplicate something agents already do reflexively.

## Decision

- **Narrow C18** to behavioural/contract-semantics changes, where transitive dependence is invisible to
  grep. Drop the rename framing.
- Do not port anything. There is still no evidence that agents miss transitive dependents in practice —
  and now a clear reason to believe the obvious case is already covered.
- Keep the "verify each consumer" step: it is cheap, and being explicit about *which* consumers were
  considered is a review aid regardless of how the list was produced.

## Boundaries

- Scratch copy; canonical workspace untouched.
- No model calls, no sessions, no payload change.
- Deterministic and repeatable.
