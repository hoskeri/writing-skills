# AI Writing Skill — Design

A skill (or small set of skills) that improves the quality of AI-generated
documents. This is the spec; the raw first-pass notes are preserved in
`notes/brainstorm.md`, and the symptom catalog lives in the skill's
`references/diagnostics.md`, not here.

## The problem with most writing advice

Advice for AI writers is usually a list of prohibitions: don't over-use
emphasis, don't leak context, don't pad. Prohibitions are easy to observe and
easy to state, but a model that only knows what to avoid writes defensively —
flat, hedged, voiceless. Worse, the rules conflict: "be concise" and "define
your terms" cannot both be followed without a way to weigh them.

So the skill needs a positive frame: a small set of goals that generate the
prohibitions as consequences, and that can be used to adjudicate conflicts.

## Positive frame: writing is reader-attention management

A document is a machine for moving a model from the writer's head into the
reader's head. The reader's attention is the scarce resource. All quality
follows from spending that attention on content rather than on decoding,
reconstruction, or navigation.

Three facts about readers constrain everything:

- Working memory is small, and it is consumed by unresolved references.
- Readers arrive with prior knowledge, expectations, and a task.
- Readers skim, jump, and stop early.

The principles:

1. **Reader model first.** Every artifact is written to a specific reader in a
   specific state — what they know, what they came from, what they will do
   next, whether they want to be here. If the reader cannot be named, the
   document cannot be written. This is the grounding principle; the others
   depend on it.

2. **Flow from given to new.** Each sentence and paragraph should begin from
   ground the reader already holds and end on what is new. Terms get defined
   before they are leaned on. This is the known-new contract.

3. **Economy.** Every sentence earns its place by reducing the reader's task.
   Detail is included when it changes understanding or action, not because it
   exists. The test is not "is this true" but "does the reader need this now."

4. **Predictable structure.** Signal the shape early, then honor it. Use the
   conventions of the genre so the reader can navigate and skim. Form follows
   use: learning, doing, looking up, and understanding want different shapes.

5. **Calibrated claims.** Assert at the confidence the evidence supports, and
   keep fact, inference, and speculation distinguishable. False precision and
   vague hedging are the same failure at opposite ends.

6. **Revise to discover.** The first draft is for the writer; the reader only
   ever sees a revision. Length and clarity are found by cutting, not by
   planning harder.

Every symptom in the diagnostics catalog is a violation of one of these. That
mapping is the point: it turns "don't do X" into "you are working against
principle N."

| Symptom | Violated principle |
|---|---|
| Context leakage, author-jargon headings, undefined terms, unearned qualifiers | 1, 2 |
| Unjustified contrast, premature mechanism | 1, 3 |
| Dead links | 2 |
| Excessive detail, false precision, counted lead-ins | 3, 5 |
| Table and emphasis over-use, listification | 3, 4 |
| Symmetry compulsion, throat-clearing | 4, 3 |

## The interview is the core mechanism

Principle 1 is the hardest to apply because a model has no theory of mind. The
fix is not a better prompt to "consider the reader" — it is a structured
interview conducted *before* drafting.

The interview asks the author for the reader model: who reads this, what they
already know, where they are coming from, what they do afterward, what artifact
this is, and what constraints apply. Where the author does not know, the skill
should surface that as a decision rather than invent an answer.

This is general enough to be its own skill, used by the writing skill and any
other skill that produces human-facing output. It should be treated as shared
infrastructure, not a stage inside the writing skill.

## The working loop

1. **Intake.** Run the reader-model interview, then build (or load) the
   set-level blueprint (`document-blueprint`): reader model, persistent
   instructions, excluded material, authority map. Identify genre and purpose.
2. **Shape.** Choose a structure that fits the reader's mode of use. Sketch the
   information order, not just headings.
3. **Draft.** Write to the reader model. Do not edit while drafting.
4. **Critique.** Pass the draft against the six principles, using the symptom
   catalog as diagnostics. Name the specific reader cost of each problem.
5. **Compress.** Cut to the length the content needs. Remove what does not
   reduce reader effort.
6. **Cold-read.** Read as the target reader, with no memory of the draft.
   Check for context leaks, missing givens, and standalone clarity.
7. **Format.** Make structure navigable and consistent; adjust emphasis and
   tables last, so they serve the content rather than decorate it.

Steps 4–6 are the value. A skill that only teaches step 3 is the thing we are
trying to replace. For a set of documents, step 4 also runs the **continuity
pass**: compare each restated fact against its owner in the authority map, to
catch drift, overlap, and scattered status before line-level fixes.

## Genre and meta-structure

Documents are not isolated. A page has siblings, an assumed reading order, and
a role. The skill should ask what the reader already read and what they read
next, and should use an established genre framework rather than inventing one.
Diátaxis (tutorial / how-to / reference / explanation) is the leading candidate
and is covered in the research brief. It does not, however, name the documents
a system's builders write *about* it — architecture notes, decision records,
status/changelog. `genres.md` extends it with those, and with an authority map
that states which document owns which fact.

## Output shape

Progressive disclosure, per the Agent Skills spec: a short `SKILL.md` that
loads only when relevant, with references read on demand. Both skills are
drafted.

