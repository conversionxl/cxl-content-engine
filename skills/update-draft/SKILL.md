---
name: update-draft
description: Consolidate the three update audits into a single revised article, in the user's voice, preserving what worked and changing only what the audits and guidance call for.
---

# Update draft

Bring the audits together into one clean, refreshed article. This is where the update
actually happens.

## Input

- Original article: `projects/content-engine/content/updates/1-extracted/{slug}.md`
- Guidance: `projects/content-engine/content/updates/0-guidance/{slug}.md`
- Claims audit: `projects/content-engine/content/updates/2-update-claims/{slug}.md`
- Product audit: `projects/content-engine/content/updates/3-update-product-mentions/{slug}.md`
- Topic gaps: `projects/content-engine/content/updates/4-update-topic-gaps/{slug}.md`
- Answer engine audit: `projects/content-engine/content/updates/6-aeo/{slug}.md` (what AI answers cover and cite on this topic, and what they get wrong about the brand)
- The user's voice: `projects/content-engine/your-setup/brand-and-voice.md` and `projects/content-engine/your-setup/voice-examples/`
- Any steering the user gave the update pipeline.

## Approach

**If `voice-examples/` holds no articles** (only its read-me): check whether
`brand-and-voice.md` points to examples kept somewhere else, and read those. If there are
none to read, write from the rules in `brand-and-voice.md`, and say so in one line at the
end of the output: "No voice examples were read, so this follows the written rules only."
Never say the piece matches examples you did not read.


1. Start from the original. Preserve what works: its voice, structure, and the parts the
   guidance marked do-not-touch.
2. Apply the accepted claim swaps, with their sources linked.
3. Add the product mentions where they were proposed, in context.
4. Write the new sections for the topic gaps, matching the article's existing voice so the
   seams do not show.
5. Keep the reader's existing experience intact where you can. This is a refresh, not a
   rewrite, unless the guidance says otherwise.

## Hard rules

- Match the user's voice from their examples.
- Never use em dashes. Never add an unsourced stat.
- Apply the layout rules in the `draft` skill ("Lay it out for a phone") to every section
  you write or touch: a short intro, paragraphs of two to three sentences, never more than two paragraphs in a row, two-column
  tables. Where the original breaks them, propose the fix in the preview instead of leaving it.

## Output

Write the revised article to `projects/content-engine/content/updates/7-updated-draft/{slug}.md`. Hand it to
`update-preview` so the user can see exactly what changed.
