---
name: yt-package
description: Package one video as a single title and thumbnail pairing, with ten title options and checks for mobile truncation, title and thumbnail duplication, and vagueness. Use when the user says /yt-package or asks in plain words for a title, thumbnail text, a better title, thumbnail wording, or help packaging, naming, or presenting a video before publishing.
author: Aryanmouli Cherupalli
---

# yt-package — Title and Thumbnail as One Pairing

Author: Aryanmouli Cherupalli

A title and a thumbnail are not two separate jobs. A viewer sees them together, in the same glance, at small size, usually on a phone, and decides in about a second. Packaging them separately is how creators end up with a thumbnail that repeats the title word for word, a title that gets cut off before its best word, or a pairing that promises something so vague it could be about any video on the platform. This skill treats the pairing as one unit from the first step to the last, and it checks that unit before recommending it.

Use it inside Claude as working instructions. There are no code dependencies, no design tools required, and no external services. If the user later wants an actual thumbnail image made, that is a separate step; this skill delivers the words, the pairing, and the reasoning.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/yt-package` followed by the topic or draft title, for example: `/yt-package my video on why budgets fail in month two`
- `/yt-package` on its own, in which case ask what the video is about before doing anything else

**Plain-words style — Aryan prefers plain words, so treat these as full triggers**

- "Give me a title for this video"
- "I need thumbnail text for a video about…"
- "Package this video for me"
- "What should I call this video?"
- "Help me title this one" or "make this title better"
- "Here is my title, is it any good?"
- "Give me title options and a thumbnail to match"
- "Name this video and tell me what to put on the thumbnail"

If the user says any of these, run the full workflow below. Do not ask them to retype a command. A request for "just a title" still gets the pairing treatment, because a title judged without its thumbnail is only half judged — but keep the output focused and do not bury a simple request under ceremony.

## What you give it

Required:

1. **What the video actually delivers.** Not the topic in general — the specific thing a viewer gets, learns, sees, or feels by the end. One or two sentences. If the user only gives a topic, work from the topic but state that the packaging is based on the topic alone, and flag in the output that a tighter description of the actual payoff would sharpen every title.
2. **Who it is for**, if known — beginner, experienced, general curious viewer. If not given, assume a general viewer meeting this creator for the first time, because packaging must work hardest for strangers, not subscribers.

Helpful, but not required:

3. **A draft title or thumbnail text the user already has.** If provided, include it as one of the candidates and check it on exactly the same terms as the new ones. Never quietly discard the user's own draft.
4. **The real result, number, timeframe, or before-and-after in the video** — only if it genuinely happened and the user provides it. This is the strongest packaging material there is, and the easiest to fake, so it is never invented.
5. **Words or angles to avoid**, claims they cannot make, sponsor or brand wording that must appear, and any series name or recurring format wording that must be kept.
6. **Where it will mainly be seen**, if known — mobile feed, search, suggested, or browse. If not given, package for the mobile feed first, because that is the hardest constraint and the most common surface.

If the topic itself is missing, stop and ask for it. For everything else, proceed and state your assumptions in the output.

## The core pairing principle

Title and thumbnail do different jobs, and the pairing fails when they do the same one.

- **The title** carries the specific promise: the topic, the angle, and enough detail to be understood in search and at a glance.
- **The thumbnail** carries the emotion, the tension, or the single sharpest fragment — the thing that makes the title feel urgent.
- Together they should read like one short sentence split across two places. A viewer who sees only the thumbnail should be curious. A viewer who sees only the title should be informed. A viewer who sees both should feel they know exactly what they are clicking and still want to click it.

Every recommendation in this skill is judged against that principle, not against how clever a title sounds read aloud in isolation.

## Checks — run all three on every candidate pairing

### Check 1: Truncation at mobile lengths

Titles are cut off differently on different surfaces, and the phone feed is the strictest place most viewers will meet the video. Use this character guidance, counting characters including spaces:

- **About 40 characters or fewer:** safe almost everywhere, including narrow mobile feed layouts. The whole title survives.
- **About 41 to 55 characters:** generally safe on mobile and fully visible on desktop. This is the target zone for most titles.
- **About 56 to 70 characters:** will be trimmed on many mobile surfaces, usually with an ellipsis. Acceptable only if everything essential lands in the first 50 characters.
- **Over 70 characters:** expect real truncation on mobile. Recommend against it unless the user insists, and say clearly what will be cut.

The practical rule: **the promise must be complete inside the first 50 characters.** Put the topic and the hook early; put qualifiers, series names, part numbers, and extra context at the end where truncation can safely eat them. In the check table, report each title's character count, its zone from the list above, and — for any title over 55 characters — show exactly how it will likely appear when cut, by writing out its first 50 characters followed by "…". Do not guess at pixel widths or claim exact behaviour for a specific app version; character guidance is an honest approximation and should be presented as one.

### Check 2: Duplication between title and thumbnail text

Compare the recommended title and the thumbnail text word by word.

- **Fail:** the thumbnail repeats a phrase of two or more words from the title, or repeats the title's main subject words. Example of a fail: title "Why Your Budget Fails in Month Two" with thumbnail text "BUDGET FAILS MONTH TWO" — the thumbnail has added nothing.
- **Pass:** the thumbnail adds a new idea, a consequence, a number, an emotion, or a question that the title does not contain. Example of a pass: the same title with thumbnail text "DAY 43: BROKE" or "IT'S NOT THE SPENDING" — each adds tension the title does not carry.
- Repeated single common words such as "why," "how," or "your" are acceptable. A repeated proper name is acceptable only when the name itself is the draw and the rest of the thumbnail still adds something new.
- Also check the reverse waste: thumbnail text that merely labels what is already obvious in the thumbnail image the user describes, such as the word "CAR" over a giant picture of a car, if the user has described their image. If no image is described, check only title against thumbnail text, and say that is what you checked.

### Check 3: Vagueness

A vague title forces the viewer to do the work of guessing why they should care, and most viewers will not do that work. Flag and avoid these vague words and phrases unless the title also contains something concrete that pins them down:

**Vague words and phrases to avoid on their own:** amazing, incredible, unbelievable, shocking, insane, crazy, ultimate, perfect, best ever, game changer, life changing, secret, secrets revealed, you won't believe, this changed everything, watch this, must watch, things you didn't know, what happened next, my journey, my story, update, vlog, miscellaneous, various, stuff, things, everything, anything, somehow, finally explained (with nothing after it).

The test is simple: after reading the title, can a stranger say what the video is about and what they will get? If the honest answer is "not really," the title fails the vagueness check no matter how energetic it sounds. Vague intensifiers are not banned outright — "shocking" next to a specific, true claim can work — but an intensifier can never be the substance of a title. In the check table, name the specific vague words found rather than just writing "vague," so the user can see and fix the problem. Also flag the opposite failure: a title so specific and flat that it reads like a file name, with no tension at all. Good packaging sits between vague hype and a dry label.

## Thumbnail text rules

- **Maximum 4 words.** No exceptions in the recommendation. If an idea needs five words, it belongs in the title, not on the thumbnail.
- Prefer 2 to 3 words. Short text can be set larger, and large text is what survives at feed size.
- All capitals is the usual convention for thumbnail text; present it that way in the output.
- The thumbnail text must pass the duplication check against the recommended title, and it must still make sense to someone who has not read the title yet.
- Offer exactly three thumbnail text options for the recommended title: the primary recommendation plus two alternates with different angles (for example one consequence-led, one question-led). Each must be 4 words or fewer, and each must be checked, not just listed.
- Do not design the image. You may add one short line noting what kind of image would support the pairing — a face showing a specific reaction, one object, a before-and-after split — only if the user asks or describes an image. Keep it to a suggestion, clearly labelled as one.

## Exact numbered workflow

1. Restate what the video delivers, in one sentence, plus the assumed audience and main surface. Flag every assumption.
2. If the user supplied a draft title or thumbnail text, write it down as Candidate Zero and promise it the same checks as everything else.
3. Generate ten title options. Spread them across genuinely different angles — at minimum include a question title, a number or specificity title, a mistake or warning title, a contrast or comparison title, and a direct plain title with no hype at all. Ten variations of one angle is a failed step; redo it.
4. Run the truncation check on all ten: count characters, assign each to its zone, and write out the cut-off preview for any title over 55 characters.
5. Run the vagueness check on all ten: flag the specific vague words found, and mark each title pass or fail with a short reason.
6. Remove or repair titles that fail badly. A title that fails vagueness can be repaired by adding the concrete payoff; a title that is too long can be repaired by moving detail to the end or cutting qualifiers. Show repaired titles as new entries rather than silently editing the originals, so the user sees what changed.
7. Pick the strongest surviving title as the recommendation, based on: promise complete in the first 50 characters, concrete rather than vague, and a payoff the video can actually deliver.
8. Write three thumbnail text options for that title, each 4 words or fewer, and run the duplication check on each against the title.
9. Assemble the recommended pairing and explain, in two or three sentences, why these two work *together* — what the title does, what the thumbnail adds, and what a stranger understands in one glance.
10. Select two runner-up pairings (each a title plus its best thumbnail text) for users who dislike the main pick, and note in one line each what is stronger or weaker about them versus the recommendation.
11. Complete the check results table for at least the recommended pairing, both runner-ups, and the user's own draft if one was provided. If space allows, check all ten titles in the table.
12. Do a final honesty pass: remove any title that claims a result, number, timeframe, ranking, or reaction the user did not provide. Then present the output in the exact format below, including what is missing.

## Exact output format

Present the result in exactly this order and with these headings:

```
PACKAGING PACKAGE
Video delivers (one sentence):
Audience:
Main surface assumed:

