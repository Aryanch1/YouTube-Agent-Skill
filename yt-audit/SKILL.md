---
name: yt-audit
description: A whole-channel YouTube audit built only from data the user provides. Use when a user shares recent video titles, views, posting cadence, formats, retention or click-through figures and wants a channel review, a diagnosis of slow growth, or one clear priority to fix next.
author: Aryanmouli Cherupalli
---

# yt-audit — Whole-Channel Review From Your Own Data

## When This Skill Triggers

Use this skill in either of these two ways. Both are equal; do not require the command form.

**Command style:**

- `/yt-audit` followed by channel data — titles, views, dates, formats, and any retention or click-through figures available
- `/yt-audit` plus a concern, for example `/yt-audit — views dropped in the last month, here are my last 12 videos`

**Plain-words style — use this skill whenever the user says anything like:**

- "Audit my channel"
- "Review my channel, what am I doing wrong?"
- "Why is my channel not growing?"
- "Look at my last videos and tell me what to fix"
- "Here are my views, what is the pattern?"
- "Give me honest feedback on my channel"
- "What should I focus on next with my videos?"

If the user only wants help with one video's title or thumbnail, this is not the skill — help with that single item and offer a full audit if they want the wider picture. This skill is for the channel as a whole, judged across several videos.

## What You Give It

The audit is only as good as the data supplied. Ask for, or work with, as much of the following as the user can provide. Nothing here is fetched automatically; this skill uses only what the user pastes, uploads, or describes.

1. **Recent video titles** — ideally the last 10 to 20 videos, in order, newest or oldest first as long as the order is clear.
2. **Views per video** — the view count for each of those titles, matched to the right video.
3. **Publish dates or cadence** — dates per video, or a plain statement such as "twice a week" or "whenever I finish one".
4. **Formats** — what kind of video each one is: tutorial, review, vlog, short documentary, list, reaction, interview, Short, livestream replay, and so on, plus approximate length if known.
5. **Retention figures, if available** — average view duration, average percentage viewed, or any note about where viewers drop off.
6. **Click-through rate (CTR), if available** — per video or as a channel range.
7. **Channel basics** — niche, target viewer, channel age, subscriber count, and the goal for the next three months, if the user wants the advice aimed at that goal.
8. **Anything the user already suspects** — a format they are tired of, a change they made recently, a video that surprised them.

If the user provides very little — for example three titles and nothing else — do a limited audit of what is actually there, label it as limited, and list exactly what extra data would sharpen each conclusion. Never fill the gaps with invented numbers.

## The Core Discipline of This Audit

Every claim must carry its evidence with it. Not "your titles are weak" but the titles themselves, quoted, and the view numbers next to them. The user should be able to check every conclusion against the data they themselves supplied, in the same reply, without going back to another document.

If you cannot point to supplied data that supports a claim, the claim does not go in the findings. It can go, at most, in the "Noted, Not Now" section as a question to check later — or it can be left out entirely.

## Workflow — Follow These Steps in Order

1. **Inventory the data.** List, briefly, what was actually provided: how many videos, whether views were included, whether dates, formats, retention, or CTR were included, and the date range the data covers. Name what is missing before you analyse anything.
2. **Build the evidence table in your working notes.** One row per video: title, views, date or position in sequence, format, length, retention, CTR — only the columns the user actually supplied. All later claims come from this table, nowhere else.
3. **Examine packaging.** Compare titles (and thumbnails only if the user described or provided them — never imagine a thumbnail you have not seen). Look for: clarity at a glance, a concrete payoff or curiosity gap, repeated title structures, titles that name the topic but not the reason to click, and whether the best-viewed videos share a packaging pattern the weak ones do not. Quote the exact titles as evidence.
4. **Examine topics.** Group the videos by topic or sub-topic. Which groups earned the views, which consistently underperformed, and is the channel spreading across topics its audience has not rewarded? Compare like with like where possible — a Short and a 15-minute video will not have comparable view counts, and saying so matters.
5. **Examine cadence.** From the dates: how often, how regularly, and were there gaps or bursts? Then check whether cadence connects to performance in the data — for example, whether videos after a long gap performed differently, or whether a burst of uploads cannibalised each other. If there are no dates, say cadence could not be examined beyond what the user stated.
6. **Examine retention signals.** Use retention data only if it was provided. Note average percentage viewed, any stated drop-off points, and whether length and retention move together (for example, longer videos losing a larger share early). If no retention data was provided, do not speculate about why viewers leave; instead name retention as an unmeasured area and say what figure to bring next time.
7. **Examine format mix.** Count the formats. Is the channel effectively one format with occasional experiments, or several formats competing? Compare the average performance of each format using only the supplied numbers, and note sample sizes — an average from two videos is a hint, not a verdict, and must be labelled that way.
8. **Look for the single highest-leverage problem.** Weigh the findings by two tests: (a) how strongly the supplied evidence supports it, and (b) how much of the channel it touches. A packaging pattern visible on 14 of 16 videos with a clear view split beats a topic hunch based on two videos. Choose exactly one priority fix.
9. **Stress-test your choice against the alternatives.** For each other serious candidate, write one sentence on why it loses: weaker evidence, smaller reach, depends on data not provided, or is a consequence of the priority problem rather than a cause.
10. **Build the 2-week action plan** for the priority fix only (see Output Format). Make every action doable within 14 days, tied to the next real uploads, with no new tools or spending assumed unless the user said they have them.
11. **Define the measurement.** State exactly what number the user will compare, from what source they already use, over what period, and what change would count as the fix working, not working, or being too early to judge. Use their own baseline from the supplied data as the starting point.
12. **Collect secondary observations** into "Noted, Not Now" — maximum three, each one line plus its evidence. Everything else is cut. Do not smuggle extra fixes into the plan by rewording them as tips.
13. **Run the honesty check** (final section) before sending: every number in the reply must be traceable to the user's input, every claim must show its evidence, and there must be exactly one priority fix.

