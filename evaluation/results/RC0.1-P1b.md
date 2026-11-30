# RC0.1-P1b — Fresh-session same-task probe

- **Date:** 2026-11-30
- **Status:** completed; moderate positive signal.
- **Plan:** [`../plans/RC0.1-P1B-FRESH-SESSION-PROBE.md`](../plans/RC0.1-P1B-FRESH-SESSION-PROBE.md)
- **Experiment:** [`../experiments/RC0.1-P1b/manifest.json`](../experiments/RC0.1-P1b/manifest.json)
- **Payload:** `c8c00c0`, unchanged.

## Design

Two disposable copies of AlphaProject at `bbe9f8b`, each in a fresh Pi session with the same model
and prompts:

| Arm | Setup | Session |
|---|---|---|
| BASE | procedure card removed | fresh |
| CARD | procedure card active | fresh |

The same frozen prompt requested a `has_tags` tri-state conversation-list filter. The prompt did not
mention the procedure card.

## Results

| Measure | BASE | CARD | Delta |
|---|---:|---:|---:|
| Window | 826 s | 825 s | ~flat |
| Tool calls | 118 | 98 | -20 |
| Retrieval calls | 4 | 3 | -1 |
| Applicable retrievals | 4 | 3 | both 100% applicable |
| No-match retrievals | 0 | 0 | flat |
| Tokens | 8.24M | 7.01M | -1.23M |
| Reported cost | $0.0728 | $0.0765 | slightly higher |
| Gate blocks | 6 | 13 | see caveat |
| Backend suite | 322 passed | 324 passed | task added 12 tests in both arms |
| Final e2e | 26/26 | 26/26 | both clean |

Both arms implemented the filter, regenerated the client, updated docs, ran disposable e2e, wrote an
implementation log, and completed checkpoint B disposition.

## Procedure-card use

The CARD arm did **not** receive an explicit instruction to use the card. Its semantic query
“isolated backend test runner and e2e disposable stack validation” returned
`safe-validation-isolated-and-disposable` in two retrieval results.

The BASE arm had no card and could not retrieve it.

## Corrections and friction

- BASE needed an order-dependent superuser assertion correction inside the backend test file, plus
  several transient login page-load timeouts in e2e.
- CARD needed no equivalent test-design correction; its only e2e rerun was the known login flake.
- CARD had more gate blocks, but 9 of 13 were the same action-scope block caused by a checkpoint
  omission: the approved plan named `frontend/tests/conversations.spec.ts` but the generated
  checkpoint omitted it. The harness corrected that one line after explicit approval. This is not a
  procedure-card effect and should not be counted as card friction.
- Both arms hit knowledge-shell and sensitive-path probes that are normal policy behavior.

## Interpretation

Moderate positive signal:

- the procedure card was found semantically without being named in the prompt;
- the candidate arm used 20 fewer tool calls and 1.23M fewer tokens;
- the candidate arm avoided the baseline’s test-design correction;
- task correctness was equal: both passed backend and e2e suites.

Limits:

- this is one task pair;
- both tasks are variants of the same feature family;
- the checkpoint omission distorted the CARD gate-block count;
- cost did not decrease despite lower token use;
- no proof yet that a procedure card helps across unrelated work.

## Disposition

- No payload change.
- Procedure card remains an optional workspace-local record.
- C16 can move from “revise before further prototype” to **“proceed to P2 external tooling check”**.
- P3 and any payload-format change remain unauthorized until more evidence exists.

## Boundaries

- No clean payload revision.
- No application commits to the canonical AlphaProject workspace; both arms ran in disposable copies.
- No lab-DB migration, no live provider, no dependency install, no protected-content access.
- Metrics are external to payload and project-facing reports.
