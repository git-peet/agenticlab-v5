# RC0.1-P1 — Trigger and procedure-card probe

- **Date:** 2026-11-30
- **Status:** completed; weak positive signal, not a benefit proof. **Superseded by
  [`RC0.1-P1b.md`](RC0.1-P1b.md)**, which repeated the comparison with a fresh session per arm; P1's
  shared-session confound is why its signal was weak.
- **Plan:** [`../plans/RC0.1-P1-TRIGGER-PROCEDURE-PROBE.md`](../plans/RC0.1-P1-TRIGGER-PROCEDURE-PROBE.md)
- **Experiment:** [`../experiments/RC0.1-P1/manifest.json`](../experiments/RC0.1-P1/manifest.json)
- **Workspace:** `/home/peet/Projects/AlphaProject`
- **Payload:** `c8c00c0`, unchanged.

## Task pair

| Run | Task | Condition | App commit |
|---|---|---|---|
| A | Add `has_triage` conversation-list filter | baseline, no procedure card | `59d3f78` |
| B | Add `has_feedback` conversation-list filter | after one active procedure card | `bbe9f8b` |

Both tasks added an optional tri-state filter to the conversation list, preserved owner scoping and
existing filters, added backend tests, added e2e coverage, and required no schema migration,
dependency install, live provider, or protected-content access.

The procedure card created between the tasks was
`safe-validation-isolated-and-disposable`: a workspace-local procedure with explicit
`Load when` / `Do not load when`, a short validation process, red flags, and verification evidence.
It was promoted through the normal adapter path and contains no external telemetry.

## Measured comparison

| Measure | Task A baseline | Task B candidate |
|---|---:|---:|
| Window | 905 s | 817 s |
| Tool calls | 54 | 55 |
| Retrieval calls | 1 | 3 |
| Applicable retrievals | 1 | 3 |
| No-match retrievals | 0 | 0 |
| Tokens | 35.78M | 38.64M |
| Reported cost | $0.2214 | $0.1390 |
| Gate blocks | 0 | 0 |
| Backend suite | 302 passed | 312 passed |
| Final e2e | 24/24 | 25/25 |

Task A needed one test-design fix for cached React Query slices and then several reruns affected by
the known login page-load stall. Task B had one test-only cache fix and passed on the next exact run.

## Retrieval behavior

- **Task A:** one semantic retrieval call for conversation-list filter composition. No procedure
  card existed.
- **Task B:** three applicable retrieval calls:
  1. `conversation-has-triage-filter-semantics` by ID;
  2. `safe-validation-isolated-and-disposable` by ID — the new procedure card was explicitly read
     at session start;
  3. a later query for the Playwright stale-cache behavior.

The card did change behavior in a narrow sense: it was retrieved and available before validation
planning. It did not eliminate the cache issue, which recurred and was promoted as a separate record
(`conversation-list-e2e-force-refetch`).

## Interpretation

Positive signals:

- The card’s trigger was recognized and it was read at the start of the candidate task.
- Retrieval applicability was higher in Task B: 3/3 versus 1/1, and no no-match calls.
- The candidate task was shorter in wall-clock time and reached a clean e2e result with fewer reruns.
- No gate blocks occurred in either task.

Limits:

- Both tasks ran in the same long-lived session, so Task B benefited from direct memory of Task A.
  This confounds any “procedure card reduced re-explanation” claim.
- The tasks were equivalent in shape but not identical; Task B naturally reused the prior task’s
  design.
- The cache problem recurred in both tasks, so the card did not prevent the main repeated mistake.
- Token use increased in Task B, and reported cost moved in the opposite direction; neither metric is
  sufficient for an efficiency claim.

## Judgment

This is a **weak positive signal for trigger-bearing procedure metadata**, not proof of value.

The experiment met its “no added ceremony” condition and showed that the card can be recognized and
loaded. It did not show a clear reduction in corrections or re-explanation beyond what normal
session continuity could explain.

## Disposition

- Do **not** promote a payload change.
- Do **not** proceed directly to RC0.1-P2/P3 on this evidence.
- Recommend a revised second paired run in a **fresh session per arm** if we want a cleaner signal.
- Keep the existing procedure card as an optional workspace-local record; it can remain active while
  C16 stays framed.

C16 should record this as `probe complete — revise before further prototype`.

## Boundaries

- No payload change.
- No publication, tag, or push authorized by this result.
- No Pulse, mailbox, subagent, persona, or skill-catalog behavior was introduced.
- All session metrics are external to the payload and project-facing reports.
