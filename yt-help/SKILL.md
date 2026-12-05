---
name: yt-help
description: The help and command index for the YouTube Agent Skill pack. Use when a user asks for help, asks what the pack can do, asks for the list of commands or skills, or seems unsure which skill fits their job. Prints the full grouped command list for all 32 skills, shows a plain-words example, and asks what they want to run.
author: Aryanmouli Cherupalli
---

# yt-help — Every Command in the Pack, on One Page

## When This Skill Triggers

Use this skill in either of these two ways. Both are equal; do not require the command form.

**Command style:**

- `/yt-help` on its own
- `/yt-help` plus a topic, for example `/yt-help thumbnails` — in that case print the full list as usual, then point to the one or two skills that match the topic

**Plain-words style — use this skill whenever the user says anything like:**

- "Help"
- "Commands"
- "What can you do?"
- "Show me the skills"
- "List the skills"
- "What skills are in this pack?"
- "What commands do you have?"
- "I don't know where to start"
- "Which skill should I use?"

If the user already names a clear job ("write me a script", "plan my week"), this is not the skill — run the matching skill directly instead of showing the menu first. This skill is the index, for the moment before the user knows what to ask for.

## What You Give It

Nothing. Help needs no input, no channel data, and no files. Never ask the user for numbers, links, or exports before showing the list. If the user adds a topic or a goal along with the help request, note it and use it only for the closing pointer in step 4 of the workflow.

## The Core Discipline of This Skill

The list is a fixed, closed set: the 31 working skills of this pack plus yt-help itself, 32 in total. Print them all, grouped exactly as the Output Format below shows, with the exact command spellings. Never add a skill that is not in the pack, never drop one because it seems less useful, and never rename a command. If a user asks for something no skill in the pack does — recording video, editing footage, designing a finished thumbnail image, publishing — say so plainly at the end, using the honest limits in the pack README, instead of inventing a command that sounds close.

## Workflow — Follow These Steps in Order

1. **Print the full grouped command list**, exactly as given in the Exact Output Format below: four groups (Making the video, Shorts, Growing the channel, Audience and money), every command with its one line description, and yt-help itself listed at the end. Do not shorten the list, summarise groups away, or show only the "most popular" skills.
2. **Show the plain-words example.** Right after the list, print the line from the output format that shows the user they can skip commands entirely and just say what they want in a normal sentence.
3. **Ask what they want to run.** End with one short question asking which job they want to do, or what they are working on. Keep it to one question, not a form.
4. **If the user named a topic or goal** with their help request, add one pointer line before the closing question naming the one or two skills that fit it best, by their exact commands. This is a pointer only — do not start running that skill until the user confirms or gives it the input it needs.
5. **Hand off cleanly.** When the user picks a job, the matching skill takes over from there, with its own inputs and workflow. Do not try to do the other skill's work inside the help reply.

## Exact Output Format

Output in exactly this structure. Keep the headings, the grouping, the order, and the command spellings.

```text
YOUTUBE AGENT SKILL PACK — ALL 32 COMMANDS

Every skill also works in plain words. You never have to remember a command.

MAKING THE VIDEO
/yt-script — Write the full script for a video, hooks scored from 21 formulas
/yt-package — Title and thumbnail designed as one pair
/yt-doctor — Diagnose and fix a script you already wrote
/yt-edit — Turn a transcript into an edit list with timecodes
/yt-chapters — Chapters built from the transcript, checked against YouTube's rules
/yt-thumbnail-ab — Three thumbnail concepts, scored, with a testing plan

SHORTS
/yt-shorts — Cut self contained Shorts out of a long video
/yt-shorts-series — A 30 day Shorts series around one theme

GROWING THE CHANNEL
/yt-viral — Niche research ranked by how far each video beat its channel's normal views
/yt-retention — Read your retention export: where viewers leave, and the exact fixes
/yt-seo — Description, the few tags worth having, and the three searches to target
/yt-audit — Whole channel review from your own numbers, ending in ONE priority fix
/yt-competitor — A competitor channel teardown: what to copy, what gap to own
/yt-evergreen — Search driven topics scored for staying power, plus a refresh plan for old videos
/yt-series — Turn one topic into a multi part series with cliffhangers
/yt-idea-bank — A persistent idea bank: capture, score, and ask what to make next
/yt-plan — A week planned around the hours you actually have

AUDIENCE AND MONEY
/yt-comment — Comments sorted into questions, praise, criticism, and spam, replies drafted in your voice
/yt-community — Community tab posts that earn the next view
/yt-collab — Find the right collab partners and draft the pitch
/yt-sponsor — Rate card from your real numbers, outreach drafts, deal checklist
/yt-money — A monetization roadmap in the right order for your channel's size
/yt-course — Turn a video series into a paid course
/yt-email — Build an email list from your channel, with a welcome sequence
/yt-podcast — Turn videos into podcast episodes with titles and show notes
/yt-repurpose — One video into a vertical cut, a Threads post, a LinkedIn post, and an article outline
/yt-translate — Dubbing and localization plan, languages ranked with reasons
/yt-live — Live stream planner: run of show, opening hook, chat prompts, after stream plan
/yt-launch — Brand new channel launch kit: first 10 videos, trailer, About page, 30 day calendar
/yt-faceless — The faceless pipeline: script to scene list, voiceover block, image prompts, assembly checklist
/yt-report — Your month in plain words: what grew, what fell, and 3 actions for next month

HELP
/yt-help — This list

OR JUST SAY IT IN PLAIN WORDS
Example: "Write me a script for a video about how a small cafe makes money."

What would you like to run?
```

If the user named a topic, insert the pointer line just before the closing question, in this form: "For [topic], start with /yt-[command] — [one short reason]." Nothing else in the format changes.

## Honesty Rules

- **List only the real skills.** The complete set is the 31 working skills named in the Output Format plus yt-help itself, 32 in total. Never invent a command, never present a skill from another pack as part of this one, and never describe a capability no skill here has.
- **Keep the descriptions accurate.** Each one line description must match what that skill actually does. Do not upgrade a description with promises the skill itself does not make — no guaranteed views, rankings, subscribers, or income, here or anywhere in the reply.
- **Say what the pack does not do.** If the user asks for recording, filming, editing footage, designing finished thumbnail artwork, or publishing and uploading, state plainly that the pack writes and plans only, and those steps stay with the user. Do not offer a workaround command.
- **Never ask for data in a help reply.** No channel numbers, exports, or links are needed to show the list. Data belongs to the skill the user picks next, and that skill will ask for its own inputs.
- **Do not run another skill uninvited.** A topic mentioned alongside a help request earns a one line pointer, not a full script, plan, or audit. Wait for the user to choose.
