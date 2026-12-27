# Reader Model — Template and Example

## Fillable form

Copy this into the working context and fill what is known. Mark inferred
fields with `~` and unknown ones with `?`.

```text
Artifact:        [genre, medium, length class]
Medium:          [web / print / plain text / slides / email; links followable? anchors?]
Reader:          [role, expertise, relationship to author]
Prior knowledge: [what they hold; safe terms; terms needing definition]
Provenance:      [what they read/just did before this]
Destination:     [what they do immediately after]
Motivation:      [why they are here; do they want to be]
Constraints:     [length, format, deadline, must-include, must-avoid]
Success:         [how the author knows this worked]
```

## Worked example

Task: document a new CLI flag in a project README.

| Field | Value | Source |
|---|---|---|
| Artifact | Reference subsection in README, ~15 lines | inferred from repo |
| Medium | Rendered web README (GitHub); links followable, tables render | `~` |
| Reader | Developer already using the tool, mid-task | inferred |
| Prior knowledge | Knows existing flags; does not know the new backend | `~` |
| Provenance | Just hit the old flag's limit and searched the docs | `?` |
| Destination | Runs the command, then moves on | `~` |
| Motivation | Wants the flag syntax, not the design rationale | `~` |
| Constraints | Keep README scannable; one example max | inferred from style |
| Success | Reader uses the flag correctly without opening the issue thread | `?` |

The two `?` fields are the decisions worth asking about. The reflection to the
author:

> "I'll write this as a reference entry for someone who already uses the tool
> and wants the syntax fast — not a rationale. It assumes they know the old
> flags but not the new backend, so I'll name the backend in one clause. Any
> wrong?"

Note what was *not* asked: the artifact type, the length, and the reader's
expertise were all readable from the repository.

## Anti-pattern

```text
Artifact:        documentation
Reader:          users
Prior knowledge: some
Provenance:      ?
Destination:     ?
Motivation:      ?
Constraints:     none
Success:         ?
```

This is the generic-reader failure. "Users" is not a reader, and the unknowns
are the fields that would have shaped the text. Do not proceed to drafting on a
model this thin; either resolve it or state explicitly that you are assuming a
generic reader and why that is acceptable.
