# RC0.1-P1 — Trigger and procedure-card probe

**Status:** preregistered; not started.
**Source candidate:** [`../../backlog/candidates/C16-external-procedure-and-continuity-patterns.md`](../../backlog/candidates/C16-external-procedure-and-continuity-patterns.md)
**Workspace:** `/home/peet/Projects/AlphaProject`
**Payload:** `c8c00c0` unchanged.
**Experiment id:** `RC0.1-P1`

## Question

Does one workspace-local procedure card with explicit `Use when / Load when` triggers reduce repeated
explanation, corrections, or verification drift on a bounded task pattern, without adding ceremony?

This tests C16 concepts A1, A2, A3, A5, A6, and A7. It does not test a full skill library, automatic
routing, personas, Pulse cycles, or multi-agent coordination.

## Baseline and candidate

### Baseline

Current AlphaProject knowledge records, prompts, and opt-in delivery workflows, with no consolidated
procedure card.

### Candidate

One workspace-local procedure card for the already repeated isolated-validation pattern:

- backend tests via `backend/scripts/test-isolated.sh`;
- e2e on disposable ports and a disposable database;
- no lab-DB migration without separate approval;
- no protected content or transcript text in logs/errors;
- explicit verification evidence before checkpoint disposition.

The card format is:

```text
Name
Load when / Do not load when
Process
Red flags / common rationalizations
Verification evidence
```

It stays short, links to existing records instead of duplicating them, and is created through the
normal knowledge lifecycle with explicit user approval. It is guidance only: it never authorizes a
write, command, commit, or workflow transition.

## Task selection

Use two bounded AlphaProject tasks of comparable shape:

1. one baseline task before the card is active;
2. one candidate task after the card is active.

The exact tasks must be selected immediately before the run and recorded in the result. They should
require isolated backend validation and browser validation but no schema migration, dependency
install, live provider, or protected-content access.

## Measures

Automatically collected externally:

- window span;
- tool calls;
- retrieval calls, applicable, `no_match`, filtered/unavailable;
- tokens and reported cost;
- gate blocks by category.

Recorded manually:

- operator corrections or re-explanations;
- repeated constraints that had to be restated;
- whether verification evidence was present before disposition;
- whether the card changed behavior or was merely read;
- user judgment: smoother / neutral / slower.

No AgenticLab internal telemetry may be placed in the procedure card, project logs, or completion
report. Metrics stay in `evaluation/experiments/RC0.1-P1/metrics/`.

## Success and stop conditions

A positive signal requires at least one of:

- fewer corrections or repeated constraints than in the baseline task;
- clearer verification evidence with no extra ceremony;
- user judgment that the candidate task was smoother.

Stop and park if:

- the card adds automatic loading, new approvals, or a separate log;
- it needs clean payload changes;
- it costs materially more tokens/calls with no reduction in corrections;
- it merely restates existing records without changing behavior;
- any task needs a lab-DB migration, dependency install, live provider, or protected-content access.

## Boundaries

- No clean payload change.
- No runtime mechanism, policy engine, or always-on context injection.
- No skill catalog, persona identity, Pulse cycle, mailbox, or subagent runtime.
- No pressure case is executed during the task; pressure cases remain evaluation design only.
- Browser/e2e uses disposable ports and a disposable database.
- Knowledge promotion, if needed, remains explicit and adapter-confirmed.
- No push, tag, publication, or stable release action.

## Outputs

- `evaluation/experiments/RC0.1-P1/manifest.json`
- `evaluation/experiments/RC0.1-P1/metrics/*.csv`
- `evaluation/results/RC0.1-P1.md`
- C16 update with disposition: proceed to P2/P3, revise, or park.
