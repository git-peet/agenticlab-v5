# RC0.1-P5 — Bidirectional neighbourhood as a planning input

**Status:** preregistered; not started.
**Source candidate:** [`../../backlog/candidates/C17-structural-graph-evidence.md`](../../backlog/candidates/C17-structural-graph-evidence.md)
**Prior probes:** [`../results/RC0.1-P3.md`](../results/RC0.1-P3.md), [`../results/RC0.1-P4.md`](../results/RC0.1-P4.md)
**Experiment id:** `RC0.1-P5`
**Subject workspace:** `/home/peet/Projects/AlphaProject` (read-only; scratch copy)

## Why this probe exists

P3 and P4 both used a single query shape: `affected`, which is **reverse traversal only** — who depends
on me. That answers the breakage question. It does not answer the question that matters for planning:

> If I change this, what sits up and downstream of it?

Graphify exposes that directly, and neither probe used it:

| Query | Direction | Shape |
|---|---|---|
| `affected X` | downstream only | breakage / work list |
| `explain X` | **both** | immediate neighbourhood, edges tagged `EXTRACTED` or `INFERRED` |
| `query --seed <file> --depth N` | **both, transitive** | budgeted subgraph |
| `path A B` | between two nodes | relationship |
| `cycles` | — | circular imports |

Both prior conclusions are therefore narrower than they were stated. P5 tests the bidirectional
instrument against ground truth that has not been used yet: **what the agent actually touched while
delivering the work.**

## Question

For work already delivered, does the bidirectional neighbourhood of the primary module(s) cover the
files the agent actually read and changed, and how much noise does it carry?

## Ground truth

Per delivered run, from the Pi session log for `/home/peet/Projects/AlphaProject`:

- **Change set (C)** — `git show --name-only` for the run's commit.
- **Touch set (R)** — every repo path referenced by a tool call during the run window:
  `read` arguments, plus paths appearing in `bash` commands (absolute and repo-relative forms).
  Session logs record 15 `read` calls and ~327 `bash` calls for a typical run, so most touch evidence
  is inside bash commands. Path extraction is therefore a heuristic and must be reported as such.

Window per run: the interval between the preceding commit and the run's own commit, filtered to the
AlphaProject session logs. Windows are derived from git committer dates so the method is reproducible.

## Neighbourhood set (N)

For each run, from the primary module(s) recorded in P3:

- `explain` the primary module to capture the immediate ring;
- `query --seed <primary module> --depth 2` for the transitive ring;
- reduce both to the set of distinct repo files.

## Measures

| Measure | Question |
|---|---|
| `\|N ∩ R\| / \|R\|` | does the ring cover what the agent actually had to touch? |
| `\|N ∩ C\| / \|C\|` | does the ring cover what actually changed? |
| `\|N\|` and `\|N\| / repo files` | how large is the ring? |
| `\|N ∩ (R ∪ C)\| / \|N\|` | how much of the ring was actually relevant — the noise measure |
| frontend coverage | does any backend seed reach the frontend tree? (expected: no) |

The **noise measure** is the honest counterpart to coverage. A 321-node ring that covers everything has
failed if it is unreadable; a 30-node ring that covers the touchers has succeeded.

## Qualitative check

One run gets a manual read of the ring against its implementation log: would the ring have
front-loaded a file the agent found late, or omitted a file the agent needed early?

## Success criteria

The bidirectional instrument earns a follow-on evaluation if:

- ring coverage of the touch set is high, **and**
- the ring is small enough that reading it is cheaper than the exploration it replaces, **or**
- the ring surfaces a file that the recorded planning did not mention and that the work needed.

## Stop conditions

Stop and park if:

- the ring is trivially the whole repository at depth 2;
- coverage of the touch set is no better than a directory listing;
- path extraction from session logs proves too noisy to support the comparison;
- the probe would need unapproved service, network, or dependency changes.

## Boundaries

- Scratch copy only; canonical AlphaProject untouched.
- Read-only queries; no renames, no edits to project source.
- No git hooks, no Pi extension, no always-on block, no committed graph artifacts.
- No LLM extraction, no API key.
- No payload change; no push, tag, or publication from the probe.
- Reports carry file sets and counts only; no source bodies.

## Outputs

- `evaluation/experiments/RC0.1-P5/manifest.json`
- `evaluation/experiments/RC0.1-P5/metrics/neighbourhood.csv`
- `evaluation/results/RC0.1-P5.md`
- C17 disposition update.
