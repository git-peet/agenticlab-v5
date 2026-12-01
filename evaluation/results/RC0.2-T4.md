# RC0.2-T4 — Continuity recovery: documentary finding

- **Date:** 2026-12-01
- **Status:** **not run as an experiment** — the precondition does not exist. A precise capability gap was
  found by reading the payload contract instead.
- **Source candidate:** [`../../backlog/candidates/C05-continuity-observability.md`](../../backlog/candidates/C05-continuity-observability.md)

## Why there is no experiment here

C05's E2 probe requires a **genuinely interrupted substantial task** — work stopped mid-implementation, then
resumed in a fresh session. No such task exists right now: everything is at a clean checkpoint, and
manufacturing an interruption would test a scenario nobody actually had.

Rather than simulate it, the payload's own contract was read to establish whether the state a resumer needs
is even produced. It isn't, and the reason is structural.

## Finding: the payload has a handoff artifact, not a resume artifact

`prompts/delivery/checkpoint.md` defines the checkpoint precisely:

| Property | Value |
|---|---|
| Purpose | "Carry an approved plan across `/plan` and `/implement`" |
| Lifecycle | created by `/plan` after approval; read once at `/implement` start; deleted at completion |
| Schema | `phase`, `status`, `task`, `approvedAt`, `scope`, `summary`, `inScope`, `outOfScope`, `validation`, `stopConditions`, `decisions`, `handoff_candidates`, `planPath` |
| Explicitly | "It is workflow state, not durable project knowledge" |

That schema describes **intent and authorization** — what may be touched, with which commands, under which
stop conditions. It has no field for progress: no completed steps, no changed files, no verified-versus-pending
state, no "next action".

And the lifecycle guarantees it is gone by the time interruption would matter: it is retained through
`/implement` and then deleted at the completion disposition — which every delivery run in this project chose.

The only other artifacts are:

- **git working-tree state** — accurate, but silent about intent and about which changes were verified;
- **the implementation log** — written at the *end* of a run, describing what was done, not what remains;
- **`DEV-LOG.md`** — material decisions, not task progress.

So a session that dies mid-`/implement` leaves: changed files, an approved checkpoint that says what was
*planned*, and no record of how far it got.

## What this means for C05

The candidate currently describes continuity as "partly framed", with checkpoints among the mechanisms. That
overstates it. The accurate statement:

> V5 has a plan→implement handoff artifact and no interruption-recovery artifact. Mid-task resume is
> unsupported; recovery relies on git state plus re-reading the approved checkpoint and re-deriving progress.

This is not a defect in the checkpoint — it was designed for a different job, and it does that job well. It is
a gap in the *continuity* candidate, now stated precisely.

## When a real test becomes available

The next time a substantial task is genuinely interrupted — session crash, timeout, deliberate stop — record:

1. what state existed at the interruption (git status, log presence, checkpoint presence);
2. what a fresh session could reconstruct from it;
3. whether it re-verified source state and re-validated authorization, or assumed both;
4. what it had to ask the user that a resume artifact would have answered.

No new machinery should be proposed before that data exists. A resume artifact is a recurring-cost mechanism
and would need the same evidence bar as everything else in this round.

## Boundaries

- No mechanism added, no payload change, no experiment run.
- The finding is documentary and reproducible by reading `prompts/delivery/checkpoint.md`.
