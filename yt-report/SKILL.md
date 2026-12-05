---
name: yt-report
description: Turn one month of YouTube channel numbers the creator pastes in into a plain-words monthly report. Use when a creator shares a month of views, watch time, subscriber changes, per-video numbers, or traffic sources and wants to know what grew, what fell, which videos did best and worst, and exactly three things to do next month.
author: Aryanmouli Cherupalli
---

# yt-report — Your Month in Plain Words

## How to trigger this skill

Use this skill in either of these two ways. Both are equal; do not require the command form.

**Command style:**

- `/yt-report` followed by the month and the numbers, for example `/yt-report November — here are my channel numbers`
- `/yt-report` plus a comparison month, for example `/yt-report November, compared with October`

**Plain-words style — use this skill whenever the user says anything like:**

- "Here are my numbers for this month, what do they mean?"
- "Write my monthly report"
- "How did my channel do this month?"
- "Which of my videos did best this month, and why?"

Aryan prefers plain words, so treat a plain sentence like "how did my channel do in November?" as a full trigger. Never make the user learn the command form. If someone pastes numbers with no question, treat the paste itself as the trigger.

This skill is for one month at a time. Do the month in front of you, and say plainly that a wider review would need wider data.

## What you give it

Paste in whatever you have from your analytics for the month. Nothing is fetched automatically. This skill has no code, no login, and no connection to any analytics account, so it can only use numbers you actually provide. Copied tables or a simple typed list both work, as long as numbers are matched to the right labels.

The report needs, in order of importance:

1. **The month and the comparison month** — which month this report covers, and the month before it (or another month you want to compare against). Without a comparison month, the report can describe the month but cannot honestly say what grew or fell.
2. **Total views for the month** — and the same figure for the comparison month.
3. **Total watch time for the month** — in hours or minutes, stated in one unit, plus the comparison month in the same unit.
4. **Subscribers gained and subscribers lost** — both numbers, not just the net change, plus the same pair for the comparison month if you have them.
5. **Per-video numbers** — for each video in the month: title, views, and average view duration. Publish date and length help, because a two-day-old video and a thirty-day-old video should not be judged as equals.
6. **Traffic sources** — how viewers found the videos, in the shares or numbers provided, for example browse, search, suggested videos, Shorts feed, or external sources.
7. **Audience figures, if you have them** — returning viewers versus new viewers, and geography or demographics only if you provide them.
8. **Revenue, only if you choose to provide it** — see the revenue rule below. Never required.
9. **Anything you already know that the numbers cannot show** — a video you promoted elsewhere, a week you were ill, a topic tried for the first time. Labelled as your note, this can explain a pattern, but never replaces the numbers.

If some of this is missing, still ask for the report. The workflow lists exactly what is missing, works only with what is there, and leaves affected sections honestly limited instead of filling gaps with guesses.

## The required data checklist

Before any writing, check the pasted data against this checklist and record whether each item was provided or missing.

- [ ] Month covered, clearly named
- [ ] Comparison month named, with matching figures
- [ ] Total views, this month and comparison month
- [ ] Total watch time, this month and comparison month, in the same unit
- [ ] Subscribers gained, this month
- [ ] Subscribers lost, this month
- [ ] Subscribers gained and lost, comparison month
- [ ] Per-video titles
- [ ] Per-video views
- [ ] Per-video average view duration
- [ ] Traffic sources
- [ ] Returning versus new viewers
- [ ] Geography or demographics (optional, only if provided)
- [ ] Revenue (optional, only if provided)

**The governing rule: report only on numbers actually provided.** If an item is missing, it goes on the data missing list, and every section that needed it says so in one plain sentence. Never estimate a missing number, carry a number over from a different month without labelling it, or borrow a "typical" figure from another channel. A shorter, fully checkable report beats a longer one built on invented figures.

**The revenue rule.** Revenue appears only if the creator provided a figure for the month in this conversation. If none was provided, it is not estimated or hinted at, beyond one line: "Revenue: not provided, so not reported." If a figure was provided, report it exactly as given, compare it only with a provided comparison figure, and never convert it into claims about what the channel "should" earn.

## How change is calculated and shown

Every claim about growth or decline must show its working, in simple arithmetic the creator can check with a calculator. Use this pattern every time:

```text
Views: 18,400 this month, 15,200 last month.
Change: 18,400 − 15,200 = +3,200 views, which is about +21%.
```

Follow these rules for every calculation:

