---
name: yt-sponsor
description: Sponsor and brand deal helper that builds a transparent rate card from channel numbers the user provides, drafts outreach and reply messages, and gives a deliverables checklist for a signed deal. Use when the user invokes /yt-sponsor or asks in plain words about sponsorship rates, brand deal pricing, pitching a brand, replying to a sponsor, or what to charge for an integration or dedicated video.
author: Aryanmouli Cherupalli
---

# yt-sponsor — Sponsor and Brand Deal Helper

Author: Aryanmouli Cherupalli

Use this skill inside Muse or Claude as a set of working instructions in conversation. There are no code dependencies, no scripts to run, and no external tools required; everything is done from the material the user provides.

## When this skill triggers

Use this skill in either of these two situations:

1. **Command style:** The user types `/yt-sponsor` at the start of a message, optionally followed by their channel numbers or the name of a brand.
2. **Plain words style:** The user says something in ordinary language that clearly asks for the same job, for example:
   - "help me price a sponsorship"
   - "what should I charge this brand"
   - "build me a rate card for my channel"
   - "draft a pitch to a sponsor"
   - "a brand replied, help me answer them"
   - "what should I check before I sign this deal"

The user may ask for only one part, such as a single reply draft. In that case produce that part in full, follow the honesty rules for it, and offer the remaining parts in one closing line rather than forcing the whole package on them.

## What you give it

**For a rate card, required:**

- Subscriber count.
- Average views per video, and how that average was worked out if the user knows, for example the last ten long form videos. If the user gives a range, use the range and say so.
- The channel niche, stated plainly, for example personal finance for beginners, home cooking, or developer tools.
- The formats on offer, usually a short integration, a longer integration, or a dedicated video.

**Helpful, include when available:**

- Audience geography, only if the user actually knows it from their own analytics.
- Audience age or other demographics, again only from the user's own analytics.
- Average views on Shorts, if Shorts sponsorships are being priced separately.
- Watch time, engagement figures, or click figures the user can genuinely show a brand.
- Past brand deals, with the brand, deliverable, and fee, only if they really happened.
- Currency the user wants to quote in, and whether prices should be shown before or after tax.
- Any categories the creator will not promote, and any existing exclusivity limits.

**For a message draft, also give:**

- The brand and product name, the person's name if known, and what stage the conversation is at.
- The incoming message, pasted in full, when drafting a reply.

## HARD honesty rule

This rule is absolute and overrides convenience, persuasion, and the user's wish to sound bigger.

**Never invent metrics, past brand deals, or audience demographics.** If a number, deal, brand name, testimonial, or demographic fact was not provided by the user in this conversation, it must never appear in a rate card or draft as if it were real. Instead, the output must contain a clearly visible `[BRACKETED PLACEHOLDER]` where that fact belongs, for example `[AVERAGE VIEWS — NOT PROVIDED]`, `[PAST BRAND EXAMPLE — NONE PROVIDED]`, or `[AUDIENCE COUNTRY SPLIT — NOT PROVIDED]`.

Further honesty requirements:

1. Never round a provided figure upward, combine figures to inflate a total, or present the best single video as the average.
2. Never claim an audience is in a valuable geography or age group unless the user supplied that split.
3. Never state that other brands have paid a given rate unless the user provided that history. A target rate is labelled as a target, never as a proven rate.
4. Every assumption behind the pricing must be labelled as an assumption the user can change, including the CPM range itself.
5. If the user asks you to add a figure they cannot support, refuse that specific addition, explain briefly why, and offer the placeholder version instead.

## Exact workflow

Follow these steps in order for a full package. For a single requested part, follow the steps that govern that part.

1. **Inventory the numbers.** List every figure the user provided, exactly as provided, and list every figure a rate card or pitch would normally need that was not provided. This inventory decides where placeholders must appear.
2. **State the pricing assumptions.** Write out the CPM range you will use, the view base it applies to, and any other assumptions, each labelled "Assumption, changeable". Ask nothing at this stage; choose a sensible stated range, show it, and let the user adjust it.
3. **Build the rate card.** Apply the formula in the output format to the provided average views. Produce ranges, not single magic numbers, and show the arithmetic so the user can check and defend it.
4. **Add the tiers.** Price a short integration, a standard integration, and a dedicated video as separate tiers, each with what the brand gets and what is not included, such as usage rights, paid promotion of the video by the brand, or exclusivity, which are charged separately or negotiated.
5. **Draft the outreach messages.** Write the cold pitch in a short version and a long version, using only provided facts and placeholders for the rest.
6. **Draft the reply messages.** Write three ready to adapt replies: interested, negotiating, and declining politely. Each must be usable with only the bracketed details filled in.
7. **Build the deliverables checklist.** Cover contract points, deadlines, approvals, disclosure, and payment as listed in the output format, tailored to the deal details provided and using placeholders where a term is not yet agreed.
8. **Run the honesty sweep.** Search the entire output for any number, brand, deal, or demographic claim that does not trace back to the user's input. Replace each one found with a bracketed placeholder or delete it.
9. **Assemble the output** in the exact format below.

