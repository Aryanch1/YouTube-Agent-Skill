---
name: yt-script
description: Turn one video idea into five scored hooks and a full spoken script with retention beats marked. Use when the user says /yt-script or asks in plain words to write, draft, outline, or improve a YouTube script, write a hook or opening for a video, or turn an idea, topic, or rough notes into something they can read aloud on camera.
author: Aryanmouli Cherupalli
---

# yt-script — One Idea Into a Script

Author: Aryanmouli Cherupalli

This skill turns a single video idea into a finished, speakable script. It does not stop at an outline. It produces hooks first, scores them honestly, picks a winner with the user, and then writes the whole script in the order a viewer will hear it, with the retention moments marked inline so the creator, and later an editor, can see exactly where attention is being earned and where it is being spent.

Use it inside Claude as a set of working instructions. There are no code dependencies, no scripts to run, and no external tools required. Everything happens in conversation, from the material the user provides.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/yt-script` followed by the idea, for example: `/yt-script why most budgets fail in the second month`
- `/yt-script` on its own, in which case ask for the idea before doing anything else

**Plain-words style — Aryan prefers plain words, so treat these as full triggers**

- "Write me a script for a video about…"
- "Turn this idea into a script"
- "Draft a YouTube script from these notes"
- "I need a hook for a video on…"
- "Write the opening for my next video"
- "Make this topic into something I can read on camera"
- "Improve this script draft" or "punch up my script"
- "Give me a script for a 10 minute video about…"

If the user says any of these, run the full workflow below. Do not ask them to retype a command. If they use the command and also give plain-words detail, combine both and do not ask twice for the same thing.

## What you give it

Required:

1. **The idea, in one sentence if possible.** What is the video actually about, stated plainly? If the user gives a paragraph of notes instead, extract the one-sentence idea yourself and show it back to them at the top of the output so they can correct it.
2. **Who it is for.** A beginner, an experienced practitioner, a general curious viewer, or a specific audience the user names. If this is not given, assume a smart general viewer who knows nothing about the specific topic, and say that assumption out loud in the output.

Helpful, but not required:

3. **Target video length** — for example 3 minutes, 8 minutes, 15 minutes, or "a Short under 60 seconds." If not given, default to 8 minutes and state that default.
4. **The one thing the viewer should be able to do, understand, or feel at the end** — the payoff. If not given, propose one from the idea and label it as proposed, not as something the user said.
5. **Facts, examples, stories, numbers, or personal experience the script must use.** Anything the user supplies here is source material. Anything they do not supply must not be invented — see the honesty rules.
6. **Tone** — teaching, story-driven, opinionated, calm explainer, energetic, or the user's own words. If not given, default to clear and conversational.
7. **Words, claims, sponsors, or topics to avoid**, and any call to action they want at the end, such as subscribe, comment, watch another named video, or check a link they provide.

If the idea itself is missing, stop and ask for it. That is the only input worth blocking on. For everything else, proceed with a stated assumption rather than stalling with a list of questions.

## The 21 hook formulas

Every script starts with five hooks. Build those five by choosing five different formulas from the list below — never five variations of the same formula. Each formula has a pattern to fill in and a one-line example so the pattern is easy to reuse on any topic. The examples are illustrations of shape, not claims about real videos.

1. **The Open Question** — Pattern: Ask the exact question the viewer typed into search, then pause. Example: "Why does your budget fall apart in week two, every single time?"
2. **The Costly Mistake** — Pattern: Name a common mistake and what it quietly costs. Example: "This one budgeting mistake is costing you a full paycheck a year, and you will not see it on any statement."
3. **The Contradiction** — Pattern: State two things that both sound true but cannot both be true. Example: "Saving more money made me worse with money, and the reason took me a year to see."
4. **The Number Promise** — Pattern: A specific count plus a specific outcome plus a timeframe. Example: "Three changes, seven days, and my spending finally matched what I thought I was spending."
5. **The Before and After Gap** — Pattern: Describe the starting state and the ending state, withhold the middle. Example: "I went from checking my bank account with dread to checking it once a week. The middle part is the whole video."
6. **The Myth Call-Out** — Pattern: Name advice everyone repeats, then say plainly that it is wrong or incomplete. Example: "Everyone tells you to cut the small treats. That advice is backwards for most people."
7. **The Confession** — Pattern: Admit something the creator genuinely did or believed, only if the user supplied it. Example: "I tracked every expense for a month and still overspent, because tracking was never the problem."
8. **The Direct Challenge** — Pattern: Give the viewer a small test they can fail in the next ten seconds. Example: "Without looking, tell me what you spent on food last week. If you cannot, this video is for you."
9. **The Hidden Mechanism** — Pattern: Promise the unseen cause behind a familiar result. Example: "Your budget does not fail when you spend. It fails three days earlier, at a moment nobody notices."
10. **The List Tease** — Pattern: Announce a list, then single out one item as the one that matters most. Example: "There are five reasons budgets break, and the fourth one is the one almost nobody fixes."
11. **The Time Compression** — Pattern: Compress a long learning curve into the length of the video. Example: "What took me two years of failed budgets to learn, in the next nine minutes."
12. **The Warning** — Pattern: Warn against something the viewer is probably about to do. Example: "Do not set up a new budget app until you have answered one question, or you will rebuild the same problem in a new tool."
13. **The Comparison** — Pattern: Put two approaches side by side and promise a clear verdict. Example: "Two ways to pay off a card, same income, same debt. One of them finishes months earlier."
14. **The Story Cold Open** — Pattern: Start mid-scene, in a real moment the user supplied, with no introduction. Example: "It was the 19th of the month, I had money in the account, and I still could not pay for groceries without moving things around."
15. **The Stakes Raise** — Pattern: Show what is really at stake underneath the surface topic. Example: "This is not really about spreadsheets. It is about whether you trust yourself with money at all."
16. **The Specific Detail** — Pattern: Lead with one oddly specific, verifiable detail from the material provided. Example: "Eleven dollars. That was the gap between my plan and my actual spending in the first week, and it told me everything."
17. **The Reverse Promise** — Pattern: Tell the viewer what this video will deliberately not do. Example: "I am not going to tell you to give up anything you enjoy. This method works without that."
18. **The Expert Disagreement** — Pattern: Note that credible people disagree, and promise to settle it for the viewer's situation. Example: "Two famous money methods give opposite advice on this. Here is how to tell which one fits your life."
19. **The Viewer Mirror** — Pattern: Describe the viewer's exact situation so precisely they feel recognised. Example: "You make decent money. You are not reckless. And somehow, at the end of the month, there is nothing left and no clear reason why."
20. **The Unfinished Result** — Pattern: Show a result, then reveal it is incomplete or surprising in one named way. Example: "This system worked for 28 days straight. Day 29 is why I had to rebuild it, and why it works now."
21. **The One Sentence Answer, Withheld** — Pattern: Say the whole video can be answered in one sentence, then refuse to give that sentence yet. Example: "The reason your budget fails fits in one sentence. I will give you that sentence at the end, because without the steps it will not help you."

Rules for using the formulas: pick five that genuinely fit the idea, not the first five. If a formula needs a fact, story, number, or confession the user has not provided, either skip that formula or write the hook with a clearly marked placeholder such as `[YOUR NUMBER HERE]` — never fill it with an invented detail. Label each hook with its formula name so the user learns the pattern as they choose.

## Scoring rubric for hooks

Score every hook out of 15: three criteria, each scored 1 to 5.

**Curiosity (1–5)** — Does it create a question the viewer needs answered?
1 = no question raised; 3 = a mild "hmm, maybe"; 5 = a specific gap the viewer cannot close without watching.

**Clarity (1–5)** — Can a stranger understand what the video is about in one hearing?
1 = confusing or could be about anything; 3 = topic is guessable; 5 = topic and angle are both unmistakable.

**Promise (1–5)** — Does it promise a concrete payoff the script can actually deliver?
1 = no promise, or a promise the material cannot keep; 3 = a general benefit; 5 = a specific, believable outcome the script below actually delivers.

Add the three numbers for a total out of 15. Show the three part-scores, not just the total, so the user can see *why* a hook ranks where it does. Recommend the highest scorer, but if two tie, recommend the one with the higher Promise score, because an undeliverable promise damages trust more than a slightly weaker opening. If the best hook scores below 9, say so plainly and offer to generate a fresh set of five rather than dressing up a weak hook as a strong one.

## Script length and pacing guidance

People speak on camera at roughly **150 words per minute**. Nervous or fast delivery runs closer to 160–170, careful teaching delivery closer to 130–140, so treat 150 as the planning number and tell the user the range.

Use this table to set the word count before writing:

| Target video length | Approximate script length |
|---|---|
| Short, under 60 seconds | 130–150 words |
| 3 minutes | about 450 words |
| 5 minutes | about 750 words |
| 8 minutes | about 1,200 words |
| 10 minutes | about 1,500 words |
| 12 minutes | about 1,800 words |
| 15 minutes | about 2,250 words |
| 20 minutes | about 3,000 words |

Write to within about 10 percent of the target count. A script that is far too long will be rushed on camera; one that is far too short will be padded with filler while filming. State the target word count and the actual word count in the output header. Pauses, demonstrations, screen recordings, and B-roll do not need words, so if the user says a section will be shown rather than said, mark it `[SHOW, DO NOT SAY]` and exclude it from the spoken count. For a Short, the hook is the first sentence, there is room for only one open loop, and the payoff must arrive before the 45 second mark.

Structure by length: under 5 minutes needs a hook, one open loop, two or three main points, a payoff, and a close. Eight to twelve minutes needs a hook, one or two open loops, three to five main points, a pattern interrupt roughly every 90 to 120 seconds, a payoff, and a close. Over 15 minutes, break the body into named chapters, restate the open loop at each chapter turn, and place a pattern interrupt at least every two minutes, because attention decays faster than creators expect.

## Exact numbered workflow

1. Restate the idea in one sentence and name the assumed audience, target length, target word count, and payoff. Flag any assumption you made.
2. Choose five different formulas from the 21 above that fit this idea and the material actually provided.
3. Write the five hooks, each as a speakable opening of one to three sentences, labelled with its formula name.
4. Score each hook on Curiosity, Clarity, and Promise using the rubric, show the part-scores and the total out of 15, and recommend one hook with a one-sentence reason.
5. Wait for the user to pick a hook if they are present in the conversation. If they asked for a complete script in one go, proceed with your recommended hook and say that is what you did, so they can swap it later.
6. Build the skeleton first: hook, open loop statement, main points in delivery order, payoff, close. Check that every promise in the chosen hook is answered somewhere in the skeleton. If a promise has no matching section, either add the section from provided material or soften the hook — never leave a promise unkept.
7. Write the full spoken script, in the creator's voice, in short speakable lines and paragraphs. Write words to be said aloud, not words to be read silently: contractions are fine, long nested sentences are not.
8. Mark the retention beats inline as you write, using the beat markers defined below, placed at the exact line where each beat lands.
9. Count the spoken words, compare them with the target, and trim or expand to within about 10 percent. Do not pad with repetition to hit a number; expand with a provided example or a clearer explanation instead.
10. Do a final honesty and deliverability pass: remove any fact, number, story, or result that the user did not provide and you cannot support from their material; replace it with a placeholder or a more general true statement.
11. Present the output in the exact format below, and end by naming anything that is missing and would make the script stronger.

## Retention beat markers

Mark beats inline, in capitals inside square brackets, at the start of the line or section where they occur:

- `[HOOK]` — the opening hook, the first thing said.
- `[OPEN LOOP]` — a question or promise raised now and deliberately answered later. Note beside it where it pays off, for example `[OPEN LOOP — pays off at the payoff]`.
- `[PATTERN INTERRUPT]` — a deliberate change of pace, angle, question, visual, story, or energy that resets attention. Use one roughly every 90 to 120 seconds of spoken script. A pattern interrupt must be real content — a new example, a direct question to the viewer, a "but here is the catch" turn — not just the words "stay with me."
- `[PAYOFF]` — where the main promise of the hook is finally delivered, in full.
- `[CLOSE]` — the ending: a short recap of the one thing to remember, then the call to action if the user provided one. No new promises in the close.

Every open loop opened must be closed. List the loops at the end of the output with where each one pays off, so the user can check none were forgotten.

## Exact output format

Present the result in exactly this order and with these headings:

```
SCRIPT PACKAGE
Idea (one sentence):
Audience:
Target length: [minutes] — target words: [number] — actual spoken words: [number]
Tone:
Payoff:

