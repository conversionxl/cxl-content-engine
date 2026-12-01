---
description: Find what to write or update next. Reads your Search Console data, what your audience asks in search, communities and reviews, your customers' own words and your competitors' coverage, and returns one ranked list with the command to run for each item. Usage: /content-engine:opportunities [topic or notes]
argument-hint: [example] [topic to focus on, or notes]
---

Find the next pieces worth making for: **$ARGUMENTS**

## First, check the setup

Run `bash "${CLAUDE_PLUGIN_ROOT}/plugin/setup.sh" "<this folder's absolute path>"`. It never
overwrites a file, and prints where the engine folder is and whether personalisation is done.

- If it prints `Personalisation: NOT DONE`, STOP. Tell the user to run `/content-engine:setup`
  first, and why: the engine will not rank topics against placeholder brand data. Do not continue.
- If `.claude/folders.json` exists, every `projects/content-engine/...` path in this command and
  in the skills it invokes is read and written under the engine folder the script printed.

## Then, read the living context

Unless this is an example run, invoke the `living-context` skill before anything else. It
reads the brand brain (ICP, positioning and messaging, voice, vocabulary), the personal OS
(`CLAUDE.md`, memory, recent daily logs) and the active campaigns, and saves a short context
note. Every skill below reads that note first. If the piece fits a live campaign, the
campaign's offer is its one call to action.

## Example mode

If the first word of the input is `example`, this run is on **Acme Deals**, a fictional brand
that is already set up. Run the setup script with `example` as a second argument:
`bash "${CLAUDE_PLUGIN_ROOT}/plugin/setup.sh" "<this folder's absolute path>" example`

- The script prints `Example folder:`. For this whole run, every `projects/content-engine/...`
  path in this command and in the skills it invokes is read and written under that folder
  instead (`.../example/your-setup/`, `.../example/inputs/`, `.../example/content/`). Tell each
  skill so when you invoke it.
- Ignore the `Personalisation:` line. The example needs no setup, and never reads or changes
  the user's own setup or content.
- Open with one line: "Running on Acme Deals, a fictional brand. Nothing here touches your
  own setup."
- Take `example` off the input, then parse the rest as usual. Where this command expects a
  published URL, example mode takes a slug and reads
  `content/8-publish/{slug}.md` in the example folder as the published article.
- The Search Console export in the example is made up. Label any figure from it "dummy
  data" in the output. Web search results are real: keep the two apart.
- Every next-step command you print carries `example` as its first word, and names a
  published article by its slug, not its URL
  (`/content-engine:update-pipeline example "still-using-it-in-six-months"`). If the example
  folder has no file for a slug, say so.
- Nothing is published and no CMS is asked about.

## Parse the input

- Anything the user typed is the **topic or steering**: a topic to focus on, a product to
  favour, things to leave out.
- With no input, use the main topics in `projects/content-engine/your-setup/brand-and-voice.md`.

## Say what will run

Before starting, tell the user in a short list which of the four sources below will run and
which will be skipped, with the reason (Search Console not connected and no export, no
voice-of-customer files). Then start. Do not wait for an answer.

## Run these skills, saving each output

For each step, **invoke the named skill with the Skill tool** (each is listed as
`content-engine:<name>`). Do not perform the step from memory. Never skip the saves.

1. **search-console-opportunities** (only if Search Console is `on` in `data-sources.md`, or
   an export is in `projects/content-engine/inputs/search-console/`)
   -> `projects/content-engine/content/opportunities/search-console-{date}.md`
2. **trend-signals** (search questions, communities, reviews)
   -> `projects/content-engine/content/opportunities/trends-{topic-slug}-{date}.md`
3. **voice-of-customer-mining** (only if `projects/content-engine/inputs/voice-of-customer/`
   holds files other than the read-me) -> `projects/content-engine/content/0-voice-of-customer/`
4. **content-gap-analysis**, then **keyword-prioritization**
   -> `projects/content-engine/content/keyword-ideas.csv`

## Merge into one list

Write `projects/content-engine/content/opportunities/{date}.md`:

1. **Do these first:** the top five, each with the exact command to run.
2. **The full list,** 20 rows at most:

   | Opportunity | Type | Evidence | Our angle | If AI answers it | Why now | Next step |
   |---|---|---|---|---|---|---|

   - **Type** is one of: new article, refresh, title fix, repurpose.
   - **Evidence** names the source and its numbers or links (Search Console figures, the
     threads, the review theme, the customer quote, the competitor page).
   - **Our angle** names what the user has that the pages ranking now do not: their own
     data, a customer quote from the voice-of-customer files, a point of view from
     `brand-and-voice.md`, a method from `your-offer.md`. If there is none, write "none
     found". Do not invent one.
   - **If AI answers it** says whether an AI answer shows for the query (from the keyword
     tool's results-page features, or one web search), and how the piece still earns a
     visit or a citation: a tool, original data, a comparison, a worked example. "Not
     checked" is allowed. A guess is not.
   - **Next step** is the command:
     `/content-engine:blog-pipeline "..."`, `/content-engine:update-pipeline "url"`, the
     `title-and-meta` skill, or `/content-engine:repurpose "slug"`.

3. **What was skipped** and what connecting it would add.

**How to rank:** an item backed by two sources outranks one backed by one. A topic close to
what the user sells outranks a bigger generic one. A fix to a page that already ranks
outranks a new page, when both serve the same topic. Merge duplicates: the same topic found
in Search Console and in a community thread is one row with two pieces of evidence.

## Strategy gate

Run the **quality-gate** skill, gate `strategy`, on each of the top five, one at a time.
This is the check that the list fits what the user sells and rests on evidence, before
anything is written.

- Add a **Check** column to "Do these first" and to the full list: Ready, Needs a look or
  Needs fixing. Rows outside the top five say "not checked".
- Show one combined result for the five, in the skill's format: what needs fixing, what is
  worth a look, what is good.
- **Then stop and ask:** approve the list, update it, or stop. Do not suggest a pipeline to
  run until the user approves.
- **On update,** edit the list (fill a missing angle, check for an AI answer, reorder, drop
  an item the user rejects), then run the gate again on the items that changed.
- **Stamp the list.** The status block at the top of the list says which round it is, what
  was edited after each check, and whether the user approved it. Anyone opening the file
  must be able to tell whether it changed after the gate.
- An item that needs fixing stays in the list, below the items that passed, with the reason.
  Do not drop it without the user's say.
- If gates are off in `quality-gates.md`, skip this section and say so in one line.

## When done

Once the user has approved the list, show the top five with their commands, and point to the file. Ask which one to
start. Do not start a pipeline unasked.

Follow the data-source toggles. Use a figure only from a page or file you opened, never from a search result summary. Never invent a volume, a position, a quote or a thread: if a
number cannot be retrieved, leave it blank and say so. Never use em dashes.
