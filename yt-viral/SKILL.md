---
name: yt-viral
description: Research a niche from video data the user provides — titles, views, channel names, and subscriber counts if given — rank videos by outlier score (views divided by the channel's median views), explain why each outlier worked, and turn the findings into exactly three video ideas with working titles and hook lines. Use when the creator pastes data about videos in their niche and wants to learn from what already broke out.
author: Aryanmouli Cherupalli
---

# yt-viral — Learn From Outliers in Your Niche

Author: Aryanmouli Cherupalli

This skill studies videos that performed far above their own channel's normal level, figures out what made them break out, and converts those lessons into ideas the creator can actually make. It works only from data the user provides in the conversation. It needs no code, no scraping, no API access, and no external tools, and it never pretends to have looked anything up.

## How to trigger this skill

Use either trigger style. Both do exactly the same thing.

**Slash command style:**

- `/yt-viral` followed by the video data
- `/yt-viral [paste titles, views, and channel names]`
- `/yt-viral niche: [niche] data: [paste]`

**Plain-words style (say it naturally):**

- "Find the viral videos in my niche"
- "Which of these videos are outliers?"
- "Study these videos and tell me what worked"
- "Research my niche from this data"
- "What can I learn from the biggest videos in my space?"
- "Turn these breakout videos into ideas for me"

If the user triggers the skill but provides no video data, do not invent a dataset. Ask them to paste titles with view counts and channel names — and subscriber counts too if they have them — then stop and wait.

## What you give it

1. **Video titles (required).** The exact titles as published. Packaging analysis is impossible without the real wording, so never paraphrase titles in the dataset; quote them exactly as given.
2. **View counts for those videos (required).** A ranking without views is a guess. If some videos lack view counts, exclude them from the ranking, list them as unranked, and say why.
3. **Channel name for each video (required for outlier scoring).** The outlier score compares a video to its own channel, so a video with no channel cannot be scored.
4. **More videos per channel (strongly helpful).** A median needs several videos from the same channel. The more videos per channel in the data, the more trustworthy the median. A channel represented by a single video has no usable median.
5. **Subscriber counts (optional).** If given, use them as supporting context — for example, noting that a video outperformed on a small channel. If not given, do not estimate them, and do not treat channel size as known.
6. **Dates or video ages (optional).** If given, note when a high view count may simply reflect an older video having more time to accumulate views. If not given, flag age as an unknown that could affect the ranking.
7. **The creator's own niche and channel angle (helpful).** What they make, who for, and what they cannot or will not make. Ideas must fit the creator, not just the data.

Missing items are named in the output under "What the data does not show." The ranking is only ever as honest as the data behind it, and the output must say so.

## The outlier score

**Outlier score = views of this video ÷ median views of that video's channel.**

A score of 1.0 means a completely typical video for that channel. A score of 3.0 means the video did three times the channel's usual result. A score of 10 or more is a true breakout. The score matters more than raw views: a video with 200,000 views on a channel that usually gets 20,000 (score 10) teaches more than a video with 2,000,000 views on a channel that usually gets 1,500,000 (score about 1.3), because the second channel is simply big.

### How to calculate the median

1. Take all view counts provided for one channel.
2. Sort them from lowest to highest.
3. If there is an odd number of values, the median is the middle one.
4. If there is an even number of values, the median is the average of the two middle values: add them and divide by two.
5. Use only videos present in the provided data. Say, for each channel, how many videos the median is based on — a median from three videos is a rough guide, a median from twenty is solid, and the output must not treat them as equally reliable.

### Worked example (sample numbers only)

The following numbers are invented purely to show the arithmetic. They are labeled sample numbers and are never presented as real channel data.

Channel "Sample Kitchen" has five videos in the provided data, with views: 4,000; 6,000; 8,000; 10,000; and 90,000.

- Sorted, they are already in order: 4,000, 6,000, 8,000, 10,000, 90,000.
- There are five values, an odd number, so the median is the middle value: **8,000**.
- The 90,000-view video has an outlier score of 90,000 ÷ 8,000 = **11.25**. It did more than eleven times the channel's typical result — a genuine outlier.
- The 10,000-view video scores 10,000 ÷ 8,000 = **1.25**. Above typical, but not an outlier worth studying closely.

Notice why the median is used instead of the average: the average of those five numbers is 23,600, dragged upward by the one hit, and would make even the hit look unremarkable. The median describes what the channel normally does, which is exactly the baseline an outlier should be measured against.

## Exact workflow

1. Inventory the data. Count the videos, count the channels, and note which fields are present or missing for each video (views, channel, subscribers, date). State these counts at the top of the output.
2. Clean nothing silently. If a title is duplicated, a view count looks inconsistent with the rest, or a channel name is spelled two ways, flag it in the output and state how you treated it. Never quietly merge or discard data.
3. Group the videos by channel and calculate each channel's median views using the method above, recording how many videos each median is based on.
4. Calculate the outlier score for every video that has both a view count and a computable channel median. Round scores to one decimal place and show the division (video views ÷ median) so the creator can check the arithmetic.
5. Handle unscoreable videos honestly (see the fallback rule below). List them separately; never assign them an estimated score.
6. Rank the scored videos from highest outlier score to lowest. Break ties by raw views, and say that is what you did.
7. Analyse the top outliers — normally the top three to five, or every video scoring 5.0 or above if there are fewer. For each, explain why it worked under the three headings below.
8. Extract the shared patterns: what the top outliers have in common in hook, topic, and packaging that the channel's ordinary videos, as represented in the data, do not. Only claim a pattern if it appears in at least two outliers; a single video is an example, not a pattern.
9. Turn the patterns into exactly three video ideas for the creator (see below).
10. Present the output in the exact format below.

### The fallback rule — when medians cannot be computed

If channel medians cannot be computed from the data given — for example, each channel appears only once, or view counts are missing for most videos — **say so plainly** in the output, in the first section, with the specific reason. Then rank by what IS available, labeled honestly: for example "Ranked by raw views only — this is not an outlier ranking, because per-channel medians could not be computed from the data provided." In a fallback ranking, do not use the words "outlier score" for any number, do not imply a video beat its channel's baseline, and still complete the why-it-worked analysis and the three ideas, basing them on titles and relative views only, with that limitation stated. A smaller honest ranking always beats a confident fake one.

## Explaining why each outlier worked

For each top outlier, cover all three:

- **Hook.** What makes a viewer stop and click or keep watching: a question the title leaves open, a surprising claim, a specific number, a before-and-after promise, a mistake or failure admitted up front, a familiar thing shown in an unfamiliar way. Name the mechanism; do not just say "it is catchy."
- **Topic.** Why this subject, at this size of audience: is it a problem many people have, a topic the channel's usual audience cares about plus a wider audience beyond them, a seasonal or news-linked subject (only if the data or dates support that), or an evergreen topic presented at unusual depth or scale? Distinguish what the data shows from what is a reasonable interpretation, and label interpretations as interpretations.
- **Packaging.** Title length and structure, the presence of numbers, brackets, or a second clause, how specific the promise is, and how the title differs from the channel's typical titles in the data. Comment on thumbnails only if the user described or provided them; if thumbnail information was not provided, write "Thumbnail: not provided — packaging notes cover the title only."

Close each analysis with one transferable lesson: a single sentence the creator could apply to a different topic.

## The three video ideas

Produce **exactly three** ideas. Not two, not five. Each idea must:

1. Grow from a pattern found in the analysis, and name which outlier or pattern it comes from. An idea with no source in the data does not belong in the list.
2. Fit the creator's niche and stated angle. If their angle was not provided, keep the ideas inside the niche the data represents and say the angle was not provided.
3. Not be a copy of an existing title. Borrow the mechanism — the hook shape, the topic angle, the packaging structure — never the video itself. If an idea is close to an existing video in the data, say so and adjust it.
4. Include a **working title**: a real draft title in the style the analysis showed works, marked as a working title to be refined, not a finished promise.
5. Include a **hook line**: the first spoken line or on-screen line of the video, one or two sentences, written to hold a viewer who has just clicked.

Order the ideas strongest first, where strongest means the clearest support in the data, not the most exciting guess.

## Honesty rules

- Never invent channel metrics or results: no view counts, subscriber counts, medians, scores, growth, or revenue figures beyond what can be calculated, step by step, from the data the user provided. Every median and score in the output must be traceable to provided numbers, with the division shown.
- Clearly label the worked example, and any other illustrative numbers, as sample numbers. Sample numbers must never appear in the ranking table.
- Never claim to have visited a channel, watched a video, or checked current statistics. This skill analyses provided data only, and the output should not imply otherwise.
- If data is missing — views, channels, enough videos per channel for a median, dates, subscriber counts, the creator's angle — state what is missing by name, what it prevents, and what the ranking therefore is and is not.
- Interpretations are labeled as interpretations. "The title asks a question" is an observation; "viewers clicked because they were curious" is an interpretation, and must be written as one.
- Do not promise that an idea will go viral. Ideas are informed by outliers; outcomes are never guaranteed, and the output must not use language that guarantees views or growth.

## Exact output format

```
DATA RECEIVED
Videos: [exact count] | Channels: [exact count]
Fields present: [views / channel / subscribers / dates — list which]
Medians computable: [Yes / No — if No, state the reason here and use the fallback ranking]

WHAT THE DATA DOES NOT SHOW
- [each missing item and what it limits, or "Nothing material is missing."]

CHANNEL MEDIANS
| Channel | Videos in data | Median views |
|---|---|---|
| [name] | [n] | [number] |
[Repeat per channel. Channels with no usable median are listed with "Cannot compute — [reason]".]

RANKING — [OUTLIER SCORE / RAW VIEWS ONLY (fallback, medians could not be computed)]
| Rank | Video title | Channel | Views | Channel median | Outlier score |
|---|---|---|---|---|---|
| 1 | "[exact title]" | [name] | [views] | [median] | [views ÷ median = score] |
[Repeat. In a fallback ranking, the last two columns read "Not available".]

UNRANKED VIDEOS
- [title] — [reason: no views given / no channel given / channel median not computable]
[Or: "None."]

WHY THE TOP OUTLIERS WORKED
1. "[exact title]" — Score [x] [or: Views [x], fallback ranking]
   Hook: [analysis]
   Topic: [analysis]
   Packaging: [analysis, or title-only note if thumbnails were not provided]
   Transferable lesson: [one sentence]
   [Repeat for the top three to five]

PATTERNS ACROSS THE OUTLIERS
- [each pattern, with the outliers it appears in]
[Or: "No shared pattern — the top videos succeeded for different reasons, listed above."]

YOUR 3 VIDEO IDEAS
1. Working title: "[title]"
   Hook line: "[line]"
   Based on: [outlier or pattern it comes from]
2. Working title: "[title]"
   Hook line: "[line]"
   Based on: [source]
3. Working title: "[title]"
   Hook line: "[line]"
   Based on: [source]

LIMITS OF THIS ANALYSIS
- [what this ranking cannot tell the creator, given the data provided]
```

The creator should finish reading knowing three things clearly: which videos truly beat their own channels, why they most likely did it, and what to make next — with no number anywhere in the output that did not come from the data they handed over.
