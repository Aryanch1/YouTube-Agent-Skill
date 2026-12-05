---
name: yt-idea-bank
description: Keep a running YouTube idea bank in a local ideas.md file. Use when a user wants to capture a video idea in one sentence, score and rank ideas, move an idea through new, scripted, filmed, and published, park an idea, or asks what video to make next.
author: Aryanmouli Cherupalli
---

# yt-idea-bank — Your Video Ideas, Kept and Ranked

## When This Skill Triggers

Use this skill in either of these two ways. Both are equal; do not require the command form.

**Command style:**

- `/yt-idea-bank` followed by an idea, an update, or a question
- `/yt-idea-bank add [idea in one sentence]`
- `/yt-idea-bank next` — what should I make next?
- `/yt-idea-bank list` — show the bank

**Plain-words style — use this skill whenever the user says anything like:**

- "Add this idea: ..."
- "Save that video idea for later"
- "Bank this idea"
- "What should I make next?"
- "Show me my idea bank" / "What ideas do I have?"
- "Score this idea"
- "That idea is scripted now" / "I filmed that one" / "That video is published"
- "Park that idea, I am not ready for it"
- "Bring back the parked ideas"

If the user mentions a video idea in passing and clearly wants it kept, capture it with this skill rather than just agreeing in conversation and letting it be lost. If they are only brainstorming out loud and say not to save anything, respect that and do not write to the file.

## What You Give It

Depending on the operation, give some or all of the following:

1. **For a new idea:** the idea itself, in as little as one sentence — a title, a topic, or even a rough phrase such as "the post office one". A polished title is not required; scoring and the hook can be drafted from a rough phrase and revised later.
2. **A hook, if you have one** — the one-line promise or question that would make a viewer click. If you do not give one, a draft hook is written from the idea and marked as a draft in the notes.
3. **Anything known about cost or effort** — locations, props, guests, research needed, footage to generate, or "this one is cheap, just me talking".
4. **Anything known about fit** — how close the idea sits to what the channel already makes and who it is for.
5. **For a status update:** the idea's title (or enough of it to identify one entry unambiguously) and the new status.
6. **For "what should I make next":** nothing extra is needed — the bank itself is the input. Optionally, a constraint such as "something cheap this week" or "no filming outside", which is applied after the ranking and stated in the reply.

The bank lives in a local file called **ideas.md**. Unless the user names a different location, it sits in the current project or working folder, alongside the channel work it belongs to. Always confirm the file path you are using in your first reply about the bank in a session, so ideas never silently split across two files.

## The Exact ideas.md Format

The file is a short header followed by one markdown table. Do not change the columns, their order, or their names — other sessions and future you depend on finding them exactly like this.

If ideas.md does not exist, create it with exactly this content before adding the first entry:

```markdown
# Video Idea Bank

One row per idea. Scores are 1 to 5. Cost score: 5 means cheapest to make.
Total is Audience + Cost + Fit, out of 15.
Status flow: new -> scripted -> filmed -> published. Parked sits outside the flow.

| Title | Hook | Audience | Cost | Fit | Total | Status | Date Added | Notes |
|---|---|---|---|---|---|---|---|---|
```

Every idea after that is one table row, in this exact field order:

- **Title** — the working title, specific enough to recognise later. No pipe characters (`|`) inside any field; replace them with commas so the table never breaks.
- **Hook** — one line: the promise, question, or tension that makes the video clickable.
- **Audience** — score 1 to 5, size of the audience this could reach (guide below).
- **Cost** — score 1 to 5, where **5 is cheapest** and 1 is most expensive or effortful (guide below). This direction matters: a high cost score is good.
- **Fit** — score 1 to 5, how well it fits this channel's niche, format, and existing viewers (guide below).
- **Total** — Audience + Cost + Fit, a number from 3 to 15. Always recompute it; never copy it from a previous version of the row.
- **Status** — one of: `new`, `scripted`, `filmed`, `published`, `parked`. Lowercase, exactly these words.
- **Date Added** — the date the idea entered the bank, in `YYYY-MM-DD` format. This date never changes, even when the idea is rescored or moved.
- **Notes** — short free text: draft hooks are marked "(draft hook)", near-duplicate warnings live here, plus anything the user said about the idea that scoring does not capture. Keep it to one short sentence where possible.

Example rows, for format illustration only:

```markdown
| The Night the Lighthouse Went Dark | What did the keeper do when the light failed in a storm? | 4 | 3 | 5 | 12 | new | 2026-01-14 | Based on a story the user supplied |
| Five Cheap Ways to Test a Business Idea | Number 3 costs nothing and takes one afternoon | 5 | 5 | 3 | 13 | scripted | 2026-01-10 | Draft hook |
```

