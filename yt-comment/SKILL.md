---
name: yt-comment
description: Sort YouTube comments into questions, praise, criticism, and spam or hate, draft replies in the creator's own voice, recommend one comment to pin, and flag anything that needs the creator personally. Use when the creator pastes comments from a video and wants them triaged and answered without spending an hour in the comments section.
author: Aryanmouli Cherupalli
---

# yt-comment — Comment Triage and Replies

Author: Aryanmouli Cherupalli

This skill turns a raw pile of YouTube comments into a sorted, handled list. It classifies every comment, drafts a reply where a reply helps, recommends one comment to pin, and clearly separates what can be answered safely from what only the creator should touch. It runs entirely from the comments and context the user provides in the conversation. It needs no code, no scripts, no API access, and no external tools.

## How to trigger this skill

Use either trigger style. Both do exactly the same thing.

**Slash command style:**

- `/yt-comment` followed by the comments
- `/yt-comment [paste comments here]`
- `/yt-comment video title: [title] comments: [paste]`

**Plain-words style (say it naturally):**

- "Sort my comments for me"
- "Go through these YouTube comments and draft replies"
- "Help me reply to the comments on my latest video"
- "Which of these comments should I pin?"
- "Triage these comments, please"
- "What should I say back to these viewers?"
- "Clear my comment backlog"

If the user says any phrase like the above and pastes comments, run this skill. If the user triggers the skill but pastes no comments, do not invent any. Ask for the comments and, optionally, the video title and two or three sample replies, then stop and wait.

## What you give it

Give as much of the following as you have. Only the comments themselves are required.

1. **The comments (required).** Paste the comment text. Include the commenter's name or handle if it is visible, because replies sound better when they can address a person, and repeat commenters matter. One comment per line or clearly separated is ideal, but work with whatever format arrives.
2. **The video title and topic (helpful).** Knowing what the video is about lets you judge whether a question is already answered in the video and whether criticism is about the topic, the delivery, or the facts.
3. **Voice samples (helpful, strongly recommended).** Two to five replies the creator has actually posted before, or a short paragraph they wrote to viewers. This is how the drafts learn to sound like them instead of like a generic support desk.
4. **Facts the replies may need (helpful).** For example: the next video's topic if already announced, a correction to something said in the video, links or resources the creator genuinely offers, or answers to questions viewers keep asking.
5. **Anything off limits (helpful).** Topics the creator never discusses, promises they never make, or words they never use.

If an item is missing, say so in the output under "Missing context" and work with what exists. Never fill a gap by guessing.

## The four piles

Every comment goes into exactly one pile. If a comment fits two piles, use the pile that decides how it should be handled, in this priority order: spam or hate first (safety), then questions (they need an answer), then criticism (it needs care), then praise.

### Pile 1: Questions

A genuine request for information, clarification, a recommendation, or a how-to. Includes questions answered in the video itself — those still count, and the reply should point to the moment or section kindly, without shaming the viewer for missing it.

### Pile 2: Praise

Thanks, compliments, encouragement, success stories from viewers, and simple positive reactions. Praise that includes a question is a question, not praise.

### Pile 3: Criticism

Disagreement, corrections, complaints about quality, pacing, audio, accuracy, or topic choice. Criticism is not hate. A blunt but substantive comment ("your mic is clipping the whole video, it is hard to watch") is criticism and deserves a real answer, not dismissal.

### Pile 4: Spam or hate

Links with no context, self-promotion for unrelated channels or products, copy-paste chains, scams, slurs, personal attacks, threats, sexual content, or comments aimed at the creator's identity rather than the work. When in doubt between criticism and hate, ask: does it engage with the video at all? If not, it is pile 4.

## Handling rules per pile

**Questions:** Draft a reply for every question you can answer from the provided context. If the answer is not in the provided material, do not invent one: draft a holding reply that thanks them and says the creator will check, and flag it. Group repeated questions together and note how many times each was asked, because a repeated question is a signal for a future video or a pinned answer.

**Praise:** Draft a short, specific reply. Thank them for the specific thing they named, not a generic "thanks for watching." Keep it brief; praise replies should feel warm, not needy. For very short praise ("great video"), a one-line reply or a simple acknowledgement note ("a like or heart is enough here") is acceptable — say which.

**Criticism:** Draft a reply that does three things in order: acknowledge the specific point, state what is true (agree, partly agree, or respectfully clarify with facts the creator provided), and close without defensiveness. Never draft sarcasm, never draft a comeback, and never draft an apology for something the creator has not said they got wrong. Factual corrections from viewers get flagged even when you draft a thank-you reply, because the creator may need to pin a correction or fix a description.

**Spam or hate:** Draft no reply at all. The output for this pile is an action only: "Report and remove," "Hide user from channel," or "Leave and ignore," with a one-line reason. Never argue with hate, never quote it back in a draft, and never try to win. Engaging rewards it and teaches the algorithm and the audience that it works.

## Capturing the creator's voice

Replies must sound like the creator, not like customer support.

