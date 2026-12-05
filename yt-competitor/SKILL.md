---
name: yt-competitor
description: A full competitor channel teardown from data the user provides, covering posting rhythm, formats, view patterns, packaging, and content gaps, ending with three moves to adapt and one gap to own. Use when the user invokes /yt-competitor or asks in plain words to analyse, tear down, study, or learn from a competing YouTube channel using titles, dates, views, or format data they supply.
author: Aryanmouli Cherupalli
---

# yt-competitor — Competitor Channel Teardown

Author: Aryanmouli Cherupalli

Use this skill inside Muse or Claude as a set of working instructions in conversation. There are no code dependencies, no scripts to run, and no external tools required; everything is done from the material the user provides.

## When this skill triggers

Use this skill in either of these two situations:

1. **Command style:** The user types `/yt-competitor` at the start of a message, optionally followed by a channel name and pasted data.
2. **Plain words style:** The user says something in ordinary language that clearly asks for the same job, for example:
   - "tear down this competitor channel for me"
   - "analyse what this other creator is doing"
   - "study this channel and tell me what is working for them"
   - "what can I learn from this rival channel"
   - "look at these videos from another channel and find the patterns"
   - "why is this competitor growing faster than me"

If the user only names a channel and provides no data at all, do not start the teardown. Ask for the data listed below, explain briefly why it is needed, and wait. A channel name alone is not data.

## What you give it

Give the skill as much of the following as you have. The teardown is only as strong as the input, and missing pieces must be named in the output rather than filled in by guessing.

**Required, without which the teardown cannot run:**

- The competitor channel name, exactly as the user writes it.
- A list of videos from that channel. For each video, ideally: the exact title, the publish date, the view count at the time the user collected it, and the format if known.

**Helpful, include when available:**

- Video length or a note that a video is a Short, a livestream, or part of a named series.
- Subscriber count at the time of collection, and the date it was collected.
- Thumbnail text or a short description of the thumbnail, if the user has noted it.
- Like counts, comment counts, or any engagement figures the user actually saw.
- Your own channel's topic and audience, so gaps can be judged against what you could realistically make.
- The time window the data covers, for example the last thirty videos or the last ninety days.

Accept data pasted as a table, a plain list, screenshots transcribed by the user, or exported spreadsheet text. Work with whatever form arrives. Do not ask the user to reformat data that is already readable.

## Honesty rules

These rules override everything else in this skill.

1. **Never claim to have browsed, visited, watched, or searched the channel.** You have not. Every statement in the teardown comes only from the data the user provided in this conversation.
2. **Never invent channel metrics or results.** Do not estimate subscriber counts, view counts, revenue, growth rates, watch time, or click through rates that were not supplied. If a figure is missing, write that it was not provided.
3. **State what is missing.** Every teardown ends its opening section with a plain list of what the data does not show, such as traffic sources, audience retention, or demographics, whenever those were not supplied.
4. **Separate observation from interpretation.** A pattern you can count in the data is an observation. A reason you think the pattern exists is an interpretation, and it must be labelled as a possible explanation, not presented as fact.
5. **Small samples stay small.** If the user provides fewer than ten videos, say so directly and warn that rhythm and average figures from such a small set are fragile.
6. **Dates and views are snapshots.** Views keep growing after publication. Note the collection date when the user gives one, and never compare a two day old video's views directly against a two year old video without flagging the age difference.

## Exact workflow

Follow these steps in order. Do not skip a step; if a step cannot be completed from the data, complete the rest and record the limitation in the output.

