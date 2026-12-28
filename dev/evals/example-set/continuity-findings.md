# Continuity findings: Sundial docs

`writing` step 4, against the authority map in `_blueprint.md`.

## C1 — Drifted restatement: is the sync engine wired? (high)

The same fact is asserted in three places with two answers:

| Location | Claim |
|---|---|
| `README.md` §3 | "the sync engine is not wired yet" |
| `ARCHITECTURE.md` §5 | "not wired yet; direct mode is still Phase 0" |
| `STATUS.md` (authority) | "partial: direct mode works over mDNS; relayed mode unbuilt" |

Reader cost: the maintainer's first question — "what works?" — cannot be
answered without opening the code. *Symptom: drifted restatement.*

## C2 — Status asserted outside its authority (high)

`README.md` and `ARCHITECTURE.md` both assert current state instead of linking
to `STATUS.md`. Writing the authority map made the owner visible; the defect
is that two documents ignore it. *Symptom: scattered status.*

## C3 — Excluded-material leakage (medium)

`ARCHITECTURE.md` §4 narrates the rejected relay-side search design, which the
blueprint parks as working context. *Symptom: excluded-material leakage.*

## C4 — Resolved item in an open list (low)

`ARCHITECTURE.md` §6 item 1 is settled. *Symptom: structure/content
mismatch.*

## Resolution

- `README.md` §3 and `ARCHITECTURE.md` §5 became links to `STATUS.md`; the
  `Phase 0` label was dropped.
- `ARCHITECTURE.md` §4 keeps the decision ("no server-side search") and drops
  the rejected-design narrative and the sibling link.
- The resolved item moved to a short "Decided" line.
