# V52-C19 — Controlled language for procedure artifacts

**Status:** `framed, parked` — concept recorded; no probe run.

**Implementation readiness:** **Not ready for payload implementation.** Everything below is workspace-local
and read-only. Nothing is authorized.

**Parent:** [`../README.md`](../README.md) · [`../../V5.2-roadmap.md`](../../V5.2-roadmap.md) ·
related: [C06 procedures](C06-procedures-routines.md),
[C16 external procedure patterns](C16-external-procedure-and-continuity-patterns.md),
[C18 contract-change surface](C18-contract-change-surface-check.md)

## Problem / value hypothesis

Much of what V5 produces is **procedure-shaped**: implementation logs, knowledge records with triggers and
conditions, checkpoint and handoff summaries, PBI acceptance criteria. Ambiguity there is expensive rather than
cosmetic:

- a vague trigger is never selected, so a correct record silently does nothing;
- a compound instruction gets half-followed, and the missing half is invisible in review;
- hedging inside a record hides an unresolved decision behind polite wording.

ASD-STE100 (Simplified Technical English) is a controlled language the aerospace industry uses to make
maintenance procedures hard to misread. Its rules are mechanical: ≤20 words per procedural sentence, one
instruction per sentence, active voice, present tense, command verb first, one meaning per approved word,
vertical lists for three or more conditions.

**Hypothesis worth testing:** a narrow controlled-language style applied to *procedure artifacts* reduces
ambiguity defects, and — the part that matters for V5 — **conformance is checkable without a model**, so it can
live as a gate in the same family as `knowledge-write-gate` and `action-scope-gate`.

The claim to reject up front: that this makes output "clearer and more natural". The source repository says the
opposite about its own scope, and a checklist is not natural prose.

## Sources reviewed

| Source | What it contributes | Limit |
|---|---|---|
| `menonpg/ste-prompt` (MIT) | rule set, approved-word dictionary, `/ste` command, `AGENTS.md` fragment | guidance only — shapes what a model writes, enforces nothing; its own README restricts use to procedures, runbooks, step logs and API how-tos, and warns against nuance, risk discussion and research summaries |
| `ctotheameron/agent-ste` | a **linter**: blocks the write and names each fault; runs in Claude Code, **pi**, standalone | lints prose only; heuristic rules warn rather than block |
| ASD-STE100 | the underlying standard | paid, trademarked specification; neither project reproduces its text, and neither may we |

The second source is the more relevant one for V5. V5 already prefers enforcement to guidance: a rule a script
can fail is worth more than a rule a model is asked to follow.

## Scope — artifact level, not session level

**In scope:** implementation logs, knowledge records (especially trigger and condition text), checkpoint and
handoff summaries, PBI acceptance criteria, runbook-style documentation.

**Out of scope:** risk discussion, research summaries, design rationale, README prose, contradictory-evidence
notes. In those, the hedging **is** the content, and removing it would make a document confidently wrong. This
is the main failure mode of adopting a controlled language carelessly, and the reason the scope is artifact-level
rather than a global output style.

## Probes, cheapest first

| Probe | Cost | Question | Deterministic |
|---|---|---|---|
| **P1 — decidability and compliance** | ~half a day | which rules can a script enforce, and what is the false-block rate on records that are already accepted? | yes, no model calls |
| **P2 — retro-rewrite** | ~1 h | rewriting 10 records and 10 log sections into the style — what ambiguity surfaces *during* the rewrite? | no, proxy |
| **P3 — blind preference** | ~30 min | ranked pairs, origin hidden: is the controlled version clearer? | no, human |
| **P4 — behavioural** | expensive | do two agents, one reading controlled records, take fewer wrong actions? | no; defer until P1–P3 justify it |
| **P5 — trigger interaction** | ~1 h | does controlled phrasing disturb the `Use when` / `Do not use when` convention measured in RC0.2-T1 (top-1 7/8, top-3 8/8)? The deterministic `readKnowledge()` harness already exists | yes |

P2 carries a known bias: the person rewriting already knows what each record meant, so "surfaced defects" are a
proxy for clarity, not a measurement of it. Record it as a proxy, never as a result.

P5 exists because short sentences may either sharpen trigger text or strip the exclusion clause that RC0.2-T1
found carries real matching value. That is an interaction worth measuring before any style rule touches records.

## Success criteria

- **P1:** ≥90% of procedure sentences are mechanically decidable, and false-blocks on accepted records stay under
  5%. A blocking rule needs to be unambiguous; everything heuristic stays advisory.
- **P2:** at least one real ambiguity per five rewritten records. If rewriting finds nothing, the records were
  clear enough and this candidate is decoration.
- **P3:** the controlled version is preferred or equal in ≥70% of pairs.
- **P5:** no regression in trigger top-1 or top-3.

## Decision rule

Adopt only if P1 shows the style is enforceable **and** P2 finds genuine defects. If P2 returns nothing, record
"no-op: existing artifacts already comply in substance" and close the candidate. A style that cannot be checked
and finds no defects is not worth a gate.

## Payload surface it would touch — later, and unauthorized

1. A style lint in the same family as `knowledge-write-gate`: advisory by default, blocking only on two or three
   rules with no legitimate exception (banned words, semicolons in procedure text, sentence length).
2. An `AGENTS.md`-style fragment scoped to procedure output only.
3. A test with adversarial fixtures, in the shape of the v5.2.1 shell-command tests: text that must pass, text
   that must be flagged, text that must not be flagged.

## Non-goals

- No global output style. Judgement text keeps its hedging.
- No claim of conformance to ASD-STE100, and no reproduction of the specification's text. Rules are derived from
  the public description; the MIT dictionary is reusable **with attribution**.
- No "more natural answers" claim. The style is deliberately terse.
- Generated explainer artifacts are a separate claim and are **not** part of this candidate. Position recorded
  here so it is not re-litigated: **diagrams yes** where they replace prose (the order state machine and the
  refund saga are two pictures that beat a page of text); **interactive pages marginal**; **explainer video
  declined** — a rendered video is watched once and then rots while the code moves, and no consumer exists.
- No model calls in any probe.

## Risks and costs

| Risk | Mitigation |
|---|---|
| Over-application makes judgement text sound authoritative while removing uncertainty | artifact-level scope, written in the rule itself |
| Heuristic rules produce false blocks and teach people to bypass the gate | blocking set limited to rules with no legitimate exception |
| Rule-set maintenance becomes a second language to learn | advisory first, and the rule set is versioned like any other artifact |
| Licence drift — mixing the standard's text with derived rules | derived rules only, attribution to both projects, no spec text |

## Stop conditions

Stop if P1 shows the rules are mostly heuristic (false-block rate above 10%), because a gate that argues with
people gets disabled. Stop if P5 shows trigger recall regresses.

## Revisit trigger

Reopen when a handoff or knowledge record is demonstrably misread twice — a second implementer acting on the
wrong file, condition or trigger — or when a future artifact class keeps producing ambiguity that a human review
must resolve.

## Next safe action

Run **P1 only**, workspace-local and read-only: a throwaway script over 20 accepted records reporting, per
record, the decidable violations, which rules were heuristics, and the false-block rate. Do not modify records,
the payload or any gate. Report the P1 numbers and stop for a decision.
