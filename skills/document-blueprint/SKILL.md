---
name: document-blueprint
description: "Build and maintain a writer-side blueprint for a set of interrelated documents: the reader model, persistent instructions, material that must not appear, and an authority map that keeps the set consistent. Use at the start of writing or editing any document set (a docs tree, a site, a deck, a book), and re-read it before every revision pass."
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

- **Intake → shape.** Run `author-interview`, inventory the set, then draft the
  blueprint with the author (protocol below). It is the output of the writing
  skill's steps 1–2.
- **Draft.** When a sentence is true and relevant but not for the reader, park
  it in *Excluded material* rather than deleting it or leaking it.
- **Critique.** Every flagged sentence gets the **doc-or-blueprint test**: does
  this belong in the output, or in the blueprint? Cross-check the *Authority
  map* during the continuity pass (`writing` step 4).
- **Cold-read.** Check the output against the *Excluded material* list: did
  anything leak? Did a given go missing because it was parked here?
- **Revision, months later.** Read the blueprint first. It is the re-entry
  point that the reader model and the authority map make possible.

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
4. **Record and proceed.** Persist the blueprint, then hand off to the writing
   loop. Re-read it at every later pass.

Do not interrogate. Two or three well-chosen questions usually resolve a
blueprint; the rest is reading.

## Persistence and location

The blueprint is a file, by default `<set-root>/.writing/blueprint.md`, so it
survives sessions and guides future edits. Keep it beside the set it describes,
not in the writing tool.

- It is writer-side: decide with the author whether it is committed or
  ignored. Excluded material and private instructions may not belong in a
  public repository.
- If the author declines a file, keep the blueprint in the working context and
  say so; the failure modes below become more likely.
- For a throwaway artifact, skip the blueprint and name the reader in one line.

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
