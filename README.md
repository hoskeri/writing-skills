# writing-skills

A set of Agent Skills for writing and revising human-facing documents with a
reader-attention model.

## Skills

- [`skills/author-interview/`](skills/author-interview/) — elicit a reader model
  before drafting. Shared infrastructure.
- [`skills/writing/`](skills/writing/) — the reader-first loop: intake, shape,
  draft, critique, compress, cold-read, format.
- [`skills/document-blueprint/`](skills/document-blueprint/) — build the
  writer-side spec for a *set* of documents: reader model, persistent
  instructions and free-form directives, excluded material, authority map.

## Development

`dev/` holds the material about *building* these skills, not the skills
themselves:

- [`dev/design.md`](dev/design.md) — the design spec and status.
- [`dev/research/brief.md`](dev/research/brief.md) — the evidence audit of the
  skill's claims.
- [`dev/notes/brainstorm.md`](dev/notes/brainstorm.md) — raw first-pass notes.
- [`dev/evals/`](dev/evals/) — the eval method and a synthetic worked example.

Skills live under `skills/`; only directories containing `SKILL.md` are
discovered, so `dev/` is never loaded.
