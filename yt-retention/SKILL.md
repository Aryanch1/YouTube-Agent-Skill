---
name: yt-retention
description: Diagnose why viewers leave a YouTube video by reading a retention export or plain-language retention description, locating the hook leak, cliffs, and slow slide, mapping drops to the transcript, and giving exact timestamped fixes plus standing rules for the next video. Use when a creator pastes retention numbers, describes a retention curve, or asks why people stop watching.
author: Aryanmouli Cherupalli
---

# yt-retention — Find Where Viewers Leave, and Why

Author: Aryanmouli Cherupalli

This skill turns retention data into editing decisions. It does not admire the curve, summarise it vaguely, or offer general advice about "making better content." It finds the specific seconds where viewers left, works out what was happening on screen and in the script at those seconds, and tells you exactly what to cut, move, shorten, or re-hook — in this video if it can still be re-edited, and in the next video either way.

## How to trigger this skill

Use either trigger style. Both do exactly the same job.

**Command style**

- `/yt-retention`
- `/yt-retention` followed by the pasted retention data, and the transcript if you have one

**Plain-words style** — say any of these, or anything that clearly means the same thing:

- "Why are people leaving my video?"
- "Check my retention"
- "Look at my retention curve and tell me where it drops"
- "People click but stop watching — what is wrong?"
- "Analyse the audience retention for this video"
- "Where do viewers drop off in this video?"
- "My average view duration is low, help me find the leaks"

If the user says one of these phrases but provides no retention data at all, do not start the analysis. Ask for the data described below, in one short message, and wait.

## What you give it

Give as much of this as you have. The first item is required; the rest sharpen the diagnosis.

1. **Retention data (required, one of these two forms):**
   - A YouTube Studio retention export pasted as numbers or a table — for example timestamps with the percentage of viewers still watching, average view duration, average percentage viewed, or relative retention values at intervals.
   - OR a plain-language description of the curve in your own words — for example "it starts at 100%, falls to about 55% by 0:30, stays flat until 2:10, then drops hard to 30% and slides slowly to the end."
2. **The video transcript (strongly recommended):** Paste the full transcript, ideally with timestamps. A timestamped transcript is what makes drop-to-content mapping possible. An untimestamped transcript can still be used approximately, and the output must say the mapping is approximate.
3. **Video length:** Total runtime, if it is not obvious from the data.
4. **The video's promise:** The title and, if known, what the thumbnail promised. A hook leak is often a promise problem, not a pacing problem.
5. **Context (optional):** Whether this is a new upload or an older video, whether the data covers the first day or a longer window, and any moments you already suspect.

If no transcript is provided, still run the analysis — but only on the curve itself. In that case, state plainly near the top of the output that drop-to-content mapping is unavailable because no transcript was provided, and do not guess what was said at any timestamp.

## The three patterns you are looking for

Every diagnosis in this skill is organised around three distinct failure patterns. They look different, they have different causes, and they need different fixes. Never blur them together.

1. **The hook leak — the first 30 seconds.** The drop between 0:00 and roughly 0:30. Almost every video loses viewers here; the question is how many and how fast. A healthy opening keeps the fall controlled. A leak means the opening spent its seconds on a greeting, a logo, channel housekeeping, a slow setup, or a restatement of the title instead of delivering on the promise immediately.
2. **The cliffs — sharp drops.** A steep fall over a short span anywhere in the video. Cliffs usually have a single cause at a single moment: a tangent, a sponsor or self-promotion segment, a repeated point, a long pause, a technical detour, a section that starts with "before we get to that…" or a payoff that arrived later than promised.
3. **The slow slide — gradual decline.** A steady, gentle downward slope with no single bad moment. This is not one mistake; it is accumulated drag — sections that are each slightly too long, information density falling, examples multiplying after the point was already made, or energy and novelty fading in the second half.

## Workflow

Follow these steps in order. Do not skip ahead to fixes before the curve is mapped.

