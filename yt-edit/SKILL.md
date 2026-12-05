---
name: yt-edit
description: Turn a timestamped transcript into an edit decision list with dead air, filler words, retakes, and weak sections marked, a keep, cut, or trim verdict per segment, an estimate of runtime saved, and a final cut order summary. Use when the user says /yt-edit or asks in plain words to edit a video from its transcript, clean up a recording, cut filler and silence, or decide what to remove before editing.
author: Aryanmouli Cherupalli
---

# yt-edit — A Transcript Into an Edit Decision List

Author: Aryanmouli Cherupalli

Editing software cuts footage. This skill makes the decisions that come before anyone touches editing software: what stays, what goes, what gets tightened, and in what order the surviving pieces should run. It works from a transcript, which is the cheapest and fastest way to find the problems in a recording — long silences, repeated takes, filler habits, and sections that sounded strong while filming and read weak on the page. The output is an edit decision list an editor, or the creator editing their own video, can work through from top to bottom without re-watching the whole recording to hunt for cuts.

Use it inside Claude as working instructions. There are no code dependencies, no editing tools required, and nothing to install. This skill does not edit audio or video itself and must never claim that it has.

## How to trigger this skill

Both trigger styles work, and both mean the same thing.

**Command style**

- `/yt-edit` followed by the pasted transcript or a note that the transcript is attached or provided in the conversation
- `/yt-edit` on its own, in which case ask the user to paste or provide the transcript before doing anything else

**Plain-words style — Aryan prefers plain words, so treat these as full triggers**

- "Edit this transcript for me"
- "Clean up this recording, here is the transcript"
- "Tell me what to cut from this video"
- "Go through this transcript and mark the filler and the dead air"
- "Which parts of this should I remove?"
- "Make me an edit list from this transcript"
- "This video feels too long, find the weak parts"
- "Mark the retakes so I know which take to use"

If the user says any of these, run the full workflow below. Do not ask them to retype a command.

## What you give it

Required:

1. **The transcript of the recording.** Pasted text is fine. The more faithful the transcript, the better the decisions: a transcript that preserves repeated words, false starts, and pauses gives this skill something real to work with, while a transcript that has already been cleaned up by a transcription service may have silently removed the very filler and retakes this skill exists to find. If the transcript looks pre-cleaned, say so in the output and note which categories you therefore could not judge reliably.

Helpful, but not required:

2. **Timestamps** — ideally on every line or speaker turn, in a form such as `00:04:12` or `[04:12]`. See the section on transcripts without timestamps; the skill still works, differently and more cautiously.
3. **The target length**, if the user has one — for example "get this under 10 minutes." If given, judge weak sections against it: a section that survives in a relaxed cut may be a cut when a target must be met. If not given, judge on quality alone and say so.
4. **What must never be cut** — a sponsor segment, a required disclosure, a story the creator insists on keeping, a call to action. Anything named here gets a Keep verdict regardless of quality, marked as protected so the editor knows the reason is an instruction, not a judgement.
5. **Filler tolerance.** Some creators want every "um" gone; others keep a natural speaking texture and only want clusters removed. If not given, default to the middle: cut filler that clusters, interrupts a sentence, or sits at a segment boundary; keep an occasional isolated filler inside an otherwise strong line, and mark it Trim rather than Cut.
6. **Whether reordering is allowed.** Some videos must run in recorded order; others can be tightened by moving a strong later section earlier. If not stated, you may *propose* a reorder in the final cut order summary but must label it as a proposal, never as an instruction already agreed.

If there is no transcript at all, stop and ask for one. This skill cannot judge a recording it cannot read, and it must not guess at the contents of a video from its title.

## The four problem categories

Every flagged segment belongs to one of these four categories. Define them the same way every time, so verdicts stay consistent across a long transcript.

**Dead air** — Silence, pauses, or non-speech stretches that carry no information or effect: long gaps between sentences, a pause while the creator thinks, checks notes, drinks water, adjusts equipment, waits for something to load, or reacts to an interruption. A short pause before an important line is a dramatic tool and is not dead air; as a working guide, treat pauses the transcript marks as roughly two seconds or longer as candidates, and pauses at segment boundaries as the safest cuts of all, because tightening them changes nothing the viewer hears except pace. If the transcript does not record pause lengths, you cannot measure dead air — see the honesty rules.

