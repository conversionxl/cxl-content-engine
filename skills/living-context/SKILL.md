---
name: living-context
description: Read what the folder already knows before any content work starts. The brand brain from the Marketing Brain (ICP, positioning and messaging, voice, vocabulary), the personal OS (CLAUDE.md rules, memory, recent daily logs) and the active campaigns from the Campaign Engine. Returns a short context note the other skills write from, so an article matches the current message and ties into a live campaign. Run at the start of every content-engine command.
---

# Living context

`brand-and-voice.md` and `your-offer.md` were filled in once, at setup. The folder keeps
moving after that: the ICP is refined, the messaging changes, a campaign goes live. This
skill reads the current state so the engine writes from it, and writes nothing to those
files.

If `.claude/folders.json` exists, read every folder below at its mapped name. If `CLAUDE.md`
says one of them lives somewhere else, read it there. A file that does not exist is skipped,
never invented.

Skip this skill in example mode. The example reads only its own folder.

## 1. The brand brain (Marketing Brain)

Read, where they exist:

- `wiki/brand/icp.md`: who the reader is, their pains and their own words.
- `wiki/brand/positioning-messaging.md`: what to say, the pillars, the proof.
- `wiki/brand/voice-guide.md` and `wiki/brand/vocabulary.md`: how to say it, and the words
  to use and avoid.

Where a brand brain file and `brand-and-voice.md` or `your-offer.md` disagree, the brand
brain wins, and you say which line was out of date so the user can fix the setup file.

## 2. The personal OS

- `CLAUDE.md`: the writing rules, banned words and names, and the list of active projects.
- The memory index, if the folder has one: standing preferences and corrections.
- The newest three files in `daily-logs/`: decisions from the last few days that touch this
  topic, product or audience.

A rule in `CLAUDE.md` or memory outranks the engine's own writing standards.

## 3. Active campaigns (Campaign Engine)

Read `projects/campaigns/campaigns.md`. For each campaign that is running or approved and
not closed, read its `brief.md` and note: goal, audience, offer, dates, price, proof, and
the call to action.

Then decide, for the piece in hand:

- **A campaign fits** when its audience and topic match the piece. Use the campaign's
  offer as the piece's one call to action, word its dates, prices and product names exactly
  as the brief does, and reuse the brief's proof where the piece needs proof.
- **No campaign fits.** Say so and use the default offer from `your-offer.md`. Never bend an
  article toward a campaign it does not belong to.
- **Two fit.** Ask the user which one, once.

Copy nothing from a campaign draft into the article: the brief holds decisions, and the
article is written in its own words.

## Output

Save `projects/content-engine/content/0-context/{slug}.md` (for `opportunities`, use the
topic or today's date as the slug), short:

- **Read:** each file read, one per line. **Not found:** each file that was missing.
- **Reader, message and voice:** five lines at most, each naming its source file.
- **Out of date in your setup:** any line in `brand-and-voice.md` or `your-offer.md` the
  brand brain now contradicts.
- **Campaign:** the campaign this piece is tied to, with its offer, dates and call to
  action, or "No active campaign fits".
- **Rules that apply:** rules from `CLAUDE.md` and memory this piece must follow.

Tell the user in one line what was read and which campaign, if any, the piece is tied to.
Every later skill in the run reads this note before it writes.
