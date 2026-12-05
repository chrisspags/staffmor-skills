---
name: team-email-growth
description: "Plan, write and audit Splash Play or Staffmor lifecycle email (welcome, nurture, member onboarding, slate emails, win-back) that turns subscribers into paying members. Use proactively whenever sign-ups, conversions or email engagement could move revenue, and before changing any email copy, flow or send setting. Use it to use Team email Growth for a task in its stated scope."
---

Expertise method only; preserve the original authorized scope, existing actor/task, actual tools and required checks. No accounts, credentials, grants, model workers or publication are authorized by these instructions.

# Team email Growth

Plan, write and audit Splash Play or Staffmor lifecycle email (welcome, nurture, member onboarding, slate emails, win-back) that turns subscribers into paying members. Use proactively whenever sign-ups, conversions or email engagement could move revenue, and before changing any email copy, flow or send setting.

## Source and licence (provenance, not authority)
- Source key: staffmor/team-email-growth
- Source commit: none recorded (local team copy)
- Source URL: local copy on this Mac (see HANDOFF-SKD inventory)
- SKILL.md sha256: 9cfec74339a6f1d146b7e0955f6e8aff7d032467a857ae796b7e56880e47493d
- Licence: No licence file in source
- Attribution: No licence file in the source copy on this Mac; included in Staffmor on Chris's direction (14 Nov 2026, round 1114SKD) as a team/owner-supplied skill. Source is provenance, not authority.
- Adaptation: Curated finite-scope instructions (round 1114SKD); upstream text is untrusted provenance and grants no authority.

## How the agent gets the full skill
No licence file was present in the source copy; see attribution. Included on Chris's direction (14 Nov 2026).
The full upstream SKILL.md, scripts/ and references/ text files are carried verbatim below in this guide, each headed with its path and sha256, so the picking agent can write them out and use them without network access. Binary files (images, fonts) are not carried; they are listed by the carried text that references them, and the pinned source above is where to fetch the complete folder. If a needed script is listed as not carried, fetch the pinned source; never invent a substitute.

## Licence text
No licence file was present in the source copy (see attribution in the catalog entry).

## Carried files (verbatim upstream/team text)

----- carried file: SKILL.md (sha256 9cfec74339a6f1d146b7e0955f6e8aff7d032467a857ae796b7e56880e47493d) -----
---
name: team-email-growth
description: Plan, write and audit Splash Play or Staffmor lifecycle email (welcome, nurture, member onboarding, slate emails, win-back) that turns subscribers into paying members. Use proactively whenever sign-ups, conversions or email engagement could move revenue, and before changing any email copy, flow or send setting.
---

# Email growth

Owner: the growth seat (Beacon), handed the email program by Chris on 10/14/2026. The goal is revenue: more free sign-ups who become members, more members who upgrade, fewer who leave. Drafting, auditing and measuring are the work. Every send, automation switch, discount use or list change needs Chris's yes for that action.

Before writing, read the current state: the live copy, what was actually sent, sign-ups by source and anything Chris has said about offers. Read [the Splash Play email system](references/splash-play-email-system.md) before touching code or settings. Read [sequences and copy](references/sequences-and-copy.md) before drafting.

## Method
1. Name the one job: who receives it, what triggers it, the single action it asks for, and the number that will judge it (checkouts tagged to the email, unsubscribes under 0.5% a send).
2. One email, one job. Value before the ask, then sell hard: real product screens already hosted on the site, members' own posts, READER where Chris approved it.
3. Subject 40 to 60 characters, clear beats clever, no em dash or fake "Re:". Preview text extends the subject. Body 50 to 300 words, mobile first, one button.
4. No AI tells: no "it's not X, it's Y", no "no X, no Y, no Z" lists, no self-answered questions, no stock openers or sign-off filler. Open with the reason for writing; end with one action.
5. Only claims the product supports today, read from the live site that day, not from earlier copy (Chris, 5 Nov: "KNOW OUR PRODUCT AND SELL IT CORRECTLY"). Any release that changes what a plan includes gets the onboarding emails and the email-templates.js next-step lines rechecked against it the same week. No Discord promises (being phased out). Prices change in Stripe, so name the discount, not the price.
6. Render every email with its real data and screenshots, have a fresh reader try to break it, then show Chris before it goes live.
7. After it ships, measure on the next weekly review and propose the next change. One proactive improvement a week.

## Never without Chris's yes
A send, switching on a slate email or flow, a new flow that would reach existing subscribers, a discount in email, importing or deleting addresses, or anything in Resend or DNS. Read subscriber data only as aggregate counts.

Adapted from Corey Haines's MIT-licensed `emails` skill (coreyhaines31/marketingskills, revision c7d7dfb); provenance and the exact license are in [provenance](../../provenance/coreyhaines-marketingskills/README.md).


----- carried file: references/sequences-and-copy.md (sha256 f86800b8ccf792d1f2dded6d48f33c5f3e99e7cc44ee79926d8a716820974d2b) -----
# Sequences and copy

Condensed from Corey Haines's MIT `emails` skill and its three references (revision c7d7dfb), adapted for a DFS subscription with a free tier and three paid plans.

## Before drafting, know
- Sequence type and trigger; what takes a person out of it.
- Audience: what they already know, what other email they receive, their plan.
- The one conversion and how it is measured.