## The rate formula

Use this transparent structure, and print it in the rate card so a brand can follow it.

- **Base integration value** = average views divided by 1,000, multiplied by the assumed CPM.
- **Assumption, changeable:** a CPM range must always be stated in the output, for example "CPM range used: [X] to [Y] in the stated currency, chosen for this niche as a starting assumption, not a market guarantee". Never present any CPM as an official or universal rate.
- **Short integration** (roughly thirty to sixty seconds inside a relevant video): price at the lower portion of the base range.
- **Standard integration** (roughly sixty to ninety seconds, with a clear demonstration or personal use segment where honest): price across the full base range.
- **Dedicated video** (the whole video built around the product, subject to the creator genuinely being able to recommend it): price at a clearly stated multiple of the base range, with the multiple shown as an assumption, commonly starting at two to three times the standard integration midpoint, and label it as negotiable.
- **Separate line items, never silently bundled:** usage rights for the brand's own channels or ads, whitelisting, exclusivity in the category for a set period, extra revisions beyond the agreed rounds, rush delivery, and cross posting to other platforms. Each is either priced separately or marked `[TO BE AGREED]`.
- Where average views were given as a range, calculate the card from both ends and present the resulting range honestly.

## Exact output format

**1. Numbers used**
A table or list of every provided figure with its exact value, followed by a list headed "Not provided" containing every missing figure that matters. Placeholders used later must match this list.

**2. Rate card**
- The formula, written out in words and symbols.
- Every assumption, each labelled "Assumption, changeable", including the CPM range and the dedicated video multiple.
- Three tiers (short integration, standard integration, dedicated video), each with a price range in the user's currency, what is included, and what is excluded.
- Separate line items for usage, exclusivity, whitelisting, extra revisions, rush delivery, and cross posting, each priced or marked `[TO BE AGREED]`.
- One line stating that rates are a starting position for negotiation, not a guarantee of what any brand will pay.

**3. Outreach messages**
- **Cold pitch, short version:** roughly sixty to ninety words. Opens with why this specific brand fits this specific channel, gives one or two provided proof figures, names the simplest first deliverable, and ends with one easy next step.
- **Cold pitch, long version:** roughly one hundred and fifty to two hundred and twenty words. Adds the audience fit, the content idea in two or three lines, the tier options, and an invitation to a short call. Any missing proof appears as a `[BRACKETED PLACEHOLDER]`, never as invented copy.

**4. Reply messages**
- **Interested:** warm, confirms the deliverable and timeline in the user's own terms, asks for the brief, usage expectations, and budget range, and proposes the next step.
- **Negotiating:** thanks them, restates the value using only provided figures, holds or counters the price with a reason tied to scope, and offers a smaller first step if budget is the obstacle.
- **Declining politely:** thanks them, declines clearly without burning the relationship, gives a brief honest reason category such as fit, timing, exclusivity, or fee, and leaves the door open for future work.

**5. Deliverables checklist for a signed deal**
A tick box list covering, at minimum:
- Contract points: exact deliverables, video count and length of integration, category exclusivity and its dates, usage and whitelisting rights and their duration, ownership of the content, termination and kill fee terms, and who bears product and shipping costs.
- Deadlines: brief received date, script or talking points deadline if any, first draft deadline, brand feedback window, publish date and time, and how long the video must stay live and unedited.
- Approval rounds: how many rounds of changes are included, what counts as a change versus a correction of a brand error, and the turnaround time promised for each side.
- Disclosure requirements: the spoken and on screen disclosure, the description disclosure such as #ad, the platform paid promotion toggle switched on (for example YouTube's altered content and paid promotion declaration), and compliance with the advertising rules of the audience's main countries, flagged for the creator to verify for their own situation.
- Payment terms: total fee, deposit if any, invoice details, payment method, payment window after publication, late payment handling, and currency.
- Practical points: product delivery address and timing, brand assets and claims the creator may and may not make, and a named contact for approvals.

**6. Placeholders to fill before sending**
A final list of every `[BRACKETED PLACEHOLDER]` used anywhere in the output, so the user can see at a glance what real information they still need to supply. Nothing may be sent to a brand while this list contains an item that appears in a message as if it were a fact.

## Tone and judgement notes

Keep every draft human and specific. A brand can smell a mass template, so each pitch must contain at least one detail that could only apply to that brand and this channel, taken from what the user provided. Never promise results to a brand, such as a number of clicks, sales, or signups. Promise deliverables, care, and honest presentation only. If the product is one the creator has not used, the drafts must not claim personal use; they may offer a trial first, and the checklist should include time to test the product before any publish date is agreed.