**Filler words** — Words and sounds that fill space without adding meaning: "um," "uh," "erm," "like" used as filler rather than comparison, "you know," "basically," "actually" and "literally" used as throat-clearing, "so, yeah," repeated "right?" and sentence-starting "so" stacked several times in a row. One filler in a sentence is normal speech. Filler becomes a cut when it clusters (two or more close together), when it starts and ends the same sentence, or when removing it leaves a cleaner sentence that says exactly the same thing.

**Retakes** — The same point, line, or section attempted more than once: a sentence restarted after a stumble, a whole explanation given twice, a closing line recorded three ways. The rule for retakes is simple: keep the most complete, cleanest, most confident version — which is usually, but not always, the last attempt — and cut the others. Always say *which* attempt you are keeping and why, because "cut the retake" is not an instruction an editor can follow. If two attempts each contain something the other lacks, mark the segment Trim and note the exact join: keep the opening of one attempt and the ending of the other.

**Weak sections** — Material that is spoken cleanly but does not earn its time: explanations that repeat a point already made, examples that illustrate nothing new, tangents that leave the video's promise and never return, sections that build toward a claim the video never makes, throat-clearing introductions several minutes in, and endings that trail off after the real ending. Weak is a judgement, so it must always carry a reason in the output. Never mark a section weak without writing why, and never cut a section solely for being weak if it is the only place a promise from the title or hook is delivered — that section gets Trim and a note instead.

## Verdicts

Every segment in the decision list gets exactly one verdict:

- **Keep** — Use as recorded. No change needed.
- **Cut** — Remove entirely. The following material must still make sense without it; if it would not, the verdict is Trim, not Cut.
- **Trim** — Keep the segment but shorten it: remove the filler at its edges, take out its middle repetition, start it later, or end it earlier. Every Trim verdict must say what specifically comes out, in words an editor can act on.

Do not invent a fourth verdict, and do not leave a flagged segment without one.

## Transcripts without timestamps — read this carefully

This situation is common and it changes what the skill is allowed to claim.

1. **Ask first, once.** If the transcript has no timestamps, ask whether the user can provide a timestamped version, or the video's total runtime. A timestamped transcript turns this skill's output from a guide into a precise work list, so the question is worth asking exactly once.
2. **If they cannot, or say to proceed anyway, proceed by position, not by invented time.** Segment the transcript by line number, paragraph, or topic turn — whatever structure the text itself has — and label segments that way: "Segment 14, beginning 'So the second reason…'" rather than with a clock time.
3. **Estimates are allowed only when labelled as estimates and derived honestly.** If the user provides the total runtime, you may estimate a segment's position proportionally from its word count, using the fact that speech runs at roughly 150 words per minute: a segment starting about 600 words into a transcript starts at roughly the 4 minute mark. Present such figures as "approx. 04:00 (estimated from word position)" — never as bare timecodes.
4. **Never invent precise timecodes.** Do not write `00:07:23` for a moment you located only by reading untimed text. False precision sends an editor hunting for a cut point that does not exist and destroys trust in every other entry in the list. This is the single most important honesty rule in this skill.
5. **Runtime saved becomes a word-based estimate too.** Without timestamps, estimate time saved from words removed at roughly 150 words per minute, plus any pause time the transcript itself actually records, and label the whole figure as an estimate with its method stated.

## Exact numbered workflow

