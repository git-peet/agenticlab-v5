# V52-C16 — External procedure and continuity patterns for RC0.1

**Status:** `framed, parked` — external review complete; P1/P1b/P2 executed; no implementation selected.

**Implementation readiness:** **Not ready for payload implementation.** A small workspace-overlay
prototype is possible under explicit approval. Nothing here changes the clean payload by default.

**Parent:** [`../README.md`](../README.md) · [`../../V5.2-roadmap.md`](../../V5.2-roadmap.md) ·
related: [C01 operating model](C01-operating-model.md), [C05 continuity](C05-continuity-observability.md),
[C06 procedures](C06-procedures-routines.md), [C07 coordination](C07-specialists-coordination.md),
[C08 adapters](C08-runtime-adapters.md), [C15 frontier](C15-modern-agentic-capability-frontier.md)

## Problem / value hypothesis

V5.2 RC1 has a coherent mechanism foundation but only limited evidence of user-visible value. The
RC sufficiency review found no missing mechanism that should ship now, but it identified two narrow
gaps worth exploring: procedure support and continuity support. Two external projects contain mature
patterns in exactly those areas.

**Hypothesis:** a small RC0.1 workspace overlay can test whether trigger-bearing knowledge, a
single procedure card, and explicit consolidation/continuity rituals reduce repeated explanation or
improve recovery — without importing a full skill catalog, persona system, mailbox runtime, or
always-on telemetry.

## Sources reviewed

Read-only review; no source project was changed.

1. `/home/peet/Projects/Clean Baselines/agent-skills-main/`
   - `README.md`, `docs/skill-anatomy.md`, `docs/comparison.md`;
   - `evals/README.md`, `evals/cases/using-agent-skills.json`, `scripts/run-evals.js`;
   - `scripts/lib/skill-lint.js`;
   - `skills/using-agent-skills/SKILL.md`, `skills/doubt-driven-development/SKILL.md`.
   - MIT-licensed. This review extracts patterns, not text wholesale.
2. `/home/peet/Projects/Clean Baselines/identity-agent-skill-main/`
   - `README.md`, `SKILL.md`;
   - `references/genesis.md`, `pulse-ritual.md`, `dream-ritual.md`, `mailbox.md`, `philosophy.md`,
     `migrate-log.md`;
   - coordinator role/task/pulse/genesis/delegation references.
3. V5 evidence: `evaluation/results/ALPHA-PBI2.md`, P3-1 in `AlphaProject/PBIs3.md`,
   `evaluation/results/RC-SUFFICIENCY-REVIEW-001.md`.
4. V4 backlog cross-check: `evaluation/results/RC-SUFFICIENCY-REVIEW-001.md`.

The agent-skills project is a polished 25-skill lifecycle catalog with router, validation, and evals.
The identity project is a file-based continuity architecture with named agent identities, Pulse and
Dream rituals, mailboxes, and optional coordinator roles. Both are richer than V5 needs, but both
contain compact ideas that may fit V5’s minimal boundary.

## Actionable concept map

| ID | Concept | Source | V5 fit | Disposition |
|---|---|---|---|---|
| A1 | Trigger-bearing descriptions: every procedure states `Use when ...` explicitly | agent-skills frontmatter | Add a precise trigger/load-when line to knowledge records or index entries; complements INDEX/MOC rather than replacing it | **RC0.1 prototype candidate** |


