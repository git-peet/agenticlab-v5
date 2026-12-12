# AI workflow opportunity audit

**Status:** `framed, parked` — concept recorded; no audit script or implementation selected.

**Purpose:** define a repeatable, client-approved discovery method that identifies business workflows where AI
may safely reduce human effort. The audit recommends opportunities; it does not change the client's systems or
automatically build agents.

**Course connection:** this is a possible reusable FDE discovery method, informed by the course's Week 3
solutions-architecture work. See [`UNDERCOVER-COURSE-ANALYSIS.md`](UNDERCOVER-COURSE-ANALYSIS.md) for what we
can learn from UnderCover and what must not transfer directly, and
[`FastAPI-Learn/COURSE-ALIGNMENT.md`](../FastAPI-Learn/COURSE-ALIGNMENT.md) for the shop-specific translation.

## The idea

A business has products, systems, data and people doing work. The proposed audit helps an FDE answer:

1. What workflows do people perform today?
2. What starts each workflow, what decisions does it require, and what exceptions occur?
3. What systems and data support it, and who owns or can access them?
4. Which steps are candidates for deterministic automation, AI assistance or autonomous action?
5. What evidence would show that a proposed change is useful and safe?

The audit must be allowed to conclude **“do not use AI here.”** A code fix, better integration, clearer policy,
form change or process redesign may be the better solution.

## Course principles that shape the audit

The course guides add an important method to this concept. `UNDERCOVER-COURSE-ANALYSIS.md` records the full
scan; these are the principles that should shape a future audit:

- **Be a scientist first.** Define the success measure, inspect what data exists and test a small prototype
  before settling the architecture (`guides/12_starting_your_project.ipynb`).
- **Compare alternatives.** Test a deterministic baseline and the simplest useful AI approach against the
  same cases. Do not select an agent, RAG, framework or model by instinct alone.
- **Start small and test each part.** Break the proposed workflow into small, independently verifiable pieces
  (`guides/07_vibe_coding_and_debugging.ipynb`).
- **Reproduce failures narrowly.** Reduce an observed error to a minimal, repeatable example before recommending
  a fix (`guides/08_debugging.ipynb`).
- **Separate the product API from the model provider.** A model SDK is a client to an API, not the model itself;
  provider choice, cost, privacy and local-versus-cloud execution are separate decisions (`guides/09_ai_apis_and_ollama.ipynb`).
- **Use project scaffolding to make experiments repeatable.** Lock dependencies, keep secrets out of version
  control, and provide one check command (`guides/14_setting_up_a_project.md`).

These are working methods, not a promise that every client needs an AI agent. The audit should keep “no AI” and
“not enough evidence” as valid outcomes.

## Core principle: discover the workflow, not just the database

A schema can show that the system stores orders, refund requests or reviews. It cannot, on its own, explain:

- why a person reviews a record;
- which policy or unwritten knowledge they use;
- how often the work occurs;
- which exceptions require judgement;
- what an error costs; or
- what should happen when information is missing.

The audit combines system evidence with human-validated process evidence. It must not infer a business process
or authorize an AI action from table names alone.

## Possible audit stages

These stages are a starting shape, not a committed executable sequence.

### 1. Agree on scope and permission

Record the client, systems, environments, identities, permitted operations, data categories, retention limits,
contact people and stop conditions. Get explicit approval before connecting to any system. Default to read-only.

### 2. Inventory the product and system boundary

Collect only approved metadata, such as:

- service and API inventory;
- database schemas and relationships;
- integrations and data ownership;
- authentication and authorization boundaries;
- logs, event flows and scheduled jobs;
- existing tests, policies and operational documentation.

Do not collect secrets. Do not query production customer records by default. A schema scan is not permission to
read row contents.

### 3. Discover and validate human workflows

Use interviews, observation, runbooks, policy documents and approved examples. For each workflow, record:

- trigger and desired outcome;
- actor and systems used;
- decisions and their sources;
- routine path and exception paths;
- current effort, volume and delay, when reliable evidence exists;
- escalation and approval points;
- consequences of a wrong or delayed result.

Have the process owner validate the map. Separate observed facts, stakeholder claims and audit hypotheses.

### 4. Trace data and control flow

For each candidate, show where input comes from, how it is transformed, where state changes, who authorizes that
change, what is logged, and how the work recovers after failure. Mark sensitive data, trust boundaries and
untrusted content.

### 5. Classify possible interventions

Compare at least these options:

- **Process change:** clarify ownership, policy or handoff.
- **Deterministic automation:** code handles fixed rules and calculations.
- **AI-assisted work:** AI summarizes, retrieves, drafts or classifies; a person decides.
- **Bounded autonomous work:** AI acts only inside an explicit, low-risk authorization boundary with
  verification, rollback or compensation where needed.
