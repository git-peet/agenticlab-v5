# RC0.1-P2 — External trigger/collision check

**Status:** preregistered; not started.
**Source candidate:** [`../../backlog/candidates/C16-external-procedure-and-continuity-patterns.md`](../../backlog/candidates/C16-external-procedure-and-continuity-patterns.md)
**Prior results:** [`../results/RC0.1-P1b.md`](../results/RC0.1-P1b.md),
[`../results/ALPHA-PBI2.md`](../results/ALPHA-PBI2.md)
**Experiment id:** `RC0.1-P2`

## Question

Do current knowledge-record triggers and index descriptions provide enough applicability signal to
explain observed retrieval outcomes, or do records have missing/vague/overlapping triggers that
would justify a bounded authoring change?

This tests C16 concepts A1, A7, and A15. It does not test or authorize a payload mechanism.

## Inputs

Read-only inputs:

- active records under `/home/peet/Projects/AlphaProject/AgenticLab/knowledge/records/`;
- `INDEX.md` and record frontmatter/title/claim text;
- retrieval outcomes already recorded in:
  - `ALPHA-PBI2` session metrics and run records;
  - `ALPHA-PBI3` P3-1 metrics;
  - `RC0.1-P1` and `RC0.1-P1b` results.

No new live retrieval run is required for the first pass.

## Candidate tool

An external diagnostic script, outside the clean payload. It should be content-free in output and
report only:

- record id;
- trigger/load-when present or absent;
- trigger length and genericness flags;
- pairwise lexical similarity of trigger text;
- which records have very similar triggers;
- aggregate counts.

It must not print record bodies, conversation content, prompts, model output, emails, or secrets.

## Method

1. Parse active record frontmatter and the first `Use when` / `Load when` statement in each record.
2. Normalize trigger text: lowercase, strip punctuation, remove stopwords, light stemming.
3. Flag:
   - missing trigger;
   - very short trigger;
   - very broad trigger terms;
   - pairwise cosine similarity above the preregistered thresholds.
4. Compare flags with known retrieval outcomes:
   - applicable/no-match counts by phase;
   - specific cases where a record was or was not found.
5. Produce a diagnostic report and a qualitative interpretation.

Preregistered thresholds:

- warn at pairwise cosine similarity ≥ 0.50;
- high-similarity flag at ≥ 0.75;
- short-trigger flag below 8 content words;
- broad-trigger flag when only generic terms remain after stopword removal.

Thresholds are advisory, not policy. The result must state false-positive risk.

## Measures

- number of active records scanned;
- trigger present / missing;
- short / broad trigger counts;
- pairwise collision warnings and high-similarity flags;
- observed retrieval no-match and applicable counts from prior phases;
- qualitative relation between flags and observed outcomes.

## Success criteria

The check is useful if at least one of:

- it identifies a specific missing/vague/overlapping trigger that plausibly explains a past no-match;
- it confirms triggers are generally clean and no authoring change is justified;
- it produces a repeatable diagnostic that can be run after future record promotion.

## Stop conditions

Stop and park if:

- output depends on record bodies rather than bounded trigger metadata;
- similarity flags are mostly false positives on manual review;
- the check requires changing the clean payload or runtime gates;
- the tool starts rewriting records automatically;
- it cannot be run without exposed content or protected paths.

## Boundaries

- No clean payload change.
- No runtime policy or automatic routing.
- No record rewrite.
- No live provider, network, dependency install, or database access.
- No push, tag, or publication from the probe.
- Output stays content-free and external to project-facing reports.

## Outputs

- `evaluation/experiments/RC0.1-P2/manifest.json`
- `evaluation/results/RC0.1-P2.md`
- optional diagnostic script under `AgenticLab-tools/` only if execution is separately approved
- C16 disposition update: adopt advisory check, revise record authoring guidance, or park.
