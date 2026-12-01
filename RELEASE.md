# AgenticLab V5.2 — Release Note

**Release label:** `V5.2.1 — stable baseline`
**Date:** 2026-12-01 (V5.2.1; V5.2.0 promoted from `V5.2-RC1` the same day)
**Payload revision:** `67c0d33` — tagged `v5.2.1` locally (not published)
**Status:** Stable baseline, frozen. Further payload changes require a new revision.

"Stable" here means **frozen and supported as-is**, not *proven beneficial*. The limitations below are
unchanged by promotion, and the payload makes no demonstrated claim of advantage over plain agent use.

## What this is

V5.2 is a generic AgenticLab payload for Pi-based delivery work. It installs as a workspace-local
`AgenticLab/` directory with project-local `.pi/` wiring. It does not modify the host application,
does not require a global Pi setup, and does not import project knowledge from other workspaces.

This release candidate has a coherent operating contract, bounded knowledge and governance slices,
first-use initialization, reviewed payload refresh, and an external acceptance suite. It has been
validated in fresh workspaces and across two delivery rounds, but it is **not** a claim of general
productivity, safety superiority, or stable release readiness.

## Included capabilities

- **C02 bounded knowledge lifecycle** — scoped retrieval, inactive candidate staging, explicit
  promotion/rejection, correction/supersession, and explicit retrieval outcomes.
- **C03 thin context slice** — prompt-driven context guidance and content-free context metrics.
- **C04 governance/safety slices**:
  - path-based sensitive-file protection;
  - semantic authorization-fidelity, blocker, and fail-safe rules;
  - checkpoint-derived exact write/shell scope during `/implement`;
  - knowledge-path, write-capable-read, system-subject, refresh, workflow-ordering, and
    bare-path hardening.
- **C11 initialization and refresh** — full setup preview, explicit approval, source revision and
  sha256 manifest, workspace-owned state preservation, and conflict detection.
- **Delivery workflows** — opt-in `/plan`, `/implement`, `/premortem`; transient checkpoint;
  implementation log before checkpoint disposition.
- **Knowledge contract guidance** — worked examples for convention records, explicit evidence and
  lifecycle boundaries.

## What it can claim

- Default work and explicit workflows share one scope/authority/safety contract.
- Stored records, retrieved context, plans, tool output, and confidence are not authority.
- Sensitive path values are protected by a deterministic lexical gate.
- Knowledge writes, promotions, and rejections require the dedicated adapter and explicit
  confirmation; gate failure fails closed.
- `/implement` write/shell scope is deterministically checked against the approved checkpoint for
  tested command shapes.
- Workspace-owned project scope, overview, policy, knowledge, pending candidates, and logs are
  preserved through payload refresh.
- Metrics and evaluation are external to the payload and content-free.
- Pbis2 completed seven real delivery tasks on the frozen payload: scoped retrieval, gate enforcement, explicit knowledge promotion, and checkpoint discipline were active throughout. No causal productivity, quality, or safety advantage was established.

## What it cannot claim

- It is not a product, and stable does not mean validated: no controlled comparison has shown
  advantage over plain agent use.
- It is not an OS sandbox or shell parser.
- It does not deterministically intercept every commit, push, install, network, migration, or
  destructive action.
- It does not prove general delivery speed, quality, or safety improvement over plain Pi.
- It does not include V4 tiers, zero-tolerance tables, fixed caps, structured blocker schemas,
  DIGEST injection, content-based secret scanning, a general context-policy engine, or Codemode.
- C13 query-shape guidance was tested but not published; R2 did not show improvement.
- Retrieval activation and precision remain model- and task-dependent.

## Supported host assumptions

- Pi with project-local `.pi/settings.json` and trusted project resources.
- Generic payload copied as `AgenticLab/` into a target workspace.
- Workspace root remains authoritative for scope and data boundaries.
- No global Pi configuration, host-root `AGENTS.md`, or application-source coupling is required.

## Install and use

1. Copy the clean payload into a target workspace as `AgenticLab/`.
2. Invoke `/initialize-workspace` from the workspace with the project scope.
3. Review the complete setup preview and approve explicitly.
4. Start a fresh trusted Pi session so prompts and the extension load.
5. Use `/plan` and `/implement` only when explicitly invoked or approved.
6. Use `/refresh-payload <payload-dir>` for reviewed payload updates; it preserves workspace-owned
   state and stops on divergence.

## Validation evidence

The fresh release-candidate smoke was run on payload `d07ff5d`. The final prompt-only revision
`c8c00c0` removes internal telemetry from project-facing reports and was revalidated with the static
acceptance suite. No behavioral change was introduced by that revision. After Pbis2 closeout, the
acceptance suite was re-run against `c8c00c0` on 2026-11-29: **15 checks passed** and external
AgenticLab-tools suites were **66/66 passing**.


