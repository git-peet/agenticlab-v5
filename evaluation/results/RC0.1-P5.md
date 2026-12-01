# RC0.1-P5 — Bidirectional neighbourhood as a planning input

- **Date:** 2026-11-30
- **Status:** completed; **positive within a language, silent across the API boundary**.
- **Plan:** [`../plans/RC0.1-P5-BIDIRECTIONAL-NEIGHBOURHOOD.md`](../plans/RC0.1-P5-BIDIRECTIONAL-NEIGHBOURHOOD.md)
- **Experiment:** [`../experiments/RC0.1-P5/manifest.json`](../experiments/RC0.1-P5/manifest.json)
- **Data:** [`../experiments/RC0.1-P5/metrics/`](../experiments/RC0.1-P5/metrics/)
- **Tool:** graphify 0.9.124, code-only, ~2.3 s per build
- **Payload:** `c8c00c0`, unchanged. Canonical AlphaProject untouched.

## Correction to prior framing

P3 and P4 used only `affected`, which is reverse traversal — downstream only. The two queries that
answer the actual planning question were never run:

- `query --seed <file> --depth N` — bidirectional, transitive;
- `explain <node>` — bidirectional immediate ring, edges tagged `EXTRACTED` or `INFERRED`.

P5 measures the bidirectional ring against ground truth never used before: the files the agent
actually touched, extracted from Pi session tool calls.

## Radius decides everything

Same seed (`backend/app/api/routes/conversations.py`), three radii:

| Query | Ring size | Share of repo | Ring relevance |
|---|---:|---:|---:|
| depth 1, router seed | **10** | 4% | 0.20–0.30 |
| depth 1, `models.py` also seeded | 41–45 | 17% | 0.10–0.39 |
| depth 2 | 65–67 | 27% | 0.03–0.33 |

At depth 1 from the router, the ring is the real feature surface:

```
backend/app/api/deps.py
backend/app/api/main.py
backend/app/api/routes/conversations.py
backend/app/audit.py
backend/app/conversation_import.py
backend/app/models.py
backend/app/tags.py
backend/app/triage.py
backend/app/triage_history.py
backend/tests/api/routes/test_conversations.py
```

Every module the PBIs actually added or touched is in that list.

Add `models.py` as a seed and the ring balloons to 41–45 files. Go to depth 2 and it converges to ~67:
64 of those are shared with the `models.py` ring. Depth 2 traversal converges on the god node and
stops discriminating.

## Coverage against what the agent actually touched

Touch set = repo paths appearing in `read` arguments and `bash` commands inside each run window.
Mean composition per run: **7.8 frontend files, 4.6 backend source files, 2.0 test files**.

| Run | Ring | Backend-src touched | Covered | Coverage |
|---|---:|---:|---:|---:|
| P2-1 | 10 | 11 | 3 | 0.273 |
| P2-2 | 10 | 12 | 4 | 0.333 |
| P2-3 | 10 | 2 | 2 | **1.000** |
| P2-4 | 10 | 4 | 3 | 0.750 |
| P2-5 | 10 | 7 | 3 | 0.429 |
| P2-6 | 10 | 2 | 2 | **1.000** |
| P2-7 | 10 | 4 | 2 | 0.500 |
| P3-1 | 15 | 1 | 0 | 0.000 |
| P1-A | 10 | 1 | 1 | **1.000** |
| P1-B | 10 | 2 | 2 | **1.000** |

Mean **0.63** of backend-source touch, at a ring size of **10 files (4% of the repo)**.

The pattern is legible:

- **1.000** where the work was contained in existing backend files (P2-3, P2-6, P1-A, P1-B);
- **low** where the run *created* new backend modules — `tags.py`, `routes/tags.py` (P2-2);
- P3-1 at 0.000 because the seed was `api/main.py` and the work created `dashboard.py`.

A graph built before the work cannot contain files the work creates. That is not a tunable defect.

## The boundary that dominates

**Frontend touch coverage: 0 across all ten runs.** Mean 7.8 frontend files touched per run versus
4.6 backend source files — so the majority of actual work sat on the far side of a boundary the ring
could not cross.

Measured cause, stated precisely: the frontend **is** in the graph (1,133 nodes versus 809 backend,
internally well connected, with 919 inbound edges into the generated client from frontend callers), but
there are **0 edges crossing between backend and frontend in either direction**. graphify has no HTTP
extractor: OpenAPI appears only as a generated-file *skip* marker, route nodes exist only for Dart and
Razor navigation, and the TypeScript extractor models no `fetch`/`axios` calls. The absence is at the
HTTP level, not the file level. See [`RC0.1-P3.md`](RC0.1-P3.md) and the derivable bridge chain in
[`../../backlog/candidates/C17-structural-graph-evidence.md`](../../backlog/candidates/C17-structural-graph-evidence.md).

## Interpretation

The concept works, and my earlier framing under-sold it:

| Question | Answer from this probe |
|---|---|
| Is there a bidirectional ring? | yes — `query --seed` and `explain` |
| Is it usable size? | yes, **10 files** at depth 1 from the entry point |
| Does it cover real work? | **63%** of backend-source touch, 100% when work stays inside existing files |
| Does it cross to the frontend? | **no**, and that was the larger half of the work |
| Does a bigger radius help? | no — depth 2 converges on `models.py` and relevance falls to 0.13 |

## Operational rules this establishes

1. **Seed from the change entry point**, never from a god module. `models.py` as a seed produces a
   41–45 file ring; the router produces 10.
2. **Depth 1.** Depth 2 is a different question ("what is the surrounding subsystem"), not "what
   touches this".
3. **Treat god-node membership as a separate warning**, not as a radius: "`models.py` has ~40 direct
   dependents; anything you change here is exposed to every router and test".
4. **Keep grep alongside it** for aliases and annotations, and for the frontend.

## Decision

**Not adopted**, but now on correct evidence: the bidirectional ring is a genuine, cheap,
small-surface planning aid *within a language*, with a hard cross-language boundary.

The honest V5 framing if it is ever used: **"here is the backend surface this change touches"** — a
10-file starting map, not a complete impact analysis.

## Caveats

- Touch-set extraction is heuristic: most evidence lives inside `bash` commands (≈327 per run versus
  15 `read` calls), so paths are regex-extracted and will under- or over-count.
- Ten runs, one codebase, one stack.
- All ten runs were additive or contained; none was a contract-breaking refactor at scale.

## Boundaries observed

- Scratch copy only; canonical AlphaProject unmodified.
- Read-only queries; no renames, no edits.
- No hooks, no Pi extension, no always-on block, no committed graph artifacts.
- No LLM extraction, no API key, no lab-database access, no schema change.
- No payload change; no publication or tag.
