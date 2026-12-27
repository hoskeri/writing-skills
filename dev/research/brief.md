# Research Brief: Evidence Audit of the Writing Skill

## Handoff context

We are building an agent skill that improves AI-written documents. A first
version is drafted. This brief commissions an **evidence audit** of its concrete
claims: which are supported, which are contested, and which are style folklore
presented confidently.

The skill's positive frame is that writing is reader-attention management. Its
claims are in:

- `skills/writing/references/principles.md` — six principles with worked
  examples and "boundary" notes.
- `skills/writing/references/diagnostics.md` — a symptom catalog mapped to the
  principles.
- `skills/writing/references/genres.md` — Diátaxis and meta-structure.
- `skills/author-interview/SKILL.md` — the reader-model interview.

Read those files first. The job is to attack them, not to summarize the field.

## What we need

For each claim below, return a verdict with a citation: **supported**,
**partly supported**, **contested**, or **folk wisdom**. Where the skill's rule
is wrong or over-broad, propose the corrected rule. Prefer primary sources and
meta-analyses; use practitioner sources only where they are the standard.

## Cluster 1 — Sentence-level clarity (highest priority)

These rules are the most load-bearing and the most likely to be folklore.

- The **known-new contract / given-new information structure** (principle 2):
  how strong is the empirical basis? Is "start from the known, end on the new"
  a real processing effect or a stylistic prescription inferred from it?
- **Topic-comment, end-focus, end-weight**: which are demonstrated, which are
  prescriptive grammar?
- **Cognitive load theory** as applied to *reading prose* (working memory,
  split attention, unresolved references): is the application to sentence
  construction legitimate, or borrowed from multimedia-learning research where
  it may not transfer?
- **Nominalizations and passive voice** (diagnostics): is there evidence they
  impair comprehension, or is this Orwell/Strunk folklore? Under what
  conditions does passive voice *help* readability?

## Cluster 2 — Economy and concision

The skill says economy is judged against the reader, not by length, but it still
asserts some cuts help. Test this.

- Does **shortening text** reliably improve comprehension and task performance?
  Any evidence that over-compression harms (removed connectives, compressed
  causal chains, reduced redundancy that aids memory)?
- **Plain-language research / readability formulas**: demonstrated effects on
  comprehension, and the known limits of readability scores.
- Is there evidence for the skill's "detail that changes understanding or
  action" test, or an established framework for detail selection?

## Cluster 3 — Calibration and hedging

- Evidence on **hedging and epistemic modality**: when does hedging increase
  reader trust, and when does it reduce it? The skill asserts both false
  certainty and vague hedging are failures; is that empirically supported?
- **False precision** and **overclaiming**: any studies of how readers calibrate
  trust from verb strength and numeric precision?

## Cluster 4 — Structure and genre

- **Diátaxis**: is there any evaluation or critique of it? What competing genre
  frameworks exist (e.g. Information Mapping, topic-based authoring, docs-as-
  code conventions)? Note that the skill's genre table is asserted without
  citation.
- **Document structure, headings, and skimming**: how do readers actually
  navigate reference material? Evidence for/against uniform section shapes,
  heading predictiveness, and the "one idea per slide/doc-unit" claim.
- **Meta-structure** (prerequisites, reading order, overlap): is there research
  grounding for the sibling-document relations the skill asserts?

## Cluster 5 — AI-specific writing behavior (currency-sensitive)

My priors here may be stale; prioritize recent work.

- Empirical studies of **LLM writing style** and failure modes: is there
  evidence for listification, register mismatch, emphasis inflation, "context
  leakage," or hallucinated structure? The skill asserts these from
  observation; are they documented?
- Current best practice for **evaluating generated text**: LLM-as-judge
  (G-Eval and successors), rubric design, and known judge biases. What would a
  credible eval harness for this skill look like?
- Any evidence that **explicit audience modeling** improves generation quality
  (relevant to the author-interview skill).

## Cluster 6 — Cite the stable core

These are stable; do not research deeply, just supply the canonical citation
and any important caveat so the skill can cite them honestly:

- Grice's maxims
- Halliday / given-new information structure
- Flower & Hayes' cognitive process model of writing, and expert-vs-novice
  revision
- Pinker's curse of knowledge / *The Sense of Style*
- Sweller's cognitive load theory
- The strongest style models for clear technical prose (Orwell, Zinsser, E.B.
  White, McPhee, Le Guin), marking which prescriptions are evidence-backed

## Deliverable

A single markdown memo, roughly 2000–3500 words:

1. **Claim-by-claim audit** — a table or list: claim (quoted or paraphrased from
   the skill file), verdict, evidence, corrected rule if any.
2. **Corrections** — the specific edits the skill should make, by file.
3. **Counter-evidence** — anything that undermines the core reader-attention
   frame.
4. **Citations** — with links and one-line relevance notes.

## Constraints

- Attack the claims. Confirmation is not useful output.
- Distinguish empirical evidence from practitioner convention from opinion.
- Where evidence is thin, say so; do not manufacture consensus. "No good
  evidence" is a valid verdict and an important one.
- Mark anything your sources cannot support as **folk wisdom** explicitly.
- Do not pad. Length is not a measure of thoroughness here.
