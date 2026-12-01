# RC0.1 — Capability probe phase, closeout

- **Date:** 2026-12-01
- **Status:** complete. No payload change. No adoption.
- **Payload:** `c8c00c0`, unchanged throughout.
- **Purpose:** test whether external capability ideas — trigger-bearing knowledge, procedure cards,
  and structural blast radius — deserve a place in V5, using real work rather than reasoning.

## What was tested, and what each probe answered

| Probe | Question | Result | Status |
|---|---|---|---|
| **P1** | Does a workspace-local procedure card reduce repeated explanation? | Weak positive; confounded by one shared session | superseded |
| **P1b** | Same, with a fresh session per arm and an identical task | **Moderate positive**: card found semantically without being named; −20 tool calls, −1.23M tokens, no test-design correction in the card arm | done |
| **P2** | Do record triggers explain retrieval outcomes? | Inconclusive: 1 of 24 records had an explicit trigger, so collision analysis had nothing to compare | done |
| **P3** | Does blast radius predict the change surface of delivered work? | **No** — median recall 0.24; wrong instrument on an additive sample | superseded |
| **P4** | Does it cover break sites on a contract-breaking rename? | **Yes for functions** — 13/13; aliases need qualified ids | done, corrected |
| **P5** | Does a bidirectional ring cover what the agent actually touched? | **Yes within a language** — 10-file ring, 0.63 backend-source coverage, 0 frontend | done |

## What we now know

**Procedure support has evidence.** P1b is the strongest result in the phase: an identical task, fresh
sessions, and the card arm used 20 fewer tool calls and 1.23M fewer tokens while avoiding a
test-design correction the baseline needed. The card was found through its description, not because the
prompt named it. C16 stays parked, but the mechanism is no longer speculative.

**Trigger metadata is untested, not disproven.** Only one record carries an explicit `Load when` line, so
P2 could not test collision or coverage. That is a corpus fact, not a result.

**Structural graphs are a refactor tool, not a planning oracle.** Three probes converged on the same
distinction:

| Question | Instrument | Verdict |
|---|---|---|
| If I change X, who breaks? | `affected` | complete for functions and methods |
| What does this change touch? | `query --seed X --depth 1` | 10 files, 0.63 backend coverage |
| Will it predict files I will edit? | — | no, and it was never going to |

Two operational rules came out of it: seed from the change entry point (not `models.py`), and use depth
1 (depth 2 converges on the god node and relevance halves).

## The boundary that stopped it

Frontend coverage was **0 in all ten runs**, while frontend was the *larger* share of touch — 7.8 files
per run versus 4.6 backend source. Cause: 0 backend↔frontend edges. The generated client has 343 nodes
and 919 inbound edges but none back to the route that produces the schema.

That gap is recorded as a parked follow-up (P6) in
[`../../backlog/candidates/C17-structural-graph-evidence.md`](../../backlog/candidates/C17-structural-graph-evidence.md),
not as an authorized project.

## What was never justified

- No clean payload change.
- No git hooks, background rebuilds, or always-on instruction blocks.
- No MCP requirement, specialist agents, or orchestration.
- No committed graph artifacts.
- No bulk rewrite of knowledge records.
- No release-state change: **V5.2-RC1 remains experimental, Ready with limitations.**
  *Superseded 2026-12-01: promoted to `V5.2.0 — stable baseline`; the rating is unchanged.*

## Cost and hygiene

Every probe ran against a disposable scratch copy or a disposable database. The canonical AlphaProject
workspace was never mutated; no lab-database migration, dependency install beyond the approved
`graphifyy` tool install, live provider, or protected-content access occurred.

Session metrics and result files are preserved under `evaluation/experiments/` and
`evaluation/results/`. Nothing internal to these probes appears in project-facing reports.

## Where the phase leaves the portfolio

| Record | State |
|---|---|
| C16 external procedure and continuity patterns | framed, **parked**; P1b gives one positive datapoint |
| C17 structural graph evidence | **not adopted**; usable for renames and small backend maps |
| C15 modern agentic capability frontier | reviewed, parked — unchanged by RC0.1 |
| C14 release candidate | complete — unchanged |

## Recommended next work

Not another probe. Two options, both requiring explicit approval:

1. **Use the system normally.** The strongest remaining question is whether the mechanisms help over
   sustained real work, which no bounded probe can answer.
2. **Execute the one untested probe:** C05 E2, interruption and recovery of a substantial task with
   fresh source and authorization validation.

Neither is authorized by this closeout.
