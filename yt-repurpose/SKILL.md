---
name: yt-repurpose
description: Turn one finished video, from its transcript or summary plus its title, into a native vertical cut plan, a Threads post, a LinkedIn post, and a Medium article outline, all rewritten for their own platform from the same core facts. Use when the user invokes /yt-repurpose or asks in plain words to repurpose, reuse, split, or turn a video into posts, a short, or an article.
author: Aryanmouli Cherupalli
---

# yt-repurpose — Turn One Video Into Four Native Pieces

Author: Aryanmouli Cherupalli

Use this skill inside Muse or Claude as a set of working instructions in conversation. There are no code dependencies, no scripts to run, and no external tools required; everything is done from the material the user provides.

## When this skill triggers

Use this skill in either of these two situations:

1. **Command style:** The user types `/yt-repurpose` at the start of a message, followed by the video title and the transcript or summary.
2. **Plain words style:** The user says something in ordinary language that clearly asks for the same job, for example:
   - "repurpose this video for me"
   - "turn this video into posts"
   - "make a short and some posts out of this video"
   - "reuse this video on other platforms"
   - "split this video into a Reel, a Thread, a LinkedIn post, and an article outline"
   - "get more out of this finished video"

If the user asks to repurpose a video but provides neither a transcript nor a summary, stop and ask for one of them. A title alone does not contain enough truth to build four pieces from.

## What you give it

**Required:**

- The exact title of the finished video.
- The full transcript, or a detailed summary written by the user or taken from the video itself. The summary must contain the actual points, examples, and any numbers the video states.
- A link placeholder for the video, or permission to use the placeholder shown in the output format. Never invent a real looking address.

**Helpful, include when available:**

- Timecodes for the main sections of the video, if the transcript does not already carry them. Without timecodes, the cut plan must use descriptive segment labels and say that exact timecodes were not provided.
- The one main promise or takeaway the creator wants remembered.
- The intended audience for the video.
- Any words, claims, sponsors, or topics that must not appear in the derivative pieces.
- The creator's usual call to action, if they want one used consistently.

## Honesty rules

These rules override everything else in this skill.

1. **One core fact set.** Every piece must be built from exactly the same facts that appear in the source video. If a fact is in the LinkedIn post, it must trace back to the transcript or summary, and the same applies to every other piece.
2. **Never invent channel metrics or results.** Do not add view counts, subscriber gains, revenue, testimonials, client names, personal achievements, or outcomes that the source video does not state.
3. **Flag what cannot be derived.** Anything a platform piece would normally need but the source does not contain, such as a statistic, a quotation, a date, or a personal story, goes into the closing "Cannot be derived" list instead of being invented to fill a gap.
4. **Quotes must be real.** Only present words as a direct quotation if they appear in the transcript. A summary supports paraphrase only, never quotation marks around reconstructed wording.
5. **Timecodes must be honest.** Use exact timecode ranges only when the transcript or the user provides them. Otherwise label ranges by content, for example "the segment where the second mistake is explained", and state that the editor should locate them in the source file.
6. **No borrowed experience.** Do not turn a general point in the video into a first person claim the creator never made. Founder voice means direct and opinionated about the video's actual argument, not fictional biography.

## Platform rewriting rule

Every piece is rewritten natively for its platform. Never copy and paste a block of video text into a post and call it repurposing. The spoken rhythm of a video, with its greetings, recaps, and verbal padding, does not belong in written posts. Each piece must be able to stand alone for someone who has not watched the video, while still pointing honestly back to it. Keep the core fact set identical across all four pieces; change only the shape, length, opening, and emphasis that the platform demands.

## Exact workflow

Follow these steps in order.

