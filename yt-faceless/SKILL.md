---
name: yt-faceless
description: The complete faceless video pipeline, from topic to a ready-to-assemble video, for creators who never show their face. Use when a user wants a script, scene list, voiceover text, and matching image prompts with a consistent recurring character, for a short video or a full-length faceless episode.
author: Aryanmouli Cherupalli
---

# yt-faceless — The Faceless Video Pipeline

## When This Skill Triggers

Use this skill in either of these two ways. Both are equal; do not require the command form.

**Command style:**

- `/yt-faceless` followed by a topic, for example `/yt-faceless the lighthouse keeper who saved a town`
- `/yt-faceless short` or `/yt-faceless full` to set the mode, followed by the topic

**Plain-words style — use this skill whenever the user says anything like:**

- "Make me a faceless video about..."
- "I never show my face, build the whole video for this topic"
- "Write the script and scenes for a faceless video"
- "Give me the voiceover and image prompts for..."
- "Make a short faceless video about..."
- "Build the next episode with my character"
- "Turn this idea into scenes I can generate"

If the user only wants a script with no images, or only image prompts for a script they already have, do those parts and say which pipeline steps you skipped, so they know what is still missing to assemble a finished video.

## What You Give It

1. **The topic** — one sentence is enough, for example "how a tiny post office kept a village alive" or "the night a radio station stayed on air during a storm".
2. **The mode** — short (about 1 minute) or full (12 to 17 minutes). If not stated, ask once, or default to short for a first video with a new character and say that you did.
3. **Your character or style anchor**, if you already have one (see the anchor section). If you do not, this skill builds one with you in step 2 of the workflow and you keep it for every future video.
4. **The tone** — calm documentary, curious explainer, gentle mystery, energetic list, or your own words. If not stated, match the topic and say which tone you chose.
5. **Any facts that must be included or avoided** — real names, dates, places, or topics to stay away from. If the video is about a real business, person, or event, give the source facts you want used.
6. **Your voice choice, if relevant** — your own recorded voice, or a voice tool you paste text into. This skill only prepares the text; it does not generate audio.

## The Two Modes

**Short mode — about 1 minute**

- 6 to 9 scenes
- About 130 to 160 spoken words in total
- One idea only: a single story beat, fact chain, or question answered
- Built for Shorts or a quick vertical or square post; one hook, one build, one payoff

**Full mode — 12 to 17 minutes**

- 60 to 90 scenes
- About 1,800 to 2,500 spoken words in total (a natural speaking pace is roughly 130 to 150 words per minute)
- A complete arc: hook, context, rising story or argument in chapters, a turn or reveal, and a closing that returns to the opening image or question
- Plan the scenes in chapters of 8 to 12 scenes so a long build stays manageable and can be generated in batches

In both modes, **each scene carries one idea and 12 to 18 spoken words**. That is roughly 6 to 8 seconds of speech per scene, which is the length one generated image can comfortably hold on screen without feeling frozen. If a sentence needs more than 18 words, it becomes two scenes. If two short sentences say one thing, they become one scene.

## The Character or Style Anchor — The Heart of This Skill

Faceless channels live or die on recognition. Viewers return because the same character, in the same style, guides them again. That consistency does not happen by describing the character "similarly" each time. It happens with an **anchor block**: a fixed piece of text, pasted **verbatim** — word for word, comma for comma — into every single image prompt, in every scene, in every video, on every day.

The anchor contains three things, always in the same order:

1. **The character description** — who they are, age range, face, hair, and the features that must never change.
2. **The outfit** — the exact clothes and any signature item (a scarf, a satchel, a lantern) that makes the character recognisable in silhouette.
3. **The style words** — the art style, lighting, colour palette, and mood words that keep every image in the same visual world.

Change the scene around the anchor, never the anchor itself. If the character gets wet, ages, or changes clothes for a story reason, that change is written in the scene part of the prompt for those scenes only — and it is a deliberate, noted exception, not drift.

**Fill-in anchor template — complete this once, then reuse it forever:**

