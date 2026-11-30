# RC-SUFFICIENCY-REVIEW-001 — Plan

**Status:** completed by this entry; no implementation authorized.
**Purpose:** decide whether any V5 backlog candidate or V4 improvement should change the V5.2 RC
scope before stable release consideration.

## Question

The current RC has a coherent mechanism foundation and seven Pbis2 tasks plus P3-1 delivered without
task-breaking gate friction. It has not demonstrated causal delivery value. Does the candidate
portfolio contain something that should ship in RC because the current surface is insufficient, or
should all such ideas remain parked until prolonged use or a bounded evaluation?

## Sources

- V5 candidates `C01`–`C15`, especially `C05`, `C06`, `C09`, `C14`, and `C15`.
- Pbis2 result: [`../results/ALPHA-PBI2.md`](../results/ALPHA-PBI2.md)
- P3-1 result: [`../experiments/ALPHA-PBI3/metrics/`](../experiments/ALPHA-PBI3/metrics/) and
  `AlphaProject/PBIs3.md`.
- V4 improvement backlog: `/home/peet/Projects/AgenticLab-V4/knowledge/improvements/`, including
  both `backlog/` and `[done]/` items.

## Review lens

For each candidate:

1. **User-visible value** — what would change for a daily engineer?
2. **Evidence** — was the gap observed in Pbis2/P3-1, earlier V5 experiments, or only reasoned?
3. **Token/attention cost** — would this add recurring context or approval cost?
4. **Authority risk** — could it blur stored content with policy or human approval?
5. **Test path** — can it be evaluated in one bounded probe with clear stop criteria?
6. **Disposition** — ship in RC, bounded evaluation only, defer/park, or reject.

V4's three-question filing test is reused as a minimum bar: value, token efficiency, and explicit
user disclosure of speculative tradeoffs. Reasoning alone is not enough for a repeat-injection
mechanism.

## Boundaries

- No clean payload change.
- No new mechanism implementation.
- No claim of causal benefit.
- No publication or tag.
- Candidate records may be updated only to record review outcomes.

## Output

- [`../results/RC-SUFFICIENCY-REVIEW-001.md`](../results/RC-SUFFICIENCY-REVIEW-001.md)
- updates to relevant V5 candidate records if needed.
