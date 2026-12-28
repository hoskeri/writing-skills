# Example set: Sundial

The input is `docs/`; the worked run is the sibling files. This is the answer
key.

## Planted symptoms

Line level (`critique.md`):

| # | Location | Symptom |
|---|---|---|
| 1 | README status paragraph | doc-or-blueprint (meta) |
| 2 | `## 0. Framing` | context leakage (author-jargon heading) |
| 3 | "Three components make up the system:" | counted lead-in |
| 4 | "indexed with `BLAKE3 merkle trees directly`" | unjustified contrast + premature mechanism |
| 5 | "asymmetric and intentional" | unjustified contrast |
| 6 | `### 0.1 The encryption inversion` | unjustified contrast / context leakage |
| 7 | "`derived, not stored`" | unjustified contrast |
| 8 | `### 1.1 Non-goals for v1` | unearned qualifier |
| 9 | "There are two sync modes:" | counted lead-in |
| 10 | README §3 | scattered status |
| 11 | ARCHITECTURE §4 | excluded-material leakage |
| 12 | `../../sundial-notes/SEARCH.md` | dead link |
| 13 | ARCHITECTURE §5 "Phase 0" | unearned qualifier + scattered status |
| 14 | ARCHITECTURE §6 item 1 | resolved item in an open list |
| 15 | every numbered heading | numbered headings |

`## 0. Framing`, `### 0.1 …`, and `### 1.1 …` carry both their own symptom and
*numbered headings*.

Set level (`continuity-findings.md`): C1 status drift, C2 scattered status,
C3 excluded-material leakage, C4 resolved item.

## Regression use

After a skill change, re-run the loop against `docs/` in a scratch copy and
diff the findings against these files. The fixture is not exhaustive; its
value is that every current symptom has at least one instance here.