- Release acceptance suite: `AgenticLab-tools/release/acceptance.mjs`
  - 15 release checks passed;
  - external AgenticLab-tools suites 66/66 passed.
- Fresh release-candidate smoke: [`evaluation/results/RELEASE-CANDIDATE-001.md`](evaluation/results/RELEASE-CANDIDATE-001.md)
  - initialization, prompt/extension registration, no workflow auto-run;
  - exact/near-miss action scope;
  - sensitive path allow/deny;
  - payload refresh `noop`;
  - `/plan` → `/implement` with implementation log before disposition.
- Capability matrix: [`evaluation/RELEASE-CAPABILITY-MATRIX.md`](evaluation/RELEASE-CAPABILITY-MATRIX.md)
- R1 and R2 delivery evidence: [`evaluation/results/ALPHA-DELIVERY-R1.md`](evaluation/results/ALPHA-DELIVERY-R1.md),
  [`evaluation/results/ALPHA-DELIVERY-R2.md`](evaluation/results/ALPHA-DELIVERY-R2.md)
- Pbis2 phase result: [`evaluation/results/ALPHA-PBI2.md`](evaluation/results/ALPHA-PBI2.md)
  - seven features delivered on payload `c8c00c0`; 5222 s, 594 tool calls, 20 retrieval calls, 17 gate blocks, no task-breaking block;
  - seven knowledge promotions, all explicit; final localhost triage verified after separately authorized migration to `a5f9c2d7b143`.

## Release decision

This repository labels the current state **experimental release candidate**. Publication, tagging,
or an external announcement requires separate explicit approval.

Pbis2 provided sustained real use and confirmed mechanism activation, but it did not produce a
clearly bounded improvement comparison or a task-breaking failure. The RC label therefore remains.

Three further rounds (RC0.1's six probes, RC0.2's three tests, and the C03 port audit) added no mechanism
that cleared the port bar. That is itself the current finding: the payload is sufficient for the work it
is used for, and additional machinery does not justify its cost.

### Promotion criteria

RC1 becomes **stable** only when all of the following hold:

1. a sustained period of real delivery work on this payload, not a bounded probe;
2. no task-breaking gate event;
3. at least one occasion where a payload mechanism demonstrably prevented a mistake — knowledge that was
   used correctly, or a gate that caught something real;
4. friction judged acceptable by the operator.

RC1 is **parked** if sustained use shows no difference from plain agent use, or net added friction.

Until one of those happens, no new mechanism is justified by this release, and porting is decided
row-by-row in [`PORT-INVENTORY.md`](PORT-INVENTORY.md).

### Maintenance release — V5.2.1 (2026-12-01)

One defect fix, no behavioural change elsewhere.

**Fixed:** `initialize-workspace.md` permits a direct `test -e <exact path>` preflight check, but `test`
and `[` were missing from the shell read-only verb set, so the knowledge-path gate blocked the
initialization flow's own probes. Every fresh workspace hit it, and the agent had to improvise around a
gate — the exact behaviour the payload exists to prevent.

`test` and `[` cannot write a file; output redirection and trailing mutations remain blocked. Two
adversarial tests were added, and both fail against `v5.2.0`, so the fix is covered rather than asserted.

**Why it existed:** this is the first cold initialization attempted after `v5.2.0` was cut. Delivery
workspaces had been *refreshed*, never initialized from zero, so the first-run path carried a latent
defect that the delivery evidence could not have caught. Recorded as a validation gap in
[`backlog/defects/v5.2.0-initialize-test-e-exemption.md`](backlog/defects/v5.2.0-initialize-test-e-exemption.md).

### Promotion record — 2026-12-01

Promoted to stable on operator judgement. Scored honestly against the criteria:

| Criterion | Status |
|---|---|
| Sustained real delivery work | **Met** — 10 bounded delivery tasks across Pbis2, P3-1, and RC0.1; 594 tool calls, 5,222 s in Pbis2 alone |
| No task-breaking gate event | **Met** — 17 gate blocks across the phase, every one recoverable; none abandoned a task |
| A mechanism demonstrably prevented a mistake | **Partly met** — RC0.1-P1b's knowledge card arm avoided a test-design correction the baseline needed, and used 20 fewer tool calls. That is one instance, not a pattern |
| Friction judged acceptable | **Met** — operator reported no noticeable friction versus plain use |

The third criterion is the weak one. It is met by a single observation, and no case exists where a gate
caught a real error rather than an under-specified approval. Promotion accepts that thinness deliberately:
the label describes stability of the artifact, not strength of the evidence.

Three evidence rounds after Pbis2 (RC0.1's six probes, RC0.2's three tests, the C03 port audit) added no
mechanism that cleared the port bar.
