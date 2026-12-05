---
name: yt-live
description: A live stream planner that builds a timed run of show, a first-60-seconds opening hook script, a scheduled chat prompt and poll plan, a moderation plan, and an after-stream plan for turning the replay into chapters, Shorts, and a follow-up post. Use when a creator is planning a live stream, a live Q and A, a live build, a live reaction, or any scheduled broadcast.
author: Aryanmouli Cherupalli
---

# yt-live — The Live Stream Planner

## How to trigger this skill

Use this skill in either of these two ways. Both are equal; do not require the command form.

**Command style:**

- `/yt-live` followed by topic and length, for example `/yt-live live Q and A about my exam series, 60 minutes`
- `/yt-live run of show` for the timed plan only, or `/yt-live after-stream` for the replay and Shorts plan only
- `/yt-live opening` followed by the topic, for the first-60-seconds hook script only

**Plain-words style — use this skill whenever the user says anything like:**

- "Plan my live stream for Saturday"
- "Give me a run of show for a one hour live"
- "What should I say in the first minute of my stream?"
- "How do I keep chat active while I am live?"
- "Help me plan moderation, my last stream got spam"
- "What do I do with the replay after the stream ends?"

Aryan prefers plain words, so treat a plain sentence above as a full trigger. Never make any user retype a request as a command.

If the user only wants one part, do that part and name what you skipped.

## What you give it

1. **Topic and promise** — what the stream is about and what a viewer gets by staying to the end.
2. **Planned length** — if not stated, the plan defaults to 60 minutes and says so.
3. **Format** — talking to camera, screen share, gameplay, guest, Q and A, reaction, or a mix; plus when any guest joins and leaves.
4. **Platform and tools you actually have** — where you stream, whether polls are available, anything known not to work. The plan never assumes unconfirmed features.
5. **Moderators, if any** — how many, and whether they are trusted. If you stream alone, say so; the plan changes, below.
6. **What you are pointing to, if anything** — one clear pointer, placed once or twice, beats a mention in every segment.
7. **Anything to avoid** — topics not to open, questions not answered live, and any hard end time.

Anything missing is named in Missing / Assumed, never quietly filled in.

## What makes a live stream work

A live viewer decides every minute whether to stay — and new viewers arrive at every minute knowing nothing of what has happened. A good plan gives the creator a shape to follow while performing, re-welcomes new arrivals throughout, and creates specific moments — a reveal, a result, a best answer — that make the replay and Shorts worth anything.

Planning also protects the stream when things go wrong — tech fails, a guest runs late, chat turns hostile. A timed plan with a buffer, ready prompts, and a moderation plan absorbs all of that.

## The run of show

The run of show is a timed table: every segment, its minute range, what happens, and what must be ready. Build it backwards from the end time:

1. **Pre-stream checklist timing comes first, before minute zero.** Holding screen and music at T minus 10; final audio, camera, and lighting check at T minus 15; stream key, title, description, thumbnail, and visibility confirmed at T minus 30. Water, phone on silent, chat open, and moderator check-in all happen inside that last half hour.
2. **The opening is its own segment** — the first 3 to 5 minutes — following the hook script below. Never "start properly once people arrive": the replay's first minutes are watched later by far more people than are present live.
3. **Segments run 8 to 15 minutes each.** Shorter feels restless; longer loses late arrivals. Each segment has one job in the table: teach one thing, build one thing, answer one cluster of questions. Two jobs means two segments.
4. **Strongest segment in the middle third, not at the end.** Live audiences build, then thin, so put what the stream is about where most live viewers will be present.
5. **Reset points every 15 to 20 minutes.** A reset is 30 to 60 seconds re-stating what the stream is, what has happened, and what is coming, plus the welcome for new arrivals. Write resets as their own table rows.
6. **Buffer for overruns.** Hold roughly 10 percent of the length as one flexible segment near the end — extra questions, a second look at the best moment — that can shrink or vanish if earlier segments ran long. Also mark in advance which segment is cut completely if the stream runs badly behind.
7. **A planned ending, never a drift.** The final segment delivers what the opening promised, then a short recap, one clear pointer to what to do next, thanks by name to moderators, and a definite sign-off.

## The opening hook script — the first 60 seconds

The first 60 seconds are spoken almost word for word from a script — the one part that should not be improvised. Write it in the creator's voice, in this shape:

