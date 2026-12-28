# Diagnostics Catalog

Use this during the critique pass (step 4 of the loop). Each symptom is mapped
to the principle it violates. The mapping matters: it tells you what to fix,
not just what to delete. Before acting on a symptom, name the reader cost.

An important caution: every symptom below has legitimate uses. Flag, then judge
against the reader model. A reference doc is *supposed* to be scannable, a
tutorial *should* repeat a key command. The symptom is the pattern used
without intent.

One asymmetry to keep in mind: a reader model can make *density*, *jargon*, and
*cross-references* cheap, but it does not make a presupposed contrast, a dead
link, or a counted lead-in cheap. Those cost attention regardless of how much
the reader already knows, so "the reader is an expert" is not a reason to drop
these symptoms.

---

## Violations of principle 1 — Reader model

**Invented reader.** Prose written to a generic "user" with no state, no
provenance, no destination. *Detect:* the opening could be pasted into any
document on the topic. *Fix:* run the `author-interview` skill; if the model
stays unknown, state the assumption.

**Register mismatch.** Tone and assumed expertise do not match the reader — a
beginner's guide that assumes vocabulary, or a reference doc that over-explains.
*Detect:* compare the vocabulary against the reader model's prior knowledge.
*Fix:* move the assumption boundary to where the reader actually is.

**Wrong destination.** Prose that does not set up what the reader does next —
it explains a decision but omits the action, or ends a how-to without a success
check. *Detect:* ask "what does the reader do after this?" and whether the text
enables it. *Fix:* add or reorder to end at the destination.

---

## Violations of principle 2 — Flow

**Context leakage.** Terms from the conversation, the model's own reasoning, an
earlier draft, or the writer's outline appear as if the reader knows them.
*Detect:* scan for proper nouns and quoted identifiers that are never
introduced, and for headings and labels drawn from the writer's own process
("Framing", "settled", "v0") rather than from the content. *Fix:* define
before use; for a heading, name what the section delivers; for a label that
only marks the writer's working state, cut it.

**Unearned qualifier.** A scope, version, or status label the reader must
decode but does not need: "v0", "Phase-1", "(settled)", "(sketch)". *Detect:*
any qualifier whose only job is to mark the writer's working state or to hedge
a claim against alternatives that were never named. *Fix:* delete it. Define it
only when the reader genuinely needs the boundary, and then define it once.

