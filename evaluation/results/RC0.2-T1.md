# RC0.2-T1 — Trigger convention, isolated retrieval test

- **Date:** 2026-12-01
- **Status:** completed; **partial support**, one design constraint discovered.
- **Plan:** [`../plans/RC0.2-T1-TRIGGER-RETRIEVAL.md`](../plans/RC0.2-T1-TRIGGER-RETRIEVAL.md)
- **Experiment:** [`../experiments/RC0.2-T1/manifest.json`](../experiments/RC0.2-T1/manifest.json)
- **Data:** [`../experiments/RC0.2-T1/metrics/`](../experiments/RC0.2-T1/metrics/)
- **Harness:** `AgenticLab-tools/evaluation/retrieval-probe.mjs` (dev-only, no model calls)
- **Payload:** `c8c00c0`, unmodified. Canonical AlphaProject knowledge untouched.

## Method

Two scratch corpora, identical except for the variable:

- **A** — the 24 active AlphaProject records, unmodified (1 had a trigger line).
- **B** — the same 24, with `Use when:` / `Do not use when:` added to 8, including a deliberately
  adjacent cluster (tags, triage presence, revision pattern, e2e caching).

Twelve queries fixed before the run: 4 unambiguous, 4 adjacent-ambiguous, 4 negative.

Retrieval was driven through the payload's own exported `readKnowledge()` — **no model calls, no
session, fully repeatable**. Verified beforehand: the haystack is `id + title + category + scope + body`,
terms are raw whitespace tokens, threshold is `ceil(terms/2)` hits, ties break alphabetically.

## Results

| Measure | A (no triggers) | B (triggers) |
|---|---:|---:|
| Top-1 correct | 6 / 8 | **7 / 8** |
| Expected in top-3 | 6 / 8 | **8 / 8** |
| Adjacent-ambiguous wins | 2 / 4 | **3 / 4** |
| Negative leakage | 0 / 4 | **0 / 4** |

Per-query movement:

| Query | Change |
|---|---|
| U1–U4 (unambiguous) | unchanged, rank 1 in both |
| **A1** `current triage result pointer and revision history` | **rank 5 → rank 1** — A had ranked an unrelated export record first |
| **A2** `filter conversations by whether they have triage results` | expected record **rank 4 → rank 2**, but B's top-1 became `conversation-tag-semantics` |
| A3, A4 | unchanged, rank 1 in both |
| N1–N4 | zero matches in both corpora |

## The important finding: negative clauses attract queries

A2 is the failure mode this convention can introduce, and it was self-inflicted.

`conversation-tag-semantics`'s new `Do not use when:` clause reads *"the task is about triage presence,
feedback presence, or browser-test caching rather than tag data itself"*. Because the haystack includes
that clause, the record now **contains the words "triage" and "presence"** — so a query about triage
presence scores against a record that explicitly says it is not about triage presence.

The convention therefore needs one rule it did not have:

> Keep the exclusion clause minimal. Name the distinguishing condition, do not enumerate sibling
> domains — enumerating them advertises vocabulary the record should not compete for.

This is a genuine, reproducible design constraint, discovered rather than predicted.

## Verdict

**Partial support.** Ranking improved materially — one query moved from rank 5 to rank 1, another from
rank 4 to rank 2, and every expected record now lands in the top 3 — with **no increase in false
positives** and no regression on the unambiguous or negative sets.

Against the preregistered pass test: it fails the "-2 top-1" clause (only +1) and meets the
"≥2 adjacent-ambiguous" clause literally (3 of 4). The literal pass does not reflect the substance, which
is: **a clear ranking improvement on one query and a partial one on another, plus a newly observed
failure mode.**

## Decision

Not enough to port on its own, and not nothing.

- Keep the trigger convention unported. The port bar requires ≥2 independent scenarios; this is one
  scenario, measured deterministically, that moved two of eight queries.
- Record the exclusion-clause rule as a precondition for any future port. Without it, the convention
  degrades the adjacent cluster it is supposed to disambiguate.
- Worth one more scenario before deciding: the same harness against a different corpus (a second
  project's records, or AlphaProject after more records accumulate). Repeatable at zero cost.

## What this does not tell us

- Nothing about whether an **agent** uses the trigger line. This measured the retriever, not behaviour.
- Nothing about card anatomy beyond the trigger itself.
- Nothing about scale: 24 records does not test collision at 100.

## Boundaries observed

- Scratch corpora only; no promotion, staging, or adapter write.
- No model calls, network, database, or payload change.
- Harness is dev-only and never ships.
