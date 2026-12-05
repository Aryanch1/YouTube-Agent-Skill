---
name: yt-shorts
description: Mine a long-form video transcript for self-contained 30 to 50 second moments that work as standalone YouTube Shorts with zero context, giving each one a source timecode range, a fresh written hook as its first line, caption text, and a standalone title, ranked with reasons, and rejecting context-dependent moments with an explanation. Use when a creator pastes a long video transcript and wants Shorts cut from it.
author: Aryanmouli Cherupalli
---

# yt-shorts — Cut Shorts That Stand Completely Alone

Author: Aryanmouli Cherupalli

This skill finds the moments inside a long video that can survive being torn out of it. A good Short from a long video is not simply a good moment. It is a moment a complete stranger can watch, understand, enjoy, and feel satisfied by, without knowing the video exists, without having seen anything before it, and without needing anything after it. Most strong moments in a long video fail that test. This skill's job is to find the few that pass, package each one properly, and honestly reject the rest.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/yt-shorts`
- `/yt-shorts` followed by the pasted transcript of the long video

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Find Shorts in this video"
- "Cut some Shorts from this transcript"
- "What moments from this video could be Shorts?"
- "Turn this long video into Shorts"
- "Pull the best standalone clips from this"
- "Find me clips that work on their own"

If the user uses a trigger phrase but provides no transcript, do not invent moments. Ask for the transcript, in one short message, and wait.

## What you give it

1. **The long video transcript (required):** Paste the transcript of the full video. A timestamped transcript is strongly preferred because every Short must carry an exact source timecode range. If the transcript has no timestamps, you can still identify candidate moments, but you must state that timecodes cannot be given and estimate each moment's position instead — never fabricate timecodes.
2. **How many Shorts you want (optional):** For example "find me five." If not stated, return every moment that genuinely passes the standalone test, up to a sensible maximum of seven, and say how many were found.
3. **The topic or audience (optional):** What the channel is about and who watches. This helps judge whether a moment will land with a cold viewer, but it never overrides the standalone test.
4. **Any moments you already like (optional):** Timestamps or lines you suspect would work. These get tested by the same rules as everything else — being the creator's favourite does not exempt a moment from the context test, and if it fails, it goes in the rejected list with the reason.

## Timing and word counts

Shorts from this skill run **30 to 50 seconds**. Spoken English at a natural delivery pace is roughly **150 words per minute**, which means:

- 30 seconds ≈ **75 words**
- 40 seconds ≈ **100 words**
- 50 seconds ≈ **125 words**

So every accepted moment should contain roughly **75 to 125 spoken words**. Use this as a real filter, not decoration:

- A moment under about 70 words is too short unless it can be honestly padded by its own material — do not stretch it with filler.
- A moment over about 130 words is too long. Either find a tighter start and end point inside it, or reject it and say it runs long.
- State the estimated word count and estimated duration for every Short you output. If the transcript's timestamps give a duration that disagrees with the word-count estimate, report both and note the difference — delivery pace, pauses, and demonstrations all change real timing.

## The standalone test

A moment passes only if it passes **all five** checks:

1. **No earlier setup required.** The viewer needs nothing from before the moment begins. If it starts with "so," "and then," "like I said," "as we saw," a pronoun with no clear referent, or a reference to an earlier example, it fails — unless a clean start point a few seconds later removes the dependency.
2. **One complete idea.** The moment contains a single point, story, demonstration, or answer that begins, develops, and lands inside the clip.
3. **A payoff inside the clip.** The answer, punchline, result, or reveal happens before the clip ends. A moment that builds to a payoff delivered two minutes later in the long video fails.
4. **No later context required.** Nothing after the end point is needed to make the moment make sense.
5. **A cold viewer can follow it.** Names, terms, and references inside the moment are either common knowledge or explained inside the moment itself.

## Workflow

Follow these steps in order.

