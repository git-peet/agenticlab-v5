# V52-C18 — Contract-change surface check

**Status:** `framed` — concept recorded; no implementation selected.

**Implementation readiness:** **Not ready for payload implementation.** Two workspace-local pieces (a
procedure record and an external helper) are plausible without touching the payload. Neither is
authorized.

**Parent:** [`../README.md`](../README.md) · [`../../V5.2-roadmap.md`](../../V5.2-roadmap.md) ·
related: [C06 procedures](C06-procedures-routines.md), [C16 external patterns](C16-external-procedure-and-continuity-patterns.md),
[C17 structural graph](C17-structural-graph-evidence.md)

## Problem / value hypothesis

When a change **breaks a contract**, the failure mode is silent. Locally correct, globally broken.
Nothing in the current V5 contract prompts a consumer check: `/plan` selects scope, `/implement` writes
inside approved paths, and gates verify *authority*, never *impact*.

Three instruments were measured in this round, and the result narrows the problem substantially.

**RC0.2-T3: grep already answers the rename case.** Across four symbols, `grep -rlE` found **every**
break site — recall 1.000 for `random_lower_string` (13 files), `normalize_tag_names`,
`ConversationSummary`, and `get_current_user`. For a rename the name is known, and a text search is
complete and free.

**RC0.1-P4: tests are worse than grep here.** A definition-only rename aborted the suite at the first
`ImportError` in `conftest.py`, enumerating one break site out of thirteen. Tests are the slow instrument,
not the only one — but grep covers the same ground.

**RC0.1-P5 / P4: the structural graph adds *reach*, not coverage.** It returned 17 files where grep found
13, and 6 where grep found 1. Those extras are **indirect** consumers, reached through a helper. On a
rename they need no edit. On a **behavioural** change they may.

**Corrected hypothesis:** a consumer check earns its place only for **changes that alter behaviour without
altering names** — semantics, required fields, ordering, side effects, error contracts. There, direct
callers are greppable but incidental dependents are not, and "did I update every caller" is the wrong
question.

The rename/move/delete case is explicitly **not** covered by this candidate: grep suffices, and adding a
procedure there would duplicate something agents already do reflexively.

## What the check is

Not a tool. A *procedure with a trigger*:

1. **Fire only on behavioural contract change**, never on phase and never on a bare rename: semantics,
   required fields, ordering, side effects, error surfaces. A rename is answered by grep (RC0.2-T3).
2. **Do not fire on additive work** — new files, new endpoints, new optional fields. Nothing breaks, and
   the check is pure ceremony.
3. Produce a **consumer list** as evidence: direct importers/callers, plus indirect chains.
4. **Verify each entry** as part of the work, not as a separate report.
5. Degrade to grep when the structural tool is unavailable.

The list is evidence. It is not authority, not a gate, and not a substitute for tests or review.

## Why the trigger is the change kind, not the phase

| Trigger | Why it fails |
|---|---|
| `/plan` always runs it | ceremony on additive work, which is the majority of real work — all ten RC0.1 sample runs were additive |
| `/implement` runs it per edit | per-task tax, and too late to shape scope |
| Model discretion, unguided | skipped when it matters, applied when it doesn't |
| Hook or scheduled rebuild | silent staleness; this is V4's recorded failure mode |

## Implementation options

| Option | Shape | Cost | Notes |
|---|---|---|---|
| **A. Procedure record** | A `procedure` knowledge record with `Load when` / `Do not load when`, steps, red flags, and verification | none — no code | RC0.1-P1b showed procedure cards are found semantically without being named |
| **C. External helper** | A read-only script that prints the consumer table for a path or symbol | small, outside the payload | Makes the command short enough that a model will actually run it |
| **B. `/plan --surface`** | An opt-in flag that adds a "change surface" section to the plan | payload prompt change | Should wait for evidence; this is the only option that touches the payload |

Recommended sequence if this is ever selected: **A + C first**, B only on evidence.

## Supporting evidence

- **RC0.2-T3**: grep recall of break sites was 1.000 on every symbol tested, so the rename case is
  already served without any new mechanism.
- **RC0.1-P4**: function rename — all 13 break sites found, plus four indirect consumers grep could not
  produce (`conftest.py` reaches the symbol through `authentication_token_from_email`). The suite
  enumerated one site and stopped.
- **RC0.2-T1**: trigger-bearing applicability statements improved retrieval ranking (one query rank 5 → 1,
  another 4 → 2) with no false-positive increase — relevant to how such a check would be *discovered*, and
  to the exclusion-clause pitfall found there.
- **RC0.1-P5**: a depth-1 bidirectional ring from the change entry point is a 10-file starting map,
  covering 0.63 of backend-source touch and 1.000 when work stays inside existing files.
- **RC0.1-P4/corrected**: type aliases require a qualified identifier or grep; do not assume name-based
  lookup works.
- **Cross-language gap**: no structural tool used in these probes crosses backend↔frontend HTTP
  boundaries. grep does. For full-stack contract changes, grep remains the cross-language instrument.

## Explicit non-goals

- No automatic execution, hook, or always-on injection.
- No payload change in this record.
- No gate, block, or approval step.
- No "impact score", severity model, or risk ranking.
- No cross-language bridge (that is the parked P6 idea in C17).
- No claim of measured delivery benefit; the trigger has not yet fired on real work.

## Preconditions before implementing anything

- A real contract-breaking change actually occurred, and the check was used on it.
- The consumer list surfaced at least one entry the test suite would not have.
- The procedure added no separate log, report, or approval step.
- Degradation to grep was exercised.

## Success criteria

One measure, on real work:

> Did the consumer list include a file the test suite would not have surfaced?

If yes, the concept earns a bounded implementation (A + C). If no, park it: grep plus tests were
sufficient and the check is ceremony.

## Stop conditions

Park the concept if:

- no contract-breaking work occurs in real projects;
- the consumer list duplicates what the suite or grep already reveals;
- the procedure drifts into a per-task ritual;
- supporting it requires a hook, always-on block, or payload mechanism.

## Revisit trigger

The next real rename, move, deletion, or signature change in any active project — not a synthetic probe.
At that point run the check manually and record the one measure above.

## Next safe action

No implementation is authorized. Nothing is pending until a contract-breaking change occurs in real
work; then the check can be run by hand and measured.