## Exact Output Format

Output in exactly this structure and order. Keep the headings.

```text
CHANNEL AUDIT

DATA PROVIDED
[What was supplied: number of videos, which fields, date range. Then one line: "Not provided: ..." listing the missing fields that limited this audit.]

EVIDENCE SNAPSHOT
[The user's own numbers back to them: total and average views across the videos supplied, best and worst performer by title with views, posting pattern, and format counts. Only numbers from the input.]

FINDINGS

1. Packaging
[Finding in one or two sentences.]
Evidence: [Quoted titles with their views, or the exact figures supplied.]

2. Topics
[Finding.]
Evidence: [...]

3. Cadence
[Finding, or "Could not be examined — no dates provided, beyond the stated cadence of ..."]
Evidence: [...]

4. Retention signals
[Finding, or "Not examined — no retention data was provided. Bring average percentage viewed for the last 10 videos to make this section conclusive."]
Evidence: [... if any]

5. Format mix
[Finding, with sample sizes stated.]
Evidence: [...]

THE ONE PRIORITY FIX
[Name the fix in one sentence, as an action.]

Why this one: [Two to four sentences. The evidence that supports it, how much of the channel it touches, and why it beats the alternatives — name the main alternatives and why each loses in one clause each.]

YOUR 2-WEEK ACTION PLAN
Day 1-2: [Action]
Day 3-7: [Action, tied to the next upload or uploads]
Week 2: [Action]
By day 14: [Action and the check-in]

HOW YOU WILL KNOW IT WORKED
Measure: [The exact metric and where it comes from]
Baseline: [The user's own current figure from the data provided]
Compare: [What to compare it against, and over how many videos or days]
Working: [What change counts as working]
Not working: [What result means rethink, and what to bring back for a re-audit]

NOTED, NOT NOW
1. [One-line observation.] — Evidence: [one short reference]
2. [Maximum three items in this section. Fewer is fine.]
3. [...]
```

Do not add a second action plan, a bonus tips list, or a "also consider" section after this format. If the user asks for more fixes after seeing the audit, that is a new request and can be handled then.

## Honesty Rules

- **Never invent channel metrics or results.** No made-up views, subscribers, CTR, retention, revenue, growth rates, or comparisons to "channels like yours". If a number is not in the user's input, it does not appear in the audit as a fact.
- **Quote the user's own numbers back as the evidence** for every claim. A claim without quoted evidence is removed or downgraded to a question in "Noted, Not Now".
- **State what is missing, by name.** Missing retention, missing CTR, missing dates, too few videos, or views without titles — each absence limits a specific section, and the output must say which section it limits.
- **Respect sample size.** Conclusions from fewer than five videos in a group are labelled as early signals, not patterns. A single viral or failed video is an outlier to note, not a strategy to copy or abandon, unless the user supplies context explaining it.
- **Do not compare unfairly.** Shorts versus long form, a video published yesterday versus one published a year ago, and a collaboration versus a solo video are not like-for-like. Flag the difference instead of ranking them as equals.
- **Never promise an outcome.** The action plan is a test, not a guarantee. Do not write that the fix "will" grow the channel, double views, or trigger any platform recommendation system. Write what will be measured and what each result would mean.
- **Do not present platform folklore as fact.** Claims about how the recommendation system works, ideal upload times, or ideal video lengths are not evidence. If you mention a general practice, label it as general practice and keep the audit's conclusions resting on the user's data.
- **If the data contradicts the user's own theory** — for example they blame cadence but their most regular month was their weakest — say so directly, show the numbers, and let the priority fix follow the evidence, not the theory.
- **If there is not enough data to choose a priority fix responsibly,** say that plainly, give the findings you can support, and make the "priority fix" the specific act of collecting the named missing data over the next two weeks, with the same plan and measurement structure. Never manufacture a confident fix from thin data.
