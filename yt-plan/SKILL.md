---
name: yt-plan
description: Plan one week of YouTube content around the hours the creator actually has — one anchor video, one cheap video, and three Shorts — with a time budget per piece broken into script, film, edit, and package, a day-by-day schedule table, and rules for shrinking the plan or carrying work over. Use when the creator states their available hours and wants a realistic week, not a wish list.
author: Aryanmouli Cherupalli
---

# yt-plan — A Week Planned Around Your Real Hours

Author: Aryanmouli Cherupalli

This skill builds a one-week content plan that fits the time the creator genuinely has, instead of a plan that looks good and collapses by Wednesday. Every plan contains the same five pieces — one anchor video, one cheap video, and three Shorts — each with an honest time budget, placed on specific days. It needs no code, no calendar software, and no external tools. Everything comes from what the user states in the conversation.

## How to trigger this skill

Use either trigger style. Both do exactly the same thing.

**Slash command style:**

- `/yt-plan` followed by your available hours
- `/yt-plan I have 10 hours this week`
- `/yt-plan 8 hours, evenings only, anchor topic is [topic]`

**Plain-words style (say it naturally):**

- "Plan my YouTube week"
- "I have six hours this week, what should I make?"
- "Make me a content plan for this week"
- "Plan my videos around my schedule"
- "What can I realistically film this week?"
- "Help me plan my anchor video and some Shorts"

If the user triggers the skill but does not state how many hours they have, ask for that one number first and stop. The whole skill depends on it, and guessing it produces exactly the kind of plan this skill exists to prevent. Also ask, in the same message, which days they can work and whether any day is completely off, then wait.

## What you give it

1. **Available hours this week (required).** A single honest number, or a per-day breakdown if they know it ("two hours Monday, three on Saturday"). Use the stated total as a hard ceiling. Never plan more hours than the user states — not "just a little over," not by rounding up, not by assuming they will find extra time.
2. **Available days and constraints (helpful).** Which days they can work, which are blocked, deadlines such as a sponsor date or a video tied to an event, and limits like "no filming after 9 pm" or "I can only film at weekends."
3. **Topics or ideas in progress (helpful).** An anchor topic they already want, half-finished videos, footage already shot, or ideas they are choosing between. If they give none, propose topics in plain terms and label them as suggestions to confirm, not decisions made for them.
4. **What already exists (helpful).** A script drafted, footage filmed, a thumbnail done. Work that already exists changes the budget: do not charge the plan again for finished stages.
5. **Format facts (helpful).** Typical video length, whether Shorts are filmed separately or cut from long videos, and whether anyone helps with editing. Help changes what is cheap; if no help is mentioned, assume the creator does everything alone.

If something is missing, name it under "Assumptions and missing information" in the output. In particular, if topics were not provided, say the topics are placeholders the creator should swap, and keep the time structure, which is the real value of the plan.

## The five pieces

**1. The anchor video.** The week's main long-form video: the one most likely to bring in new viewers or satisfy existing ones. It gets the largest share of hours and the best filming slot — the day and time when the creator has the most energy and the fewest interruptions, as far as their stated constraints allow. It is scheduled first; everything else fits around it.

**2. The cheap video.** A long-form or mid-length video that is deliberately inexpensive to make: one setup, little or no new filming complexity, a format the creator already knows — for example a reaction to their own past work, a Q and A built from real viewer questions, a screen-only walkthrough, an update, a list read to camera, or footage that already exists. Cheap means cheap in hours, not low in care: it still gets a real title, a real thumbnail decision, and a proper edit pass, just budgeted smaller.

**3. Three Shorts.** Three vertical short videos. Prefer, in order: cut-downs of the anchor video (cheapest, because the footage exists), cut-downs of the cheap video, then standalone Shorts filmed in one batch in a single sitting. Batching is mandatory in the plan: all standalone Short filming happens in one block, never scattered across three days.

## Time budgets

Every piece gets a budget broken into the same four stages:

- **Script** — outline, talking points, or full script, plus any research the creator said the piece needs.
- **Film** — setup, recording, and teardown.
- **Edit** — cutting, captions, music, and export.
- **Package** — title, thumbnail, description, and scheduling the upload.

Rules for budgets:

1. The four stages for each piece must add up to that piece's total, and all five piece totals must add up to no more than the user's stated hours. Show the arithmetic; do not hide it.
2. Leave a buffer. Plan at most 90 percent of the stated hours and label the remainder "Buffer / overrun." If the stated hours are very small (under 3), plan at most 85 percent, because fixed setup costs eat a larger share. If the arithmetic cannot fit five pieces inside the ceiling, shrink using the shrinking rules below — never solve it by quietly exceeding the ceiling.
3. Never budget zero for package. An unpackaged video is an unfinished video.
4. A Short cut from existing footage gets a small film budget of zero, stated as zero — do not invent filming time for footage that already exists, and say why it is zero.
5. Budgets are estimates based on the creator doing the work alone unless they said otherwise. Label them as estimates.

## Exact workflow

