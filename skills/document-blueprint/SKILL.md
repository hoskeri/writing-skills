---
name: document-blueprint
description: "Build and maintain a writer-side blueprint for a set of interrelated documents: the reader model, persistent instructions, material that must not appear, and an authority map that keeps the set consistent. Required for any set of three or more documents. Use at the start of writing or editing a document set (a docs tree, a site, a deck, a book), expect an existing one before editing, and re-read it before every revision pass."
metadata:
  short-description: Writer-side spec for a document set — reader, rules, exclusions, authority
---

# Document Blueprint

## Why this exists

Models leak their working context into documents: rationale, superseded
options, the conversation that produced the request, and facts the reader
already holds. The inverse error — omitting a load-bearing given because the
writer never separated *what I know* from *what the reader needs* — is the same
failure in reverse. Both have one root cause: there is no explicit place for
the writer's working set.

The blueprint is that place. It is the writer-side spec for a **set** of
interrelated documents, and the reader never sees it. It holds four things the
output must not carry directly:

1. **Persistent instructions** — the durable rules for this set (house style,
   must-include, must-avoid, tone) and for each document in it.
2. **Excluded material** — true, relevant information that must *not* appear in
   the output, each entry saying why it is excluded and where it belongs.
3. **The authority map** — which document owns which fact, what each defers to,
   and what each must not restate.
4. **The shape** — the information order, and what each part enables.

It also carries the **reader model** elicited by the `author-interview` skill,
which is an input, not the whole blueprint.

## Why one blueprint per set, not per document

Documents are nodes in a set — a docs tree, a website, a slide deck, a book, a
release-note series. The failures that matter most are set-level: a fact
restated in two files drifts until the two contradict, and no single file's
spec can say who wins. Authority, overlap, and status are properties of the set.
So there is one blueprint per set, with set-wide fields and a section per
document.

## The fields

- **Set identity** — what the set is, its medium and its affordances (are
  links followable? do tables render?), its root path, and the documents in it.
  The medium sets what a reference costs (`writing/references/genres.md`).
- **Reader model(s)** — one per distinct reader if the set serves several
  (via `author-interview`), each mapped to the documents it reads.
- **Persistent instructions** — set-wide and per-document: conventions,
  constraints, must-include/must-avoid, tone, and rules future edits must keep.
- **Directives** — the free-form, author-owned block. Durable instructions,
  rules, and running feedback that are not interview answers live here and
  survive every later pass. Unlike the structured fields, it is appended to in
  place, not rebuilt; date feedback entries so stale ones can be retired.
- **Authority map** — for each fact or decision that appears in more than one
  place, the document that owns it. Also: what each document is authoritative
  for, and what it defers to. This is the anti-drift device.
  - **An unowned fact gets `(unowned)` and an action.** The most common and
    most damaging is an unowned *status* fact: current state asserted in many
    places with no authority, so the assertions drift (finding C1 in
    `dev/evals/example-set/`).
  - **Status has exactly one owner.** Choose the artifact that is most current
    — most-recently edited, or the one that already tracks work — declare it in
    the authority map, and make every other status mention link to it. Do not
    leave status distributed.
- **Excluded material** — per set or per document: the material, why it is
  excluded (working-set leak, economy, calibration, author-private), and where
  it belongs instead. This is where context gets parked instead of leaking.
- **Shape** — per document: the given→new order and what each part enables.
- **Success checks** — per-document cold-read prompts: what must be true when
  the reader is done.

See `references/blueprint-template.md` for a fillable form and a worked
example.

## Lifecycle

The blueprint is built once and read often.

- **Intake → shape.** Look for `_blueprint.md` at the set root and load it. If
  it is absent (or stale) for a set at or above the size threshold, run
  `author-interview`, inventory the set, then draft the blueprint with the
  author (protocol below). It is the output of the writing skill's steps 1–2.
- **Draft.** When a sentence is true and relevant but not for the reader, park
  it in *Excluded material* rather than deleting it or leaking it.
- **Critique.** Every flagged sentence gets the **doc-or-blueprint test**: does
  this belong in the output, or in the blueprint? Cross-check the *Authority
  map* during the continuity pass (`writing` step 4).
- **Cold-read.** Check the output against the *Excluded material* list: did
  anything leak? Did a given go missing because it was parked here?
- **Revision, months later.** Read the blueprint first, including *Directives*
  — the rules and feedback that accumulated since the last pass. It is the
  re-entry point that the reader model and the authority map make possible.

## Protocol — build it with the author

This is a conversation, not a form to fill alone.

1. **Gather evidence first.** Run `author-interview`. Read the entire set — the
   repository, the sibling documents, the conversation. Infer every field you
   can. Never ask for what you could have read.
2. **Inventory the set.** List the documents, what each is for, and where they
   overlap. The overlaps are the authority-map candidates.
3. **Draft the blueprint and reflect it back.** State the reader model, the
   proposed authority map, and the excluded material as a short draft, then ask
   the author to correct it. Correcting a wrong draft is cheaper than answering
   an open question. Name the gaps you cannot fill rather than inventing them.
   Leave the *Directives* block open: it is the author's to fill.
4. **Record and proceed.** Persist the blueprint, then hand off to the writing
   loop. Re-read it at every later pass. When the author gives a durable rule
   or corrects you, write it into *Directives* so it survives the session.

Do not interrogate. Two or three well-chosen questions usually resolve a
blueprint; the rest is reading.

## When a blueprint is required

Size decides. Write and keep one file when the set has **three or more
documents**, or when two or more documents can state the same fact (which is
the anti-drift case even for a pair). This is most docs trees, sites, decks,
and books.

- **Expect one.** Before editing a set at or above the threshold, look for
  `_blueprint.md` at the set root. If it is missing, build it before editing —
  a set large enough to drift has already decided it needs the authority map.
- **Skip it** only for a single standalone document, or a throwaway artifact;
  name the reader in one line instead.

The threshold is about set-level risk, not document count for its own sake. A
single long report is still one document; two short notes that share a status
fact still need an owner.

## Persistence and location

The blueprint is a file, by default `<set-root>/_blueprint.md`, so it survives
sessions and guides future edits. Keep it beside the set it describes, not in
the writing tool. The file is visible in the repository but the leading
underscore marks it as writer-side, so it is never mistaken for a document in
the set and build tools can exclude it.

- **Directives are free-form and author-owned.** The interview fills the
  structured fields; the *Directives* block is where persistent instructions,
  rules, and running feedback accumulate over time. Leave room for it and
  append to it in place.
- It is writer-side: decide with the author whether it is committed or
  ignored. Excluded material and private instructions may not belong in a
  public repository.
- If the author declines a file, keep the blueprint in the working context and
  say so; the failure modes below become more likely.

## Failure modes

- **Blueprint theater.** Fields no one reads or updates. If a field will not
  change the text, drop it.
- **Dumping ground.** Every stray fact saved, nothing decided. The blueprint
  records decisions and exclusions, not notes.
- **Output confusion.** Material from the blueprint appears in the document (or
  vice versa). The blueprint is never shipped.
- **Stale blueprint.** The document changed and the blueprint did not, so it now
  misleads the next revision. Update it in the same pass that changes the
  document.
