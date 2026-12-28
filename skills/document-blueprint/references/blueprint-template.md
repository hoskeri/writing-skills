# Blueprint — Template and Worked Example

## Fillable form

Copy into a file (default `<set-root>/_blueprint.md`) and fill what is known.
Mark inferred fields with `~` and unknowns with `?`. One blueprint per set;
repeat the per-document blocks as needed. The *Directives* block is
free-form and author-owned: leave it open and add to it as work proceeds.

```markdown
# Blueprint: <set name>

## Set
- What it is:        [docs tree / website / deck / book / series]
- Medium:            [web / print / plain text / slides]; links followable?
- Affordances:       [anchors? rendered tables/emphasis? scroll vs pages?]
- Root:              [path or location]
- Documents:         [list, each with its one-line job]
- Assumed order:     [entry point and reading sequence, if any]

## Readers
- Reader:            [role, expertise, relationship to author]
- Prior knowledge:   [safe terms; terms needing definition]
- Provenance:        [what they read/did before]
- Destination:       [what they do after]
- Motivation:        [why they are here; do they want to be]
- Reads:             [which documents this reader uses]
- (repeat per distinct reader)

## Persistent instructions
- Set-wide:          [style, constraints, must-include, must-avoid, tone]
- [doc]:             [per-document rules; what future edits must keep]

## Directives
Free-form, author-owned, appended in place. Persistent instructions, rules,
and running feedback that are *not* interview answers live here and survive
every later pass. Date feedback so stale entries can be retired.
- [rule / instruction] — [why, if not obvious]
- [YYYY-MM-DD] feedback: [what was said]; [applied / open]

## Authority map
- [fact / decision]  → owned by [doc]; others link, never restate
  (link only where the medium supports it; otherwise cite or restate)
- [fact / decision]  → (unowned): decide the owner or record why none exists
- STATUS            → [one doc only]; every other mention links to it
- [doc] is authoritative for [scope]; defers to [doc]
- [doc] must not restate [what]

## Excluded material
- [material] — excluded because [working-set leak / economy / calibration /
  author-private]; belongs in [blueprint / another doc / nowhere]
- (repeat)

## Shape
- [doc]: [given -> new order]; each part enables [next]

## Success checks
- [doc]: [what must be true when the reader is done]
```

## Worked example — the Sundial docs

Set: a four-document architecture set for a fictional local-first sync tool
(the full run is in `dev/evals/example-set/`). The reader is the maintainer,
re-orienting months later.

| Field | Value |
|---|---|
| Set | `README.md` (orientation), `ARCHITECTURE.md` (cross-cutting), `SYNC.md` (subsystem), `STATUS.md` (status) |
| Reader | The maintainer, returning. High domain knowledge; low memory of recent reasoning and current state. |
| Destination | Decide whether a claim is still true; find the authority for a subsystem; resume work without re-reading the code. |
| Persistent instruction | Reasoning and decisions must survive; density and cross-references are fine. |
| Persistent instruction | Status must have a single source; other mentions link to it. |
| Directive | (author-owned, empty at intake) — the place to append later rules and review feedback. |
| Authority map | `ARCHITECTURE.md` owns the trust boundary and store layout; `SYNC.md` owns the merge rules. **`STATUS.md` owns current status** — every other status mention links to it. |
| Excluded material | The rejected relay-side search design — working context; the decision may appear, the design narrative must not. |
| Excluded material | The `v1` / `Phase 0` scoping labels — internal plan vocabulary, not reader content. |
| Shape (ARCHITECTURE) | Components → trust → store → sync → status link → open questions. |
| Success check | The maintainer can answer "is the sync engine wired?" from one place, and it agrees with the code. |

### Reflection to the author (step 3 of the protocol)

> "I'll treat this as one set for the returning maintainer, not for a new
> reader. `ARCHITECTURE.md` stays normative for cross-cutting decisions;
> `SYNC.md` stays normative for its detail, and I'll record which fact each
> doc owns so a contradiction has a winner. The rejected search design is
> working context — the decision stays, the narrative goes. Wrong anywhere?"

Note what was *not* asked: the reader's expertise, the genre, and most of the
authority map were readable from the set and `STATUS.md`.

## Anti-pattern

```text
Readers: users
Instructions: none
Authority map: ?
Excluded material: everything
```

A blueprint that excludes everything and decides nothing is a note file, not a
spec. If the authority map and the excluded list are not doing work, the next
revision will re-litigate what this one settled.

## Using it during critique

Every sentence flagged in the critique pass gets one question:

> **Does this belong in the output, or in the blueprint?**

- In the output and the reader needs it → keep.
- True and relevant but not for the reader → move to *Excluded material*.
- Already parked there and appearing anyway → working-set leak; cut.
- A fact owned by another document → delete the copy; link to the owner.
