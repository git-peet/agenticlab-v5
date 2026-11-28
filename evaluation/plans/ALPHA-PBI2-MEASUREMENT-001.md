# ALPHA-PBI2 — Measurement Plan

**Status:** preregistered for the Pbis2 delivery phase; no experiment result yet.
**Subject workspace:** `/home/peet/Projects/AlphaProject`
**Installed payload:** `d07ff5d` (refreshed 2026-11-28)
**Model phase:** `deepseek-v4.1-flash`
**Tooling:** `/home/peet/Projects/AgenticLab-tools`

## Purpose

Collect consistent, low-friction metrics while implementing the seven Pbis2 application PBIs. The aim is observational calibration: friction, retrieval behavior, gate events, and cost under real bounded delivery work. This phase is not a controlled proof of AgenticLab benefit.

## Questions

1. Do the published governance controls stay out of the way during ordinary feature work?
2. When gates fire, are the blocks correct and recoverable without workarounds?
3. Does retrieval activate in real implementation work, and are applicable records used?
4. Which facts are promoted, and are they source-backed and deduplicated?
5. What are the per-PBI tool/token/cost profiles under the declared model phase?
6. Does the user or operator judge that the payload helped, was neutral, or added friction?

## Per-PBI protocol

For each PBI from `PBIs2.md`:

1. Start a fresh or clearly idle trusted Pi session after payload prompt changes; restart if needed.
2. Record `start` timestamp immediately before the `/plan` prompt.
3. Run `/plan`, review, approve, and run `/implement`.
4. Resolve checkpoint disposition explicitly; prefer B after the log exists.
5. Record `end` immediately after completion.
6. Run `session-metrics.mjs` with:
   - `experimentId = ALPHA-PBI2`;
   - `runId = ALPHA-PBI2-P2-x`;
   - declared `start` and `end`;
   - workspace session path;
   - role `delivery_pi`.
7. Save session, roundtrip, and gate CSVs under:
   `AgenticLab-v5/evaluation/experiments/ALPHA-PBI2/metrics/`.
8. Append a short run record to `PBIs2.md` with outcome, changed files, retrieval outcomes, promotions, gate blocks, deviations, and the subjective judgment.

## Measures

Automatically extracted:

- window span;
- tool calls by type;
- retrieval calls, applicable, `no_match`, filtered, unavailable;
- gate blocks by category;
- tokens by category;
- cost under the declared model phase.

Recorded manually:

- checkpoint path correctness;
- plan re-serialization or operator interventions;
- schema/lab DB migration handling;
- generated client side effects;
- task correctness;
- subjective judgment: “faster / neutral / slower without payload”.

## Boundaries

- No payload changes during Pbis2.
- No C13 publication or staged prompt guidance; AlphaProject is at published `d07ff5d`.
- No live provider, network beyond model/tooling, dependency installs, services, or external DB.
- Backend tests via `backend/scripts/test-isolated.sh`.
- Browser/e2e via disposable ports and database.
- Schema-changing PBIs must migrate the running lab DB after isolated validation.
- No push, tag, or release action from this experiment.

## Stop / revisit triggers

Pause measurement and ask the user if:

- a PBI requires a payload change to proceed;
- a gate block cannot be resolved through the approved checkpoint path;
- a task needs dependency install/network/service approval;
- a repeated failure suggests a real release blocker rather than a normal deviation.

## Outputs

- `evaluation/experiments/ALPHA-PBI2/manifest.json`
- `evaluation/experiments/ALPHA-PBI2/metrics/*.csv`
- updated `AlphaProject/PBIs2.md` run records
- final consolidated result after P2-7
