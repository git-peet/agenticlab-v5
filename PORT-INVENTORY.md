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

**Cost class matters as much as placement.** A line in `AGENTS.md` is paid by every workspace on every
session; a line in `brain/*.md` is paid only when a record is authored or read; a prompt line is paid per
workflow. The trigger convention, for example, is expensive in `AGENTS.md` and nearly free in `brain/`.
Prefer the cheapest surface that still reaches the reader.

## Rules

1. **`Port? No` is the default.** A row earns `Yes` only through a bounded port: apply to a disposable
   payload copy, validate there, review the diff, then request approval for the real payload.
2. **Re-verify on payload change.** The header names the payload revision. A new payload revision
   invalidates every "in payload" check until re-run.
3. **Never port by memory.** If a row's evidence link is gone, the row is stale and the port stops.
4. **Project-local content never ports.** Procedure card *content* is project knowledge; procedure
   *anatomy* is contract guidance. Do not confuse the two.

## Port test

The payload is generic, uninitialized, and project-agnostic. Before any row can earn `Port? Yes`, it must
pass this test:

> **Method may ship; instance may not.**
>
> *Method* is how to decide, verify, or sequence — phrased so any consumer workspace can follow it.
> *Instance* is a project's names, paths, commands, stack, or data. Instances never ship.

Practical form of the question: **could this text sit in a Go monorepo or a Rails app without being
wrong?** If it names a stack, a path, or a command, it is an instance.

Four obligations that follow:

1. **De-project the wording.** Strip project names, file paths, and commands. "Run the project's own
   focused test command" ports; "run `backend/scripts/test-isolated.sh`" does not.