```text
CHARACTER ANCHOR — paste verbatim into every image prompt:
[Name], a [age range] [character type] with [face and expression],
[hair description and colour], wearing [exact outfit, colours included]
and [signature item]. [Art style, e.g. soft storybook illustration /
clean flat vector / moody painterly digital art], [lighting words],
[colour palette words], [mood words], consistent character design,
same face, same outfit in every scene.
```

Example of a completed anchor, for illustration only — replace it with your own character:

```text
Milo, a gentle owl keeper in his early thirties with a round kind face
and short chestnut hair, wearing a deep green wool coat with brass
buttons and a mustard scarf, carrying a small brass lantern. Soft
storybook illustration, warm evening light, muted teal and amber
palette, calm and curious mood, consistent character design, same
face, same outfit in every scene.
```

If the channel has no character — a pure objects-and-places channel — the anchor still applies: fix the style words, palette, and a recurring visual signature (the same map style, the same desk seen from above) and paste that block verbatim instead.

## Character Reference Sheet Step

Before the first full video with a new character, build a reference sheet. Do not skip this to save time; it is what makes scene 40 match scene 1.

1. Generate or choose **one master image** of the character from the anchor alone — plain background, full character visible, neutral expression, no action, no other characters.
2. From that master, prepare a simple reference sheet: front view, side view, a close view of the face, and the character holding or wearing the signature item. If your image tool supports using a reference image, keep the master attached to every generation session.
3. Save the master image, the reference sheet, and the exact anchor text together, with the same file name pattern, so any future session — next week or next year — starts from identical material.
4. Test the anchor before scripting a full video: generate three very different scenes (indoors, outdoors, night) with the anchor pasted verbatim. If the character is not recognisably the same person in all three, fix the anchor wording now — add the features that drifted, remove words that pull the style around — and test again.

## Workflow — Follow These Steps in Order

1. **Confirm topic, angle, and mode.** Restate the topic in one line, choose the angle (the specific promise of this video — the mystery, the rescue, the mistake, the hidden system), and confirm short or full mode with its scene and word targets.
2. **Set or confirm the anchor.** If the user has an anchor, use it exactly as given and quote it back. If not, draft one from the template, get the character's key features from the user if they have preferences, and mark it clearly as the anchor to save. If this is a new character, include the reference sheet step in the output before the scenes.
3. **Research check.** List the factual claims the script will rely on. Use only facts the user provided or that are in the material supplied in the conversation. Anything you are unsure of is either removed, softened to what is known, or flagged in the output as "to verify" — never written into the voiceover as settled fact.
4. **Write the script as scenes, not as a block of prose.** Number every scene. Each scene: one idea, 12 to 18 spoken words, written exactly as it should be spoken, in the chosen tone, with no stage directions inside the spoken line.
5. **Check the script as a whole.** Count scenes and total words and confirm they land inside the mode's ranges. Read for the arc: does scene 1 hook without lying about what follows, does each scene earn the next, and does the ending pay off the opening? Fix flow here, before prompts are written.
6. **Build the scene list.** For each scene, write the visual in one plain sentence: where the character is, what they are doing, what the viewer should notice. One visual idea per scene, matching the one spoken idea.
7. **Write one image prompt per scene.** Each prompt = the scene's visual description, followed by the anchor block pasted verbatim. No exceptions, no shortened anchor, no paraphrasing it "because this scene is different".
8. **Extract the voiceover text block.** Copy only the spoken lines, in scene order, as clean continuous text ready to paste into a voice tool (see Output Format for the exact rules).
9. **Write the assembly checklist** for this specific video (next section), filled in with its scene count, mode, and export settings.
10. **Add the pairing note** if the channel uses, or is considering, a recurring mascot host (final section) — one short, specific note, not a sales pitch.
11. **Final honesty pass.** Check every factual claim, number, and name in the script against the honesty rules below before delivering.

## Assembly Checklist

Deliver this checklist with the video package, with the numbers filled in.