**Unjustified contrast.** A contrast the reader was never set up to care about:
"This is a bird — but a flightless one," when flight was never in question.
*Detect:* not only "but" and "however," but any phrasing that presupposes a
competing expectation — emphasis ("**talks to the database directly**"),
evaluative adverbs (*asymmetric*, *inverted*, *directly*, *observed*), "X, not
Y" appositives, and labels like "(settled)". Cover the bold and the adjective:
does the sentence still make a claim, or only deny one the reader never held?
*Fix:* state the property that matters. Keep the contrast only when the reader
actually holds the alternative and the comparison is the content ("not through
the ORM, because…" after naming it).

**Forward reference.** A term or section is relied on before it is given —
"as described below," or a pronoun whose referent arrives later. *Detect:* read
each sentence's opening; is its subject already held? *Fix:* reorder, or give a
one-clause preview.

**Deferred-given illusion.** A sentence leans on a link as if the link were a
given, but the reader cannot (print, plain text) or will not (mid-task) follow
it. *Detect:* cover the links — is the sentence still readable? If not, the
given is external. *Fix:* inline the one clause the sentence needs, and keep the
link for depth; where the medium has no followable links, restate or cite.

**Dead link.** A link the reader is invited to follow that does not resolve in
their medium — a repository-relative sibling path on a rendered site, a moved
page, or a private target. *Detect:* open the link from the reader's side (the
rendered page, not the author's checkout). A path that works only because a
sibling repository happens to sit next to this one is broken. *Fix:* use a
target that resolves there (absolute URL, published page), or demote the path
to a citation when no route exists.

**Premature mechanism.** An orientation or overview section delivers
implementation nouns the reader has no frame for yet — "ephemeral worker
processes," "a Unix-domain socket" — before the architecture that would make
them givens. *Detect:* in the first section, mark each noun that is first
explained later; the overview is spending attention on a section the reader has
not reached. *Fix:* state the capability, not its mechanism; give the mechanism
where its given now exists.

**Paragraph pile-up.** A paragraph's topic sentence arrives after supporting
detail, so the reader holds material with no frame. *Detect:* read only the
first sentence of each paragraph — does it predict the rest? *Fix:* promote the
frame to the front.

**Redundant restatement.** The same point delivered twice in different words,
usually as a summary immediately following a clear statement. *Detect:* mark
sentences that add no new referent, relation, or action. *Fix:* cut or merge.

---

## Violations of principle 3 — Economy

**Excessive detail.** True facts the reader does not need to act or understand;
the 122 cows, the full list of breeds. *Detect:* for each fact, name what the
reader can now do. *Fix:* cut, or round to the precision that matters
("dozens").

**False precision.** A number or qualifier sharper than the evidence or the
reader's need. *Detect:* does the extra digit change any decision? *Fix:* round,
or widen the claim.

**Padding and throat-clearing.** Intros that announce the topic instead of
stating it, conclusions that restate what was just said, "It is important to
note that." *Detect:* delete the first and last sentences of each section and
ask if meaning survived. *Fix:* cut; if the reader needs orientation, give
information, not framing.

**Empty transitions.** "Moreover," "Furthermore," "Additionally" used to signal
connection the sentences do not actually have. *Detect:* replace with the real
logical relation, or nothing. *Fix:* show the relation, don't assert it.

**Over-hedging.** Stacked qualifiers ("may possibly sometimes") that remove all
content. *Detect:* does the sentence still make a claim? *Fix:* see principle 5
— give the strongest defensible claim.

**Nominalization.** Verbs turned into abstract nouns ("performs an evaluation
of" for "evaluates"), which hides the actor and the action. *Detect:* hunt for
noun phrases ending in *-tion*, *-ment*, *-ance*. *Fix:* restore the verb.

**Emphasis inflation.** Bold on many list-item openings or scattered through
prose. *Detect:* any artifact with emphasis on more than a small fraction of
items. *Fix:* reserve emphasis for the rare thing that must survive a skim.

**Counted lead-in.** A list or set introduced by its size: "Three shared
decisions…", "Two distinctions…", "N things…". *Detect:* any lead-in whose only
content is the number of items that follow. *Fix:* drop the number ("The
following", "These"), write a natural lead, or skip the lead. Keep the count
only when the size itself is the point ("two of the eight rooms…").

**Table abuse.** A table whose cells hold sentences, or whose columns do not
need to be compared. *Detect:* could a list carry the same content with less
width? *Fix:* use a list for one dimension of grouping, prose for narrative; a
table only when the reader genuinely looks things up across two axes.

---

## Violations of principle 4 — Structure

**Hallucinated structure.** Headings that mirror a generic outline ("Overview,"
"Details," "Conclusion") rather than the content's actual shape. *Detect:* do
the headings make claims about this document specifically? *Fix:* rename to
what the sections actually deliver.

**Numbered headings.** An ordinal (`## 3. Store`, `### 3.1 …`) whose only job
is to give cross-references an anchor. The number is a second identifier that
drifts when sections move, and it implies a sequence the content may not have;
Markdown derives the link anchor from the heading text, so the ordinal buys
nothing as a target. *Detect:* any heading whose number is not part of the
subject. *Fix:* drop the number and name the heading by what it delivers. Keep
numbering only when an *outside* reader is expected to cite the number — an RFC
section, a statute clause, a procedure's step — or when the order itself is the
content. A document set citing its own `§n` is not the test: changing those
numbers is the owner's call, not the writer's to assume.

**Listification.** Bullets used for prose whose items need connective tissue,
so the reader must reconstruct causality the list erased. *Detect:* read the
list as sentences — is the order or relation meaningful and missing? *Fix:*
convert to prose when sequence, causation, or contrast matters; keep lists for
genuinely parallel items.

**Symmetry compulsion.** Every subsection forced to a similar length, padding
the thin ones and truncating the rich ones. *Detect:* compare section lengths
against information content. *Fix:* let sections be as long as their content
requires.

**Buried lede.** The most important information appears several paragraphs in.
*Detect:* is the first paragraph the one the reader most needs? *Fix:* promote
it.

**Structure/content mismatch.** The genre's conventions promise one thing and
the body delivers another — a "how-to" that is actually explanation. *Detect:*
check the artifact's stated job against its content. *Fix:* choose the genre
that fits and signal it (see `genres.md`).

---

## Violations of principle 5 — Calibration

**Unearned certainty.** Strong verbs ("eliminates," "guarantees," "obviously")
for inferred or partial results. *Detect:* for each claim, ask how it was
established. *Fix:* weaken to the evidence, and name the boundary of the claim.

**Weasel words.** "Some," "arguably," "it seems," used to avoid committing when
the evidence actually supports a claim. *Detect:* is the hedge protecting the
writer or informing the reader? *Fix:* commit, or state the uncertainty
specifically ("we tested only under X").

**Unlabeled speculation.** Inference or guess presented in the same register as
measured fact. *Detect:* can the reader tell which claims are observed? *Fix:*
label it, or separate it into a clearly-marked section.

---

## Violations across a set (continuity)

These need more than one document. Run them as the continuity pass (step 4),
against the blueprint's authority map.

**Drifted restatement.** A fact restated in a second document no longer matches
its source, so the set now contradicts itself. *Detect:* for each fact that
appears twice, find its authority and compare the restatements. *Fix:* delete
the copy and link to the authority, or update the stale copy. This is distinct
from redundant restatement *within* one text, and it is the one that damages
trust.

**Scattered status.** Current state is asserted in many places with no single
authority, so the reader cannot answer "what exists now?" from one page — and
the claims drift. *Detect:* count the places that claim current status. *Fix:*
one status authority (a `STATUS` page or one table); every other mention links
to it rather than asserting.

**No authority map.** Nothing states which document owns which fact, so a
disagreement has no mechanical winner. *Detect:* ask "if these two disagree,
which wins?" and there is no answer. *Fix:* record the mapping in the blueprint
(`document-blueprint`).

**Excluded-material leakage.** Material the blueprint parked as not-for-output
appears in the document: background, superseded options, the author's private
reasoning, working-set context. *Detect:* compare the document against the
blueprint's *Excluded material* list. *Fix:* remove it; it belongs in the
blueprint, not the output.

### Running the continuity pass

1. Build the authority map if there is none (`document-blueprint`); mark any
   fact with no owner as `(unowned)` and say what the action is.
2. Grep the set for status markers: `Status`, `implemented`, `not wired`,
   `pending`, `superseded`, `defaults to`, `future`.
3. For each restated fact, find its owner and compare the restatements. Record
   the *spread*: the same claim in eight places is a different problem from one
   contradiction, because it means no owner was ever named.
4. Read the status-bearing and authority-bearing sections, not the whole set,
   and name what you did not read.

## Cross-cutting

**Length without budget.** The document is long because generating is easy, not
because the reader needs it. *Detect:* the scrollbar, or word count against
content. *Fix:* the compress pass (step 5), judged against the reader model,
not a target count.

**Anthropomorphizing systems.** Software "wants," "decides," "knows." *Detect:*
scan for agentive verbs with non-agent subjects. *Fix:* name the mechanism.

**Medium mismatch.** The form assumes a medium the reader is not in: a table in
plain text, an unfollowable link in print, or a link where the medium expects
restatement. *Detect:* check the artifact against the medium in the reader
model. *Fix:* use the form the medium renders — link on the web, restate or cite
in print (`genres.md`, *Medium*).

**Em-dash and aside tics.** The same punctuation flourish repeated as a
stylistic reflex. *Detect:* frequency of any one device across paragraphs.
*Fix:* vary or cut; these read as voice, not as necessity.

---

## Using the catalog

1. Read the draft once without the catalog, as the reader.
2. Read again with the catalog; tag each occurrence with a symptom and the
   reader cost.
3. Apply the **doc-or-blueprint test** to every flag: does this belong in the
   output, or in the blueprint's *Excluded material*?
4. For a set, run the **continuity pass** before line-level fixes: find each
   restated fact's authority and compare. Cross-set findings usually clear
   many flags at once.
5. Fix by cause, not by symptom: several symptoms usually trace to one broken
   principle. Fixing the reader model often clears a dozen flags at once.
6. Ignore tags you cannot justify as reader cost. The catalog is a lens, not a
   linter.
