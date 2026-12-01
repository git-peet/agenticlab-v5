# PORT INVENTORY — what exists outside the clean payload

**Status:** current. **Verified against clean payload `c8c00c0`** on 2026-12-01.
**Owner:** this repository. One ledger; do not create a second.

## What this is

A tracked record of concepts that have been **prototyped, demonstrated, or framed outside the clean
payload**, together with a classification of whether and how each could ever reach it.

The clean payload at `/home/peet/Projects/C03-clean-payload` is the authoritative runtime. Work happens in
delivery workspaces (`AlphaProject`), in evaluation probes (`evaluation/`), or in external tooling
(`AgenticLab-tools`). Those places accumulate ideas faster than the payload does — by design, since the
payload must stay generic. This file is the delta, and the decision record for it.

## What this is not

- Not a roadmap. `Port? No` is the default state, not a backlog of pending work.
- Not a diff. A payload/prototype diff would be noise; this records *concepts* and their port decision.
- Not authority. A row here never authorizes a payload change.

## Classification

| Class | Meaning |
|---|---|
| `payload-code` | Adapter, gate, or runtime logic under `adapters/` |
| `payload-contract` | Guidance text in `brain/` — knowledge contract, operating contract |
| `payload-prompt` | A file under `prompts/` |
| `init-flow` | Initialization procedure, templates, or `README` setup guidance |
| `project-local` | Belongs to a consuming workspace; **never ports** |
| `dev-only` | Tooling or evaluation outside the payload; **never ports** |
| `not-portable` | Experiment-specific or host-specific; retained as record only |

## Rules

1. **`Port? No` is the default.** A row earns `Yes` only through a bounded port: apply to a disposable
   payload copy, validate there, review the diff, then request approval for the real payload.
2. **Re-verify on payload change.** The header names the payload revision. A new payload revision
   invalidates every "in payload" check until re-run.
3. **Never port by memory.** If a row's evidence link is gone, the row is stale and the port stops.
4. **Project-local content never ports.** Procedure card *content* is project knowledge; procedure
   *anatomy* is contract guidance. Do not confuse the two.

## Inventory

| Item | Lives now | Class | Evidence | In payload? | Port? | Condition to change |
|---|---|---|---|---|---|---|
| Record categories incl. `procedure` | payload | `payload-contract` | `brain/knowledge-contract.md:15`; adapter enum in `knowledge-capture-core.mjs:22` | **yes** | n/a | — |
| Worked example required for procedures/conventions | payload | `payload-contract` | `brain/knowledge-contract.md:33` | **yes** | n/a | — |
| Policy read triggers (`knowledgeReadTriggers`) | payload, default empty | `payload-code` | `adapters/pi/knowledge-write-policy.mjs:331`; gate at `knowledge-write-gate.mjs:64` | **yes** | n/a | — |
| Record-level trigger convention (`Load when` / `Do not load when`) | AlphaProject record | `payload-contract` | RC0.1-P1b; RC0.1-P2 | **no** | **No** | a second task family reproduces the P1b gain; P2 re-run on a corpus that has triggers |
| Procedure-card anatomy (trigger, process, red flags, verification) | AlphaProject record | `payload-contract` | same as above; payload already requires the worked example | **partial** | **No** | same as above |
| Contract-change surface check (C18) | concept only | `payload-contract` or `payload-prompt` | none — fires only on real contract-breaking work | **no** | **No** | the check must first surface a consumer the test suite missed, on real work |
| Structural graph tooling (C17) | `~/.local/bin/graphify` + `AgenticLab-tools` | `dev-only` | RC0.1-P3/P4/P5 | **no** | **No, never** | — |
| Frontend bridge, `openapi` → client → callers (P6) | idea only | `dev-only` | chain verified derivable; not built | **no** | **No, never** | — |
| `safe-validation-isolated-and-disposable` card content | AlphaProject record | `project-local` | RC0.1-P1/P1b | **no** | **never** | — |
| RC0.1 probe plans, results, metrics | `evaluation/` | `dev-only` | this repository | **no** | **No, never** | — |

## Interaction worth watching

The payload has a **policy read trigger**: reading or grepping a configured source path blocks (up to two
times, then fails open) until `readKnowledgeRecords` is called for that topic. It is configured per
workspace by path or term, and defaults to empty.

The prototyped **record-level trigger** is a different instrument: the record declares when it applies, and
retrieval surfaces it. One fires by *path touched*, the other describes *applicability*.

They are complementary, but if both are ever published they need a stated precedence, or the same
intuition will be implemented twice with different behaviour.

## Relationship to earlier audits

[`C03-carry-to-clean-payload.md`](C03-carry-to-clean-payload.md) is the exp4-era predecessor: a real,
careful inventory pinned to payload `119705d` and scoped to C03. It is now **historical**. Its
classification vocabulary is adopted here; its item list is superseded. Do not maintain two ledgers.

## Maintenance

Update this file when:

- a prototype is created, promoted, or rejected;
- the payload revision changes (re-verify every "In payload?" cell);
- a port is approved or completed (record the resulting payload commit).

Keep rows terse. The reasoning lives in the candidate record or evaluation result the row links to.