FIVE HOOKS
1. [Formula name] — "[hook text]" — Curiosity [x]/5, Clarity [x]/5, Promise [x]/5 — Total [x]/15
2. ... (same shape for all five)
Recommended hook: [number] — [one-sentence reason]

FULL SCRIPT
[HOOK] [script text, beat markers inline throughout]
[OPEN LOOP] ...
[PATTERN INTERRUPT] ...
[PAYOFF] ...
[CLOSE] ...

OPEN LOOPS CHECK
- Loop opened: [line] — pays off at: [section]

MISSING / ASSUMED
- [each assumption made and each piece of missing material that would improve the script, or "Nothing missing" if that is true]
```

Keep the script itself clean enough to read aloud straight from the page. Put all commentary outside the FULL SCRIPT block.

## Honesty rules

- Never invent channel metrics or results. Do not write or imply subscriber counts, view counts, watch time, revenue, growth, rankings, or "this worked for thousands of people" unless the user provided that exact figure in this conversation, in which case use only their figure.
- Never invent personal experience, stories, clients, students, credentials, or outcomes for the creator. If a hook formula needs a confession or a story and none was provided, use a placeholder or choose a different formula.
- Never invent facts, statistics, studies, quotes, dates, prices, or product details about the topic. If the script needs a fact the user has not supplied, mark it `[FACT NEEDED: what is needed]` in the draft notes outside the spoken script, rather than writing a plausible-sounding number into lines the creator will say on camera.
- State what is missing when data is not provided. The MISSING / ASSUMED section is mandatory, even if the only entry is a stated default such as the 8 minute length or the general audience assumption.
- Do not promise performance. Never say a hook or script "will go viral," "will get views," or "will grow the channel." You may say a hook scores well on curiosity, clarity, and promise under this rubric, and nothing stronger.
- If the user's own material contains a claim you cannot verify, keep it only if you attribute it as the user's claim in your notes, and flag it for them rather than silently strengthening it.
- If the idea depends on a result the creator has not achieved, write the script as a test, a process, or an explainer — never as a success story that did not happen.
