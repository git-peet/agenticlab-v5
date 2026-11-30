# V52-C15 — Modern agentic capability frontier

**Status:** `reviewed` — Pbis2 evidence reviewed; no implementation selected.

**Implementation readiness:** **Reviewed and parked.** The Pbis2 evidence refresh produced preliminary dispositions with no capability slice selected. This record prevents “feature parity” from becoming implementation authority.

**Parent:** [`../README.md`](../README.md) · [`../../V5.2-roadmap.md`](../../V5.2-roadmap.md) · related: [C03 context engineering](C03-context-engineering.md), [C06 procedures](C06-procedures-routines.md), [C07 specialists](C07-specialists-coordination.md), [C08 runtime/adapters](C08-runtime-adapters.md), [C10 reuse](C10-bounded-reuse.md), [C12 Codemode](C12-codemode-orchestration.md)

## Problem / value hypothesis

Mainstream agentic engineering systems now offer capabilities V5 does not yet have: packaged skills, richer memory/RAG, external tool protocols such as MCP, subagent coordination, context engineering, and richer runtime capability negotiation.

Some of these may be valuable; some are hype, host-specific, or premature. V5 now has enough evidence to compare them against actual product needs rather than design anxiety or feature parity.

**Hypothesis:** a bounded capability review can identify which modern concepts deserve a V5-native slice, which should remain parked, and which are irrelevant to V5's product boundary. It should not itself implement any of them.

## Comparison frame

| Modern capability | V5-adjacent candidates | Current V5 state | Revisit trigger |
|---|---|---|---|
| Packaged skills / reusable procedures | C06 | No skill library; prompts are opt-in workflows | Repeated real work uses the same procedure and loses time or quality |
| Rich memory / RAG / semantic retrieval | C02, C03, C10, C13 | Local scoped records and lexical adapter; worked examples help transfer conventions | Complete scoped retrieval repeatedly misses a named, relevant record |
| MCP / external tool protocol | C08 | Pi adapter exists; no general capability matrix or external tool framework | Real task needs a stable external tool boundary unavailable through native tools |
| Subagents / specialists / orchestration | C07 | No multi-agent runtime; independent review only conceptual | Independent judgment or parallelism materially improves a real task |
| Context budgets / selectors | C03, C12 | Thin metrics; no selector or automatic policy | Context cost or irrelevant model-visible output becomes a repeated problem |
| Workflow recommendation / routing | C01, C09 | Default work and explicit workflows coexist; no automatic router | Real sessions repeatedly show costly mode confusion |
| Persistent decision reuse / caching | C10 | Parked; no repeated equivalent decision evidence | Repeated equivalent decisions with measurable evaluation cost |
| Runtime capability negotiation | C08 | Generic contracts + thin Pi adapter only | A second host/adapter must be supported |

## V5-shaped concept

This candidate should produce a **capability disposition table**, not a feature roadmap.

For each concept:

1. **User value** — what problem would it solve in real delivery work?
2. **V5 boundary** — does it fit host-neutral contracts and project-local integration?
3. **Evidence** — has real use shown a need?
4. **Cost/risk** — configuration, friction, safety, opacity, maintenance.
5. **Disposition** — promote to bounded candidate, keep parked, or reject.
6. **Revisit trigger** — specific evidence required before implementation.

## Non-goals

- No feature-parity implementation.
- No MCP server/client implementation.
- No vector database or embedding pipeline.
- No automatic subagent team.
- No general skill marketplace.
- No context-budget engine.
- No Jev/API use.
- No clean payload change.
- No change to AlphaProject application PBIs.

## Evidence needed

Useful evidence:

- repeated real tasks where agents rediscover reusable procedures;
- retrieval miss log for named topics;
- external tool needs that native tools cannot satisfy;
- quality benefit from independent review or parallel work;
- measured context waste from irrelevant tool output;
- mode confusion in default work;
- repeated equivalent decisions that could be cached safely.

