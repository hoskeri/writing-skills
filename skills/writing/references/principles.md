# The Six Principles

The principles are ordered by dependency: the later ones cannot be applied
without the earlier ones. Reader model first is load-bearing; everything else
is a consequence of it. Treat a failure to name the reader as the root failure,
not a preliminary.

Each section gives the principle, how to apply it, a worked example, and the
symptoms it governs.

---

## 1. Reader model first

Every artifact is written to a specific reader in a specific state: what they
know, what they just came from, what they do next, how much they want to be
here. Writing to a generic "user" produces text that is plausible and
ungrounded — it defines things they know and assumes things they do not.

**Apply it.** Run the `author-interview` skill before drafting. State the model
in a few lines. When a choice is unclear — define this term or not, include
this caveat or not — resolve it against the model, not against completeness.
For a set of documents, capture the model, the durable instructions, and the
material kept out of the output in a blueprint (`document-blueprint`).

**Worked example.** A migration guide.

- Weak: "This document explains the new migration system." (Reader-model-free;
  could open any document.)
- Better: "If you're on `v1`, your config still works, but the `apply` flag now
  fails on partial state. This page gets you to a clean `v2` state in one
  command." (Names the reader's state: already on v1, affected by a specific
  change, wants to be done.)

The second is longer and *more* economical, because every clause reduces the
reader's uncertainty. This is why economy cannot be applied before the reader
model.

**Symptoms governed:** context leakage, undefined terms, irrelevant detail,
mismatched register.

---

## 2. Flow from given to new

Each sentence and paragraph should begin from ground the reader already holds
and end on what is new. The reader parses the new by attaching it to the
known; if a sentence opens with a novel term and a novel relation at once,
there is nothing to attach it to. This is the known-new contract.

**Apply it.** Read each sentence's beginning. Is it referring to something the
reader now holds? Read its ending. Is that the information it is trying to
deliver? Terms should be defined before they are leaned on, not at first use in
passing. A hyperlink is a *deferred given*: it counts only if the reader can
and will follow it. Link for optional depth; for a prerequisite, give the one
clause inline and link the detail. In a medium with no followable links, a link
is not a given at all — restate or cite (`genres.md`, *Medium*). A link also has
to resolve *for the reader*: a repository-relative path that works only because
a sibling checkout is present is not a route on the rendered site.

**Worked example.**

- Weak: "A cache invalidation strategy keyed on the content hash keeps the
  renderer correct, and the cache lives in shared memory." (Opens on two novel
  terms at once: the strategy and its key.)
- Better: "The renderer caches each frame. To keep the cache correct, it keys
  entries on the content hash, so a changed frame is never served stale."
  (Opens on known objects — renderer, frames — and introduces the mechanism as
  the new information.)

**Symptoms governed:** context leakage, unearned qualifiers, forward
references, unjustified contrast, dead links, premature mechanism, paragraph
pile-up.

---

## 3. Economy

Every sentence earns its place by reducing the reader's task. The relevant
question is not "is this true?" but "does the reader need this now?" Detail
that is true but irrelevant competes with the detail that matters, because the
reader's attention is finite.

**Apply it.** For each sentence, name what the reader can now do that they
could not before. If the answer is nothing, cut it. Cut qualifiers that hedge
without adding information, and cut restatement that follows a clear statement.

**Worked example.**

- Weak: "The farm has 122 cows, 3 of which are Guernsey and the rest a mix of
  Holstein and Jersey breeds, and the barn was built in 1974."
- Better: "The farm keeps about 120 cows."

The precise count matters only if the reader is doing something with it
(accounting, capacity planning). Otherwise precision is noise. Note the
inverse too: economy does not mean vagueness — if the number matters, give it
exactly.

**Boundary.** Economy is judged against the reader model. Reference material
should be complete and scannable, not short; a tutorial should omit
alternatives. "Short" is not the goal — reduced reader effort is. In
particular, for an author-reader re-orienting in their own document, restating
a load-bearing invariant next to each decision that depends on it often
*reduces* effort, because it saves the reader from holding it across sections.
Judge restatement by that test, not by a rule against repetition. The medium
sets the other half of the trade: on the web a followable link is cheap and
preferred to a repeated paragraph, while in print the choice is restate or cite,
because there is nothing to follow (`genres.md`, *Medium*).

**Symptoms governed:** excessive detail, false precision, padding, counted
lead-ins, over-hedging, redundant summary.

---

## 4. Predictable structure

Signal the shape early, then honor it. Readers navigate by prediction; a
document that announces one structure and delivers another forces them to
rebuild their map. Use the conventions of the genre, because they carry
expectations the reader already holds.

**Apply it.** Tell the reader what this is and how it is organized near the
top. Keep sections functionally distinct — if two headings describe the same
job, merge them. Name headings by what they deliver, not by the writer's
outline vocabulary (see `context leakage` in `diagnostics.md`). Do not number
headings unless the number is part of the content — a step in a procedure, a
clause an *outside* reader will cite by number (an RFC section, a statute
clause, a runbook step). That the set's *own* documents cross-reference `§n` is
not the test; the renumbering cost is real, but it is the owner's call, so
surface it rather than assume the numbers. An ordinal otherwise implies a
sequence the sections may not have, and a moved section breaks both the ordinal
and every `§n` that pointed at it; in Markdown the anchor comes from the heading
text anyway. Let the
reader's mode of use pick the genre (see `genres.md`): learning, doing, looking
up, and understanding want different shapes.

**Worked example.**

- Weak: a document titled "Configuration" that opens with a design rationale,
  then lists options, then gives a tutorial, with no signal which is which.
- Better: an explanation section ("Why the config works this way") followed by a
  reference table of options, clearly separated, each introduced by its purpose.

**Boundary.** "Predictable" means honoring genre expectations, not rigid
symmetry. Sections should be as long as their content warrants; forcing equal
lengths adds filler to the thin ones.

**Symptoms governed:** symmetry compulsion, listification, structure/content
mismatch, throat-clearing intros, buried lede.

---

## 5. Calibrated claims

Match the confidence of the prose to the strength of the evidence, and keep
fact, inference, and speculation distinguishable. Readers calibrate their trust
from your verbs; overclaiming and vague hedging both break that channel — one
by asserting too much, the other by refusing to assert.

**Apply it.** For each claim, ask what would have to be true and how you know.
Use definite verbs for facts, "suggests/can/may" for inference, and label
speculation as speculation. Avoid intensifiers ("clearly," "obviously") as
substitutes for evidence.

**Worked example.**

- Weak (overclaim): "The new scheduler eliminates tail latency."
- Weak (underclaim): "The new scheduler may possibly help with some latency
  characteristics in certain cases."
- Better: "The new scheduler removes the head-of-line block that caused p99
  spikes in our benchmarks; it does not address queue growth under sustained
  overload."

The calibrated version is more useful than either extreme, because it tells the
reader where the boundary of the claim is.

**Symptoms governed:** false precision, unearned certainty, weasel words,
unlabeled speculation.

---

## 6. Revise to discover

The first draft is for the writer; the reader only ever sees a revision.
Quality is found by cutting and re-reading, not by planning harder before
writing. A model that generates once and stops has skipped the step where the
document actually becomes good.

**Apply it.** Separate drafting from revision. Revise in passes — structure
first, then line level, then copy — because fixing a sentence in a section that
should not exist is wasted work. Use the diagnostics catalog for the critique
pass and the reader model for the cold read.

**Boundary.** Revision is not infinite polish. Stop when the remaining changes
are taste, not reader cost.

**Symptoms governed:** all of them, since this principle is what makes the
others reachable.