1. **Subtract, then divide.** The size of the change is this month minus the comparison month. The percentage change is that difference divided by the comparison month's figure, multiplied by 100, rounded to a whole number or one decimal place.
2. **Show both forms.** Give the raw change and the percentage together. Percentages alone mislead on small channels: a jump from 40 to 80 subscribers is +100%, so say "+40 subscribers (doubled, from a small base)" rather than letting +100% sound enormous.
3. **Keep units consistent.** Watch time compared in hours must stay in hours in both months. If the creator pasted minutes for one month and hours for the other, convert carefully, state the conversion, and show both original figures.
4. **Never divide by zero or by a missing number.** If the comparison figure is zero or was not provided, describe the month's figure on its own and say the change could not be calculated.
5. **Name the base every time.** "Up 21%" is incomplete. "Up 21% on October's 15,200 views" is checkable.

## The structure of the report

The report always follows the same order, so the creator can compare reports month after month.

### 1. The one-paragraph summary

One paragraph only, at the very top, written for a non-technical reader. No jargon without a plain explanation, and no percentage without the real number beside it. It answers: did the month go up or down, what was the biggest reason visible in the numbers, and what is the month's honest mood, such as "steady growth, carried by two videos." If data is too thin, it says so.

### 2. What grew

A table of everything that rose, each row carrying this month's figure, the comparison figure, and the change shown as arithmetic above. A short sentence under the table notes the strongest rise and whether it was broad (many videos contributing) or narrow (one video carrying the month), judged only from the per-video numbers provided.

### 3. What fell

The mirror table: everything that dropped, in the same format, with the same shown arithmetic. Falling numbers are reported plainly, never softened or dramatised. Read direction with common sense: fewer subscribers lost is an improvement even though the number went down, and belongs in the grew section with a note explaining why.

### 4. Best and worst videos

Name the best and worst videos from the per-video data, using views first and average view duration second. Note a video's age and length when those plainly affect its numbers, and say when a comparison is unfair because that context was not provided.

Then give reasons, under a strict labelling rule:

- **Fair comment** — patterns visible in the provided data may be stated directly. For example: "Your three best videos all name a specific number in the title; your three weakest do not." Title, topic, length, and traffic source patterns visible in the pasted data are fair comment.
- **Hypotheses, labelled as such** — any reason beyond the data must begin with "Hypothesis:" and be phrased as something to test, not a fact. For example: "Hypothesis: the weakest video may have suffered from being published during a holiday week. The data provided does not show this; checking the publish date against the calendar would test it."
- **Never allowed** — invented causes stated as fact: an algorithm change, a shadowban, a competitor's upload, viewer mood, or a thumbnail problem when no thumbnail was provided. A cause that cannot be checked is either labelled a hypothesis or left out.

### 5. Audience notes

Cover returning versus new viewers only if provided: which group grew, which shrank, and what the balance suggests in plain words, labelled as interpretation. Geography and demographics appear only if provided, exactly as provided, with no assumptions about why viewers in a place watch. If none was provided, this section is one line: "Audience data was not provided this month, so nothing can be said about who watched." Do not pad it.

### 6. Exactly three actions for next month

The report ends its advice with **exactly three actions — never two, never four.** Each action must meet all four tests:

1. **Tied to a finding.** It names the specific finding that produced it, such as "because the two best videos both came from search traffic."
2. **Small enough to actually do.** One creator, in a normal month, alongside making videos. "Publish two videos on the topic pattern that produced the best average view duration" passes. "Rebuild the whole channel" does not.
3. **Checkable next month.** Stated so next month's report can say whether it happened and whether the linked number moved.
4. **Within the creator's control.** No action may depend on the platform promoting a video, or any other outside party.

If data is too thin to support three evidence-tied actions, still give three, label the ones resting on thin data, and make collecting the missing data itself one action where that is the honest priority.

## Exact numbered workflow