1. Confirm what you have: a transcript, whether it is timestamped, its total word count, its stated or estimated total runtime, any target length, any protected sections, and the filler tolerance in force. State all of this in the output header.
2. If there are no timestamps, follow the "Transcripts without timestamps" procedure above before analysing anything.
3. Read the whole transcript once without marking anything, to understand the video's promise, structure, and real ending. Cuts judged without this pass routinely remove a setup whose payoff arrives ten minutes later.
4. Divide the transcript into segments: one segment per topic, section, or continuous run of speech between natural breaks. Number the segments in recorded order and note each segment's timecode range, or its position label if untimed.
5. Pass one — dead air: mark every pause, gap, and non-speech stretch that qualifies, with its duration if the transcript records one.
6. Pass two — filler: mark filler clusters and boundary filler. Count them rather than listing every single instance if there are dozens; group a cluster into one entry with the count stated.
7. Pass three — retakes: group every set of repeated attempts, choose the keeper for each set, and mark the rest Cut with the keeper identified by segment and timecode.
8. Pass four — weak sections: mark sections that repeat, wander, or under-deliver, each with a written reason, and check each one against the video's promises and the protected list before assigning a verdict.
9. Assign a Keep, Cut, or Trim verdict to every segment — not only the flagged ones. A decision list that only lists problems leaves the editor unsure whether the unlisted material was reviewed at all.
10. Check continuity after the proposed cuts: read only the surviving segments in order and confirm the video still makes sense, every setup still has its payoff, every pronoun and reference still points at something present, and no cut strands a phrase such as "as I said earlier" pointing at a section that was removed. Where a cut breaks continuity, downgrade it to Trim or add a bridging note.
11. Calculate the runtime saved: add the durations of all Cut segments, the estimated time removed by each Trim, and the dead air removed. Show the arithmetic in summary form — original runtime, time removed, estimated final runtime — and label every figure that rests on an estimate as an estimate, with the method named.
12. If a target length was given, state plainly whether these cuts reach it. If they do not, say how far short they fall and identify the next sections that would have to go, without silently cutting protected or promise-delivering material to hit the number.
13. Write the final cut order summary: the surviving segments in the order they should appear in the finished video. If this is the recorded order minus the cuts, say exactly that. If you propose any reordering, list each move separately with its reason and label the whole reorder as a proposal.
14. Present the output in the exact format below, ending with what is missing or uncertain.

## Exact output format

Present the result in exactly this order and with these headings:

```
EDIT DECISION LIST
Source: [timestamped transcript / untimestamped transcript]
Original runtime: [time, or "not provided" — with estimated runtime and method if estimated]
Target length: [time, or "none given"]
Protected sections: [list, or "none named"]
Filler tolerance: [strict / standard / relaxed]

SEGMENT DECISIONS
| # | Timecode / Position | Category | Verdict | What to do |
|---|---|---|---|---|
| 1 | 00:00:00–00:00:38 | — | Keep | Opening hook, use as recorded |
| 2 | 00:00:38–00:01:05 | Retake | Cut | First attempt at the intro; keeper is Segment 3 |
| 3 | ... | ... | ... | ... |
(Every segment appears. Category is Dead air, Filler, Retake, Weak, or — for clean segments.)

TOTALS
Original runtime:
Dead air removed:
Filler and trims removed (estimated where applicable):
Full segments cut:
Total runtime saved: [time — labelled exact or estimated, with method]
Estimated final runtime:
Target reached: [Yes / No — short by X / No target given]

FINAL CUT ORDER
1. Segment [n] — [short label] — [timecode]
2. ... (surviving segments only, in finished order)
Reorder proposals: [each move and its reason, or "None — recorded order kept, minus the cuts"]

MISSING / UNCERTAIN
- [anything not provided, anything that could not be judged from this transcript, and every estimate's basis, or "Nothing missing" if that is true]
```

Keep the "What to do" column concrete enough that an editor who has never seen the transcript can act on it without asking a follow-up question.

## Honesty rules

- Never invent precise timecodes for an untimestamped transcript. Estimate by word position only when a total runtime is known, label every such figure as an estimate, and state the method. This rule has no exceptions for tidiness or for making the table look complete.
- Never invent channel metrics or results. Do not claim a cut will improve retention by a percentage, raise views, or fix an audience drop-off unless the user provided analytics showing that drop-off, in which case work from their figures and cite them as theirs. You may say a cut tightens pace; you may not promise what that pace will earn.
- Never claim to have heard or seen the recording. All judgements come from the transcript text. Things a transcript cannot show — tone, energy, facial expression, audio quality, whether a pause felt awkward or deliberate, whether a "weak" section is carried by a strong visual — must be named in MISSING / UNCERTAIN rather than judged silently. Where a verdict could flip based on delivery, say so on that row.
- State what is missing when data is not provided: no timestamps, no total runtime, no target length, a pre-cleaned transcript with filler already stripped, or missing context about what the video promised its viewers. Each absence limits specific categories of judgement; name the limit, not just the absence.
- Do not present estimated runtime saved as an exact figure. Dead air the transcript does not time cannot be totalled precisely, and trims are estimates until an editor makes them. Round estimates sensibly and label them.
- Never cut, on paper, a protected section or the only delivery of a promise, and never hide that a proposed cut is a judgement call. Weak-section verdicts especially must carry their reasons, because the creator may know context the transcript does not contain.
- If the transcript is too short, too cleaned up, or too fragmentary to support a real decision list, say that plainly and produce only the judgements the material can support, rather than filling a full table with guesses dressed as decisions.
