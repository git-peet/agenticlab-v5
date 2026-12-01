# RC0.2-T1 — Trigger convention, isolated retrieval test

**Status:** preregistered; running under user-granted autonomy for the RC0.2 round.
**Source candidate:** [`../../backlog/candidates/C16-external-procedure-and-continuity-patterns.md`](../../backlog/candidates/C16-external-procedure-and-continuity-patterns.md)
**Port ledger row:** `Record-level trigger convention` in [`../../PORT-INVENTORY.md`](../../PORT-INVENTORY.md)
**Experiment id:** `RC0.2-T1`

## Question

Does an explicit applicability statement in a record body — `Use when:` / `Do not use when:` — improve
retrieval ranking for that record, without increasing false positives?

This isolates the **convention** from the procedure card and from agent behaviour. RC0.1-P1b showed a
card was found semantically; it did not show that the trigger line caused it.

## Why a deterministic harness

`readKnowledge()` is exported from `adapters/pi/knowledge-capture-core.mjs:1300` and takes
`(cwd, {query, scope, category, limit}, {expectedRoot})`. It can be driven with **no model calls and no
session**, so the comparison is repeatable and free.

Relevant implementation facts, verified before designing the queries:

- the search haystack is `id + title + category + scope + full body` (`core.mjs:1469`);
- query terms are `query.toLowerCase().split(/\s+/)` — no stemming, no stopword removal
  (`core.mjs:1436`);
- a record scores by substring hits, and must reach `ceil(terms.length / 2)` to be returned
  (`core.mjs:1470-1471`);
- ties break by record id alphabetically (`core.mjs:1474`).

Consequence for design: queries must use distinctive vocabulary, because a body term present in every
record produces ties resolved alphabetically rather than semantically.

## Fixtures

Two scratch corpora, identical except for the trigger lines:

| Corpus | Content |
|---|---|
| **A** | the 24 active AlphaProject records, unmodified |
| **B** | the same 24 records, with `Use when:` / `Do not use when:` added to 8 |

Each corpus root contains `AgenticLab/knowledge/records/` plus a minimal
`AgenticLab/config/knowledge-capture-policy.json` with `project: alphaproject` so scope matching works.

**Triggers added in B** — chosen to include a deliberately adjacent cluster, because collision is the
failure mode a convention like this can introduce:

| # | Record | Why chosen |
|---|---|---|
| 1 | `conversation-tag-semantics` | adjacent cluster |
| 2 | `conversation-has-triage-filter-semantics` | adjacent cluster |
| 3 | `conversation-has-tags-filter-semantics` | adjacent cluster |
| 4 | `conversation-list-e2e-force-refetch` | adjacent cluster |
| 5 | `isolated-runner-requires-running-postgres` | different category |
| 6 | `playwright-compose-targets-app-database` | risk category |
| 7 | `account-export-bundle-contract` | decision category |
| 8 | `post-commit-best-effort-audit` | decision category |

`safe-validation-isolated-and-disposable` already has a trigger line and is left unchanged in both
corpora, so it acts as an internal control.

## Query set

Twelve queries, fixed before the run.

**Unambiguous (4)** — one record clearly answers:

1. `orphan tag cleanup when deleting a tag`
2. `account export bundle size cap excluded secret fields`
3. `audit event written after the business commit`
4. `playwright test writing to the application database`

**Adjacent-ambiguous (4)** — several records could plausibly match; the right one must rank first:

5. `filter conversations by whether they have tags`
6. `filter conversations by whether they have triage results`
7. `conversation list browser test cached result refetch`
8. `tag names normalized lowercase maximum length`

**Negative (4)** — nothing in the corpus answers them:

9. `kubernetes helm chart rollback`
10. `graphql subscription websocket scaling`
11. `rust async borrow checker lifetime`
12. `image thumbnail cdn cache invalidation`

## Measures

Per query, per corpus: `status`, `count`, top-1 record id, rank of the expected record, and whether the
expected record appears in the top 3.

Aggregate:

| Measure | Definition |
|---|---|
| top-1 correct | queries where the expected record ranks first |
| expected in top-3 | ranking robustness |
| negative leakage | negative queries that returned any match |
| ambiguous wins | of queries 5–8, how many rank the expected record first |
| rank deltas | per-query change from A to B |

## Pass / stop

**Pass** if B beats A by at least two questions on top-1 **and** adds no negative leakage, or if B
resolves at least two of the four adjacent-ambiguous queries.

**Stop and park** if:

- B does not beat A on top-1;
- B increases negative leakage;
- trigger lines cause the adjacent cluster to *displace* each other (collision, the predicted failure
  mode);
- the harness cannot run without mutating the canonical workspace.

## Boundaries

- Scratch corpora only; canonical AlphaProject knowledge untouched.
- No promotions, no staging, no adapter writes.
- No model calls, no network, no lab database, no payload change.
- Harness lives in `AgenticLab-tools/evaluation/`, dev-only, never shipped.

## Outputs

- `evaluation/experiments/RC0.2-T1/manifest.json`
- `evaluation/experiments/RC0.2-T1/metrics/*.csv`
- `evaluation/results/RC0.2-T1.md`
- `PORT-INVENTORY.md` row update if the result changes the port decision.
