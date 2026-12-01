# V52-C17 — Structural graph evidence for planning

**Status:** `candidate` — three probes complete. Rename break-site coverage is complete; bidirectional rings work at depth 1 within a language and are silent across the API boundary. Not adopted.

**Implementation readiness:** **Evaluation only.** Nothing here authorizes a payload change, a hook
install, an always-on instruction block, or a committed graph artifact. Execution of any probe
requires separate explicit approval, including the tool install.

**Parent:** [`../README.md`](../README.md) · [`../../V5.2-roadmap.md`](../../V5.2-roadmap.md) ·
related: [C06 procedures](C06-procedures-routines.md), [C08 runtime/adapters](C08-runtime-adapters.md),
[C15 frontier](C15-modern-agentic-capability-frontier.md),
[C16 external patterns](C16-external-procedure-and-continuity-patterns.md)

## Problem / value hypothesis

V5 carries one half of a dual-graph knowledge model: semantic project knowledge (what a concept
means, which decisions and conventions govern it). It has no structural layer (what imports, calls,
or depends on what).

As a result, `/plan` scope selection and change-impact judgment rely on reading files and grep. That
works on small surfaces and degrades on larger ones, and it does not systematically surface the class
of bug where a change is locally correct and globally breaking.

V4 used an external structural graph (`graphify`) for exactly this and the user reports it produced
very efficient planning and avoided many regression bugs.

**Hypothesis:** a read-only structural graph, consumed as plan-time evidence rather than as
infrastructure, can improve scope selection and change-impact awareness in V5 without importing V4's
hooks, always-on injection, or specialist orchestration.

## Sources reviewed

- `https://github.com/Graphify-Labs/graphify` (Apache-2.0), including `graphify/affected.py`,
  `graphify/hooks.py`, `graphify/always_on/agents-md.md`, `graphify/pi/index.ts`,
  `docs/how-it-works.md`.
- V4 `MANUAL.md` §6.15 and `prompts/delivery/plan.md`'s Graph pre-scan.
- V4 `knowledge/improvements/[done]/graphify-hook-root-scope-gap.md`.
- V5 evidence: `evaluation/results/ALPHA-PBI2.md`, `RC0.1-P1.md`, `RC0.1-P1b.md`,
  `RC-SUFFICIENCY-REVIEW-001.md`.

Not installed on this machine at time of writing; no `graphify-out/` artifacts exist locally.

## What the tool actually provides

Deterministic, local, AST-based (tree-sitter, ~40 languages). No LLM for code; no embeddings; no
vector store.

| Surface | Value |
|---|---|
| `affected "<node>"` | reverse dependency traversal — blast radius of a change |
| God nodes / centrality | where risk concentrates; change magnets |
| Communities / clusters | coherent change surfaces and subsystem boundaries |
| `path`, `explain`, `section` | scoped subgraphs instead of raw greps |
| `GRAPH_REPORT.md` / `graph.json` / `graph.html` | human overview, queryable artifact, browser view |
| `EXTRACTED` vs `INFERRED` edge tagging | separates read-directly from resolved-by-inference |
| SHA256 cache + incremental rebuild | re-runs skip unchanged files |

The `EXTRACTED`/`INFERRED` distinction is the most V5-aligned property: evidence and inference are
labelled separately, and neither is authority.

## V5 fit

**Fits:**

- answers a question V5 cannot: *what depends on this, and what is the blast radius?*
- complements semantic knowledge rather than competing with it;
- host-neutral: a CLI that writes files, invocable as a normal tool;
- requires no specialist agent, no orchestration, no persona;
- deterministic and local for the code path.

**Conflicts with the current V5 boundary:**

- V4's manual states V4 has *no external infrastructure*; graphify adds a Python tool, networkx,
  tree-sitter, git hooks, background rebuilds, and a committed artifact tree;
- graphify's `always_on/agents-md.md` instructs the agent to query the graph before its first grep —
  always-on injection, which V5 deliberately avoids;
- post-commit/checkout hooks are runtime automation V5 deliberately avoids;
- `graph.json` is rewritten whole on every build, producing very large diffs if committed.

**Conclusion:** only the read-only, manually invoked slice is a plausible V5 fit.

## Evidence needed before adoption

The claim to test is narrow and falsifiable:

> For already-delivered work, does graphify's blast-radius output predict the actual change surface,
> and would it have surfaced risk the agent's own planning did not?

AlphaProject provides ground truth: delivered commits with real changed-file sets plus implementation
logs. That permits a retrospective probe with no new feature work.

Preconditions the probe must establish:

- the graph can be built locally with one approved install;
- staleness is detectable (built-from commit vs HEAD);
- predicted radius is neither trivially everything nor trivially the file itself;
- the codebase's relevant edge types are present (Python imports/calls; TS/React `imports`,
  `re_exports`, and `dynamic_import`, since dynamic imports are load-bearing in the frontend).

## Explicit non-goals