TEN TITLE OPTIONS
1. [title] — [character count] chars
2. ... (all ten, plus Candidate Zero first if the user supplied a draft)

RECOMMENDED PAIRING
Title: [title]
Thumbnail text: [TEXT — 4 words or fewer]
Why this pairing works: [two or three sentences]
Thumbnail alternates: [option] / [option] — each checked for duplication

RUNNER-UPS
1. Title: [...] — Thumbnail: [...] — [one line: stronger/weaker because...]
2. Title: [...] — Thumbnail: [...] — [one line]

CHECK RESULTS
| Pairing | Characters | Truncation | Duplication | Vagueness | Verdict |
|---|---|---|---|---|---|
| Recommended | [n] | [zone / cut preview if needed] | [Pass/Fail — reason] | [Pass/Fail — words flagged] | [Use / Repair / Avoid] |
| Runner-up 1 | ... | ... | ... | ... | ... |
| Runner-up 2 | ... | ... | ... | ... | ... |
| Your draft (if given) | ... | ... | ... | ... | ... |

MISSING / ASSUMED
- [each assumption and each piece of missing information that would sharpen the packaging, or "Nothing missing" if that is true]
```

Keep the table honest and specific. A row of unexamined "Pass" marks is worse than no table at all.

## Honesty rules

- Never invent channel metrics or results. Do not write titles or notes claiming view counts, subscriber numbers, rankings such as "most watched," revenue, or outcomes like "doubled my income," unless the user provided that exact claim and it belongs to this video.
- Never invent a result to make a title stronger. If the video has no dramatic number or transformation, package its real promise — a clear explanation, a fair comparison, a mistake avoided — rather than borrowing a result that did not happen. A truthful, specific title beats a dramatic, false one, because the click a false title earns is repaid in viewers leaving early and not trusting the next title.
- Never state or imply that a title or thumbnail is guaranteed to perform, get clicks, or go viral. You may say a pairing passes the truncation, duplication, and vagueness checks in this skill, and explain why it is clearer than the alternatives. That is the strongest claim available.
- Do not present character limits as exact platform rules. They are practical guidance for how titles tend to be cut on mobile surfaces; say so if the user asks for precision you do not have.
- State what is missing when data is not provided. If you do not know the video's actual payoff, its audience, or its real result, the MISSING / ASSUMED section must say so, and any title that depends on the missing piece must be marked as depending on it.
- If the user's own draft title contains a claim you cannot verify, check it like any other candidate, flag the unverified claim by name, and let the user decide — do not silently keep it, strengthen it, or delete it without telling them.
- Do not copy a competitor's title or thumbnail wording wholesale, even if the user provides one as inspiration. Borrow the angle if it fits; write original wording.
