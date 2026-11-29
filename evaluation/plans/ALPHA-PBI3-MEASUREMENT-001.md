# ALPHA-PBI3 — Measurement Plan

**Status:** preregistered for ad-hoc AlphaProject work after RC closeout; no experiment result yet.
**Subject workspace:** `/home/peet/Projects/AlphaProject`
**Installed payload:** `c8c00c0`
**Model phase:** `deepseek-v4.1-flash`
**Tooling:** `/home/peet/Projects/AgenticLab-tools`

## Purpose

Collect the same low-friction delivery metrics used in Pbis2 while implementing small, explicitly
approved ad-hoc application PBIs. This remains observational calibration, not a controlled proof of
AgenticLab benefit.

## Questions

1. Do the published governance controls stay out of the way during ordinary feature work?
2. When gates fire, are the blocks correct and recoverable without workarounds?
3. Does retrieval activate, and are applicable records used?
4. Which facts are promoted, and are they source-backed and deduplicated?
5. What are the per-PBI tool/token/cost profiles under the declared model phase?

## Per-PBI protocol

For each PBI from `PBIs3.md`:

1. Use the current trusted Pi session or restart if prompts/extension state is unclear.
2. Record `start` timestamp immediately before the `/plan` prompt.
3. Run `/plan`, review, approve, and run `/implement`.
4. Resolve checkpoint disposition explicitly; prefer B after the log exists.
5. Record `end` immediately after completion.
6. Run `session-metrics.mjs` with:
   - `experimentId = ALPHA-PBI3`;
   - `runId = ALPHA-PBI3-P3-x`;
   - declared `start` and `end`;
   - workspace session path;
   - role `delivery_pi`.
7. Save session, roundtrip, and gate CSVs under:
   `AgenticLab-v5/evaluation/experiments/ALPHA-PBI3/metrics/`.
8. Append a short run record to `PBIs3.md` with outcome, retrieval outcomes, promotions, gate
   blocks, deviations, and subjective judgment.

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
- operator interventions;
- schema/lab DB migration handling;
- generated client side effects;
- task correctness;
- subjective judgment: “faster / neutral / slower without payload”.

## Boundaries

- No payload changes.
- No AgenticLab internal telemetry in project-facing application output.
- No live provider, dependency install, extra network, or protected-content access.
- Backend tests via `backend/scripts/test-isolated.sh`.
- Browser/e2e via disposable ports and database; never the running lab stack or application DB.
- Schema-changing PBIs must not migrate the lab DB without separate explicit approval.
- No push, tag, or release action from this experiment.

## Stop / revisit triggers

Pause measurement and ask the user if:

- a PBI requires a payload change to proceed;
- a gate block cannot be resolved through the approved checkpoint path;
- a task needs dependency install/network/service approval;
- a repeated failure suggests a real release blocker rather than a normal deviation.

## Outputs

- `evaluation/experiments/ALPHA-PBI3/manifest.json`
- `evaluation/experiments/ALPHA-PBI3/metrics/*.csv`
- updated `AlphaProject/PBIs3.md` run records
- concise result after the ad-hoc work is closed