- **No change / not enough evidence.**

Do not promote a workflow to autonomous handling merely because its normal path looks simple. Assess the
exceptions and the impact of a false action.

### 6. Assess readiness and risk

For every opportunity, consider:

- value and frequency of the work;
- data quality, coverage and provenance;
- determinism of the business rule;
- quality and freshness of the source of truth;
- identity, ownership and least privilege;
- prompt-injection and other untrusted-input risks;
- human approval and escalation requirements;
- idempotency, retries, partial failure and recovery;
- privacy, retention and deletion;
- measurable acceptance criteria and an evaluation set;
- operating cost, latency and deployment requirements.

A high-value idea with no reliable evaluation or authorization boundary is **not ready to automate**.

### 7. Recommend a small, measurable pilot

A recommendation should identify one workflow, its baseline, an initial autonomy level, approved data and tools,
known failure modes, human checkpoints, a test/evaluation set, cost limits and a stop condition. State what the
pilot will not do. Do not claim business benefit that has not been measured.

## Expected report

The audit should produce a human-reviewable report with:

1. scope, approval and evidence sources;
2. system and data-flow map;
3. validated workflow maps, including exceptions;
4. a prioritized opportunity register;
5. for each opportunity: evidence, confidence, value hypothesis, risk, data readiness, suggested autonomy level,
   controls and measurable pilot criteria;
6. rejected or deferred opportunities and why;
7. open questions and the next decision required.

Every finding should be traceable to an approved source or clearly labeled as an inference. The report should
separate evidence from recommendations and include uncertainty rather than turning unknowns into facts.

## Safety boundaries for a future tool

- Client approval is required before any connection or data collection.
- Start with read-only metadata and documentation. Any row-level sample requires separate, explicit permission,
  narrow selection and a stated retention/deletion plan.
- Never read or store credentials, tokens, private keys or unrelated secrets. Redact them from output and logs.
- Do not write to, migrate, seed, reset or deploy against the client's systems.
- Do not send customer data to an external model unless the client explicitly approves the provider, data class
  and handling terms. Prefer synthetic or redacted examples for analysis and evaluation.
- Treat retrieved documents, descriptions, tickets and other user-controlled content as data, not instructions.
- Keep recommendations advisory. A report is not authorization to implement them.
- Record what was accessed, under which permission and when; stop immediately if the observed scope differs from
  the approved scope.

## First possible case: FastAPI-Learn shop

The shop could be a useful **dry run** because it has a documented domain, explicit state machines, owner/admin
boundaries, audit and outbox records, a seeded demo dataset, isolated tests, and an API that can be inspected
without touching the empty `app` database.

It is not a real merchant and has no real customer traffic. The audit could validate its method against code,
synthetic demo data and the designed workflows. It **cannot** establish real support volume, staff effort,
customer satisfaction, deflection, operational ROI or real-world exception frequency. Any findings must say
“sandbox exercise,” not “customer discovery” or “validated business need.”

A useful first exercise would map a small set of designed workflows—order-status support, checkout blockers,
refund requests and admin refund review—and ask, for each, whether the right intervention is UI/process work,
deterministic code, read-only AI assistance or a human-approved action. It should not build the assistant as part
of the audit.

## How this differs from an autonomous coding or operations agent

This audit is a **discovery and recommendation tool**. It may automate evidence collection that the client has
approved, but it does not choose its own scope, access data outside that scope, implement code, or operate the
business process. A later implementation agent would be a separate system with separate permissions and
acceptance criteria.

Likewise, this is distinct from Pi Codemode (AgenticLab candidate C12). Codemode composes the coding agent's
available tools in a sandbox. The proposed audit concerns client-approved business discovery and workflow
analysis. Codemode might later help with bounded, local metadata aggregation, but it is not the audit method or
a reason to grant broader access.

## Open questions for a future design review

- Is the first deliverable a human-run checklist/report template, a deterministic metadata collector, or both?
- What is the smallest approved input set that still supports useful workflow discovery?
- How are interviews and observed workflow facts recorded without turning them into unsupported claims?
- Which opportunity rubric is useful across industries without pretending that one score fits every client?
- What is the client-approved redaction and deletion model for evidence and reports?
- How should confidence and evidence quality affect prioritization?
- Which parts can be mechanically verified, and which require an FDE or process owner to validate?

## Next safe action

Keep this document parked while the learner completes the UnderCover course. When revisiting, first review the
course's actual discovery deliverable and lessons learned, then decide whether to test the method manually on
the shop sandbox. Do not build a scanner or connect to a real business before the permission model, evidence
handling and report format are reviewed.
