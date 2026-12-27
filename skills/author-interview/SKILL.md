---
name: author-interview
description: "Elicit a reader model from the author before drafting or editing any human-facing artifact. Use at the start of writing, rewriting, summarizing, or doc-generating tasks, when the audience is unstated, or when output is meant for someone other than the person asking."
metadata:
  short-description: Reader-model interview to ground writing in the reader's state
---

# Author Interview

## Why this exists

A model has no theory of mind. Asked to "write for the reader," it invents a
generic reader and produces text that is plausible but ungrounded — context
leaks, undefined terms, detail the reader does not need.

The fix is not a better instruction; it is to **elicit the reader model from
the author before writing**. Everything else in a writing task depends on this
step. Do not start drafting until the model is explicit, or the author has
explicitly declined to provide one.

## The reader model

Capture these fields. Downstream writing and editing steps consume them.

1. **Artifact** — what is this? (genre, medium, length class). Record the
   **medium** and what it allows: followable links, in-page anchors, rendered
   tables and emphasis, scroll versus pages. It sets how much must be restated
   in place (`writing/references/genres.md`).
2. **Reader** — who specifically? (role, expertise, relationship to author)
3. **Prior knowledge** — what do they already hold? Which terms are safe?
4. **Provenance** — where are they coming from? (a prior doc, an action, a
   conversation, a search)
5. **Destination** — what do they do immediately after reading?
6. **Motivation** — why are they here, and do they want to be?
7. **Constraints** — length, format, deadline, must-include, must-avoid.
8. **Success** — how will the author know this worked?

Fields 3–6 are the ones a model cannot guess. Prioritize them.

## Protocol

Follow this order. The goal is to spend as few questions as possible.

### 1. Gather evidence first

Read what is available: the repository, surrounding docs, the conversation,
prior artifacts, the code itself. Infer every field you can. Never ask the
author for something you could have read.

### 2. Reflect a provisional model

State your inferred reader model back to the author in a few lines, and ask
them to correct it. Correcting a wrong draft is cheaper and more reliable than
answering an open question.

> "Here's who I think this is for: a backend engineer who knows the current
> API but not the migration. They've just been paged and want the fix, not the
> rationale. Wrong anywhere?"

### 3. Ask only for the gaps

For fields still unknown, ask focused questions. Prefer concrete choices over
open prompts.

- "Who reads this: current maintainers, or evaluators deciding whether to
  adopt?" beats "Who is the audience?"
- "Do they already know `config` means the build config here, or should the
  first use define it?"

Use the `ask_user` tool when available; otherwise ask directly. Ask the
smallest number of independent questions that resolve the model. Do not
interrogate — two or three well-chosen questions usually suffice.

### 4. Surface unknowns as decisions

When the author does not know a field, do not invent an answer. Name the gap
and make it an explicit decision, because that gap is usually the real problem
with the document.

> "You're not sure whether the reader knows the auth flow. That changes the
> opening a lot. Want to write it assuming they don't, or add a prerequisite
> link?"

### 5. Record and proceed

Write the agreed model down in the working context, then hand off to drafting.
The `document-blueprint` skill embeds it in the set-level spec, alongside the
persistent instructions and the authority map. Reuse it for the cold-read pass:
read the result as *that* reader, with no memory of the draft.

## When not to run the full interview

- The artifact is trivial (a commit subject, a one-line reply).
- The author has already supplied the reader model explicitly.
- The task is purely mechanical (format conversion, extraction).

In these cases, still name the reader in one line if it costs nothing.

## Failure modes to avoid

- **Interview theater.** Asking eight questions whose answers do not change the
  text. If an answer will not alter the draft, do not ask it.
- **Inventing the reader.** Filling a gap with a plausible guess and silently
  writing to it. Name the guess instead.
- **Ignoring the model later.** The cold-read pass must use the same model; a
  model that never constrains revision was decoration.

See `references/reader-model-template.md` for a fillable form and a worked
example.