1. Record the stated hours, available days, blocked days, and deadlines exactly as given. Restate them at the top of the output so the creator can correct a misreading before following the plan.
2. Fix the five pieces: choose or confirm the anchor topic, the cheap format, and the three Shorts (noting which are cut-downs and which are standalone). If topics were not provided, propose one sensible set and label it as proposed.
3. Draft the four-stage budget for each piece. Add up each piece, then add up the week.
4. Check the total against the ceiling. If it exceeds the planned share (90 percent, or 85 percent for very small weeks), apply the shrinking rules in order until it fits. If it is far under, do not invent extra work to fill it — note the spare capacity and suggest, as an option only, using it to get ahead on next week's anchor script.
5. Build the day-by-day schedule table. Place the anchor's filming on the strongest available slot. Batch Shorts filming. Put editing after filming for each piece, packaging last for each piece, and never schedule packaging for the same hour block as filming unless the creator said they work that way. Respect every blocked day: a blocked day gets no tasks, written as "Off — nothing scheduled."
6. Write the publish order: which piece goes live on which day, based on the schedule. If the creator gave no posting preferences, spread the five pieces across the week and label the days as suggested.
7. Write the carry-over list for anything already in progress that this plan deliberately does not finish, using the carry-over rules.
8. Present the output in the exact format below.

## Shrinking rules — when hours are cut

Apply these in order when the user reduces their hours, mid-conversation or in a later week. Do not skip steps, and never shrink by making every stage slightly worse.

1. **Cut the third Short first**, then the second. Keep at least one Short, preferably a cut-down of the anchor, because it costs the least.
2. **Convert the cheap video to a cheaper format** — for example from filmed to screen-only, or from new footage to existing footage — before cutting it entirely.
3. **Trim the anchor's edit and script stages**, never its filming below what the topic needs: a rushed filming session cannot be fixed in editing, but a simpler edit can still ship.
4. **Cut the cheap video entirely** before touching the anchor's core stages. The anchor is the week's point; protect it second to last.
5. **As a last resort, split the anchor across two weeks**: script and film this week, edit and package next week, and say plainly that this week's publish will be the cheap video and the Shorts only.
6. After any shrink, restate the new totals and confirm they fit the new ceiling. Show what was removed, by name, so the creator knows what they gave up.

## Carry-over rules

1. Unfinished work carries over by stage, not by video. "Anchor: filmed, edit and package remain (2.5 hours)" is a carry-over item; "anchor unfinished" is not.
2. Next week's plan must budget the remaining stages of carried-over work first, before any new piece is added, and must say it is doing so.
3. A piece may be carried over in full only once. If it would carry a second time, the plan must say so and recommend either scheduling it as the next anchor or dropping it deliberately — silent repeated carry-over is how ideas rot.
4. Carried-over work is never double-counted: stages already done are listed as done and charged zero hours.
5. If the user does not mention prior unfinished work, ask about it in one line in the output rather than assuming there is none.

## Honesty rules

- Never plan more hours than the user states. This is the skill's hard rule and overrides every other consideration, including fitting all five pieces.
- Never invent channel metrics or results: no view counts, subscriber numbers, growth rates, or claims about what a video will earn or achieve. A plan can say what a piece is for; it cannot promise what it will do.
- Never invent the creator's circumstances: no assumed days off, equipment, help, locations, or skills that were not stated.
- Label estimates as estimates and proposed topics as proposed. If data is missing — hours, days, topics, existing progress — state what is missing by name and what difference it would make.
- If the stated hours genuinely cannot fit even a shrunk plan, say so plainly, present the smallest honest version (anchor plus one Short), and name what was left out. Do not compress budgets into fantasy numbers to make the table look complete.

## Exact output format

```
YOUR WEEK
Stated hours: [exact number as given] | Planned: [total] | Buffer: [remainder]
Available days: [as stated] | Blocked: [as stated, or "None stated"]

ASSUMPTIONS AND MISSING INFORMATION
- [each assumption or missing item, or "None — everything below is based on what you stated."]

THE FIVE PIECES
1. ANCHOR — [title or topic]
   Script [x]h | Film [x]h | Edit [x]h | Package [x]h | Total [x]h
   Why this is the anchor: [one sentence]
2. CHEAP VIDEO — [title or format]
   Script [x]h | Film [x]h | Edit [x]h | Package [x]h | Total [x]h
   Why it is cheap: [one sentence naming the saving]
3. SHORT 1 — [idea] — [cut-down of anchor / cut-down of cheap video / standalone]
   Script [x]h | Film [x]h | Edit [x]h | Package [x]h | Total [x]h
4. SHORT 2 — [same fields]
5. SHORT 3 — [same fields]

WEEK TOTAL: [x]h of [stated]h — [fits / shrunk to fit, see below]

DAY-BY-DAY SCHEDULE
| Day | Time block | Task | Piece | Hours |
|---|---|---|---|---|
| Monday | [as available] | [task] | [piece] | [x] |
[One row per block, every available day, blocked days shown as "Off — nothing scheduled".]

PUBLISH ORDER
- [Day]: [piece] [repeat for all five, or fewer if shrunk]

IF YOUR HOURS GET CUT
- [the first thing this specific plan drops, then the next, following the shrinking rules]

CARRY-OVER
- [stage-level items carried in or out, with remaining hours, or "None stated — tell me anything half finished and I will budget it first next week."]
```

End with one plain sentence naming the single most important session of the week — usually the anchor filming block — so the creator knows what to protect if the week goes wrong.