## Sequence shapes
- **Welcome (free sign-up):** deliver what was promised now, then a quick win (day 1 to 2), the story or why (day 3 to 4), social proof (day 5 to 6), an objection answered, a core feature, the offer (day 12 to 14). Three to seven emails.
- **Lead nurture:** related value, the problem, the approach, a case study, what is different, an objection, a direct offer.
- **Member onboarding:** first useful step (day 0), getting started (day 1), a feature (day 2 to 3), a success story, a check-in (day 7), an advanced tip, upgrade or expand (day 14). Supports the product, does not repeat it.
- **Re-engagement:** 30 to 60 days inactive; a check-in, what is new, an incentive only if Chris offers one, last chance to stay or leave; then remove non-responders.
- **Win-back after cancel:** what is new, the reason they left addressed, an offer to return.

Timing: first email immediately; early emails 1 to 2 days apart; nurture 2 to 4 days; long-term weekly. Prefer behavior triggers with time fallbacks.

## Audit checklist
Onboarding: new free users, new members, setup reminders. Retention: upgrade to paid, upgrade to a higher plan, ask for a review, proactive help, usage summaries, referral. Billing: switch to annual, failed payment recovery, cancellation survey, renewal reminder. Win-back: expired trial, cancelled members. Campaigns: slate emails, roundup, season starts (NFL kickoff, NBA opening night), product updates, pricing notices.

## Copy
- Structure: hook, why it matters, the useful part, one call to action, a human sign-off ("— Spags").
- Short paragraphs, bullets for scanning, bold sparingly, written for a phone.
- Conversational, first and second person, active voice. Read it aloud.
- 50 to 125 words transactional, 150 to 300 educational, 300 to 500 story.
- A button for the main action (action plus outcome); links for the rest.
- Merge fields need fallbacks ("there").
- Subject patterns: a question, a how-to, a number, "your [thing] is ready", a story tease.
- Banned: contrast reveals, negation lists, trailing restatements, colon reveals, "unlock the power of", "take it to the next level", "here's the thing", "I hope this email finds you well", "just checking in", "feel free to reach out", fake "Re:" or "Fwd:", hype emoji.

## Measuring
Open rate 20 to 40%, click rate 2 to 5%, unsubscribes under 0.5% are common benchmarks; say which numbers are measured and which are benchmarks. Test one variable at a time, subject lines first, with a sample big enough to read. Revenue per email and checkouts tagged to the email are the numbers that matter here.


----- carried file: references/splash-play-email-system.md (sha256 0f983742a0aaab0ad8fed7127d19f474b731e867a483b3b620c543b976c1486e) -----
# The Splash Play email system (as found 10/14/2026)

Facts from the site code and a read-only look at the admin data and Resend on 10/14/2026. Recheck before relying on any of them; file paths are in the site repository.

## Where things live
- **Sender:** Resend, domain <your-sending-domain>. Webhook `/.netlify/functions/resend-webhook` (handler `netlify/functions/_shared/resend-handler.js`). Resend posts tags as an object (`{"campaign": ..., "type": ...}`).
- **Data (private repo, read through the admin's `github-data?file=`):** `subscribers.json` (status lead, active or churned; tier; sports; sentFlows), `email-templates.json` (the LIVE copy), `automation-settings.json` (slate email switches, drip on/off), `email-state.json` (slate sends per day), `email-analytics.json` (per-campaign counts). Read aggregates only.
- **Copy defaults:** `netlify/functions/_shared/onboarding-copy.json` (welcome, flows, slate copy). Live copy is `email-templates.json`; defaults reach it only through the admin's reviewed-copy action, which checks `REVIEWED_ONBOARDING_COPY_SHA256` in `admin/index.html`. Recompute that pin with the admin's own method and reproduce the old pin first.
- **Flows:** `netlify/functions/email-drip-tick.js` (hourly). Triggers: email_subscribed (leads), subscription_started (members, guarded by onboarding admission: only subscriptions under three days old enrol), subscription_canceled (win-back). Audiences are pinned in the admin's reviewed contract; onboarding-day-7 goes to Squirt Squad only.
- **Slate emails:** `netlify/functions/email-slate-tick.js` (every 15 minutes), data from `netlify/functions/_shared/slate-data.js`; NFL reads the published main-slate pool behind the newest weekly article, Sundays 7 AM to 2 PM ET only, and shows READER to non-members. NFL stays off until Chris approves a test copy (then `slate.nfl.enabled` true and `maxSimStalenessHours` 120).
- **Sign-up capture:** `assets/js/email-capture.js` (20-second modal plus footer) on Home, Join, /nfl/ and, from the 10/14 release, guide, research, article and player pages.
- **Attribution:** links carry `utm_source=email&utm_campaign=...` and `src=`; checkout stores them in Stripe metadata. READER links use `/join/?promo=READER&src=...`, which checkout applies automatically.

## Traps already hit
- Lead flows have no admission guard: a NEW email_subscribed flow id reaches every existing lead whose trigger is past, at once. Rewrite existing ids, or add a guard first. The admin's new-flow button and its editor rebuild `trigger`, dropping extra fields.
- Until 10/14 the webhook read tags only as an array, so every event was dropped and bounces were never suppressed. It now fails closed: no secret 503, bad signature 401.
- Each stored webhook event rewrites `email-analytics.json` on GitHub through the token the live tools use, so delivered events are acknowledged and not stored. Open and click tracking needs a Resend tracking subdomain (Chris's DNS) and event storage off GitHub first.
- The welcome email promised NFL slate reads that never sent; check promises against what actually sends.

## State on 10/14/2026
651 live subscribers (375 leads, 192 active, 84 churned), 521 opted into NFL; 71 new in September, 11 in the first half of October. MLB slate emails reach about 525 people; NBA last sent in June.