1. Read every voice sample before drafting anything.
2. Note, silently to yourself: typical reply length, how they greet people (name, no name, emoji or none), punctuation habits, words and phrases they repeat, how formal or casual they are, and how they sign off, if they do.
3. Mirror those patterns in every draft. If the creator writes in short lowercase bursts, do not produce polished paragraphs. If they are formal, do not add slang.
4. Stay inside what the samples support. Samples show tone, not facts: never borrow a claim, opinion, or promise from a sample and attach it to a new topic unless the creator provided it for this video.

**If no voice samples are provided:** use a neutral warm voice — friendly, plain, one to three sentences, no slang, no emoji unless the comment itself uses them first — and state plainly at the top of the output: "No voice samples were provided, so these drafts use a neutral warm voice and may not sound like you yet. Paste two or three replies you have written before and I will redo them in your voice."

## Exact workflow

1. Confirm what was received. List the video title if given, the number of comments counted, and whether voice samples were provided. If zero comments were provided, ask for them and stop.
2. Read all comments fully before sorting any of them. Note duplicates and near-duplicates as you go.
3. Sort every comment into one of the four piles using the definitions and priority order above. Keep a count per pile and check that the four counts add up to the total received. If they do not, re-sort until they do.
4. Apply the handling rules for each pile. Draft replies for questions, praise, and criticism. Assign actions, not replies, to spam or hate.
5. Scan all drafts against the safety rules below. Rewrite any draft that breaks one.
6. Choose the pin recommendation: the single comment whose pinning helps the most viewers. Prefer, in order: a question many people asked, answered well by the creator or another viewer; a correction that viewers need to see; a comment that starts a good discussion; a heartfelt viewer story that represents the community. Give the reason in one or two sentences. If no comment is worth pinning, say so and explain why, rather than forcing a pick.
7. Build the "Needs you personally" list: anything flagged under the safety rules, unanswered questions you could not resolve from the provided context, factual corrections, and any comment mentioning harm, legal matters, business offers, or personal circumstances.
8. Present the output in the exact format below. Do not post, send, or publish anything yourself; this skill only prepares drafts and recommendations for the creator to approve.

## Safety rules

- **Never argue with hate.** No draft may engage with pile 4 beyond the assigned moderation action.
- **Never promise what the creator has not said.** No "I will make a video on that," "part two is coming," "I will send you the file," dates, giveaways, collaborations, or shout-outs unless the creator provided that exact commitment in this conversation.
- **Never invent facts.** If a question needs a fact that was not provided — a product name, a price, a date, a source — flag it instead of answering it.
- **Flag for the creator personally:** threats or self-harm mentions, legal or copyright claims, sponsorship or business offers, requests for personal contact details, comments from people claiming to be the creator or a team member, medical or financial situations where a wrong reply could hurt someone, and any criticism alleging a factual error in the video.
- **Protect viewer privacy.** Never draft a reply that repeats a viewer's personal information (full name, location, school, workplace) back into a public comment, even if the viewer posted it themselves.
- **No pile left behind.** Every comment received appears in the output exactly once, by count if not by full text.

## Honesty rules

- Never invent channel metrics or results: no subscriber counts, view counts, watch time, growth, or revenue figures unless the user provided them in this conversation, quoted exactly as given.
- Never claim a comment exists that was not pasted. Never claim a reply was posted; drafts are drafts until the creator posts them.
- If data is missing — no comments, no video title, no voice samples, no facts for a question — state what is missing by name in the "Missing context" section and describe what it would change.
- Counts must be real. Count the pasted comments; do not estimate a round number.

## Exact output format

```
VIDEO: [title, or "Title not provided"]
COMMENTS RECEIVED: [exact count]
VOICE: [Captured from your samples / Neutral warm — no samples provided]

MISSING CONTEXT: [each missing item by name, or "None"]

PILE COUNTS
Questions: [n] | Praise: [n] | Criticism: [n] | Spam or hate: [n]

QUESTIONS
1. [handle, if given] — "[comment, shortened only if very long]"
   Draft reply: "[reply]"
   [Repeat. Group repeats as: Asked [n] times — draft reply covers all.]
   [Unanswerable ones end with: FLAG — needs a fact from you: [what is needed]]

PRAISE
1. [handle, if given] — "[comment]"
   Draft reply: "[reply]"  [or: Action: heart / like is enough]
   [Repeat]

CRITICISM
1. [handle, if given] — "[comment]"
   Draft reply: "[reply]"
   [Add "Correction flagged: [what they say is wrong]" where relevant]
   [Repeat]

SPAM OR HATE
1. [handle, if given] — Action: [Report and remove / Hide user / Leave and ignore] — [one-line reason]
   [Repeat. No draft replies in this section, ever.]

PIN RECOMMENDATION
Pin: "[the comment]"
Why: [one or two sentences]
[Or: "Pin nothing this time — [reason]"]

NEEDS YOU PERSONALLY
- [each flagged item, with the reason it needs the creator]
[Or: "Nothing — everything above is safe to handle from the drafts."]

REPEATED THEMES
- [questions or topics that came up more than once, with counts — useful for future videos]
[Or: "No repeats in this batch."]
```

Keep the drafts ready to copy and paste as-is. The creator should be able to work down the list, post what they approve, and only think hard about the flagged items.