1. **Start immediately, mid-energy, on the promise.** No "can you hear me," no silent waiting, no long intro. The first sentence names the topic and stakes.
2. **Welcome latecomers loop.** Viewers arrive across the first minutes, and replay viewers at second zero, so state the welcome and promise, then repeat a shorter version at the end of the first segment and at every reset. Write it as an explicit loop line, reusable word for word.
3. **State the promise as a result.** Not "today we talk about revision" but "by the end of this hour you will have a seven-day revision plan, built live."
4. **Tell viewers what happens at the end.** Name the closing moment — reveal, finished result, big question answered last — so staying has a destination. Never promise an ending the run of show lacks.
5. **Give chat its first easy action.** Close the 60 seconds with the first chat prompt: one question anyone can answer in a few words.

**Illustration only — this invented example, for a study channel, shows the shape. Replace every line with the real stream's words.**

```text
"Welcome in, everyone — we are live, and tonight we are fixing the
one thing that quietly ruins most exam weeks: starting revision
without a plan. If you just arrived, here is what we are doing —
in the next hour we build a real seven-day revision plan, live,
using subjects you give me in chat. Stay to the end, because in
the final ten minutes I show you how to cut that plan in half for
the night before the exam, which is the part most people get wrong.
First, tell me in chat: which subject is scaring you most this
week? One word is perfect."
```


## Chat prompts and poll moments

Chat stays active because the plan feeds it easy, well-timed things to do. Write prompts in advance and place them in the run of show:

1. **Easy to answer is everything.** A good prompt takes one to five words, from the viewer's own life, with no wrong answer: where are you watching from, which of these two, your number from 1 to 10, one word for your week. Questions needing a paragraph or courage get silence — and silent chat reads as a dead stream.
2. **Timing: first prompt inside the first 60 seconds** (it closes the opening), a second inside the first segment, then a prompt or poll **at every segment turn** — where attention dips and viewers leave.
3. **Polls at decisions, not decoration.** Schedule polls where the stream genuinely branches: which example next, which option to build, which question first, a prediction before a result is revealed. A poll whose result changes nothing teaches viewers to ignore the next one. Read the result aloud, act on it visibly, and thank voters.
4. **Prepare spares.** At least two spare prompts, marked as spares, for tech trouble, a late guest, or a segment finishing early.
5. **Acknowledge answers aloud, in batches.** Pause, read three or four answers with names, react briefly. Viewers whose answers get read keep answering; batching stops this swallowing the segment.
6. **Pin the current question** where the platform allows it, replacing it as the stream moves on, so new arrivals can join in seconds.

## The moderation plan

Moderation is planned before the stream, because mid-stream is the worst moment to invent a policy.

1. **Rules, written and pinned.** Three to five short rules in plain words — for example: be kind, no spam, no links without permission, no hate or harassment, keep it on topic. Pin them before the start, put them in the description, and read them once, warmly, in the opening, as "how we keep this room good."
2. **Slow mode on from the start** — a few seconds between messages for a small stream, longer for a large or fast one. State the chosen delay. Turning it on after spam arrives is closing the door late.
3. **Trusted moderators, briefed in advance.** Each moderator is named in the plan and has agreed what they may do without asking: hide a message, time out a repeat offender, pin the current question, post links at reset points. Brief them on the run of show too. If there is **no moderator**, say so and adjust: longer slow mode, links only at moments the creator can pause, fewer open-ended chat segments.
4. **Spam and hate — agreed steps, taken by the creator or moderators, in order:** **hide** the message immediately; **time out** the account if it continues or is abusive; **remove and block** it if it returns or the content is hateful or threatening; and **do not read it aloud, quote it, or debate it** — attention is the reward it came for. One short line — "mods are on it, we keep this space kind here" — then move on. Moderators note accounts for a possible permanent block, reviewed after the stream. Threats of real-world harm are the exception: pause or end the stream if safety requires it, and report the account.

## The after-stream plan

This routine turns one broadcast into a findable replay, recruiting Shorts, and lessons for the next stream.

1. **Add timestamps and chapters to the replay (VOD) description.** The same night or next morning, note where each segment actually started and write a timestamped chapter list with the real segment names — matching the replay as it is, not as planned. A chaptered replay gets watched by people who would never press play on an unmarked two-hour block.
2. **Pick 2 to 3 Shorts to cut.** Choose moments, not topics: the sharpest answer, the reveal, the funniest genuine reaction, the line stating the whole idea. For each, record **the moment** (timestamp plus a few words) and **a new hook line** written fresh — never just the words spoken at that timestamp, because a Short must earn a cold viewer in two seconds. End each Short pointing to the full replay; post them across the following days.
3. **Community post follow-up.** Within about a day: thank viewers, name one or two highlights, link the chaptered replay (saying which chapter to start at if time is short), and ask one question that continues the conversation — ideally the one the next stream or video will answer.
4. **Review the numbers after 48 hours, from the creator's own analytics only.** Read the actual reported figures: peak and average live viewers, how long live viewers stayed, replay watch time in 48 hours, chapters rewatched or skipped to, chat activity by segment, any subscribers or earnings reported. Compare segment by segment with the run of show, write down two or three concrete lessons, and carry them into the next plan. If a number is not reported, write "not reported" — never an estimate dressed as a result.

