# RC0.1-P3 — Retrospective blast-radius probe

- **Date:** 2026-11-30
- **Status:** completed; **value hypothesis not supported on this sample**; tool behaviour confirmed.
  **Superseded on interpretation by [`RC0.1-P4.md`](RC0.1-P4.md) and [`RC0.1-P5.md`](RC0.1-P5.md)**:
  this probe used reverse-only traversal on an additive sample, which conflated impact with change
  surface. The measurements below stand; the conclusion "parked" does not.
- **Plan:** [`../plans/RC0.1-P3-RETROSPECTIVE-BLAST-RADIUS.md`](../plans/RC0.1-P3-RETROSPECTIVE-BLAST-RADIUS.md)
- **Experiment:** [`../experiments/RC0.1-P3/manifest.json`](../experiments/RC0.1-P3/manifest.json)
- **Data:** [`../experiments/RC0.1-P3/metrics/`](../experiments/RC0.1-P3/metrics/)
- **Tool:** graphify 0.9.124, user-level install, code-only extraction
- **Payload:** `c8c00c0`, unchanged. Canonical AlphaProject never mutated.

## What ran

For each of ten delivered AlphaProject runs: check out the pre-change commit in a scratch copy,
build a code-only graph (local AST, no LLM, no API key), query `affected` at depth 2 for the modules
that run modified, and compare the predicted set with the files the run actually changed.

Build cost: **~2.4 s per graph**, 2,296–2,863 nodes, no network, no LLM.

## Headline numbers

| Run | Predicted | Actual code files | Hit | Recall |
|---|---:|---:|---:|---:|
| P2-1 | 28 | 9 | 2 | 0.222 |
| P2-2 | 28 | 14 | 3 | 0.214 |
| P2-3 | 32 | 7 | 2 | 0.286 |
| P2-4 | 33 | 9 | 3 | 0.333 |
| P2-5 | 34 | 10 | 4 | 0.400 |
| P2-6 | 36 | 9 | 2 | 0.222 |
| P2-7 | 2 | 6 | 0 | 0.000 |
| P3-1 | 41 | 6 | 1 | 0.167 |
| P1-A | 3 | 4 | 1 | 0.250 |
| P1-B | 3 | 4 | 1 | 0.250 |

Median recall **≈ 0.24**. Predicted sets were 0.8–16.8% of the code graph, so the sets were not
trivially "everything" — they were small and *wrong in a specific way*.

## Why recall is low: four structural causes, each evidenced

**1. All ten runs were additive.** Every change added endpoints, nullable columns, new tables, or new
modules. Reverse-dependency traversal answers *"who is exposed if this changes?"* — but an additive
change requires no edits in the exposed files. Loosening a nullable field does not break its importers.

**2. New modules are invisible to a pre-change graph.** `tags.py`, `routes/tags.py`,
`conversation_import.py`, `account_export.py`, `dashboard.py` did not exist at the parent commit. A
graph built before the work cannot predict files the work creates.

**3. The frontend is extracted, but nothing links it to the backend.** The graph contains **1,133
frontend nodes versus 809 backend nodes**, and frontend files are densely connected *within* their own
island: `conversations.tsx` alone has 13 nodes and 54 outbound edges to sibling components.
Cross-language edges, however, are **0 in both directions**. Tree-sitter reads
`url: '/api/v1/conversations/'` as a string and `@router.get("/")` as a decorator, with no signal that
they describe the same endpoint. This is a tool limitation, not a scoping choice: per-domain builds
would produce two disconnected maps rather than one map with a gap.

**4. Reverse traversal excludes the module itself.** Most runs edit the queried module, which is
never in its own blast radius.

## What the tool did do well

For a router, the answer was small, precise, and correct:

```
graphify affected "backend/app/api/routes/conversations.py" --depth 2
  → backend/app/api/main.py, backend/app/main.py, backend/tests/api/routes/test_conversations.py
```

That is exactly the right answer to *"if I change this router, what breaks?"* — three real
dependents, correct, in under a second.

For `models.py` the answer was 27–40 nodes and grew with each PBI (27 → 35 across P2-1 … P2-6).
That is *also* correct and plan-relevant: by P2-6, touching `models.py` exposed essentially every
router and every test module. `god-nodes` reported the same signal directly (`UserCreate` 58 edges,
`User` 52). "This file is a change magnet with a 35-file blast radius" is genuine plan-time
information, and it cost two seconds.

## What the probe did not support

The preregistered claim was that blast radius *predicts change surface* and *surfaces risk planning
missed*. It did neither on this sample:

- no material near-miss was identified across ten runs;
- predicted-but-untouched sets were mostly dependents that legitimately needed no edit;
- no run had a missed-dependent regression — all ten shipped with full backend and e2e suites green,
  which is consistent with additive changes rather than with the graph preventing anything.

## Measurement caveat (recorded against the plan)

The preregistered primary measure — recall against the changed-file set — turned out to conflate
**impact** with **change surface**. Those are different questions:

| Question | Instrument |
|---|---|
| If I change X, what might break? | `affected X` (reverse) |
| What will I need to touch to deliver this? | forward dependencies + new modules + frontend + tests |

The probe measured the second question with the first instrument. The low recall is therefore
**predictable from the design**, not a defect discovered after the fact. It is recorded here rather
than reframed as success.

## Additional operational finding: staleness is not detectable

`graph.json` carries no source-commit field. The code-only artifacts are:

- `graph.json` — `nodes`, `edges`, `hyperedges`, no commit, no schema version
- `manifest.json` — per-file `mtime`, `seen`, `ast_hash`, `semantic_hash`
- `.graphify_build.json` — `{"code_only": true}`
- `.graphify_root` — the build root directory

So the "compare built-from commit against HEAD" check from C17 **is not possible from the artifact**.
The safe pattern is the one this probe used: **rebuild at the commit you are planning for** (~2.4 s),
rather than trusting a cached graph. That materially weakens the "commit a graph and reuse it" idea.

## Decision

Per the preregistered rules — no near-miss identified, and the required edge types
(frontend↔backend) absent — the capability was recorded as **parked** at the time of this probe.

**That disposition is superseded.** P4 and P5 showed this probe used the wrong instrument: reverse-only
traversal, applied to additive work. See [`RC0.1-P4.md`](RC0.1-P4.md),
[`RC0.1-P5.md`](RC0.1-P5.md), and the consolidated disposition in
[`../../backlog/candidates/C17-structural-graph-evidence.md`](../../backlog/candidates/C17-structural-graph-evidence.md).
The measurements in this record stand; only the framing was wrong.

## Boundaries observed

- Canonical AlphaProject untouched; all builds ran in `/tmp/p3-scratch`.
- No git hooks installed; no Pi extension; no always-on instruction block.
- No `graphify-out/` committed anywhere.
- No LLM extraction, no API key, no network beyond the one-time install.
- No payload change; no publication or tag.
