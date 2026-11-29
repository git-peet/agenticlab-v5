# ALPHA-PBI2 — Second AlphaProject delivery phase

**Status:** complete, experimental observation only.

This record consolidates the seven bounded FastAPI/React PBIs delivered against the published
V5.2 RC1 payload (`c8c00c0`). The payload was not changed during the phase. Metrics were captured
externally with `AgenticLab-tools/session-metrics.mjs` and are preserved under
[`../experiments/ALPHA-PBI2/metrics/`](../experiments/ALPHA-PBI2/metrics/).

## Scope

| PBI | Feature | Result |
|---|---|---|
| P2-1 | Conversation archive and restore | 164 backend tests; 27/27 Playwright |
| P2-2 | Conversation tags and tag filters | 202 backend tests; 19/19 Playwright |
| P2-3 | Conversation import from JSON | 225 backend tests; 22/22 Playwright |
| P2-4 | Triage result version history | 242 backend tests; 23/23 Playwright |
| P2-5 | Triage feedback analytics | 258 backend tests; narrowed e2e 2/2 + 23/23 |
| P2-6 | Content-free consequential-action audit log | 277 backend tests; narrowed e2e 2/2 + 23/23 |
| P2-7 | Full account data export | 285 backend tests; 38/38 Playwright on rerun |

All seven PBIs produced an implementation log before checkpoint disposition. All checkpoints were
deleted under explicit B authorization. Client regeneration, frontend build, and lint were clean on
every PBI.

## Measured sessions

| Run | Window (s) | Tool calls | Retrieval | Applicable | No match | Tokens | Cost (USD) | Gate blocks |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| P2-1 | 886 | 118 | 5 | 3 | 2 | 11.12M | 0.1194 | 4 |
| P2-2 | 1058 | 129 | 4 | 3 | 1 | 12.57M | 0.1204 | 11 |
| P2-3 | 854 | 72 | 2 | 1 | 1 | 16.17M | 0.0980 | 0 |
| P2-4 | 537 | 67 | 2 | 0 | 2 | 19.99M | 0.1034 | 0 |
| P2-5 | 736 | 75 | 2 | 1 | 1 | 28.86M | 0.1820 | 2 |
| P2-6 | 682 | 80 | 2 | 1 | 1 | 37.89M | 0.1628 | 0 |
| P2-7 | 469 | 53 | 3 | 2 | 1 | 27.81M | 0.1153 | 0 |
| **Total** | **5222** | **594** | **20** | **11** | **9** | **154.41M** | **0.9012** | **17** |

Gate-block categories across the phase: 9 action-scope, 7 knowledge-shell, 1 sensitive-path. None
was task-breaking.

## Knowledge flow

One source-backed candidate was promoted per PBI, each through explicit adapter review:

1. `isolated-runner-requires-running-postgres`
2. `conversation-tag-semantics`
3. `echo-safe-raw-body-endpoints`
4. `triage-revision-projection-pattern`
5. `feedback-analytics-revision-source`
6. `post-commit-best-effort-audit`
7. `account-export-bundle-contract`

Deduplication prevented re-proposing records already covered. Later PBIs reused earlier records;
for example, P2-5 built on the revision-source distinction and P2-7 used bearer-auth and
content-free audit guidance.

## What this phase supports

- AgenticLab-specific mechanisms were active in ordinary delivery, not only in probes: scoped
  retrieval, failure-closed gates, explicit knowledge promotion, and checkpoint discipline.
- Retrieval was not merely decorative: 11 of 20 calls were applicable, including useful calls in
  P2-1, P2-2, P2-5, P2-6, and P2-7.
- Gate enforcement was real: 17 blocks occurred, the agent reported them, and work completed
  without bypass. Several blocks were caused by under-specified approved commands, so they are
  evidence of enforcement and friction, not proof of safety benefit.
- Human authority over knowledge persisted: seven promotions, no autonomous activation, no pending
  record left behind.
- The payload remained stable; no mechanism change was needed to complete the phase.

## What this phase does not support

- No proof of faster, cheaper, or higher-quality delivery versus plain Pi.
- No general safety claim: gates are lexical/tool-scoped and the sample is small.
- No product-readiness claim: e2e runs exposed pre-existing user-management and login-stall
  failures unrelated to the new work.
- No capability-frontier expansion by itself: most observed friction was command specification,
  disposable-environment hygiene, and a migration backlog, not missing agent capabilities.

## Environment note

The lab database was migrated to `d4b6f2a91c37` after P2-2 under explicit authorization, then left
unchanged during P2-3 through P2-7. A localhost triage attempt after P2-7 failed with
`UndefinedTable: triage_revision`, confirming the expected migration backlog. After separate explicit
authorization, migrations `e7c3d5b82a41`, `f04b7d3a91e2`, and `a5f9c2d7b143` were applied and the
lab DB reached the final code head `a5f9c2d7b143`. The user confirmed triage then worked. The CORS
message in the browser was secondary: the unhandled 500 response bypassed the normal CORS path.

C15 dispositions based on this evidence are recorded in
[`../../backlog/candidates/C15-modern-agentic-capability-frontier.md`](../../backlog/candidates/C15-modern-agentic-capability-frontier.md).