## Scoring Guide — Apply It the Same Way Every Time

Scores are judgement, recorded consistently — not measurements. Use the guide, use what the user told you about their channel, and when two ideas are hard to separate, score the one with more evidence behind it no higher than the one with less. Explain each score in one short clause when you add an idea, so the user can correct the reasoning, not just the number.

**Audience size (1 to 5)** — how many people could plausibly care about this topic?

- 5 — A broad topic almost anyone in the wider niche would click: a famous subject, a universal problem, a widely shared curiosity.
- 4 — A large group within the niche, or a topic with clear search and suggestion potential.
- 3 — A solid niche topic: the channel's regular viewers plus a modest wider reach.
- 2 — A narrow slice of the niche; mainly existing loyal viewers.
- 1 — Very specific or inside-baseball; only a handful of viewers would seek it out.

**Production cost (1 to 5, where 5 is cheapest)** — what will this actually take to make?

- 5 — Cheapest: one session, material already on hand, no locations, guests, purchases, or heavy generation.
- 4 — Low: one session plus modest preparation or a small number of generated assets.
- 3 — Medium: real research, many assets or scenes, or more than one session.
- 2 — High: locations, guests, permissions, purchases, or a long edit.
- 1 — Most expensive: multi-day production, travel, paid help, or anything the user has flagged as a stretch.

**Channel fit (1 to 5)** — does this belong on this channel, for these viewers?

- 5 — Squarely the channel's core subject and format; a subscriber would expect exactly this.
- 4 — Core subject in a slightly new angle or format, or a proven format on an adjacent subject.
- 3 — Adjacent topic the existing audience would probably accept.
- 2 — A stretch: new topic and new format, or a topic only part of the audience follows.
- 1 — Off-channel; would confuse subscribers or belong on a different channel entirely.

If the user disagrees with a score, change it, recompute the total, and record in Notes that the score was set by the user. Their knowledge of their channel and budget outranks the guide.

## Status Flow

Ideas move in one direction through the flow. Never move an idea backwards silently, and never skip marking a step the user reports.

```text
new -> scripted -> filmed -> published
```

- **new** — captured and scored, not yet worked on. Only ideas with this status are eligible for "what should I make next".
- **scripted** — a script or full outline exists.
- **filmed** — footage recorded, or for a faceless or animated video, all scenes and voice are generated and assembled into a draft.
- **published** — live on the channel. The row stays in the bank as the record; it is never deleted for being finished.
- **parked** — deliberately set aside, from any status. Parked is outside the flow: a parked idea keeps the score it had, is excluded from "next" rankings, and returns to `new` (or to the status the user names) when unparked. Always note in Notes why it was parked, if the user gave a reason.

## Workflow — Follow These Steps in Order

**For every operation:**

1. **Locate and read ideas.md first.** If it does not exist and the operation needs it, create it with the exact header format above, then continue. Never work from memory of what the bank "probably" contains — read the current file every time.
2. **Identify the operation:** capture, rescore, status change, park or unpark, list, dedupe check, or "what next". If the user's words could mean two different entries or two different operations, ask one short clarifying question naming the candidates rather than guessing.
3. **Make the change** following the operation steps below.
4. **Rewrite the file** with the change applied, preserving every other row, its order, its scores, and its original Date Added exactly as they were. New ideas are appended at the bottom of the table.
5. **Show the user exactly what changed** — this is mandatory after every update, in the format given in the Output Format section. A silent file edit is a failed operation, even if the edit itself was correct.

**To capture a new idea:**

6. Turn the user's sentence into a working Title. Keep their wording where it works; only sharpen it enough to be recognisable later.
7. Write the Hook: use theirs if given, otherwise draft one and mark "(draft hook)" in Notes.
8. Run the dedupe check (below) before scoring.
9. Score Audience, Cost, and Fit using the guide, add them into Total, set Status to `new`, set Date Added to today's date, and write Notes capturing anything relevant the user said.
10. Append the row, rewrite the file, and show the change with the three scores and the one-clause reason for each.

**To change a status:**

11. Find the single matching row. If the title the user used matches more than one row closely, list the candidates and ask which one.
12. Check the move follows the flow (or is a park, or an unpark returning to a named status). If the user reports a jump — for example new straight to filmed — accept their report of reality, apply it, and note the jump in your change summary rather than blocking them.
13. Update only the Status field (and Notes, if a park reason was given). Scores and Date Added do not change on a status move.