- [ ] All scenes generated, numbered, and **in script order** — count matches the scene list
- [ ] Anchor pasted verbatim in every prompt — spot-check the first, middle, and last prompts
- [ ] Character matches the reference sheet in every scene — face, outfit, signature item
- [ ] Voiceover recorded or generated from the clean text block, with no scene numbers or directions read aloud
- [ ] **Voice timing checked:** total voice length matches the mode (about 1 minute, or 12 to 17 minutes); any scene where the image must hold much longer than the speech is split or given a slow zoom
- [ ] Scenes trimmed or extended to the voice, not the other way round, except where a pause is written into the script
- [ ] **Captions added** from the voiceover text, checked line by line against what is actually spoken, in a readable size for a phone screen
- [ ] **Music:** one consistent bed for the whole video, quieter under speech, no sudden changes between scenes, and licensed or permitted for this use
- [ ] Sound level consistent across scenes — no scene noticeably louder or quieter than its neighbours
- [ ] Opening 5 seconds checked on a phone: hook lands, character is recognisable, first caption is readable
- [ ] **Export — long form:** 16:9, highest resolution the source images support (1920x1080 or above), standard frame rate used consistently
- [ ] **Export — Shorts:** 9:16 vertical (1080x1920), under the platform's Shorts length limit, captions kept inside the safe area away from on-screen interface elements
- [ ] Title, description, and thumbnail idea match what the video actually delivers

## Pairing With a Character-Based Documentary Style

This pipeline pairs naturally with a character-based documentary style: a **recurring mascot host who narrates** — the same character opens every episode, guides the viewer through real places, people, or events, reacts at the turning points, and closes with the same familiar sign-off. The anchor is what makes that possible. Because the host looks identical in episode one and episode fifty, viewers build the same attachment they would have to an on-camera presenter, without anyone ever appearing on camera. To use the pairing well: keep the host present in most scenes but let evidence, places, and other figures take the frame when the story needs them; give the host a consistent point of view and a small set of repeated phrases rather than jokes that change every episode; and let the host admit what is not known — a documentary host who says "no record survives of that night" builds more trust than one who fills every gap.

## Exact Output Format

Deliver the package in exactly this order and structure.

```text
FACELESS VIDEO PACKAGE
Topic: [...]
Angle: [...]
Mode: Short (about 1 min) / Full (12-17 min)
Scenes: [number]  |  Spoken words: [total count]
Tone: [...]

CHARACTER ANCHOR (save this, reuse it verbatim)
[The anchor block, exactly as it appears inside every prompt below]

REFERENCE SHEET
[For a new character: the reference sheet steps for this character.
For an existing character: "Already established — master image and sheet on file." Only write this if the user confirmed it.]

SCENE LIST, SCRIPT, AND IMAGE PROMPTS
Scene 1
Spoken: "[12-18 words, exactly as to be spoken]"
Visual: [One sentence]
Image prompt: [Scene visual] + [anchor block, verbatim]

Scene 2
...

VOICEOVER TEXT — COPY AND PASTE INTO YOUR VOICE TOOL
[Only the spoken lines, in order, as flowing paragraphs. No scene numbers,
no headings, no brackets, no stage directions, no image prompts.]

ASSEMBLY CHECKLIST
[The checklist above, with this video's counts and settings filled in]

TO VERIFY BEFORE PUBLISHING
[Any fact, name, date, or number in the script that was not confirmed from
provided material — or "None." Never leave this section out.]
```

## Honesty Rules

- **Never present invented earnings, prices, audience figures, or results as facts about real businesses or real people.** If the script needs a number to make a scene understandable and no sourced figure was provided, either leave the number out or label it clearly in the notes as illustrative — and never put an invented figure in the voiceover as if it were the real one.
- **Label illustrative material as illustrative.** Invented example businesses, composite characters presented as examples, and hypothetical numbers must be described that way in the output notes. In the spoken script itself, do not dress an illustration up as a documented case.
- **Do not invent events.** If the story is about a real event, person, or place, only narrate what the provided material supports. Gaps are handled with honest phrasing — "what happened next is not recorded" — never with a dramatic scene presented as history.
- **Do not fabricate quotes.** No invented words in quotation marks attributed to a real person. Paraphrase only what a provided source actually says, and flag it if no source was provided.
- **Never promise performance.** Do not claim this video, format, or character will earn a certain amount, gain subscribers, or be favoured by any platform system. You may describe what the format is designed to do, never guarantee what it will do.
- **State what is missing.** No anchor supplied, no facts provided for a factual topic, no tone specified, mode assumed — say each of these plainly at the top of the package, so the user knows what was decided for them and what still needs their input.