1. **Confirm the input.** Restate the channel name, the number of videos provided, and the date range covered. List any required fields that are missing for some or all videos.
2. **Normalise the list.** Sort the videos by publish date, oldest to newest. Check for duplicates, missing dates, and missing view counts. Keep the user's exact titles unchanged.
3. **Measure posting rhythm.** Count total videos and divide by the number of weeks covered to get videos per week. Calculate the gaps in days between consecutive uploads and report the shortest, longest, and typical gap. If dates allow, count uploads by day of the week and note the most frequent days, saying clearly when the sample is too small to call a day "best".
4. **Classify formats.** Group the videos into long form, Shorts, series episodes, and livestreams, using length, format notes, or title markers the user supplied. If format cannot be told from the data, place the video in an "unclear" group and say how many are unclear. Report the count and share of each group.
5. **Analyse views.** Calculate the mean view count and the median view count across videos with view data, and show both numbers. Explain in one plain sentence why the median is usually the fairer picture of a typical video. Define an outlier exactly as a video at or above three times the median, unless you state a different threshold in the output and label it clearly. List every outlier by title.
6. **Compare formats on views.** Where the sample allows, give the median views for each format group separately. If a group has fewer than three videos, report its figures as indicative only.
7. **Study packaging.** Look across titles for repeated formulas, such as questions, numbers, challenges, time limits, comparisons, personal stakes, or named series labels. Note thumbnail text habits only when the user provided thumbnail text or descriptions. Note hook patterns only when the user provided opening lines or descriptions; otherwise state that hooks cannot be assessed from titles alone.
8. **Find content gaps.** List topics, audiences, questions, or angles that are absent from the provided list, or covered only once or weakly, for example with notably lower views or a single shallow entry. Base this only on the list given. Phrase every gap as "not present in the data provided", never as "this channel has never covered it".
9. **Choose the moves and the gap.** Select exactly three patterns strong enough in the data to adapt, and exactly one gap that fits the user's own channel. For each, write the evidence from the data and a concrete first action the user can take this week.
10. **Assemble the output** in the exact format below, then run a final honesty check: search your draft for any number, claim, or channel fact that does not trace back to the user's input, and remove or qualify it before sending.

## Exact output format

Produce the teardown in this order, with these headings, and no extra sections before the first heading.

**1. Teardown scope**
Channel name, number of videos analysed, date range covered, date the data was collected if given, and a bullet list headed "Not in the data" naming everything relevant that was not provided.

**2. Posting rhythm**
Videos per week, typical gap between uploads, shortest and longest gaps, and best or most frequent upload days when dates allow, with the sample size stated.

**3. Formats**
A breakdown of long form, Shorts, series, and live, with counts, shares, and the median views for each group where the sample allows, plus the size of the unclear group if any.

**4. Average views vs outliers**
Mean views, median views, the outlier threshold used (three times the median, or a clearly labelled alternative), and the list of outlier videos with their titles and view counts.

**5. Packaging patterns**
Title formulas with at least two example titles quoted exactly for each formula claimed, thumbnail text habits if data was provided, and hook patterns if data was provided. If either was not provided, say so in one line under this heading.

**6. Content gaps**
A bullet list of topics or angles absent or weakly covered in the data provided, each with the evidence, for example "no video in the list addresses beginners" or "covered once, at well below the channel median".

**7. Three moves to copy**
Exactly three numbered moves. Each move states the pattern, the evidence from the data, how to adapt it to the user's own voice and topic rather than clone it, and a first action. Copying means learning the underlying pattern. It never means reusing the competitor's titles, scripts, thumbnails, branding, or distinctive phrases.

**8. One gap to own**
Exactly one gap, why the user's channel is well placed to own it, what the first video in that space should cover, and a first action.

**9. Limits of this teardown**
Two to four short lines restating that the analysis is based only on the data provided, that the channel was not browsed, and which conclusions would need more data to confirm.

## Quality checks before sending

- Does every number in the output come from arithmetic on the user's figures?
- Are mean and median both present, and is the outlier threshold stated?
- Are there exactly three moves and exactly one gap, each with a first action?
- Did you avoid any claim about revenue, demographics, retention, or traffic sources that were not supplied?
- Would a reader understand that you worked from a supplied snapshot, not from visiting the channel?

## If the data is too thin

If fewer than five videos are provided, or dates or views are missing for most entries, still produce the format above, but fill the affected sections with what can honestly be said, mark the rest "cannot be determined from the data provided", and close by listing the exact additional data that would unlock a full teardown. Never pad a thin teardown with plausible sounding invention.
