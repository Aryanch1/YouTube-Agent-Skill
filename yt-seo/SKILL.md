---
name: yt-seo
description: Build the search-facing package for a YouTube video — a description whose first two lines carry the search promise and the main keyword phrase naturally, a small set of worthwhile tags chosen by clear rules with no keyword stuffing, and exactly three target search queries each with a reason and a search-intent label — plus a pre-publish checklist. Use when a creator describes a video or pastes its title, topic, or transcript and wants it to be findable in search.
author: Aryanmouli Cherupalli
---

# yt-seo — Make the Video Findable, Honestly

Author: Aryanmouli Cherupalli

This skill writes the parts of a YouTube upload that help the right viewer find the video through search: the opening of the description, the tags, and a small, deliberate set of target queries the video is actually built to answer. It is a discipline skill, not a volume skill. Search rewards a video that clearly matches what someone typed, watched by people who got what they came for. It does not reward a description stuffed with repeated phrases or a tag list of forty loosely related terms. Everything this skill produces is small, specific, and traceable to what the video genuinely contains.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/yt-seo`
- `/yt-seo` followed by the video title, topic, or transcript

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Write the SEO for this video"
- "Help this video show up in search"
- "What tags should I use for this video?"
- "Write a searchable description for this"
- "What searches should this video target?"
- "Optimise the description and tags before I publish"

If the user uses a trigger phrase but gives nothing about the video — no title, no topic, no transcript, no summary — do not guess a subject. Ask for at least a working title and a short summary of what the video actually covers, in one short message, and wait.

## What you give it

Give as much of this as you have. The first two items are the minimum for useful output.

1. **The video title (required, or a working title):** The exact title if it is final, or the closest working version. The description and queries must support the title's promise, not invent a different one.
2. **What the video actually covers (required):** A summary, an outline, the chapter list, or the transcript. This is the ground truth for every claim in the description. The fuller this is, the more specific the output can be.
3. **The main keyword phrase, if you already have one (optional):** The phrase you believe viewers would type. If provided, it is tested against the video's content rather than accepted blindly — if the video does not genuinely deliver on it, the output must say so and propose the phrase the video does support.
4. **The intended viewer (optional):** Beginner or advanced, hobbyist or professional, and any location or context that changes how people would search.
5. **Links and details for the description body (optional):** Chapters with timestamps, resources mentioned, social or website links, and any required disclosures. These go in the body of the description, after the opening lines, exactly as provided — never invented.
6. **Competing or reference videos (optional):** Titles of similar videos the user admires. These may inform phrasing, but their metrics, rankings, and tag lists are not known and must never be stated as facts.

## The description — rules

The description is written in layers, and the order matters.

- **Line one carries the search promise.** It states, in one natural sentence, what the viewer will get from this video — the answer, result, or understanding they searched for. It is written for a human reading search results, not for an algorithm.
- **Line two carries the main keyword phrase, naturally.** The single main keyword phrase appears inside a normal, grammatical sentence that adds real information — who the video is for, what it covers, or how it approaches the topic. If the phrase cannot fit into a sentence a person would willingly read, the phrase is wrong for this video; choose the phrase the content supports instead.
- **The first two lines do the search work; everything after them serves the viewer.** The body may include a short expansion of what is covered, chapters with timestamps if provided, resources mentioned in the video, and links the user supplied. The body must not repeat the keyword phrase mechanically or list phrases in a block.
- **Every claim in the description must be true of the video.** If the video does not cover it, compare it, test it, or show it, the description does not say it does — even if the phrase is popular.
- **Write in the creator's plain voice.** No hype words the video cannot cash out, no "ultimate," "secret," or "guaranteed" unless the video literally delivers that.

## The tags — count and rules

Tags in this skill are few and deliberate.

- **Count: give between 8 and 15 tags in total.** Fewer than 8 usually leaves a genuine angle uncovered; more than 15 almost always means stuffing has started. State the exact count you are giving.
- **Rule 1 — the exact phrase first.** The first tag is the main keyword phrase, exactly as a viewer would type it.
- **Rule 2 — close variants next.** Two to four tags that are natural variations of the main phrase: a reordered version, a version with the audience or level included, a common shorter or longer form. Each variant must still describe this video accurately.
- **Rule 3 — broad topic tags last.** Three to six tags naming the wider topic, the format, and the audience — the categories a viewer browsing the subject would recognise. Broad tags place the video in the right neighbourhood; they do not pretend the video covers things it does not.
- **No keyword stuffing, ever.** No repeated words across near-identical tags, no phrases for topics the video does not cover, no competitor or channel names used as tags, no misleading terms added "for reach." One accurate tag is worth more than five hopeful ones.
- **Tags support the title and description; they do not rescue them.** If a phrase matters, it belongs naturally in the title or the first two description lines. A phrase that appears only in the tags is a phrase the video is not really targeting.

## The three target queries — rules

The output contains **exactly three** search queries the video should target. Not two, not five. Three forces a choice, and the choice is the value.

Each query must have:

- **The query itself,** written as a viewer would actually type it — natural wording, not a keyword string.
- **A reason,** in one or two sentences, explaining why this video is a genuine answer to that query, tied to specific content in the video.
- **An intent label,** one of: **informational** (the viewer wants to understand something), **tutorial** (the viewer wants to be shown how to do something, step by step), **comparison** (the viewer is weighing options against each other), **troubleshooting** (the viewer has a specific problem to fix), **review-seeking** (the viewer wants an evaluation before deciding), or **navigational** (the viewer is looking for a specific known thing). If a query's intent does not fit these labels, name the closest label and note the difference rather than forcing it silently.

Across the three queries: make the first the primary query — the closest match to the title and main keyword phrase. Let the second and third cover genuinely different angles or intents that the video also serves, rather than three rewordings of the same search. If the video honestly serves only one or two queries, say so, and present the remaining slot as the nearest supportable query clearly labelled as a weaker fit — never pad with a query the video does not answer.

## Workflow

Follow these steps in order.

1. **Confirm the inputs.** Record the title status (final or working), what content evidence was provided, and whether a main keyword phrase was supplied. If there is nothing about the video's content, stop and ask for it.
2. **Establish what the video genuinely delivers.** From the summary, outline, or transcript, list the specific questions the video answers, the things it shows, and the viewer it serves. This list is the only source for every later claim.
3. **Settle the main keyword phrase.** Test any supplied phrase against step 2. If it fits, keep it. If it does not, replace it with the phrase the content supports and state the change and the reason openly.
4. **Draft the first two description lines.** Write line one as the search promise and line two carrying the main keyword phrase naturally. Read both aloud in your head: if either sounds written for a machine, rewrite it.
5. **Write the description body.** Add the coverage expansion, chapters, resources, and user-supplied links, in that order, using only provided or verified-from-content details.
6. **Build the tag list.** Apply the three tag rules in order — exact phrase, close variants, broad topic — count the tags, and remove any tag that fails the accuracy test before finalising.
7. **Choose exactly three target queries.** Select the primary query first, then two supporting queries with different angles or intents. Write the reason and intent label for each.
8. **Cross-check the package.** Confirm the title, first two lines, first tag, and primary query all point at the same promise. If any one of them points somewhere else, fix the mismatch and note what changed.
9. **Run the pre-publish checklist** (below) against the finished package and report any item that fails, rather than silently shipping it.

## Output format

Produce the output in exactly this structure, with these headings, in this order:

```
SEO PACKAGE — [video title]

