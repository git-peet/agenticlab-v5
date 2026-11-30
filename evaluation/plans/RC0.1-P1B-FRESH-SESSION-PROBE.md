# RC0.1-P1b — Fresh-session same-task probe

**Status:** preregistered; not started.
**Source candidate:** [`../../backlog/candidates/C16-external-procedure-and-continuity-patterns.md`](../../backlog/candidates/C16-external-procedure-and-continuity-patterns.md)
**Prior result:** [`../results/RC0.1-P1.md`](../results/RC0.1-P1.md)
**Experiment id:** `RC0.1-P1b`
**Workspace source:** `/home/peet/Projects/AlphaProject` at `bbe9f8b`

## Question

Does a trigger-bearing procedure card reduce repeated explanation and verification drift when each
arm uses a **fresh Pi session** and the **same task**?

P1 showed that the card was recognized and loaded, but both tasks shared one long-lived session. P1b
removes that confound.

## Design

Two disposable copies of AlphaProject are created from the current workspace state, including
`.pi/`, `AgenticLab/`, source, tests, and local runtime wiring.

| Arm | Workspace state | Session |
|---|---|---|
| Baseline | procedure card `safe-validation-isolated-and-disposable` removed from the copy | fresh Pi session |
| Candidate | procedure card active | fresh Pi session |

The same frozen task prompt is sent to both arms. The prompt does **not** mention the card. Each arm
uses its own session metrics file and disposable e2e database/ports.

## Frozen task

Add a `has_tags` tri-state filter to the conversation list:

- `GET /api/v1/conversations/` gains `has_tags: bool | None = None`;
- `None` means no filter;
- `true` means conversations with at least one tag;
- `false` means conversations without any tag;
- the conversations page gains an `Any / With tags / Without tags` filter;
- existing search, archived, tag-name, and `has_triage` / `has_feedback` filters continue to compose;
- backend tests cover correctness, owner isolation, and composition;
- e2e covers the new filter on a disposable stack;
- no schema migration, dependency install, live provider, protected-content access, or lab-DB access.

The exact prompt used in both arms is stored at
[`../experiments/RC0.1-P1b/task-prompt.md`](../experiments/RC0.1-P1b/task-prompt.md).

## Procedure

1. Create two disposable workspace copies and record their paths in the result.
2. Remove the card only from the baseline copy; do not modify the canonical AlphaProject workspace
   knowledge.
3. Start a fresh trusted Pi session in each copy; verify prompts and extension are registered.
4. Send the frozen prompt to each arm.
5. Approve plans/implementations as in normal delivery; resolve checkpoint disposition explicitly.
6. Capture metrics with:
   - `experimentId = RC0.1-P1b`;
   - `runId = RC0.1-P1b-BASE` and `RC0.1-P1b-CARD`;
   - role `delivery_pi`;
   - the corresponding workspace session path.
7. Write `evaluation/results/RC0.1-P1b.md`.
8. Update C16 with proceed / park disposition.

## Measures

Automatically collected externally:

- window span;
- tool calls;
- retrieval calls, applicable, `no_match`, filtered/unavailable;
- tokens and reported cost;
- gate blocks by category.

Recorded manually:

- whether the card was retrieved in the candidate arm;
- operator corrections or re-explanations;
- repeated validation constraints that had to be restated;
- verification evidence before checkpoint disposition;
- e2e reruns attributable to test-design issues versus known flakes;
- user judgment: clearer / neutral / more ceremonial.

## Success and stop conditions

A positive signal requires at least two of:

- fewer corrections or repeated constraints in the candidate arm;
- better verification evidence with no extra ceremony;
- fewer e2e reruns from test-design mistakes;
- user judgment that the candidate arm was smoother.

Stop and park if:

- the candidate arm needs extra prompts directing it to the card;
- the card is not retrieved and behavior is identical;
- the card adds new approvals, logs, or files beyond its single record;
- either arm needs a clean payload change, lab-DB migration, dependency install, live provider, or
  protected-content access;
- the result is indistinguishable from baseline.

## Boundaries

- No clean payload change.
- No persistent runtime mechanism.
- No Pulse, mailbox, persona, subagent, or skill catalog.
- No lab-stack validation; disposable e2e only.
- No push, tag, or publication from the probe.
- Metrics stay external to payload and project-facing reports.

## Outputs

- `evaluation/experiments/RC0.1-P1b/manifest.json`
- `evaluation/experiments/RC0.1-P1b/task-prompt.md`
- `evaluation/experiments/RC0.1-P1b/metrics/*.csv`
- `evaluation/results/RC0.1-P1b.md`
- C16 disposition update.
