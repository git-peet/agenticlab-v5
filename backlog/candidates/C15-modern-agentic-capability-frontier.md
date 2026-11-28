# V52-C15 — Modern agentic capability frontier

**Status:** `framed` — capability review candidate; no implementation selected.

**Implementation readiness:** **Not ready for implementation.** This record exists to revisit modern agentic capabilities after V5 has a stable experimental baseline. It prevents “feature parity” from becoming implementation authority.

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

Only capabilities with a concrete V5-native problem and bounded evaluation should become new candidates.

## Risks and costs

- Feature-parity thinking could reopen long-deferred mechanisms without evidence.
- External ecosystems may be host-specific and weaken portability.
- Any new mechanism may reintroduce the friction and complexity V5 was designed to avoid.
- Skills/MCP/subagents can become authority leaks if boundaries are unclear.

## Revisit trigger

This candidate is now framed because V5 has a stable experimental baseline and mainstream capability comparisons are recurring. It should be revisited after the next bounded delivery phase in AlphaProject, using observed evidence.

## Next safe action

No implementation is authorized. The next safe action is to collect observations during AlphaProject PBIs2 work: repeated procedures, retrieval misses, external-tool needs, context waste, and mode confusion. Then produce the disposition table before proposing any implementation slice.
