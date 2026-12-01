# RC0.1-P4 — Contract-breaking rename probe

- **Date:** 2026-11-30
- **Status:** completed; **positive with a sharp boundary**.
- **Plan:** [`../plans/RC0.1-P4-CONTRACT-BREAKING-RENAME.md`](../plans/RC0.1-P4-CONTRACT-BREAKING-RENAME.md)
- **Experiment:** [`../experiments/RC0.1-P4/manifest.json`](../experiments/RC0.1-P4/manifest.json)
- **Data:** [`../experiments/RC0.1-P4/metrics/`](../experiments/RC0.1-P4/metrics/)
- **Tool:** graphify 0.9.124, code-only extraction (~2.3 s per graph)
- **Payload:** `c8c00c0`, unchanged. Canonical AlphaProject untouched.

## Design

Two symbols were renamed **at their definition only**, leaving every reference untouched, in a
scratch copy at `bbe9f8b`. The graph's reported set was compared with the true break set, which for a
definition-only rename is every file that references the name in code.

## Results

| Symbol | Edge kind | Graph files | Code-ref files | Covered | Recall | Graph-only |
|---|---|---:|---:|---:|---:|---:|
| `random_lower_string` | called function | 17 | 13 | 13 | **1.000** | 4 |
| `SessionDep` | `Annotated[...]` type alias | 0 | 10 | 0 | **0.000** | 0 |

### `random_lower_string` — complete coverage

The graph named all 13 reference files. Zero misses.

It also reported four files grep could not reach:

- `backend/tests/utils/utils.py` — the definition file itself, reached through the intra-file
  `random_email() → random_lower_string()` call edge;
- `backend/tests/conftest.py`, `backend/tests/api/routes/test_items.py`,
  `backend/tests/api/routes/test_triage_feedback.py` — files that use the symbol **indirectly**, via a
  helper that calls it.

Those three indirect files do not break on this rename. They are exposure, not breakage — the correct
behaviour for a work list that must be a superset.

### `SessionDep` — total blindness

The graph has **no node at all** for the alias:

```
$ graphify affected "SessionDep"
No unique node match for SessionDep      # exit 4
```

`backend/app/api/deps.py` contains `get_db()`, `get_current_user()`,
`get_current_active_superuser()` as nodes — the functions. The module-level aliases `SessionDep` and
`CurrentUser` are absent from the graph entirely. All ten files that use them as parameter annotations
are invisible.

This is a precise, reproducible extractor limitation, not a tuning problem.

## The finding that matters most

Both renames aborted the suite at the very first import:

```
ImportError while loading conftest '/tmp/p4-scratch/backend/tests/conftest.py'
E   ImportError: cannot import name 'random_lower_string' from 'tests.utils.utils'
```

The test suite enumerates **one** break site and stops. To find the rest you fix, rerun, hit the next
one, repeat. On this rename that is a 13-file walk one error at a time.

The graph enumerated all 13 up front, in under two seconds, before any code was touched.

That is the concrete, evidenced form of the regression-prevention claim:

| | Test suite | Graph |
|---|---|---|
| Reports | first failure only | all consumers |
| Requires running code | yes | no |
| Sees untested references | no | yes |
| Cost | one suite run per discovery step | 2.3 s, once |

## Where the capability is real, and where it is not

**Real:**

- renaming, moving, or deleting a **function or method**;
- removing a module or route handler and finding every importer;
- auditing "who touches this before I change its contract?" for functions and classes.

**Not available:**

- renaming a **type alias**, including `Annotated[...]` dependency aliases (`SessionDep`,
  `CurrentUser`) — no node exists;
- names duplicated across files (`create_user` → `exit 3`, ambiguous across three files, candidates
  listed but no automatic resolution).

## Decision

The capability is **confirmed for function and method renames**, with a hard boundary at type aliases.

Recommended V5 use, if adopted later: an **opt-in, read-only pre-change check** for rename, move, and
deletion work — run the query, put the consumer list into the plan as a checklist, then verify each
entry. Not a scope predictor, not an automatic gate, not a hook.

Companion requirement: **grep for aliases and annotations**, because the extractor does not model
them. Two cheap commands, one complete picture.

## Boundaries observed

- Canonical AlphaProject unmodified; scratch copy restored to clean state after each rename.
- Disposable test database created and dropped by the existing runner on every suite run.
- No lab-database access; no schema change to the lab database.
- No git hooks, no Pi extension, no always-on block, no committed graph artifacts.
- No LLM extraction, no API key, no network beyond the pre-existing install.
- No payload change; no publication or tag.

---

## Correction — 2026-11-30 (post-probe review)

The alias section above is **wrong** and is retained only for audit. It concluded that
`SessionDep` had "no graph node at all" and that the extractor was "blind to type aliases". Neither
claim survives inspection of the graph itself.

**What the artifact actually contains:**

- 18 nodes labelled `SessionDep` and 6 labelled `CurrentUser`, one per file that mentions them, e.g.
  `backend_app_api_deps_py_sessiondep`, `backend_app_api_routes_users_py_sessiondep`;
- **82 inbound `references` edges** to alias nodes;
- `affected "SessionDep"` fails with `No unique node match` because the **label is non-unique**, not
  because the alias is unmodelled. The CLI is refusing an ambiguous name, which is correct behaviour.

**Qualified ids resolve correctly:**

```
affected backend_app_api_deps_py_sessiondep          → get_current_user()
affected backend_app_api_routes_users_py_sessiondep  → read_users(), create_user(),
                                                        update_user_me(), update_password_me(),
                                                        export_account_data()
```

**The real limitation is node fragmentation, not blindness.** Each file gets its own alias node, and
the edges attach to the *functions* that use the alias rather than to a single origin. So there is no
one node meaning "this alias and all of its users": you must query per file, or grep. That is a much
narrower and more tractable defect than "the extractor cannot see annotations".

**The function-case result stands:** `random_lower_string` recall 1.000, 13/13 break sites named, plus
three indirect consumers. The `affected`-only method was sound for that symbol because its label is
unique.

**What this correction also reveals about the probe:** only one query shape (`affected`, reverse,
downstream-only) was exercised. `explain` and `query --seed` provide bidirectional traversal and were
never used; see [`RC0.1-P5`](../plans/RC0.1-P5-BIDIRECTIONAL-NEIGHBOURHOOD.md).