- No git hook install; no background rebuild.
- No always-on instruction block in the payload or workspace instructions.
- No MCP server requirement.
- No specialist agent or multi-agent orchestration.
- No committed `graphify-out/` in the canonical repositories.
- No clean payload change.
- No substitution of the graph for tests, gates, checkpoints, or human approval.
- No claim that the graph is authority: it is evidence, and a stale graph is unavailable evidence.

## Risks and costs

- **Silent staleness.** V4's recorded bug: the hook resolved its rebuild target via `GRAPHIFY_OUT`,
  defaulted to repo root, and in a scoped package rebuilt the wrong thing while the documentation
  promised freshness. Any V5 use must compare the report's source commit against HEAD on every read
  and treat a mismatch as *unavailable*, not as weak evidence.
- **Value scales with codebase size.** graphify's own benchmark shows ~1x token benefit at 6 files
  and large benefit at larger corpora. On AlphaProject the expected benefit is structural clarity,
  not compression.
- **Artifact churn.** Whole-file graph rewrites make committed graphs noisy; keep them uncommitted.
- **Install weight and update drift.** A third-party tool becomes part of the workflow; its output
  format carries a schema version and can change.
- **Adoption creep.** The always-on block and hooks are the tempting parts, and are precisely the
  ones V5 should not take.

## Evaluation path

1. **RC0.1-P3 retrospective blast-radius probe** (preregistered separately): build the graph
   read-only in a scratch copy of AlphaProject, then for each delivered PBI compare `affected` output
   at the pre-change commit against that PBI's actual changed-file set.
2. If the probe shows real predictive value, consider a bounded **opt-in `/plan` pre-scan**:
   a manual, read-only step whose output is evidence in the plan, never an automatic input.
3. Only if that proves valuable — and only with separate approval — consider whether the capability
   deserves any representation in the payload at all, most likely as a documented optional external
   step rather than code.

## Revisit / stop triggers

Proceed if the retrospective probe shows the graph predicts real change surface and surfaces at least
one genuine near-miss.

Stop and park if:

- the graph cannot be built without disproportionate install or maintenance weight;
- predicted radius is trivially broad or trivially narrow;
- relevant edge types are missing for the target stack;
- staleness cannot be detected reliably;
- the only way to get value is a hook or always-on injection.

## Next safe action

Nothing pending. All three probes are complete and the capability is **not adopted**; see the
consolidated disposition and the parked P6 follow-up at the end of this record. Reopen only on a real
contract-breaking change or a demonstrated need for cross-language impact auditing.

## Probe result — RC0.1-P3 (2026-11-30)

A ten-run retrospective probe was completed. Full detail:
[`../../evaluation/results/RC0.1-P3.md`](../../evaluation/results/RC0.1-P3.md).

Confirmed about the tool:

- code-only extraction is fast (~2.4 s), local, and needs no LLM or API key;
- `affected` on a router returns a small, precise, correct dependent set
  (`conversations.py` → `api/main.py`, `app/main.py`, `test_conversations.py`);
- `god-nodes` identifies change magnets directly (`models.py` blast radius grew 27 → 35 across
  P2-1 … P2-6);
- 2,296–2,863 nodes, deterministic, reproducible.

Not supported on this sample:

- median recall against the actual changed-file set was ≈ 0.24;
- all ten runs were additive, so exposed dependents needed no edits;
- new modules and the entire frontend tree are structurally invisible to a pre-change build;
- no material near-miss was identified, and no run had a missed-dependent regression.

Operational finding:

- the code-only artifact records no source commit (only `mtime`/`ast_hash` in `manifest.json`), so the
  staleness check proposed earlier is not possible from the artifact. The safe pattern is to rebuild
  per commit (~2.4 s) rather than trust a cached graph.

Disposition after P3: **parked pending a contract-breaking case**. Superseded by the second and third
probes below; see the consolidated disposition at the end of this record.

Tool status: installed at user level only; no hooks, no Pi extension, no always-on block, no committed
artifacts. Retained for further exploration.

## Second probe — contract-breaking rename (2026-11-30)

Full detail: [`../../evaluation/results/RC0.1-P4.md`](../../evaluation/results/RC0.1-P4.md).

| Symbol | Edge kind | Graph files | Break files | Recall |
|---|---|---:|---:|---:|
| `random_lower_string` | called function | 17 | 13 | **1.000** |
| `SessionDep` | `Annotated[...]` alias | 0 | 10 | **0.000** |

Confirmed:

- for a **function** rename, `affected` named every break site (13/13) plus three indirect consumers,
  in ~2.3 s, before any edit;
- the test suite instead aborted at the first `ImportError` in `conftest.py`, enumerating one site and
  requiring a fix-rerun loop for the rest;
- names duplicated across files return `exit 3` (ambiguous) and need a qualified node id.

Alias case — **corrected after inspecting the artifact**:

