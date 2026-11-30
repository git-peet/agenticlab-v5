# RC0.1-P3 — Retrospective blast-radius probe

**Status:** preregistered; not started.
**Source candidate:** [`../../backlog/candidates/C17-structural-graph-evidence.md`](../../backlog/candidates/C17-structural-graph-evidence.md)
**Experiment id:** `RC0.1-P3`
**Subject workspace:** `/home/peet/Projects/AlphaProject` (read-only; probed via a scratch copy)

## Question

For work already delivered in AlphaProject, does a structural graph's blast-radius output predict the
actual change surface, and would it have surfaced risk the agent's own planning did not?

This is a retrospective test against known ground truth. It runs no new feature work and changes no
project source.

## Why retrospective

AlphaProject already contains committed delivery work with recorded changed-file sets and
implementation logs (P2-1 … P2-7, P3-1, RC0.1-P1 A/B). That means the blast radius of each primary
module can be computed at the pre-change commit and compared directly with what actually changed.

This avoids spending a live task to learn whether the tool is informative.

## Prerequisites (each needs explicit approval)

1. **Tool install.** `graphifyy` is not installed. Installation would use the local Python tool
   manager and requires network access; this is outside the standing boundaries and must be approved
   separately.
2. **Scratch copy.** A disposable copy of AlphaProject at the required commits, so the canonical
   workspace and its git history are never mutated.
3. **No hooks.** Do not run `graphify hook install`. No post-commit or post-checkout automation.

If (1) is not approved, the probe stops without running.

## Ground truth

For each selected delivery run, from git history and the implementation log:

- the pre-change commit;
- the primary module(s) the run modified;
- the complete set of actually changed files in that run's commit.

Initial selection (10 runs, chosen for cross-file change):

| Run | Primary module(s) |
|---|---|
| P2-1 | `backend/app/models.py`, `backend/app/api/routes/conversations.py` |
| P2-2 | `backend/app/models.py`, `backend/app/tags.py` |
| P2-3 | `backend/app/conversation_import.py`, `backend/app/api/routes/conversations.py` |
| P2-4 | `backend/app/triage_history.py`, `backend/app/models.py` |
| P2-5 | `backend/app/api/routes/triage_feedback.py`, `backend/app/models.py` |
| P2-6 | `backend/app/audit.py`, `backend/app/api/routes/conversations.py` |
| P2-7 | `backend/app/account_export.py`, `backend/app/api/routes/users.py` |
| P3-1 | `backend/app/api/routes/dashboard.py` |
| P1-A | `backend/app/api/routes/conversations.py` |
| P1-B | `backend/app/api/routes/conversations.py` |

Frontend-heavy runs are included through their backend counterparts; the frontend edge behaviour is
checked separately for `imports`, `re_exports`, and `dynamic_import`.

## Method

1. Build the graph read-only in the scratch copy at each pre-change commit.
2. Record build cost: wall time, files scanned, node and edge counts, and the graph's recorded source
   commit.
3. For each primary module, run `affected "<module>"` at depth 2 using the default relation set.
4. Compare the predicted set with the actually changed set.

## Measures

Per run:

- **recall** — fraction of actually changed files inside the predicted blast radius;
- **misses** — changed files outside the predicted set, classified as *routine* (tests, generated
  client, docs) or *material* (source paths whose omission would have been a real risk);
- **near-misses** — predicted high-centrality files not touched but plausibly at risk;
- **god-node status** — was a primary module a god node or high centrality?
- **staleness** — is the build's source commit recorded and comparable to HEAD?

Aggregate:

- mean/median recall;
- count of material misses;
- count of near-misses worth flagging in a plan;
- build cost per run.

Explicitly **not** a success criterion: precision. Blast radius is intentionally a superset, so a low
precision is expected and must not be read as failure. The question is whether it is a *useful*
superset — recall plus actionable near-misses without becoming trivially everything.

## Decision rules

Adopt the evidence path if at least one holds:

- median recall is high while the predicted set stays a small fraction of the repo, **and** at least
  one material near-miss is identified that the recorded planning did not mention;
- the graph flags a high-centrality module in a way that would plausibly have changed plan scope.

Park the capability if:

- predicted sets are trivially the whole repo, or trivially only the module itself;
- no near-miss is identified across the sample;
- relevant edges are missing for the stack;
- staleness cannot be detected.

## Stop conditions

Stop immediately if:

- install or execution requires unapproved network, dependency, or service changes;
- the probe would mutate the canonical workspace or its git history;
- graph output contains or would require project content beyond structural node/edge identifiers;
- a hook would be required to get value.

## Boundaries

- Read-only with respect to canonical AlphaProject.
- No hooks, no background rebuild, no always-on instruction block.
- No `graphify-out/` committed anywhere.
- No MCP server, no specialist agent, no orchestration.
- No clean payload change; no push, tag, or publication from the probe.
- The graph is evidence, never authority, and a stale graph is treated as unavailable.

## Outputs

- `evaluation/experiments/RC0.1-P3/manifest.json`
- `evaluation/experiments/RC0.1-P3/metrics/*.csv`
- `evaluation/results/RC0.1-P3.md`
- C17 disposition update: pursue an opt-in plan pre-scan, keep as reference, or park.
