# Genres, Meta-Structure, and Form

Structure is not decoration. It is how the reader predicts what comes next and
decides whether to trust the section. The genre should follow the reader's
*mode of use*, not the author's convenience and not a generic outline.

## Choose the genre from the reader's job

Diátaxis splits documentation by what the reader is doing. It is a framework
by Daniele Procida; the name is Greek — *dia-* "across" and *taxis*
"arrangement/order" — and means roughly "the arrangement of material." The
claim is that the four needs below are *opposed*, so they should be separated
rather than blended into one document. The four modes and what they demand:

| Genre | Reader is… | Shape | Does not belong |
|---|---|---|---|
| Tutorial | learning by doing, is a beginner | ordered steps, one path, guaranteed success | alternatives, exhaustive options |
| How-to | doing a real task, already competent | a goal and the shortest route to it | teaching, philosophy |
| Reference | looking something up, mid-task | complete, consistent, scannable, uniform | narrative, opinions |
| Explanation | understanding, often after the fact | discussion, trade-offs, connections | step lists, unstated-relative-to-what |

The modes are distinguished by **what the reader already has** and **what they
do next** — the reader model again. Mixing modes is the most common structural
failure: a tutorial that detours into explanation loses the beginner;
reference that turns narrative forces the mid-task reader to read.

When a document must serve more than one mode, separate them visually and
signal the switch. "If you want the reasoning, see {link}; here are the steps."

## Beyond Diátaxis: documents a system's builders write

Diátaxis describes how to use and understand a system. It does not name the
documents the system's builders write *about* it, and those are where design
docs live. Three recurring genres fall outside its four modes; mixing them
with the four is the same structural failure.

| Genre | Reader is… | Shape | Does not belong |
|---|---|---|---|
| Decision record (ADR) | the team, later | one decision: context, alternatives, choice, consequence | step lists, reference tables |
| Architecture note | someone re-orienting | the cross-cutting why — trust model, boundaries, the decisions that shape everything | exhaustive subsystem detail (link out) |
| Status / changelog | anyone asking "what exists now?" | one current state, scannable | rationale, history, duplicated per subsystem |

Two rules follow. A **decision record is append-only**: when a decision
changes, supersede it with a new record rather than rewriting history, so the
old reasoning stays auditable. A **status artifact is single-source**: exactly
one place asserts current state; everything else links to it. Scattering
status across a set is how the set starts lying (*scattered status*,
`diagnostics.md`).

An architecture note is mostly *explanation*; it should defer subsystem detail
to the documents that own it rather than restate it. Which document owns what
is the authority map (below).

## Pick the form from the content

- **Prose** carries reasoning, sequence, causation, and qualification. If the
  relation between items is "because," "then," or "unless," it is prose.
- **Lists** carry parallel items with no relation beyond membership. If the
  items need connective tissue, a list deleted it.
- **Tables** carry lookup across two or more dimensions. If the reader reads
  cells as sentences, it should be a list or prose.
- **Headings** carry the document's actual shape. Name sections by what they
  deliver, not by generic slots ("Overview," "Details," "Conclusion"). A
  heading that could sit in any document is not doing work, and neither is one
  drawn from the writer's outline ("Framing," "settled"): the heading should
  describe the content to the reader, not the author's process. Do not number
  headings unless the number is the citation — an *outside* reader cites it by
  number (an RFC section, a statute clause, a procedure's step): in Markdown the
  anchor comes from the heading text, so an ordinal is a second identifier that
  drifts when sections move (*Numbered headings*, `diagnostics.md`). A document
  set citing its own `§n` is not grounds to keep the numbers; surface that
  choice to the owner.

## Medium: what the reader's device and renderer allow

The medium decides what a *reference* costs, and so how much has to be restated
in place. It is a first-class constraint from the reader model, not a
formatting afterthought.

| Medium | Links | Tables / emphasis | Restate vs. reference |
|---|---|---|---|
| Web page / docs site | followable, anchored | render | prefer a link; keep prerequisites inline |
| Mobile web | followable, but back loses the place | render, reflow | in-page anchors are cheap; external links cost more |
| Print / PDF | not followable | fixed, page-broken | restate or cite by section; a URL is provenance, not a route |
| Plain text / terminal / email | literal URLs | not rendered | restate or footnote; avoid tables |
| Slides | not followed live | not rendered | one idea per slide; never rely on a link |

These rules follow:

- **A link is a deferred given.** It counts only if the reader *can* and
  *will* follow it. On the web, link for optional depth; for a prerequisite,
  give the one clause inline and link the detail. In print or plain text there
  is no link to follow — restate, or cite a section the reader can turn to.
- **A link must resolve in the reader's medium.** A path that works only in the
  author's checkout (`../../sibling-repo/file.md`) is a dead link on the
  rendered site. Check the target from the reader's side: an absolute URL for
  another repository, a published page for a site. If no route exists, give the
  path as provenance rather than presenting it as a link.
- **Link for depth, restate for the critical path.** If understanding the
  current sentence requires the linked page, the reader has left this document
  to read it. That is a forward reference by proxy.
- **An in-page anchor is cheaper than a cross-page link.** An anchor keeps the
  reader's place, so it can carry a prerequisite; another page cannot. Spend
  anchors freely, use external links for depth, and never make one mandatory.

## Meta-structure: documents have siblings

A document is a node in a set, not a standalone object. Before writing, settle
four relations:

1. **Prerequisites** — what the reader must already have read. State it, or
   link to it. Do not re-teach it, and do not assume it silently.
2. **Assumed reading order** — where this sits in a sequence, if anywhere. A
   reference page has no order and must stand alone; a step in a tutorial may
   assume the previous step.
3. **Next destinations** — where the reader goes after this. End by enabling
   it, and link to it.
4. **Overlap** — what this shares with siblings. Duplication across docs drifts
   and then contradicts. Prefer a single source and link.
5. **Authority** — which document owns each shared fact, and what each defers
   to. Overlap *without* an authority rule drifts, because a disagreement has
   no winner. Record the mapping in the `document-blueprint`; it is what turns
   "prefer a single source" into a mechanical rule.

These five are the reader model at document scale. Most "this doc is
confusing" complaints are a broken one of them, not a broken sentence. The
**continuity pass** (`writing` step 4) is the check that they still hold after
a change.

## Standalone vs. sequence

Ask: *can the reader arrive here from a search result with nothing else?* If
yes, the document must define its givens and state its scope. If it is a
deliberate step in a sequence, it may assume the prior step — but it must still
name what it assumes.

## Non-technical artifacts

The same frame applies outside technical docs. A slide deck is a sequence of
attention beats — one idea per slide, the givens established before the new. An
email is a how-to or an explanation with a stronger destination. Ad copy is
reference: it is scanned, not read. The genre changes; the reader-model
discipline does not.

## Formatting is last

Structure is chosen early (step 2 of the loop); formatting is applied last
(step 7). Deciding a table before knowing the content guarantees a table shaped
like the author's notes rather than the reader's lookup. Draft the content,
then let the form follow it.
