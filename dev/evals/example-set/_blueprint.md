# Blueprint: Sundial docs

From `document-blueprint` (writing steps 1–2).

## Set

- What it is: four short documents for a local-first sync tool.
- Medium: rendered docs site; internal links followable.
- Root: `docs/`.
- Documents: `README.md` orientation; `ARCHITECTURE.md` cross-cutting;
  `SYNC.md` subsystem; `STATUS.md` current state.
- Assumed order: README → ARCHITECTURE → SYNC; STATUS consulted any time.

## Readers

- Maintainer, returning (see `reader-model.md`).

## Persistent instructions

- Set-wide: no reader-facing status outside `STATUS.md`; every other mention
  links to it.
- Set-wide: reasoning must survive, but the history of rejected designs is
  not reader content.
- `ARCHITECTURE.md`: cross-cutting only; defer subsystem detail to `SYNC.md`.

## Directives

Free-form, author-owned; appended in place across passes.

- Keep the four documents short; a reader landing on any one is mid-task.
- [2026-01-06] feedback: the `Phase 0` labels read as internal plan vocabulary;
  drop them, keep the decisions. Applied.

## Authority map

| Fact / decision | Owner | Others |
|---|---|---|
| Trust boundary (relay untrusted; device holds the key) | `ARCHITECTURE.md` §2 | link |
| Store layout and index | `ARCHITECTURE.md` §3 | link |
| Merge rules and sync modes | `SYNC.md` | link |
| Current status | `STATUS.md` | link |

## Excluded material

- The rejected relay-side search index — working context; the decision (no
  server-side search) may appear, the design narrative must not.
- The `v1` / `Phase 0` scoping labels — internal plan vocabulary, not reader
  content.

## Shape

- `README.md`: what it is → components → sync model → link to status.
- `ARCHITECTURE.md`: components → trust → store → sync → status link → open.
- `STATUS.md`: one scannable table.

## Success checks

- The maintainer can answer "is the sync engine wired?" from one place.
- No document asserts current state that `STATUS.md` contradicts.
