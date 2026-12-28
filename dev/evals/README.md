# Evals

An eval is a run of the writing skills against a document set, kept as
evidence that the skills catch what they claim and as a regression fixture
when a skill changes.

## What an eval produces

Run the `writing` loop (with `author-interview` and `document-blueprint`) and
keep whichever of these the run warrants:

- **reader model** — the `author-interview` output (step 1).
- **blueprint** — the `document-blueprint` spec for the set (steps 1–2).
- **critique** — the line-level pass against `diagnostics.md` (step 4).
- **continuity findings** — the set-level pass against the authority map
  (step 4).
- **resolution** — what changed once the run was applied, if it was.

## How to use one

- **As evidence.** The artifacts show a real before/after, not just a claim
  that the skill works.
- **As a fixture.** Re-run the skills against the same input docs after a
  skill change and compare findings. A symptom that stops firing, or a new
  false positive, is the signal.

## Neutrality rule

This repo is read by people who have never heard of any project the skills
were tried on. Eval inputs and worked outputs ship as **synthetic examples**:
invent a set, plant the symptoms, and record the run.

Do not commit a real project's documents, names, or internal vocabulary here.
Run the skills against it in its own repo, and carry over only the generic
lesson. A worked example that needs prior knowledge of some external project
is a context leak by the repo's own standard.

The input set is deliberately defective and must not be "fixed" to make the
skill look good; the worked findings are the record of the defects.

## Example

`example-set/` is a small synthetic docs set ("Sundial", a fictional
local-first calendar) with planted symptoms, plus the worked run.

| Path | Shows |
|---|---|
| `example-set/docs/` | the input set (four short documents) |
| `example-set/reader-model.md` | step 1 |
| `example-set/_blueprint.md` | steps 1–2 |
| `example-set/critique.md` | step 4, line level |
| `example-set/continuity-findings.md` | step 4, set level |
| `example-set/README.md` | the answer key: what was planted, what the run found |