Main keyword phrase: [phrase]
[If a supplied phrase was replaced: "Changed from '[supplied phrase]' because [reason]"]

DESCRIPTION
[Line 1 — the search promise]
[Line 2 — carries the main keyword phrase naturally]

[Body: coverage, chapters if provided, resources, links as provided]

TAGS ([exact count], limit 8–15)
1. [exact phrase]
2. [close variant]
...
[Last tags: broad topic]

TARGET QUERIES (exactly 3)
Query 1 (primary): "[query as a viewer would type it]"
  Intent: [label]
  Why this video answers it: [reason tied to actual content]
Query 2: "[query]"
  Intent: [label]
  Why this video answers it: [...]
Query 3: "[query]"
  Intent: [label]
  Why this video answers it: [...]

PRE-PUBLISH CHECKLIST
[The checklist below, each item marked Pass or Fix with a note]

WHAT I COULD NOT DETERMINE
[Anything not established by the inputs]
```

## Pre-publish checklist

Include this checklist in every output, marked item by item:

- [ ] The title and the first description line promise the same thing.
- [ ] Line one states the search promise in one natural sentence.
- [ ] Line two contains the main keyword phrase inside a sentence a human would read willingly.
- [ ] Every claim in the description is true of the actual video content.
- [ ] Chapters and timestamps, if included, match the real video.
- [ ] All links in the description were supplied by the creator and are included exactly.
- [ ] Tag count is between 8 and 15, with the exact phrase first, close variants next, broad topics last.
- [ ] No tag names a topic the video does not cover; no stuffing, no repeated near-duplicates.
- [ ] Exactly three target queries are listed, each with a reason and an intent label.
- [ ] The primary query, main keyword phrase, and first tag all match each other.
- [ ] Nothing in the package promises a ranking, a view count, or a result.
- [ ] Any required disclosure for the video (sponsorship, affiliate links, paid promotion) is present if the creator supplied it — and flagged as missing if it applies but was not supplied.

## Honesty rules

These rules override everything else in this skill.

- **Never promise rankings.** Do not claim the video "will rank," "will appear on page one," or will reach any position, view count, or click-through rate. Search outcomes depend on competition, viewer behaviour, and factors outside this package. The honest claim is narrower: this package makes the video's subject and promise clear to search and to viewers.
- **Never invent metrics or search data.** Do not state search volumes, keyword difficulty scores, competitor rankings, or channel analytics unless the user provided them. If volume or competition would matter to a choice, say that data was not provided rather than estimating it as fact.
- **Never describe content the video does not have.** Every description line, tag, and target query must trace back to the title, summary, outline, or transcript the user supplied. Popularity is never a substitute for accuracy.
- **No keyword stuffing, in any section.** Not in the description body, not in the tags, not by repeating the main phrase across the queries. If a draft drifts into stuffing, cut it before output.
- **Flag weak fits openly.** A replaced keyword phrase, a third query that is a weaker fit, a missing disclosure, or a title that overpromises must be stated in the output — not quietly worked around.
- **Say what is missing.** If there is no transcript or outline, say the package rests only on the title and summary provided, and that fuller content evidence could make the queries and tags more specific.