2. **Degrade gracefully.** Generic guidance still assumes *something* exists — tests, a manifest, a
   runner. Phrase it so a repository without that thing can follow it without being misled ("when
   available", "if the project defines one").
3. **Keep host mechanics in `adapters/`.** Contract text in `brain/` and `prompts/` must stay
   host-neutral. Naming an adapter *contract* (`readKnowledgeRecords`) is acceptable; naming a host
   *mechanism* is not. This line already has one known tension and should be watched, not widened.
4. **Pass the mechanical check.** `release/checks/payload-static.mjs` rejects local identifiers and
   absolute home paths in the payload. That is the objective backstop, not the whole test.

Corollary for procedure cards: **content never ports, anatomy may.** The card body is project knowledge;
the template with slots is contract guidance.

## Inventory

| Item | Lives now | Class | Evidence | In payload? | Port? | Condition to change |
|---|---|---|---|---|---|---|
| Record categories incl. `procedure` | payload | `payload-contract` | `brain/knowledge-contract.md:15`; adapter enum in `knowledge-capture-core.mjs:22` | **yes** | n/a | — |
| Worked example required for procedures/conventions | payload | `payload-contract` | `brain/knowledge-contract.md:33` | **yes** | n/a | — |
| Policy read triggers (`knowledgeReadTriggers`) | payload, default empty | `payload-code` | `adapters/pi/knowledge-write-policy.mjs:331`; gate at `knowledge-write-gate.mjs:64` | **yes** | n/a | — |
| Record-level trigger convention (`Use when` / `Do not use when`) | AlphaProject record | `payload-contract` | RC0.2-T1: ranking 6/8 → 7/8 top-1, 6/8 → 8/8 top-3, no false-positive change; exclusion clauses attract queries | **no** | **No** | one more corpus reproduces the gain, and the exclusion-clause rule is written into the guidance |
| Procedure-card anatomy (trigger, process, red flags, verification) | AlphaProject record | `payload-contract` | same as above; payload already requires the worked example | **partial** | **No** | same as above |
| Contract-change surface check (C18) | concept only | `payload-contract` or `payload-prompt` | RC0.2-T3: grep recall 1.000, so the **rename** case needs nothing; residual value is behavioural change only | **no** | **No** | evidence that agents miss *transitive* dependents on a behavioural change |
| Structural graph tooling (C17) | `~/.local/bin/graphify` + `AgenticLab-tools` | `dev-only` | RC0.1-P3/P4/P5 | **no** | **No, never** | — |
| Frontend bridge, `openapi` → client → callers (P6) | idea only | `dev-only` | chain verified derivable; not built | **no** | **No, never** | — |
| `safe-validation-isolated-and-disposable` card content | AlphaProject record | `project-local` | RC0.1-P1/P1b | **no** | **never** | — |
| RC0.1 probe plans, results, metrics | `evaluation/` | `dev-only` | this repository | **no** | **No, never** | — |
| C03-A2 plan preflight module | exp4 only | `payload-code` | deferred at `119705d`; still absent after 14 payload commits | **no** | **No** | needs project-agnostic checks separated from evaluation logic, and a demonstrated need |
| C03-A3 workflow/shell guard | exp4 only | `payload-code` | **superseded** — the C04 action-scope slice now enforces checkpoint-derived exact scope deterministically | **no** | **No** | close as superseded; reopen only on a demonstrated bypass |
| C03-A4 read-only listing during `/plan` | exp4 only | `payload-prompt` | **moot** — its motivation was exp4's guard blocking listings; the payload has no guard and real `/plan` runs list freely | **partial** | **No** | close |
| C03-A6 context-source selector | exp4 only | `payload-code` + prompt | deferred; prompt-only context selection shipped instead | **no** | **No** | only if real work shows inconsistent source selection |
| C03-A11 validation-target discovery | exp4 only | `payload-prompt` | generic guidance only; no hardcoded test paths | **partial** | **No** | only on repeated real friction |
| C03-A13 `c03-smoke-test.mjs` | payload working tree, **gitignored** | `dev-only` | tracked tests: 0; local file still hardcodes `/tmp/c03-test` | **no, not shipped** | **No** | make relocatable if the smoke test is ever reused |
| Pi paths and adapter tool names inside `prompts/` and `brain/` | payload | `payload-prompt` / `payload-contract` | 15 `.pi/`, 5 `settings.json`, 6 adapter tool names | **yes, as debt** | **No** | only when a second host adapter is seriously considered; see the section below |

## Verified as already ported (C03 audit)

Checked against `c8c00c0`; all seven C03 commits are ancestors of the current payload. Listed so these are
never re-ported:

| C03 item | Evidence in payload |
|---|---|
| A8 metric hardening (`bcd80d7`) | `adapters/pi/knowledge-capture-metrics.mjs` — event/source/outcome allowlists, dedupe, `recorded` status |
| A10 filtered-only handoff clause (`4f71221`) | `prompts/delivery/plan.md:27` — complete `filtered`, count 0, `filteredCount` equals list length, reasons must match scope |
| A9 stop-rule naming | resolved by **keeping** `context_stop_rule_triggered`; `context_stop_rule_evaluated` deliberately absent |
| A1, A12, A14 (eval card, card protocol, exp4 data) | correctly absent |
| Init bounding and handoff (`0dd5b7a`, `119705d`) | `prompts/system/initialize-workspace.md` — preview-only turn, no mutation, partial/complete-state handling |
| Prompt-only context selection (`2e5c1b0`) | `prompts/delivery/plan.md:64`, `implement.md:22` — metric recorder plus stop rule, no selector |
| Staging/metrics defaults (`ed6ecea`) | `config/knowledge-capture-policy.template.json` — both `true` |

## Host coupling — known debt in the payload

The payload separates host mechanics into `adapters/`, and its contract text is meant to be host-neutral.
It isn't fully. Measured on `c8c00c0` across `brain/` and `prompts/`:

| Token | Count | Verdict |
|---|---:|---|
| `/plan`, `/implement`, `/premortem`, `/initialize-workspace`, `/refresh-payload` | 35, 30, 11, 2, 3 | **acceptable** — these are the payload's own command contract; an adapter maps its host's surface onto them |
| `.pi/`, `settings.json`, `adapters/pi` | 15, 5, 7 | **debt** — Pi paths inside prompt prose; a second host would read them as wrong |
| `readKnowledgeRecords`, `recordContextSelectionMetric`, `triage/stage/promote/listPending/previewPending…` | 6, 2, and 1 each | **borderline** — names the adapter *contract* rather than a mechanism, so it survives a second host only if that host implements the same tool names |

No file in the payload currently claims host-neutrality, so this is undocumented drift rather than a
contradiction. It is recorded here so it is not rediscovered as a surprise.

**Revisit trigger:** the first time a second host adapter is seriously considered. De-coupling order if
that happens: `.pi/` paths in prompt prose first, adapter tool names second (behind a capability
statement), command names last or never — they are the interface, not the coupling.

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

## Port mechanics

**Staging area:** `/home/peet/Projects/C13-payload-stage` — a clone of the payload repository.

- Its **push URL is set to `DISABLED`**, so a mistaken `git push` fails loudly instead of publishing.
  Do not re-enable it.
- Its fetch URL still points at the real repository, so `git fetch` works.
- Reset it to the baseline before every port:
  `git -C ~/Projects/C13-payload-stage checkout -B stage/<name> origin/main`
- Never port directly against `C03-clean-payload`.

**Procedure**

1. Reset the stage to `origin/main`; confirm `HEAD` matches the payload revision.
2. Apply the change on the stage branch only.
3. Run the release acceptance suite — it enforces static hygiene, genericity (no local identifiers or
   absolute home paths), doc sync, and the external tool suites.
4. Review the diff: intended files only, no project names, paths, or commands.
5. Get explicit approval for the port itself.
6. Push from `C03-clean-payload`, whose remote is intact. Publish the payload commit in the ledger row.

**Known residue:** the rejected C13 query-shape branch `c13-level1` (`3b69eaa`) exists locally in both the
stage and the payload repository. It was never pushed. Leave it; it is the record of a negative result.

## Maintenance

Update this file when:

- a prototype is created, promoted, or rejected;
- the payload revision changes (re-verify every "In payload?" cell);
- a port is approved or completed (record the resulting payload commit).

Keep rows terse. The reasoning lives in the candidate record or evaluation result the row links to.