**RC0.2-T1 (2026-12-01):** an isolated retrieval harness measured the convention with no model calls. Adding `Use when` / `Do not use when` to 8 of 24 records improved top-1 from 6/8 to 7/8 and top-3 from 6/8 to 8/8, with no false-positive change: one adjacent query moved from rank 5 to rank 1 and another from rank 4 to rank 2. It also exposed a design constraint — the exclusion clause advertises vocabulary, so enumerating sibling domains makes a record compete for queries it explicitly excludes. See [`../../evaluation/results/RC0.2-T1.md`](../../evaluation/results/RC0.2-T1.md).
| A2 | Procedure card anatomy: Overview, When/When not, Process, Rationalizations, Red Flags, Verification | agent-skills `SKILL.md` | Universal format with workspace-local content; one procedure record, not a skill catalog; useful for C06 E1 | **RC0.1 prototype candidate** |
| A3 | Evidence requirements in verification | agent-skills verification sections | Strengthen existing checkpoint validation entries and implementation logs under a strict friction budget | Adopt as authoring guidance; no mechanism |
| A4 | Anti-rationalization and pressure cases | agent-skills rationalization tables and eval pressure prompts | Evaluate whether a procedure holds under “skip tests / no time / I’m authorized” prompts; evaluation-only, not runtime ceremony | Evaluation design only |
| A5 | Progressive disclosure: main card short, references on demand, scripts over inline code | agent-skills `skill-anatomy.md` | Fits V5 thin-context and host-neutral principles | Adopt as authoring guidance |
| A6 | Procedure, not workaround: do not encode model-specific or host-specific mechanics | agent-skills `skill-anatomy.md` | Strong fit with V5 portability and action-scope lessons | Adopt as authoring guidance |
| A7 | Index entries state **what** and **when to load** | identity Dream ritual | Converges with A1; makes INDEX/MOC entries applicability-aware without changing their map role | **RC0.1 prototype candidate** |
| A8 | Memory ethics: addition over destruction, compress not erase, abstraction over specifics, signal over noise | identity `SKILL.md`/philosophy | Knowledge record authoring guidance; compatible with active/correction/supersession lifecycle | Adopt as guidance; no mechanism |
| A9 | Constraint crystallization: record durable refusals discovered through real blocks | identity Pulse/log philosophy | Promote only source-backed durable facts, never telemetry; strict dedup and friction rule | **RC0.1 prototype candidate** |
| A10 | Dream-style consolidation: human-invoked move from active notes to topic files and lean index | identity Dream cycle | Could help if the active corpus grows; automatic routine would add ceremony | Park; reopen only if corpus hygiene becomes a problem |
| A11 | Pulse-style bounded agency cycle: introspect → scan → plan → act → inscribe → reflect, only with explicit permission | identity Pulse cycle | Could become an opt-in maintenance workflow, but no observed need and risk of scope creep | Park for C01/C05; no RC0.1 prototype yet |
| A12 | Coordinator decision boundaries: micro/specialist, macro/coordinator, human/consequential | identity coordinator role | Useful authority language; already largely covered by V5’s authority contract | Keep as design reference; reject as mechanism |
| A13 | Mailbox inbox/outbox and processed folders | identity mailbox pattern | Host/runtime-specific handoff interface; Orca already has stronger primitives | Park under C07/C08; not V5 core |
| A14 | Identity genesis: SOUL/personality, name, custom Pulse steps | identity genesis | V5 intentionally has no persona/identity layer | Reject for V5 |
| A15 | Three-tier eval: structural, trigger/routing, behavioral | agent-skills `evals/README.md` | V5 has structural acceptance and external evaluation; deterministic trigger/collision checks are the missing middle tier | **External tooling prototype candidate** |

## Alignment clarifications — 2026-11-30

- **A1/A7 and INDEX/MOC:** trigger metadata does not replace a future INDEX/MOC implementation.
  INDEX/MOC maps existence and location; trigger metadata supports the decision to load. A future
  semantic retriever can consume the same trigger text.
- **A2 portability:** the procedure-card format is universal; the content is workspace-local. A
  different project should create cards only for its own repeated workflows. No card is justified
  merely because AlphaProject had one.
- **Friction budget for A3/A4/A9:** verification evidence, rationalization checks, and constraint
  promotion must reuse existing checkpoints/records, add no automatic loading or separate log, and
  stop if they increase ceremony without reducing corrections or re-explanation.
- **Progressive disclosure / procedure-not-workaround:** the main card stays short and links to
  details only when needed. Guidance describes goals and capabilities, not model-specific commands or
  one host’s tool mechanics. This is authoring discipline, not a runtime mechanism.

## Convergent signal

The strongest convergence between the two projects is **trigger discipline**:

- agent-skills: descriptions must say what the skill does and when to activate;
- identity Dream: index entries must say what a topic contains and when to load it;
- V5 need: scoped retrieval was applicable in 11/20 Pbis2 calls, with 9 `no_match`; no complete miss,
  but trigger quality remains a plausible low-cost improvement.

This is more actionable than either project’s larger runtime ideas.

## V5-shaped concept

RC0.1 should mean **a workspace overlay and evaluation phase**, not a clean payload revision.

- Keep the published payload at `c8c00c0` unchanged.
- Add only optional, project-local records or external tools.
- No always-on injection, no automatic workflow, no autonomous commit, no persona identity.
- Every prototype must have a stop condition and explicit user approval before activation.
- Human authority and deterministic gates remain unchanged.

## Prototype sequence for RC0.1

### RC0.1-P1 — Trigger and procedure-card probe (C06 E1)

Combine A1, A2, A3, A5, A6, A7, and A8.

