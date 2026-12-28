---
name: writing
description: "Write or rewrite human-facing documents using a reader-attention model: understand the reader first, then draft, critique, compress, and cold-read. Use for READMEs, design docs, guides, explanations, release notes, slide decks, and any prose meant for someone other than the author."
metadata:
  short-description: Reader-first loop for drafting and revising documents
---

# Writing

## When this applies

Use this for any artifact a person will read: technical documentation, design
docs, guides, explanations, release notes, slide decks, proposals, long-form
replies. Skip it for trivial artifacts (a commit subject, a one-line answer) and
purely mechanical transformations (format conversion, extraction).

The failure this skill prevents is fluent, plausible text written to a reader
the model invented. The cure is not better grammar; it is to ground every
choice in a reader model and to revise rather than generate once.

The same failure appears across a **set** of documents: facts restated in two
files drift until they contradict, and no single file can say who wins. So for
a set (a docs tree, a site, a deck, a book), the reader model is joined by a
`document-blueprint`: the writer-side spec for the set, holding the persistent
instructions, the material that must not appear, and the authority map.

## Positive frame

Writing is the management of reader attention. The reader's working memory is
small, consumed by unresolved references, and spent against a task. Good
writing spends that attention on content, not on decoding, reconstruction, or
navigation.

The six principles, in dependency order:

1. **Reader model first.** Name the reader and their state before writing.
2. **Flow from given to new.** Start from what the reader holds; end on what is
   new.
3. **Economy.** Every sentence earns its place by reducing the reader's task.
4. **Predictable structure.** Signal the shape, honor it, and fit the genre.
5. **Calibrated claims.** Match the confidence of the prose to the evidence.
6. **Revise to discover.** The reader sees a revision, never a first draft.

Do not treat these as a checklist to satisfy. They are the lens for every
judgment below. `references/principles.md` explains each with worked examples.

## The loop

Run these in order. Steps 1 and 3–5 are where the value is.

### 1. Intake — reader model and blueprint

Read the `author-interview` skill and run it. You must be able to state, in a
few lines, who the reader is and what they know, came from, and do next. If the
model is thin and you cannot improve it, say so explicitly before continuing —
do not proceed on an invented reader.

Then read `document-blueprint`. Look for `_blueprint.md` at the set root and
load it; build one when it is missing for a set of three or more documents (or
a pair that shares facts). It holds the reader model, the persistent
instructions, the free-form directives and feedback, the excluded material,
and the authority map. One blueprint covers the whole set, with a section per
document. If the author declines a persisted blueprint, say so explicitly.
Inventory the set's overlaps here, because they are the authority-map
candidates. When the author gives a durable rule or correction, append it to
the directives so it survives the session.

Define the genre and the medium too: is this explanation, a how-to, reference,
or a tutorial, and what does the reader's renderer allow — followable links,
rendered tables? See `references/genres.md`.

### 2. Shape — order the information, not the headings

Decide what the reader must know first, and what each part enables next. This
is the given→new order at document scale. Sketch it in a few lines; a heading
outline is not the same thing, because it hides the dependencies between
sections.

Record the shape and the authority map in the blueprint: which document owns
which fact, what each defers to, and what each must not restate. This is where
a set is kept from contradicting itself later.

### 3. Draft — write to the model

Write, and resist editing. The first draft is for discovering what you are
saying. Do not introduce terms before the reader has the ground for them, and
do not include detail because it is true.

### 4. Critique — find the reader cost

Read the draft against the six principles, using `references/diagnostics.md` as
the symptom list. For each problem, name the specific cost to the reader — "the
reader must hold 'handler' across three sentences before it is defined" — not
just "unclear." A problem you cannot describe as reader effort is probably not
a problem. Beware the reverse error too: a high-knowledge reader model makes
jargon and density cheap, but it does not make presupposed contrast, dead
links, or counted lead-ins cheap. Do not let "the reader is an expert"
suppress those.

Two set-level passes belong here:

- **Doc-or-blueprint test.** For each flagged sentence, ask whether it belongs
  in the output or in the blueprint. True-and-relevant-but-not-for-the-reader
  goes to *Excluded material*; a fact owned by another document loses its copy
  and gains a link.
- **Continuity pass.** Read the set as one artifact. Start from the
  status-bearing and authority-bearing sections, not the whole text: grep the
  status markers (`Status`, `implemented`, `not wired`, `pending`, `defaults
  to`, `superseded`) and compare each claim against its owner in the authority
  map. Tag drift, overlap, and scattered status (`diagnostics.md`, *Across a
  set*). Do this before line-level fixes, because it often clears many flags at
  once. Name what you did not read.

### 5. Compress — cut to need

Cut to the length the content requires. Remove anything that does not reduce
reader effort: restatement, throat-clearing, detail that changes neither
understanding nor action. Compression is a separate pass because drafting and
cutting use different judgment.

### 6. Cold-read — read as the reader

Read the result with the reader model and no memory of the draft, and with the
sibling documents the reader would have. Check: does it stand alone? Are there
context leaks from the conversation or the model's own reasoning, and did
anything on the blueprint's *Excluded material* list leak in? Are all given
terms actually given? Are claims if anything *under*-hedged once read cold?

### 7. Format — make structure navigable

Adjust headings, lists, tables, links, and emphasis last, so they serve the
content rather than decorate the draft, and fit the medium the reader is in.
Three rules stand:

- Headings are not numbered unless the number is the content — a procedure's
  step, a clause an *outside* reader cites by number. A heading names what the
  section delivers; an ordinal implies a sequence the content may not have, and
  it is not what a Markdown anchor points at. A set citing its own `§n` is not
  grounds to keep the numbers: the cost of changing them is the owner's call.
- Tables are for genuine multi-dimensional lookup. A table whose cells hold
  prose is usually a nested list, or prose.
- Emphasis marks the rare thing that must survive skimming. If much is
  bolded, nothing is.

## References

- `references/principles.md` — the six principles, each with a worked example.
- `references/diagnostics.md` — symptom catalog mapped to principles, for the
  critique pass, including the *Across a set* symptoms.
- `references/genres.md` — Diátaxis and its limits, non-Diátaxis genres
  (architecture note, decision record, status), meta-structure, and form
  choice.
- Sibling skills: `author-interview` (reader model) and `document-blueprint`
  (the set-level spec).
