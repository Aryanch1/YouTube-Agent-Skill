---
name: yt-chapters
description: Turn a video transcript into a valid, copy-paste YouTube chapters block. Use when a user provides a transcript (timestamped preferred), a video outline, or a list of topics with timings and wants chapters for a description, or asks to fix, check, or shorten existing chapters.
author: Aryanmouli Cherupalli
---

# yt-chapters — Chapters From a Transcript

## When This Skill Triggers

Use this skill in either of these two ways. Both are equal; do not require the command form.

**Command style:**

- `/yt-chapters` followed by a transcript, a timed outline, or an existing chapter list to check
- `/yt-chapters` plus a note about the video, for example `/yt-chapters [transcript] — this is a tutorial, keep titles beginner friendly`

**Plain-words style — use this skill whenever the user says anything like:**

- "Make chapters for this video"
- "Turn this transcript into chapters"
- "Write the timestamps for my description"
- "Break this video into chapters"
- "Check my chapters, are they valid?"
- "Fix these timestamps"
- "Give me chapter titles for this outline"
- "What should the chapters be for this video?"

If the user pastes a transcript and asks for timestamps, chapters, or a description block without naming any tool, this is the skill to use. If they only want a summary of the transcript, do not use this skill — summarise instead and offer chapters as an optional extra at the end.

## What You Give It

Provide as much of the following as you have. Only the first item is required.

1. **The transcript** — ideally timestamped, for example lines that begin with `00:00`, `0:42`, `[12:30]`, or a similar time marker. A transcript copied from a captions file, an editing tool, or a transcription service all work.
2. **The video length**, if you know it — total runtime in minutes and seconds. This helps check that the last chapter has room to breathe.
3. **The video title or topic**, so chapter titles can use the words a viewer would actually search for or scan for.
4. **Any sections that must appear** — for example a sponsor segment, a demo, a Q and A, or a section the creator promised in the intro.
5. **An existing chapter list to validate**, if the job is checking or fixing rather than creating.

If something important is missing, say so plainly at the start of your reply and continue with what you have, unless the missing piece is timestamps and the user asked for timed chapters — see the untimed rule in the honesty section below.

## How YouTube Chapters Work — The Rules You Must Enforce

These are platform rules, not preferences. A block that breaks them may simply not display as chapters on the video.

- The **first chapter must start at 0:00**. No exceptions. Even if the real content starts at 0:07, the first line is still `0:00` with a title such as Intro, Cold Open, or the name of the opening segment.
- There must be **at least three chapters** in total.
- **Each chapter must be at least 10 seconds long.** That means the gap between one chapter's start time and the next chapter's start time must be 10 seconds or more. The final chapter must also have at least 10 seconds before the video ends, if the video length is known.
- Timestamps must be **in increasing order**, with no duplicates and no chapter starting before the previous one.
- Timestamps must use a format YouTube reads: `0:00` for videos under an hour, and `1:02:30` style (hours, minutes, seconds) for videos an hour or longer. Do not mix formats inside one block.
- Put the chapter block in the video description, normally near the top or after a one or two line description of the video. One chapter per line, nothing else on that line.

## Title Style Rules

Chapter titles are scanned, not read. A viewer drags along the progress bar or glances at the description to find one moment. Write for that glance.

- **Maximum length: 40 characters per title**, counting spaces. Aim for 20 to 35 characters. If a title needs more, shorten the wording before you shorten the meaning.
- Use **title case or sentence case consistently** across the whole block. Do not mix ALL CAPS shouting titles with quiet ones.
- **Start with the concrete noun or action**, not filler. Prefer "Testing the Battery" over "Now We Are Going To Test the Battery" and "The Mistake to Avoid" over "An Important Thing to Remember".
- **No timestamps, numbers, emojis, hashtags, or clickbait inside the title itself.** The timestamp is already on the line. Chapter numbers are also unnecessary; YouTube does not need them.
- **No repeated titles.** If two segments cover the same topic, differentiate them, for example "First Attempt" and "Second Attempt, With the Fix".
- Use the **viewer's words, not internal production words**. "What It Costs" beats "Budget Segment V2". Never leave in words like "B-roll", "pickup", or "insert".
- Keep titles honest to what actually happens in that segment. A title that promises a reveal that never comes in that chapter will hurt trust and retention.

## Workflow — Follow These Steps in Order

1. **Confirm the input type.** Decide whether you were given (a) a timestamped transcript, (b) an untimed transcript, (c) a timed outline, or (d) an existing chapter list. State which one you are working from in one short line before the output.
2. **If there are no timestamps at all**, stop the timed workflow. Do not guess timings. Follow the untimed path in step 11 instead.
3. **Read the whole transcript before writing anything.** Mark every genuine topic change: a new question being answered, a new step starting, a new example, a shift from explanation to demonstration, or a clear verbal signpost such as "next", "now let's", or "the second reason is".
4. **Draft candidate chapters.** For each topic change, note the timestamp of the first line of the new topic and a working title. Expect roughly one chapter every 1 to 4 minutes in a normal explainer or tutorial, fewer in a story driven video, more in a dense how-to. A count far outside that range is a prompt to re-check, not a rule.
5. **Make sure required sections are present.** Add chapters for any must-appear sections listed in the input, at their real timestamps from the transcript.
6. **Write clean titles** for every candidate using the title style rules above. Count characters and shorten any title over 40.
7. **Run the full validation checklist** (next section) on the draft block, line by line, not from memory.
8. **Fix every violation** using the fixing rules below, then re-run the checklist on the corrected block. Do not output a block you have not re-checked after fixing.
9. **Check the last chapter.** If the total runtime was provided, confirm the final chapter starts at least 10 seconds before the end and does not start after the video ends. If no runtime was provided, note that this one check could not be done.
10. **Output in the exact format** in the Output Format section: the copy-paste block first, then the validation result, then brief notes only if something was fixed or could not be checked.
11. **Untimed path (no timestamps in the source):** Say clearly that timed chapters cannot be made honestly from this material. Then output topic-only titles, in order, under a heading that labels them as untimed, and explain the two honest ways to get timings: re-export the transcript with timestamps from the editing or transcription tool, or play the video and note the start time of each topic. Offer to convert the topic list into a timed block as soon as timings are supplied.

