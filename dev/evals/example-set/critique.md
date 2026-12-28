# Critique: Sundial docs

`writing` step 4, against `diagnostics.md`. Reader model: the returning
maintainer. Each finding names the reader cost.

## README.md

1. **Status paragraph (lines 3–5)** — *doc-or-blueprint.* The role declaration
   and the "companion notes are normative" rule belong in the blueprint; if a
   cold reader needs it, it should read as prose, not a status label.
2. **`## 0. Framing`** — *context leakage.* "Framing" is the writer's outline
   word, not a description of the content. Rename to what the section
   delivers, e.g. "What Sundial is".
3. **"Three components make up the system:"** — *counted lead-in.* The count
   adds nothing; use a natural lead.
4. **"indexed with `BLAKE3 merkle trees directly`"** — *unjustified contrast*
   plus *premature mechanism.* "Directly" anticipates a wrapper the reader
   never expected, and the concrete data structure arrives before the store's
   frame. State the capability here; give the structure in §3 of
   `ARCHITECTURE.md`.
5. **"asymmetric and intentional"** — *unjustified contrast.* Presupposes the
   reader expected symmetry. State the relation: the device holds the key and
   the relay moves bytes.
6. **`### 0.1 The encryption inversion`** — *unjustified contrast / context
   leakage.* "Inversion" names a comparison to an orientation the reader was
   never given. "The trust boundary" states the content.
7. **"`derived, not stored`"** — *unjustified contrast.* The next sentence
   already says the log is authoritative; drop the denial.
8. **`### 1.1 Non-goals for v1`** — *unearned qualifier.* `v1` is never
   defined and the boundary does not matter to the reader. "Non-goals".
9. **"There are two sync modes:"** — *counted lead-in.* Use a natural lead.
10. **§3 "the sync engine is not wired yet"** — *scattered status.* Asserts
    current state outside the authority; link to `STATUS.md`. It also
    disagrees with it (see continuity pass).

## ARCHITECTURE.md

11. **§4 "The design originally put a search index on the relay…"** —
    *excluded-material leakage.* Rejected-design history is working context;
    keep the decision, drop the narrative and the sibling link.
12. **`[`../../sundial-notes/SEARCH.md`]`** — *dead link.* Resolves only in a
    checkout with a sibling tree; broken on the rendered site.
13. **§5 "still Phase 0"** — *unearned qualifier* and *scattered status.*
    `Phase 0` is undefined, and the claim should link to `STATUS.md`; it also
    contradicts it.
14. **§6 item 1 "Yes — settled"** — *structure/content mismatch.* A resolved
    item in an open-questions list; move it out.

## Both documents

15. **Every numbered heading** (`## 0. Framing` … `## 3. Current state`,
    `## 1. Components` … `## 6. Open questions`) — *numbered headings.* The
    ordinals are outline numbering, not content: no outside reader cites these
    sections by number (they are not RFC clauses, statute sections, or procedure
    steps the reader will reference), they imply a sequence the sections do not
    follow, and Markdown derives the anchor from the heading text, so the number
    is not what a link points at. That the set's own documents cite `§n` is not
    grounds to keep them. Drop the numbers and keep the descriptive names. This
    compounds findings 2, 6, and 8, where the number sits on a heading that is
    already author-outline vocabulary.

## What held up

The `STATUS.md` table is a genuine single-axis lookup, not table abuse.
`SYNC.md` stays at the level of its genre and defers detail correctly.
