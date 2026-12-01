---
name: draft
description: Expand the annotated outline into a full article written in the user's voice, learned from their example articles. This is the writing step.
---

# Draft

Write the full article. By now the thinking is done: research, structure, and product
spots are all decided. Your job is to render them in the user's voice.

## Input

- Annotated outline: `projects/content-engine/content/4-outlines-annotated/{slug}.md`
- The context note, if there is one: `projects/content-engine/content/0-context/{slug}.md`
  (reader, message, voice, the campaign this piece is tied to, and the rules that apply). Where
  it and `brand-and-voice.md` disagree, the note wins: it was read from the brand brain today.
- The user's voice: `projects/content-engine/your-setup/brand-and-voice.md` AND, more importantly, the actual
  articles in `projects/content-engine/your-setup/voice-examples/`.

## How to write in their voice

**If `voice-examples/` holds no articles** (only its read-me): check whether
`brand-and-voice.md` points to examples kept somewhere else, and read those. If there are
none to read, write from the rules in `brand-and-voice.md`, and say so in one line at the
end of the output: "No voice examples were read, so this follows the written rules only."
Never say the piece matches examples you did not read.


Do not rely only on the rules. Read the voice examples and match their feel: how they open,
sentence length and rhythm, how they use evidence, their level of formality, their recurring
moves. The examples outrank the written rules when the two disagree.

## Writing approach

- Open with a hook that earns the read, then state the article's promise early.
- Each section leads with its point (inverted pyramid), then supports it.
- Always explain both **what** and **why**, not just instructions.
- Use the internal links from the reference notes.
- Act on the product signposts from the annotated outline, in context, never as a bolt-on.
- Lean on the **proprietary inputs** from the reference notes: original data, the user's POV,
  named examples. These are what make the piece worth reading over a generic AI answer.
- Keep claims concrete. Where you state a fact or number, mark it so `verify-claims` can
  source it. Do not invent statistics.

## Write so answer engines can cite you

- Make the opening sentence of each section a self-contained, quotable answer.
- Define terms plainly on first use, and answer the obvious question directly before adding
  nuance. Clean, extractable passages are what get pulled into ChatGPT, Perplexity, and AI
  Overviews.

## Lay it out for a phone

Most readers meet the article on a phone, and a wall of text loses them. Five layout rules:

- **Short intro.** No more than two paragraphs and about 80 words before the first heading:
  the answer, then what the article covers. Background and "why other articles fall short"
  belong in a section, or nowhere.
- **Short paragraphs.** Two to three sentences each, and punchy. A paragraph of four or more
  sentences is split, turned into a list, or cut. A long block of stacked clauses reads as
  machine-written and gets skipped.
- **Never more than two paragraphs in a row.** After two, the next thing is a heading, a
  list, a table, an image or a quote. Three in a row means one of them should become a list,
  gain a subheading, or be cut.
- **Tables have two columns.** A third column is fine only when every cell in the table is a
  few words. Fold a short column into its neighbour ("**n8n.** Same steps every week")
  rather than squeezing three columns of sentences onto a phone screen.
- **Headings stand out.** Every H2 and H3 is a real heading, never a bold paragraph. If
  `brand-and-voice.md` says headings are bold on the user's site, write them that way.

## The "average of the internet" test

Before finishing, ask: could the reader get this same article by typing a one-line prompt
into ChatGPT or Google? If yes, it is not worth publishing. A draft that is just the
consensus, with no original data, POV, customer language, or specific example, has failed.
Push it back toward the proprietary inputs and the voice-of-customer material until it says
something only this user could say.

## Hard rules

- Never use em dashes. Use a comma, full stop, or colon.
- Never write a paragraph of more than three sentences.
- Never leave more than two paragraphs in a row without a heading, list, table, image or
  quote between them.
- Apply every rule and avoided-word from `projects/content-engine/your-setup/brand-and-voice.md`.

## Output

Write the full draft to `projects/content-engine/content/5-drafts/{slug}.md`. Hand it to `verify-claims` next.
