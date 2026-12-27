# AI Writing Skill

This is a starting point for one or more agent skills, supported by research
and iterative feedback, to document rules and principles to improve AI the quality of
generated documents and media.

## Notes on AI Writing

- AI does not have a theory of mind. What does the reader know or not know?
  Why is the reader even at this point in the document? Where did they come
  from? Where are they going next? Do they *want* to be here? What is the
  reader's motivation?

- Inviting contrast without justification. Eg: "This is a bird (but a
  flightless one)" - in a context where the flight ability of birds is not
  relevant. Its possible that flight was discussed in a previous iteration of
  this document, or in the conversation that generated the text, but the
  contrast is not relevant, and indeed confusing to the cold reader.

- Context leakage. Terms from the model's own thinking or previous steps in the
  conversation leak into generated documents. Often, these terms are a pure
  fabrication - no reader would be expected to know them. In some cases, they
  are well known, but a theory of mind would help determine if the term should
  be defined before use, or substituted with a different term.

- Overloaded congnitive budget. AI writing tends very long. Just seeing a long
  scroll bar might put a reader off.

- Over use of tables. Contents of tables should never contain more than a
  couple of phrases. Often a nested list is better. Tables should be reserved
  for situtations where the dimensionality of the contents actually matters.

- Excessive detail. Is it really relevant that the farm as exactly 122 cows?
  Should we be saying "dozens" instead? Do we really need to list all of the
  different breeds of dog in a pound?

- Over use of emphasis (`**Foo Bar**`), particular at beginnings of list items.

## My own habits

- Misplaced puncutation. I tend to overuse commas to break sentence rhythm -
  almost like I want to catch my breath.

- Over use of passive voice.

## Writers to emulate

- George Orwell
- Steve Yegge
- Dorothy Parker
- Suggest some more?

## Meta document structure

How is this document/page/slide related to other sibling documents or media?

Is this technical documentation, commit message, slide show, ad copy, or a
birthday card?

The formatting, tone, knowledge density and structure of our product should be tuned
to the context where it is consumed.

AI also reads its own writing. There should be affordances for both humans and
machines to navigate and edit efficiently. Internal state, output instructions,
irrelevant but useful detail, should be tracked separately from production
output.

We can focus on technical documentation for the moment, but surely there are
more general ideas we can adopt.

## Prior Art

- What's the applicable research on human cognition, theory of mind etc, meta
  document structure?  Write a research brief so I can hand it off to an
  web-capable agent to do some research to ultimately extract principles to
  guide models.

## Output

Build one or more related skills in this repository. Be careful to conserve
context. Our work should be usable in modern AI agent workflows to manage both
short single-page artifacts and more complex multi-document structures.

