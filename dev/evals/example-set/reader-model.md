# Reader model: Sundial docs

From `author-interview` (writing step 1).

- **Artifact:** a small architecture set — `README.md` (orientation),
  `ARCHITECTURE.md` (cross-cutting design), `SYNC.md` (subsystem), and
  `STATUS.md` (status).
- **Reader:** the maintainer, re-orienting after months away. Domain knowledge
  (CRDTs, cryptography, QUIC) is intact; recent reasoning and current state
  are not.
- **Provenance:** a link from an issue, the code, or memory.
- **Destination:** decide whether a claim is still true, find the authority
  for a subsystem, and resume work without re-reading the code.
- **Prior knowledge:** high. Density and cross-references are cheap; jargon
  the maintainer coined is not a context leak.
- **Medium:** the docs are read rendered on a docs site. Links to other pages
  are followable; repository-relative paths into a sibling tree are not.
- **Reads:** all of the set, non-linearly.
- **Motivation:** wants to be done quickly.