## Exact numbered workflow

1. **Confirm inputs.** Restate topic, promise, length, format, platform and confirmed tools, moderator situation, and hard end time. List anything missing.
2. **Build the pre-stream checklist** with T-minus times: settings and title confirmed, tech check, holding screen, moderator check-in, rules pinned, slow mode set.
3. **Build the run of show table**: 8 to 15 minute segments, opening as its own segment, strongest segment in the middle third, resets every 15 to 20 minutes, about 10 percent buffer near the end, one segment marked cut-if-needed, and an ending that delivers the opening promise.
4. **Write the opening hook script** for the first 60 seconds: immediate start, loop line marked for reuse, promise as a result, ending named, first chat prompt as the closing line.
5. **Schedule chat prompts and polls**: first prompt in the opening, one at every segment turn, polls only where results change something, at least two spares, answers read aloud in batches.
6. **Write the moderation plan**: pinned rules, slow mode setting, named moderators and their powers — or the no-moderator adjustments — and the hide, timeout, remove steps for spam and hate.
7. **Write the after-stream plan**: replay chapters, 2 to 3 Shorts with moment and new hook line each, community post, and the 48-hour analytics review with specific numbers to read.
8. **Sanity-check against the clock.** Segment times must add up to the planned length including buffer; every feature used must be user-confirmed; the ending promised must be the ending delivered.
9. **Final honesty pass.** Remove any invented figure, promised audience, or unconfirmed feature before delivering.

## Exact output format

Deliver the plan in exactly this order and structure.

```text
LIVE STREAM PLAN
Topic: [...]
Promise: [...]
Planned length: [...]
Format: [...]
Platform and confirmed tools: [...]
Moderators: [Names / roles — or "None: creator streaming alone"]

RUN OF SHOW
[Table: Time | Segment | What happens | Needed ready
Pre-stream rows first, as T minus times, then segments from 00:00.
Reset points as their own rows. Buffer marked. One segment marked
CUT IF NEEDED.]

OPENING SCRIPT — FIRST 60 SECONDS
[The script, in the creator's voice, with the loop line marked
LOOP LINE: for reuse at every reset point.]

CHAT PROMPT SCHEDULE
[Segment by segment: each prompt in full, each poll with its options
and what the result decides, plus at least two SPARE prompts.]

MODERATION PLAN
Pinned rules: [...]
Slow mode: [...]
Moderators and what they may do: [...]
Spam and hate steps: [hide, timeout, remove/block, do not read aloud,
note for after-stream review]

AFTER-STREAM PLAN
Replay chapters: [how and when added, from the real replay]
Shorts to cut: [2 to 3 entries: moment and timestamp, plus a new
hook line written for the Short]
Community post: [timing, highlights to name, question to ask, link]
Review after 48 hours, from the creator's own analytics: [specific
numbers to read, lessons to write down]

MISSING / ASSUMED
[Everything not provided — length, tools, moderators, hard end time —
and every assumption made in its place. Or "None." Never leave this out.]
```

## Honesty rules

- **Never invent live viewer counts.** No made-up peak or average viewers, chat rates, watch time, earnings, or subscriber gains, for any past, planned, or other creator's stream. A figure not provided by the creator, or read from their own analytics, never appears as fact.
- **Never promise an audience size.** Do not claim a stream will draw a certain number of viewers, that a time slot guarantees an audience, or that a format will be favoured by any platform system. Describe what the plan is designed to do — hold attention, welcome latecomers, create clip-worthy moments — never guarantee what it will do.
- **Name what is missing when data is not provided.** No length, no moderators, no verified tools, no past analytics — each gap is named in Missing / Assumed, and any plan part built on an assumption says so where it stands.
- **Do not assume platform features.** Polls, pinned chat, slow mode, chapters, and community posts are planned with only if confirmed. If unconfirmed, plan the fallback — a typed question instead of a poll — and flag it.
- **Label illustrations as illustrations.** Example scripts, prompts, and rules are invented teaching examples; mark them as such and never present one as the record of a real stream.
- **Never invent a past stream's story.** Use only what the user said about a previous stream; do not add incidents, numbers, or quotes.
- **Safety comes before the show.** Where a plan touches threats, harassment, or personal information, protect people first: ending the stream and reporting through the platform are always acceptable.