Not sufficient evidence:

- a competitor has the feature;
- a single awkward session;
- theoretical benefit;
- a successful smoke test of the external capability itself.

## Evaluation / decision needed

Produce a compact review with dispositions:

| Capability | Disposition | Reason |
|---|---|---|
| Skills | promote / parked / reject | ... |
| Memory/RAG | promote / parked / reject | ... |
| MCP/tools | promote / parked / reject | ... |
| Subagents | promote / parked / reject | ... |
| Context policy | promote / parked / reject | ... |
| Routing | promote / parked / reject | ... |

### Pbis2 evidence refresh — 2026-11-29

Pbis2 is complete. The following dispositions are preliminary observations from seven real
delivery tasks, not implementation authority. See
[`../../evaluation/results/ALPHA-PBI2.md`](../../evaluation/results/ALPHA-PBI2.md).

| Capability | Pbis2 disposition | Evidence / reason |
|---|---|---|
| Packaged skills / procedures | parked | Prompts and project-local records handled the work; no repeated procedure rediscovery was observed. |
| Memory / RAG | parked, positive bounded signal | 20 retrieval calls, 11 applicable; useful in five PBIs; no complete scoped miss for a named relevant record; C13 query shaping showed no gain. |
| MCP / external tools | parked | All tasks were completed with native and local tools; no stable external tool boundary was needed. |
| Subagents / orchestration | parked | No evidence that independent judgment or parallelism materially improved delivery; adapter/user gates remained authoritative. |
| Context policy | parked | Token use rose from 11.1M to 37.9M before dropping to 27.8M, but no measured context waste or selector benefit was demonstrated. |
| Routing | parked | No costly mode confusion was observed; `/plan` then `/implement` discipline held across all seven PBIs. |
| Persistent decision reuse / caching | no new candidate | Existing knowledge records performed this role; seven promotions were explicit and deduplication worked. |
| Runtime capability negotiation | parked | Only one host/adapter is in scope; no second-adapter requirement appeared. |

Observed friction was mainly under-specified approved commands, disposable-environment hygiene,
pre-existing e2e failures, and a lab-DB migration backlog. The backlog was resolved after the phase
by an explicitly authorized migration to the final code head. These are workflow and environment
issues, not evidence for new agent capabilities.

### V4 backlog cross-check — 2026-11-29

The V4 improvement backlog was reviewed under the RC-sufficiency lens. No V4 item justifies a
shipped capability change: skills starter packs, routines, episodic recall, Jev decision support,
multi-agent runtimes, meta-harnesses, content redaction, loop caps, harness parity, and greenfield
startup were all speculative, deliberately excluded from V5, or already covered in lighter form.
Continuity and procedure support remain the only plausible value probes, and both require bounded
evaluation before any mechanism work. See
[`../../evaluation/results/RC-SUFFICIENCY-REVIEW-001.md`](../../evaluation/results/RC-SUFFICIENCY-REVIEW-001.md).
Later external reviews of a skill catalog and an identity/continuity skill are preserved in
[C16 external procedure and continuity patterns](C16-external-procedure-and-continuity-patterns.md).

Only capabilities with a concrete V5-native problem and bounded evaluation should become new candidates.

## Risks and costs

- Feature-parity thinking could reopen long-deferred mechanisms without evidence.
- External ecosystems may be host-specific and weaken portability.
- Any new mechanism may reintroduce the friction and complexity V5 was designed to avoid.
- Skills/MCP/subagents can become authority leaks if boundaries are unclear.

## Revisit trigger

This candidate is now framed because V5 has a stable experimental baseline and mainstream capability comparisons are recurring. It should be revisited after the next bounded delivery phase in AlphaProject, using observed evidence.

## Next safe action

No implementation is authorized. Pbis2 observations have been collected and the preliminary disposition table above is now evidence-backed. Revisit only when the original comparison-frame triggers appear in later real work; do not turn a thin positive signal into an implementation slice.