- the earlier claim that aliases have "no graph node" was wrong. There are 18 `SessionDep` nodes and 82
  inbound `references` edges. `affected "SessionDep"` fails because the **label is non-unique**, not
  because the alias is unmodelled.
- qualified ids resolve correctly: `affected backend_app_api_routes_users_py_sessiondep` returns the
  five consuming functions in that file.
- the real limitation is **node fragmentation**: one alias node per file, with edges attached to the
  using functions, so there is no single origin for "this alias and all users". Query per file or grep.

Method limitation of P3 and P4:

- only `affected` (reverse, downstream-only) was exercised. `explain X` returns bidirectional
  neighbours with `EXTRACTED`/`INFERRED` confidence, and `query --seed <file> --depth N` returns a
  transitive bidirectional subgraph (321 nodes at depth 2 from `conversations.py`). Neither was used,
  so the "up and downstream" question is still untested. See
  [`../../evaluation/plans/RC0.1-P5-BIDIRECTIONAL-NEIGHBOURHOOD.md`](../../evaluation/plans/RC0.1-P5-BIDIRECTIONAL-NEIGHBOURHOOD.md).
- backend ↔ frontend edges: **0** in both directions, while the frontend itself is present and dense
  (1,133 nodes versus 809 backend; the generated client receives 919 inbound edges from frontend
  callers). graphify has no HTTP extractor, so the API boundary is invisible regardless of how the graph
  is scoped. Per-domain builds would yield two disconnected maps, not a bridged one.


## Third probe — bidirectional neighbourhood (2026-11-30)

Full detail: [`../../evaluation/results/RC0.1-P5.md`](../../evaluation/results/RC0.1-P5.md).

P3 and P4 used `affected` only (reverse, downstream). P5 used `query --seed` (bidirectional,
transitive) and measured the ring against the files the agent actually touched, extracted from
session tool calls.

Radius is the decisive parameter:

| Query | Ring | Share of repo | Relevance |
|---|---:|---:|---:|
| depth 1, router seed | **10** | 4% | 0.20-0.30 |
| depth 1, `models.py` also seeded | 41-45 | 17% | 0.10-0.39 |
| depth 2 | 65-67 | 27% | 0.03-0.33 |

At depth 1 from the router the ring is exactly the feature surface: `deps.py`, `api/main.py`,
`models.py`, `tags.py`, `triage.py`, `triage_history.py`, `conversation_import.py`, `audit.py`, the
router, and its test module.

Coverage of backend-source files the agent touched: **mean 0.63** at a ring of 10 files. It reached
**1.000** on the four runs whose work stayed inside existing backend files, and was low where runs
created new modules.

Frontend coverage: **0** in all ten runs, while frontend was the larger share of touch (7.8 files per
run versus 4.6 backend source). Cause: 0 backend-frontend edges; the generated client has 919 inbound
edges but none back to the defining route.

Operational rules established:

- seed from the change entry point, never from a god module (`models.py` inflates 10 -> 41-45);
- use depth 1; depth 2 converges on the god node and relevance halves;
- report god-node membership as a separate exposure warning, not as a radius;
- keep grep for aliases/annotations and for the frontend.

## Consolidated disposition — 2026-12-01

**Not adopted.** Three probes produced one clear capability and three hard limits.

| Question | Answer |
|---|---|
| Rename / move / delete a function or method | **complete** — 13/13 break sites, plus indirect consumers |
| A small within-language map of a change surface | **yes** — depth 1 from the change entry point, 10 files, 0.63 touch coverage |
| Type aliases and annotations | modelled as per-file nodes; query with a qualified id, or grep |
| Frontend reach from a backend seed | **none** — 0 cross-language edges |
| Change-surface prediction for additive work | **no** — reverse traversal answers breakage, not edits |
| Depth 2 or god-module seeding | uninformative — 67 files, relevance 0.13 |

What the tool is good for, in one line: **enumerating consumers before a contract-breaking change, and
producing a small backend map of what a change touches** — not complete impact analysis, and never a
substitute for tests, gates, or review.

No payload change, hook, always-on block, or committed artifact is justified by any of the three probes.
The tool remains installed at user level and is removable with `uv tool uninstall graphifyy`.

## Parked follow-up — P6, frontend reach

The dominant measured gap is the API boundary: 0 edges between backend and frontend, while frontend was
the larger share of touch (7.8 files per run versus 4.6 backend source).

The chain already exists in the repository, just not in the graph:

```
backend route  ->  openapi.json  ->  frontend/src/client/*.gen.ts  ->  frontend callers
```

The generated client carries 343 nodes and 919 inbound edges from frontend callers, but no edge back to
the route that produces the schema. A V5-native bridge could synthesise that link outside graphify
(statically, from `openapi.json` operation ids plus the generated client's exported function names).

Status: **parked, not designed.** It would need its own preregistration, and it is only worth doing if
full-stack change auditing becomes a real recurring need. Recorded here so the idea survives without
implying authority.