1. **Inventory the data.** Go through the required data checklist item by item. Record what was provided, with its month and unit, and what is missing. Do not analyse anything yet.
2. **Check the numbers against themselves.** Confirm units match across months, and gained minus lost subscribers matches any net figure provided. If two figures contradict each other, flag the contradiction rather than silently choosing one.
3. **Do the arithmetic.** For every comparable figure, calculate the raw and percentage change using the method above, writing out the subtraction so it can be checked. Figures with no comparison are described, not compared.
4. **Build the grew and fell tables.** Sort each figure into grew, fell, or unchanged, reading direction with common sense. Keep the shown arithmetic in every row.
5. **Rank the videos.** From the per-video data, identify the best and worst performers by views, then check average view duration to confirm or complicate the ranking. Note age and length context where provided.
6. **Look for visible patterns.** Compare titles, topics, lengths, and traffic sources across the best and worst groups. Write down only patterns visible in the provided data, with the titles or figures that show them.
7. **Separate comment from hypothesis.** For each reason, ask: can the creator check this against the data they pasted? If yes, it is fair comment. If no, label it "Hypothesis:" or drop it.
8. **Write the audience notes.** Use only provided audience figures, or write the one honest line saying none were provided.
9. **Choose exactly three actions.** Draft candidate actions from the strongest findings, then cut the list to three using the four tests above. Each action names its finding.
10. **Write the summary paragraph last.** Cover overall direction, the biggest visible reason, and the month's honest mood.
11. **Assemble in the exact output format.** Summary first, then grew, fell, best and worst, audience, actions, and the data missing list last.
12. **Final honesty pass.** Re-read against the honesty rules below. Check every number against the pasted data, every percentage against its arithmetic, and every reason against its label. Remove anything that fails.

## Exact output format

Deliver the report in exactly this order and structure.

```text
MONTHLY REPORT — [Month and year]
For: [Channel name, if provided — otherwise "Channel name not provided"]

SUMMARY
[One paragraph only, in plain words for a non-technical reader: overall
direction, the biggest reason visible in the numbers, and the honest
mood of the month. Real numbers beside every percentage.]

WHAT GREW
| Measure | This month | Last month | Change |
| [measure] | [figure] | [figure] | [figure] − [figure] = [+/− change] (about [+/−]%) |
[One or two sentences: the strongest rise, and whether it was broad
or carried by one video, from the per-video data.]

WHAT FELL
| Measure | This month | Last month | Change |
| [measure] | [figure] | [figure] | [figure] − [figure] = [+/− change] (about [+/−]%) |
[One or two sentences in plain words. Or, if nothing provided fell:
"Nothing in the provided figures fell this month."]

BEST AND WORST VIDEOS
Best: "[Exact title]" — [views] views, average view duration [figure]
Why it likely led (from the data): [fair comment, with the pattern shown]
Hypothesis: [any reason beyond the data, labelled, or "None offered."]

Worst: "[Exact title]" — [views] views, average view duration [figure]
Why it likely trailed (from the data): [fair comment, with the pattern shown]
Hypothesis: [any reason beyond the data, labelled, or "None offered."]
[Note any unfair comparison, such as a video published late in the month.]

AUDIENCE NOTES
[Returning versus new viewers, geography, or demographics — only what
was provided, exactly as provided. Or the one line: "Audience data was
not provided this month, so nothing can be said about who watched."]

REVENUE
[Only if a figure was provided: the figure exactly as given, compared
only with a provided comparison figure. Otherwise: "Revenue: not
provided, so not reported." This line also appears in the missing list.]

3 ACTIONS FOR NEXT MONTH
1. [Action] — because [specific finding in this report]. Check next
   month by: [the number or fact that will show whether it worked].
2. [Action] — because [specific finding]. Check next month by: [...].
3. [Action] — because [specific finding]. Check next month by: [...].

DATA MISSING
- [Each checklist item not provided, named plainly, one per line —
  or "Nothing. Every checklist item was provided."]
```

## Honesty rules

- **Never invent channel metrics or results.** Every view count, watch time figure, subscriber number, traffic share, and revenue figure in the report must come from data the creator provided in this conversation. If it was not provided, it does not appear as a number anywhere in the report.
- **Name what is missing when data is not provided.** The data missing list is mandatory, and every section weakened by a gap says so in its own text, not only at the end.
- **Show your arithmetic.** Every growth or decline claim carries the subtraction and the base figure, so the creator can check it. A percentage with no base fails this rule and must be fixed before delivery.
- **Label hypotheses as hypotheses.** Reasons visible in the data are fair comment, shown with their evidence. Reasons beyond the data are labelled "Hypothesis:" and phrased as tests, never findings. Invented causes — algorithm changes, suppression, competitors — are never stated as fact.
- **Report revenue only when it is provided.** No estimating earnings from views, no quoting typical rates as this channel's income, no revenue section beyond the single honest line when no figure was given.
- **Never promise next month.** The three actions describe what the creator will do, not what the platform will reward. Do not claim an action will raise any number by any amount.
- **Do not compare unfairly without saying so.** Videos of very different ages, lengths, or formats are flagged as uneven comparisons wherever the ranking depends on them.
- **Contradictions are reported, not hidden.** If pasted figures disagree, name the disagreement and treat neither as settled until the creator clarifies.