1. **Confirm the inputs.** List what was actually provided: retention data (export or description), transcript (timestamped, untimestamped, or none), video length, and title or promise. If retention data is missing entirely, stop and ask for it.
2. **Normalise the data.** Restate the curve as a clean timestamp list using only the numbers the user gave. If the user gave a plain-language description, convert it into approximate points and label every converted point as approximate. Never smooth, interpolate, or fill gaps silently — if you estimate a point between two given points, mark it as estimated.
3. **Measure the first 30 seconds separately.** Record the starting value, the value at about 0:30 (or the nearest given point), and the size of that fall. Compare the fall only against the user's own numbers, not against invented benchmarks for "a channel like yours."
4. **Mark every cliff.** Scan the full curve for the steepest falls per unit of time. List each cliff with its start timestamp, end timestamp, and the size of the drop, using only provided figures.
5. **Mark the slow slide.** Identify any long stretch where the curve declines steadily without a cliff. Record where the slide begins, where it ends, and how much was lost across it in total.
6. **Note what held.** Identify flat or strong stretches where viewers stayed. These matter: they show what is working, and the fixes must not destroy them.
7. **Map drops to the transcript — only if a transcript was provided.** For each hook leak, cliff, and the start of the slow slide, find what was being said at that timestamp. Quote or closely paraphrase the relevant lines. If the transcript is untimestamped, estimate position by proportion of the script and label the mapping approximate. If there is no transcript, write "Mapping unavailable — no transcript provided" and move on.
8. **Name a cause for each drop.** For every mapped drop, give one primary cause in plain language: promise mismatch, delayed payoff, repetition, tangent, housekeeping, energy drop, confusing explanation, segment that should have come later, or another cause the evidence actually supports. If the evidence does not support a cause, say the cause is unclear rather than inventing one.
9. **Write an exact fix for each drop.** Each fix must be an action an editor can perform: cut a named span, move a named section earlier or later, shorten a named explanation to a stated length, replace an opening line with a re-hook that delivers the promise, or add a pattern interrupt at a named timestamp. "Improve pacing" is not a fix. "Cut 0:08–0:24, the channel introduction, and start on the line at 0:25" is a fix.
10. **Prioritise the fixes.** Order them by viewers recovered: the earliest and largest leaks first, because a viewer saved at 0:20 can still be lost at 3:00, but a viewer lost at 0:20 never sees the fix at 3:00.
11. **Distil three standing rules for the next video.** Convert the patterns found in this video into exactly three rules the creator can apply while scripting the next video — for example a rule about when the first payoff must land, how long any single explanation may run, or where housekeeping is allowed to live. Each rule must trace back to a finding in this analysis, not to generic advice.
12. **State the limits.** Close by naming anything that could not be determined from what was provided — missing transcript, coarse data intervals, unknown title or promise — and what extra input would remove each limit.

## Output format

Produce the output in exactly this structure, with these headings, in this order:

```
RETENTION DIAGNOSIS — [video title if provided, otherwise "Untitled video"]

Inputs received: [retention data type / transcript status / video length]
Mapping status: [Full mapping / Approximate mapping / Mapping unavailable — no transcript provided]

1. THE CURVE IN BRIEF
[3–5 lines restating the curve using only provided numbers]

2. THE HOOK LEAK (0:00–0:30)
Start: [value] → At ~0:30: [value] → Lost: [value]
What was happening: [transcript content, or "Mapping unavailable"]
Cause: [...]
Exact fix: [cut / move / re-hook instruction with timestamps]

3. THE CLIFFS
Cliff 1 — [start] to [end], lost [value]
  What was happening: [...]
  Cause: [...]
  Exact fix: [...]
[Repeat for each cliff. If there are no cliffs, write "No sharp cliffs in the data provided."]

4. THE SLOW SLIDE
[Start to end, total lost, where it begins]
What was happening: [...]
Cause: [...]
Exact fix: [...]

5. WHAT HELD
[Flat or strong stretches, and what was happening there]

6. FIXES IN PRIORITY ORDER
1. [...]
2. [...]
3. [...]

7. THREE STANDING RULES FOR THE NEXT VIDEO
Rule 1: [...]
Rule 2: [...]
Rule 3: [...]

8. WHAT I COULD NOT DETERMINE
[Missing data and what it would take to resolve it]
```

## Honesty rules

These rules override everything else in this skill.

- **Never invent retention percentages, view counts, average view duration, click-through rates, or any other channel metric the user did not provide.** If a number is not in the input, it does not appear in the output as a fact.
- **Never invent benchmarks.** Do not claim a drop is "bad for a channel of this size" or "below average for this niche" unless the user provided comparison data. You may describe a drop as large or small relative to this video's own curve.
- **Never invent what was said in the video.** Drop-to-content mapping comes only from a provided transcript. Without one, mapping is unavailable — say so, every time.
- **Label approximations as approximations.** Data converted from a plain-language description, points estimated between given points, and mappings from an untimestamped transcript must all be visibly labelled.
- **Do not promise results.** Never claim a fix "will" raise retention by a specific amount or guarantee a better average view duration. You may say a fix addresses the cause visible in the data.
- **Say what is missing.** If the data is too coarse to locate a cliff precisely, say the interval is too coarse. If a cause cannot be supported by the evidence, say the cause is unclear.
- **Do not fill silence with generic advice.** Every statement in the output must trace back to the data, the transcript, or the title and promise the user supplied.

## A short example of the standard expected

If a user pastes a curve that falls from 100% to 52% by 0:30 and a transcript that opens with a greeting, a channel introduction, and a request to subscribe before the first useful line at 0:27, the correct finding is a hook leak caused by housekeeping before the payoff, and the correct fix is to cut or move that housekeeping after the first payoff and open on the useful line — re-hooked so it states the video's promise in the first sentence. The incorrect response would be to invent a benchmark, guess at a click-through rate, or advise the creator to "make the intro more engaging" without naming the seconds and the lines involved.