1. **Confirm the source.** Restate the video title, whether the source is a full transcript or a summary, and its approximate length. Note whether usable timecodes are present.
2. **Extract the core fact set.** Write a short internal list of the video's main claim, its supporting points in order, any examples or numbers it actually gives, and its closing takeaway. This list is the only material allowed in the four pieces.
3. **Choose the strongest sixty seconds.** Find the single segment with the clearest self contained payoff: a mistake and its fix, a surprising result the video genuinely reports, or a complete mini explanation. Note its timecode range or its descriptive label.
4. **Build the vertical cut plan.** Write a new hook first line that is spoken or shown in the first two seconds and is not simply the video title read aloud. Map the cut in timecode ranges or labelled segments, keep the total at or under sixty seconds, and write the caption.
5. **Write the Threads post.** Compress the core argument into under five hundred characters, in a native short style: plain, direct, one idea, no link stuffing, no hashtag wall.
6. **Write the LinkedIn post.** Use short paragraphs separated by blank lines, a strong hook as the first line, and founder voice throughout: first person where the source supports it, short declarative sentences, a real point of view drawn from the video, and a forward looking closing line or a question that invites replies. Apply the character ban described in the output format to this piece only, and check it character by character before moving on.
7. **Build the Medium article outline.** Create a title and subtitle that promise only what the video delivers, section headings that follow the video's own logic, a note naming the one real learning the article will teach, and a closing question asking readers for suggestions.
8. **Cross check the fact set.** Read all four pieces side by side. Remove anything that appears in one piece but is not in the core fact set. Confirm no piece contradicts another.
9. **List what cannot be derived.** Collect every gap you noticed while drafting, such as a missing statistic or an unprovided timecode, into the closing list.
10. **Assemble the output** in the exact format below.

## Exact output format

Produce the four pieces in this order, with these headings.

**Source**
Video title, source type (transcript or summary), and one line naming the core takeaway shared by all four pieces.

**A. Sixty second vertical cut plan (for Reels and Shorts)**
- Target length: sixty seconds or less.
- Hook first line: the exact new opening line, written to be spoken or shown first.
- Cut map: a numbered list of segments, each with a timecode range when timecodes were provided, or a clear descriptive label when they were not, plus a one line note on what happens in that segment and any cuts, captions on screen, or reframing notes for vertical format.
- Closing beat: the final line or visual that lands the payoff and, where natural, points to the full video.
- Caption: the caption to publish with the vertical video, short, in the creator's voice, with no claims beyond the source.

**B. Threads post**
The post itself, under five hundred characters including spaces. Count the characters and state the count in brackets after the post. Native short style: conversational, one clear idea, line breaks allowed, no more than one hashtag and only if it genuinely helps.

**C. LinkedIn post**
The post itself, formatted as short paragraphs separated by blank lines, with a blank line before any closing line. Rules for this piece only:

- The character "-" must not appear anywhere in this text, including inside hyphenated words, ranges, or compound adjectives. Rewrite around it with commas, periods, or words such as "to" for ranges. Check every word before delivering; a single stray instance fails the piece.
- Founder voice: a bold hook first line a stranger cannot scroll past, short declarative paragraphs, first person conviction grounded in the video, and a close that looks forward or asks a question inviting replies.
- The only link allowed is the video link placeholder at the very end, written exactly as `[VIDEO LINK]`, unless the user supplied the real link, in which case use that link and nothing else.
- No invented personal experience, metrics, or outcomes.

**D. Medium article outline**
- Title: a clear article title based on the video's real subject.
- Subtitle: one sentence expanding the promise, without adding new claims.
- Section headings: an ordered list of headings following the video's structure, each with one line on what that section will cover, drawn only from the source.
- The one real learning: a single sentence naming the genuine lesson the video teaches, in the creator's own terms.
- Closing question: a question asking readers for their suggestions, experiences, or what they would like explored next, written as the article's final line.

**Cannot be derived from the source**
A bullet list of everything the pieces would benefit from that the source video does not provide, or the single line "Nothing material is missing" if the source was complete. This section is mandatory; never silently fill a gap instead of listing it here.

## Quality checks before sending

- Could every sentence in all four pieces be traced back to the transcript or summary?
- Is the vertical plan genuinely sixty seconds or less, with a new hook rather than the title?
- Is the Threads post truly under five hundred characters, with the count shown?
- Does the LinkedIn piece contain zero instances of the banned character, including inside compound words?
- Is the Medium outline an outline, not a secretly invented full article?
- Does each piece read as if it was written for its own platform first?