```
skills/
  author-interview/
    SKILL.md                       # shared reader-model interview
    references/
      reader-model-template.md     # fillable form + worked example
  document-blueprint/
    SKILL.md                       # set-level writer-side spec
    references/
      blueprint-template.md        # form + worked example + doc-or-blueprint test
  writing/
    SKILL.md                       # the loop, kept short
    references/
      principles.md                # the six, with worked examples + boundaries
      diagnostics.md               # symptom catalog -> principle (+ Across a set)
      genres.md                    # Diátaxis + limits, non-Diátaxis genres, form choice
```

The blueprint is separate from `author-interview` because it is broader: the
reader model is one of its inputs, joined by durable instructions, excluded
material, and the set's authority map.

Possible later additions: a mechanizable linter for symptoms that can be
detected textually, and an `examples/` + `evals/` set of before/after pairs to
measure whether the skill actually helps.

## What is mechanizable

Some symptoms are textual and can be linted: emphasis density, paragraph and
sentence length, hedge-word frequency, transition-word over-use, tables with
prose in cells, trailing-`\` and hard-break artifacts. These are heuristics,
not judgments, and belong in a linter that flags rather than rewrites. The
principles that require a reader model (1, 2, 5) cannot be mechanized.

## Status

`research/brief.md` has been reframed as an evidence **audit** of the concrete
claims in `skills/writing/references/`, rather than a blank-page research
commission — research is more useful attacking a draft than preceding one. The
rules in the skill are therefore provisional until that audit returns.

**v0.1** added the `document-blueprint` skill and a set-level continuity pass
(its synthetic fixture is in `dev/evals/example-set/`): an authority map, four
`Across a set` symptoms (`drifted restatement`, `scattered status`, `no
authority map`, `excluded-material leakage`), and non-Diátaxis genres
(architecture note, decision record, status). The loop in `writing/SKILL.md`
now invokes the blueprint at intake and the continuity pass at critique.

**v0.2** made the *medium* a first-class constraint. The reader model and the
blueprint now record what the reader's device and renderer allow (followable
links, in-page anchors, rendered tables and emphasis), and `genres.md` gains a
*Medium* section that sets the restate-versus-reference trade: a link is a
*deferred given*, an in-page anchor is cheaper than a cross-page link, and in
print or plain text a link is not a route at all. New symptoms:
*deferred-given illusion* and *medium mismatch*.

**v0.3** added a second line-level pass, captured in the synthetic fixture
`dev/evals/example-set/`. New symptoms: *counted lead-in*, *dead link*, and
*premature mechanism*. Widened *unjustified contrast* to cover emphasis and
word choice ("directly", "asymmetric", "X, not Y"), *context leakage* to cover
author-jargon headings ("Framing"), and *undefined terms* to cover unearned
scope labels ("v0", "(settled)"). The durable lesson: a high-knowledge reader
model makes density cheap but not presupposed contrast, so the symptoms are not
suppressed by an expert reader. `writing/SKILL.md` step 4 states that
asymmetry.

**v0.4** made the blueprint file visible and durable, and scoped when it is
required. The default path moved from the hidden `<set-root>/.writing/
blueprint.md` to `<set-root>/_blueprint.md`: the leading underscore keeps it
out of the built set without hiding it from the repository. A blueprint is now
*required* for a set of three or more documents, or a pair that can restate a
shared fact; `writing` and `document-blueprint` both say to look for
`_blueprint.md` before editing and to build it when missing. The blueprint
gained a free-form, author-owned **Directives** block for persistent
instructions, rules, and dated review feedback that are not interview answers,
so durable guidance survives a session instead of living only in the
conversation. The fixture `dev/evals/example-set/_blueprint.md` carries the
block.

**v0.5** added *numbered headings* as a symptom under principle 4, and a rule
that headings are not numbered unless the number is content (a procedure's
steps, a cited clause). The reason is mechanical: in Markdown/GFM the link
anchor is derived from the heading text, so an ordinal is a second identifier
that drifts when sections move and breaks every `§n` that pointed at it — it
buys nothing as a reference target. Recorded in `principles.md`, `genres.md`,
and `writing/SKILL.md` step 7, with a planted instance added to the fixture.

**v0.6** narrowed the *numbered headings* carve-out to *external* citation.
Read plainly, v0.5's "unless the number is content (a procedure's steps, a cited
clause)" licensed keeping a spec's `§n` merely because sibling documents cited
those numbers. The test is not internal reference churn but whether an outside
reader is expected to cite the number — an RFC section, a statute clause, a
runbook step. When only the set's own documents use the numbers, the renumbering
cost is real but it is the owner's decision: surface it rather than let the
writer decide silently. Recorded in `principles.md`, `genres.md`,
`diagnostics.md`, and `writing/SKILL.md` step 7.

## Open decisions

- Whether to build the linter in the first pass or after the principles
  stabilize.
- What the eval set looks like, and what judge we trust.
- Whether the skill targets generation only, or also editing existing text —
  editing is arguably the higher-value use and has produced the observed
  value; this weakly supports building the editing path first.
- Which of the audited prescriptions change once `research/brief.md` returns.

## Next step

Run the evidence audit in `research/brief.md`, then revise the skill's rules
where the evidence disagrees with them.