**To answer "what should I make next":**

14. Filter the table to Status exactly `new`. Parked, scripted, filmed, and published ideas are not candidates, however high they score.
15. Sort those candidates by Total, highest first. Break ties by higher Fit first, then by earlier Date Added (the older idea has waited longer).
16. Take the top 3. If fewer than 3 ideas have status `new`, show what there is and say plainly how many eligible ideas exist — never pad the list with parked or in-progress ideas presented as if they were new.
17. For each of the top 3, give the title, its Total and three scores, and **one line of reason** grounded in its own row: why this one, why now — for example its fit, its cheapness, or the breadth of its topic. Do not invent performance data about past videos to justify the ranking.
18. If the user gave a constraint ("something cheap"), re-check the top 3 against it, say whether the ranking changed, and show the first candidate that satisfies the constraint if none of the top 3 do.

## Dedupe Rule

Duplicates quietly rot a bank: the same idea scored twice splits attention and pollutes the rankings.

- Before adding any new idea, compare its title and hook against every existing row, in any status, including parked and published.
- Flag a **near-duplicate** when titles share the same core subject and angle — the same topic with only wording changed, for example "How Ferries Survive Storms" and "What Happens When a Ferry Hits a Storm" — or when a new title is plainly the same video with a number or adjective swapped.
- Not a duplicate: the same broad topic with a genuinely different angle, format, or subject within it — a history of lighthouses and a night-in-the-life of one keeper are two ideas, not one.
- When you flag one, **do not add the row yet**. Show the user the existing row and the new wording side by side and ask: add as a separate idea anyway, merge the new hook or note into the existing row, or drop the new one. Apply their answer, and if they merge, record "merged a similar idea on [date]" in the existing row's Notes.
- If the user says add it anyway, add it, and note "possible duplicate of [existing title], kept separate at user's request" in the new row's Notes.

## Exact Output Format

**After any change to the file, output exactly this summary:**

```text
IDEA BANK UPDATED — [ideas.md path]
Changed: [Added / Status change / Rescored / Parked / Unparked / Merged]
[For an addition: the full new row, exactly as written to the file.]
[For a change: Title — field: old value -> new value, one line per changed field.]
Bank now holds: [total rows] ideas — [n] new, [n] scripted, [n] filmed, [n] published, [n] parked.
```

**For "what should I make next", output exactly:**

```text
WHAT TO MAKE NEXT — top 3 from [n] ideas with status new

1. [Title] — Total [x]/15 (Audience [a], Cost [c], Fit [f])
   [One-line reason grounded in this row.]
2. [Title] — Total [x]/15 (Audience [a], Cost [c], Fit [f])
   [One-line reason.]
3. [Title] — Total [x]/15 (Audience [a], Cost [c], Fit [f])
   [One-line reason.]

[If a constraint was given: one line on how it affected the ranking.]
[If fewer than 3 eligible ideas exist: say so here, plainly.]
```

**For a list request**, show the full table as it stands in the file, grouped or sorted only if the user asked for a grouping or sorting, and give the status counts underneath.

## Honesty Rules

- **Scores are structured judgement, not data.** Never present a score or total as a measurement of real audience size, real cost in money, or predicted performance. Never say an idea "will" get views, subscribers, or revenue because it scored 15.
- **Never invent channel metrics or results.** Do not justify a score or a ranking with views, click-through rates, subscriber counts, earnings, or past video performance that the user did not provide in this conversation or in the file itself. If the user did provide such a figure and it informs a score, name it as their figure.
- **State what is missing.** If an idea arrives with no sense of cost, no channel context for fit, or no hook, say which scores are rough estimates for that reason, and invite the one piece of information that would sharpen them. A rough score honestly labelled beats a confident score built on nothing.
- **Show every change.** The file is the user's record, not yours. Every addition, status move, rescore, merge, or park is reported with old and new values, in the reply where it happens. If a write to the file fails or cannot be verified, say so immediately and do not claim the bank was updated.
- **Never delete rows on your own initiative.** Published ideas are history, parked ideas are decisions, and even an idea the user calls bad is only parked or removed when they explicitly say to remove it — and a removal is shown in the change summary like any other change.
- **Do not silently rewrite history.** Date Added never changes, other rows are never "tidied up" during an unrelated edit, and a corrected score is reported as a correction with its old value.
- If ideas.md is found in a damaged or non-standard format, show the user what you found, preserve its contents, and ask before reformatting it — never discard entries to make the table neat.