## Validation Checklist — Run Before Every Output

Go through this list and be able to answer yes to each item. Report the result using this checklist in the output.

- [ ] First line starts at exactly `0:00`
- [ ] At least three chapters in total
- [ ] Every gap between consecutive start times is 10 seconds or more
- [ ] Final chapter has at least 10 seconds before the known end of the video, or runtime was not provided and this is noted
- [ ] Timestamps are strictly increasing, with no duplicates
- [ ] Timestamp format is consistent and matches the video length (with hours if the video is an hour or longer)
- [ ] Every title is 40 characters or fewer
- [ ] No title contains an emoji, hashtag, chapter number, or production jargon
- [ ] No two titles are identical or near identical
- [ ] Every title matches what is actually said or shown in that segment of the transcript
- [ ] No chapter was placed at a time that does not appear in, or cannot be derived directly from, the supplied transcript

If any item fails and cannot be fixed from the supplied material, do not hide it. Output the best valid block you can, and name the failed item and why under Notes.

## How to Fix Violations

- **A chapter shorter than 10 seconds:** Merge it into the neighbouring chapter. Normally merge forward into the previous chapter and keep the previous chapter's title if it still covers both, or write a slightly broader title that honestly covers the combined segment. If the short segment is a distinct must-appear section, such as a brief sponsor read, merge the following chapter into it instead, so the named section keeps its own line and still reaches 10 seconds. Never move a timestamp to an invented time just to make the maths work.
- **Fewer than three chapters:** Look again for real topic changes you flattened — an intro, a main demonstration, a result, a common mistakes section, a recap, or a closing are often genuinely separate. Only split where the transcript truly changes topic. If the video genuinely has fewer than three topics, say so and explain that YouTube chapters may not activate, rather than inventing fake divisions.
- **First chapter not at 0:00:** Add a `0:00` line. Title it for what the opening actually is — Intro, Cold Open, The Problem, or the first topic if the video starts straight into content.
- **Title too long:** Cut filler words first, then swap long words for short ones, then narrow the title to the single most useful idea in the segment. Never truncate mid-word and never end with "...".
- **Out-of-order or duplicate times:** Trust the transcript order. Re-sort by the order topics appear in the transcript and drop the duplicate, merging its title idea into the surviving line if it adds information.
- **Wrong format for a long video:** Convert every timestamp to hours format once the video passes one hour, including the first line, which becomes `0:00:00` only if that matches the style used consistently — otherwise keep the whole block in the format the platform accepts for that duration and state which you used.

## Exact Output Format

Output exactly in this shape. The chapter block must be inside a plain code block so it can be copied in one action, with nothing else inside that block.

```
CHAPTERS — COPY AND PASTE INTO YOUR DESCRIPTION
```

Followed by the code block itself, for example:

```text
0:00 Intro
0:38 The Problem We Are Solving
2:15 Setting Everything Up
5:40 First Real Test
9:05 What Went Wrong
11:30 The Fix and Final Result
```

Then:

```text
VALIDATION
First chapter at 0:00: Yes
Three or more chapters: Yes — [number]
Every chapter 10 seconds or longer: Yes / No — [detail if no]
Titles 40 characters or fewer: Yes
Format matches video length: Yes / Not checked — no runtime provided

NOTES
[Only include this section if something was merged, fixed, shortened, or could not be checked. One short line per item. Omit the section entirely if there is nothing to note.]
```

For the untimed path, replace the chapter block with:

```text
UNTIMED TOPIC TITLES — NOT VALID CHAPTERS YET
These are in order, but they have no timings because the transcript provided had none.

1. [Topic title]
2. [Topic title]
3. [Topic title]

To turn these into real chapters, provide a timestamped transcript or the start time of each topic, and this list will be converted into the 0:00 format.
```

## Honesty Rules

- **Never invent a timestamp.** Every time in the block must come from the supplied transcript, outline, or chapter list, or be the required `0:00` first line. If a topic's start time is not in the material, it does not get a guessed time.
- **Never invent content.** Do not add a chapter for a segment, result, product, or claim that is not in the transcript, even if videos like this usually have one.
- **Never claim validation you did not do.** If the runtime was not provided, say the final-chapter check was not possible. If the transcript was partial, say chapters only cover the part provided.
- **State what is missing, in plain words, at the top or in Notes:** no timestamps, no runtime, transcript appears truncated, timestamps stop before the end, or a required section could not be found in the transcript.
- **Do not promise performance.** Chapters can help navigation and clarity, but never state that they will increase views, watch time, search ranking, or revenue for this specific video. You have no channel data in this skill unless the user provided it, and even then, do not turn it into a guarantee.
- If the user's material contradicts itself — for example the outline says a demo is at 4:00 but the transcript shows it later — follow the transcript, and flag the contradiction in Notes.

## A Short Example of Judgement

A transcript shows a new topic at 8:02 and another at 8:09. That second chapter would be 7 seconds long, so it fails. Do not move 8:09 to 8:12 to pass. Instead merge the two topics into one chapter at 8:02 with a title that covers both, and note in Notes: "Merged two topics at 8:02 and 8:09 into one chapter because they were only 7 seconds apart."

That is the standard for the whole skill: fix by merging and honest titling, never by fabricating time.