- Create one project-local procedure card for a repeatedly observed workflow, such as the isolated
  validation pattern used throughout Pbis2/P3-1.
- Include: trigger, exclusions, short process, red flags, verification evidence, and load-when index
  entry.
- Run matched tasks with and without the card.
- Measure: retrieval applicability, corrections, deviations, ceremony, and user judgment.
- Stop if the card adds ceremony or does not reduce repeated explanation.

### RC0.1-P2 — External trigger/collision check (C15/C03 support)

Combine A1, A7, and A15.

- Add an external tool check (not payload code) for knowledge record trigger lines and pairwise
  trigger similarity.
- Run against AlphaProject’s active record corpus.
- Compare with observed retrieval outcomes from ALPHA-PBI2/3.
- Stop if trigger vocabulary has no relation to retrieval applicability or if the check produces
  mostly false alarms.

### RC0.1-P3 — Constraint crystallization probe (C04/C05 support)

Combine A8 and A9.

- Select one or two already-resolved gate-block incidents.
- Promote only the durable, source-backed constraint into normal knowledge, with no metrics or
  internal telemetry in the record.
- Verify that deduplication prevents re-promotion and that the record improves later decisions.
- Stop if the promotion adds noise or risks turning gate telemetry into project content.

### Explicitly not in RC0.1

- Pulse autonomous cycles (A11);
- mailbox/coordinator runtime (A12/A13);
- identity genesis or personas (A14);
- 25-skill starter pack;
- session-start meta-router injection;
- `/build auto`, parallel ship personas, or cross-model escalation;
- any clean payload change.

## Non-goals

- No wholesale copy of either project.
- No external dependency.
- No skill marketplace or universal catalog.
- No multi-agent runtime.
- No always-on telemetry or retention automation.
- No stable release claim.

## Success criteria for any RC0.1 prototype

- user-visible value is named before the prototype;
- no recurring context cost without evidence;
- no new authority over writes, workflows, commits, or approvals;
- all evaluation data stays external to the payload and project-facing reports;
- the prototype can be removed cleanly if the stop condition fires;
- no publication or tag is implied by a successful probe.

## Disposition

Current disposition: **RC0.1 remains an optional overlay phase; P1b is moderately positive, P2 is
inconclusive on collisions, and no payload change is justified**.

- P1 was weak because both tasks shared session continuity.
  [`../../evaluation/results/RC0.1-P1.md`](../../evaluation/results/RC0.1-P1.md)
- P1b used fresh sessions and the same task. The procedure card was found semantically without being
  named; the candidate arm used 20 fewer tool calls and 1.23M fewer tokens, and avoided the baseline
  test-design correction. See [`../../evaluation/results/RC0.1-P1b.md`](../../evaluation/results/RC0.1-P1b.md).
- P2 ran as an external content-free diagnostic. Only 1 of 24 active records had an explicit
  trigger line, so collision analysis was inconclusive. See
  [`../../evaluation/results/RC0.1-P2.md`](../../evaluation/results/RC0.1-P2.md).
- Keep the diagnostic advisory. Do not bulk-rewrite records or change the payload format. Selected
  high-value records may gain optional trigger lines through the normal knowledge lifecycle and
  explicit approval.
- P3 and any payload-format change still require more evidence.
- Everything else remains parked or rejected unless real use changes the evidence.

## Risks and costs

- Procedure cards can become ceremony or stale prose.
- Trigger metadata can be gamed to pass checks without improving routing.
- Identity/Dream/Pulse material is rich but anthropomorphic; copying it could add unnecessary
  narrative overhead.
- Constraint crystallization can leak internal telemetry into project content if not carefully
  bounded.
- A successful overlay prototype should not be treated as proof of general benefit.

## Revisit / stop triggers

Revisit or select a prototype only when:

- the user explicitly selects one RC0.1 prototype;
- a preregistered plan defines baseline, candidate, measures, stop condition, and data boundary;
- the proposal stays within workspace-local records or external tooling;
- no clean payload change is required to run the probe.

Stop and park if:

- the prototype requires a new runtime mechanism;
- it needs automatic workflow, agent identity, mailbox, or cross-model escalation;
- it cannot show lower friction or better recovery in the chosen task.

## Next safe action

P1, P1b, and P2 are complete; RC0.1 prototyping for this candidate is parked. Reopen only when real work
shows repeated procedure re-derivation, repeated trigger collisions, or painful interruption/recovery.
Payload changes, bulk record rewrites, publication, and tag remain unauthorized.
