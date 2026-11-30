# RC0.1-P4 — Contract-breaking rename probe

**Status:** preregistered; not started.
**Source candidate:** [`../../backlog/candidates/C17-structural-graph-evidence.md`](../../backlog/candidates/C17-structural-graph-evidence.md)
**Prior probe:** [`../results/RC0.1-P3.md`](../results/RC0.1-P3.md)
**Experiment id:** `RC0.1-P4`
**Subject workspace:** `/home/peet/Projects/AlphaProject` (read-only; probed in a scratch copy)

## Why this probe exists

P3 tested blast radius against the **change surface** of ten additive PBIs and found low recall
(median ≈ 0.24). It concluded that `affected` answers a different question: *who breaks if I change
this?*

P4 tests that question directly, in the only situation where it bites: a **contract-breaking change**
where every reference must be updated.

The claim under test:

> For a rename that breaks call sites, does graphify's `affected` output cover the files that actually
> break, and does it surface break sites the test suite does not reach?

## Symbols under test

Two symbols, chosen for different edge kinds, with reference counts verified against the current tree:

| Symbol | Defined in | Files | References | Edge kind exercised |
|---|---|---:|---:|---|
| `random_lower_string` | `backend/tests/utils/utils.py` | 14 | 72 | imported and **called** |
| `SessionDep` | `backend/app/api/deps.py` | 11 | 58 | type alias used in **annotations** |

`random_lower_string` is the clear positive case: a widely called function.

`SessionDep` is the boundary case: a `Annotated[...]` type alias that appears only in parameter
annotations and `Depends(...)` positions. It is genuinely unknown whether tree-sitter extraction
records annotation references; if it does not, that is a precise, useful limitation.

Both were verified by grep at preregistration time, not assumed.

## Method

Per symbol, in a disposable scratch copy at HEAD:

1. Build a code-only graph (local AST, no LLM, no API key) and record build cost.
2. Run `graphify affected "<symbol>" --depth 2` and record the reported file set (**G**).
3. Compute the textual reference set by grep, excluding the definition file (**T**). This is the
   upper bound: every file that mentions the old name.
4. Rename the symbol **at its definition only**, leaving every call site untouched.
5. Run `bash backend/scripts/test-isolated.sh` against a disposable database and record which files
   fail at import or runtime (**B**, the real break set).

Then compare the three sets.

## Measures

| Measure | Question |
|---|---|
| `G ∩ B` / `B` | recall of real break sites — the primary measure |
| `G ∩ T` / `T` | coverage of textual references |
| `T − G` | textual references the graph missed (the boundary) |
| of `T − G`, count that appear in `B` | graph misses that actually broke |
| `G − T` | graph-only files (inferred or indirect edges) |
| `T − B` | references that exist but are **untested** — latent breakage |

The `T − B` measure is the reason to care: files that reference a renamed symbol but are never
exercised by the suite are silent regressions. If the graph covers them and tests do not, that is the
concrete regression-prevention argument.

## Success criteria

The capability earns a follow-on evaluation if:

- graph recall of real break sites is high, **and**
- the graph surfaces at least one file that references the changed symbol but does not break under the
  suite (untested path), **or** the graph materially exceeds grep coverage for the annotation case.

## Stop conditions

Stop and park if:

- graph output for a symbol is empty or trivially the definition file alone;
- grep coverage greatly exceeds graph coverage with no compensating precision;
- the probe cannot run without unapproved service, network, or dependency changes;
- the scratch copy would need canonical workspace mutation.

## Prerequisites

- `graphify` installed at user level (already present, 0.9.124).
- The `db` compose service reachable for `backend/scripts/test-isolated.sh` (it creates, migrates, and
  drops its own disposable database; it does not start PostgreSQL). Currently running.
- No lab-database access; no schema change to the lab database.

## Boundaries

- Scratch copy only; canonical AlphaProject is not modified.
- No git hooks, no Pi extension, no always-on instruction block, no committed graph artifacts.
- No dependency install, no LLM extraction, no API key.
- No payload change; no push, tag, or publication from the probe.
- Results are aggregated sets and counts; no source bodies in reports.

## Outputs

- `evaluation/experiments/RC0.1-P4/manifest.json`
- `evaluation/experiments/RC0.1-P4/metrics/rename-probe.csv`
- `evaluation/results/RC0.1-P4.md`
- C17 disposition update.