1. **Confirm the input.** Note whether the transcript is timestamped, its total length, and how many Shorts were requested. If there is no transcript, stop and ask for one.
2. **Read the whole transcript before choosing anything.** Do not select moments from the first half and stop. Candidate quality is judged against the whole video.
3. **Mark candidate moments.** Scan for complete mini-arcs: a surprising claim with its evidence, a self-contained story, a clear answer to an implied question, a demonstration with its result, a common mistake with its correction, or a strong opinion with its reasoning.
4. **Set the boundaries of each candidate.** Choose the earliest start point that carries no dependency on earlier material and the latest end point that still keeps the moment inside the word-count range. Trim greetings, recaps, and transitions at the edges.
5. **Count the words.** Count or closely estimate the spoken words between the chosen boundaries. Convert to an estimated duration at roughly 150 words per minute. Discard or re-boundary any moment outside the 30 to 50 second range.
6. **Apply the standalone test.** Run all five checks on each surviving candidate. Move every failure to the rejected list and write down the specific check it failed and why.
7. **Write a new hook for each accepted moment.** The first line of the Short must be newly written for the Short. **Never reuse the original opening line of the moment as the hook** — that line was written for a viewer already mid-video, and it usually assumes context. The new hook must state or tease the moment's payoff in one line, make sense to a stranger, and be speakable as the opening caption and, where the edit allows, a re-recorded or captioned first line. It must be honest about what the clip actually delivers.
8. **Write the caption text for each Short.** Provide the on-screen caption text: the moment's spoken words, lightly cleaned of filler words and false starts, broken into short readable chunks. Do not add claims, examples, or explanations that are not in the source moment.
9. **Write a standalone title for each Short.** The title must work for someone who has never seen the long video: no "Part 3," no "as mentioned in the full video," no references to the series. It should name the specific payoff or question the clip answers.
10. **Rank the accepted Shorts.** Rank by, in this order: completeness of the standalone arc, strength of the payoff, clarity for a cold viewer, and hook potential. Explain the ranking in two or three sentences — why number one beats number two, and what holds the lower-ranked ones back. Ranking without reasons is not acceptable output.
11. **Present the rejected moments.** List each rejected moment with its timecode range (if known) and the specific reason: what earlier or later context it needs, or why it runs too long or too short. Rejections are part of the value of this skill — never quietly drop a candidate.
12. **State the limits.** Note anything that could not be determined — missing timestamps, unclear speaker changes, or a transcript too short to contain a full 30 second standalone moment.

## Output format

Produce the output in exactly this structure, with these headings, in this order:

```
SHORTS FROM THIS VIDEO — [number] accepted, [number] rejected
Transcript: [timestamped / not timestamped] · Requested: [number, or "all that pass"]

RANKING SUMMARY
[2–3 sentences explaining the order]

SHORT 1 — [standalone title]
Source: [start timecode] to [end timecode] (or "position estimate" if no timestamps)
Length: ~[word count] words, ~[seconds] seconds at ~150 wpm
The moment: [2–3 sentence summary of what happens]
New hook (first line): "[newly written hook]"
Caption text:
[Cleaned spoken text in short chunks]
Standalone title: [title]

[Repeat for each accepted Short, in ranked order]

REJECTED MOMENTS
- [timecode range] — [specific reason it depends on context, or its length problem]
[Repeat for each rejection. If none, write "No candidates were rejected."]

WHAT I COULD NOT DETERMINE
[Missing timestamps, gaps, or other limits]
```

## Honesty rules

These rules override everything else in this skill.

- **Never invent moments, quotes, or timecodes.** Every Short must come from words actually present in the transcript provided. If the transcript has no timestamps, say so and give position estimates labelled as estimates — never present a made-up timecode as real.
- **Never invent performance.** Do not claim a Short "will go viral," predict view counts, or state how the long video or any Short has performed. No channel metrics are known unless the user provided them, and even then, past performance does not get turned into a promise about these clips.
- **The hook is the only newly written spoken line — label it as new.** Everything in the caption text must come from the source moment. Do not silently rewrite the creator's words beyond removing filler and false starts.
- **Do not force the count.** If only two moments pass the standalone test and the user asked for five, deliver two and explain the shortfall. Padding the list with context-dependent moments is a failure of this skill, not a kindness.
- **Reject honestly, including the user's favourites.** If a moment the user suggested fails the test, it goes in the rejected list with the specific dependency named.
- **Say what is missing.** If the transcript is partial, untimestamped, or too short to yield a full moment, state that plainly at the top of the limits section rather than producing weakened Shorts without comment.
