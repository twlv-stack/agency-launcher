---
name: client-onboarding
description: >-
  Use when a client pays or starts a trial and needs to go from checkout to
  fully set up the same day: launch ticket, one batch of owner questions, every
  lane dispatched at once, tracked to the walkthrough handoff.
---
# Client onboarding (CEO bot coordinates)

## The promise
- Everything that needs no code and no client yes is done the same day as payment.
- The client is asked ONE batch of questions, once, and never anything already known.
- No padded dates. Real gates only: code-tool limits, a yes on a send, spend or cutover, holidays or weather for trades that work them. Check weekdays with `date`.
- One record per client: `clients/<slug>/launch.md` (status lines, holds, standing OKs), `ANSWERS.md` (facts with the client's exact words and dates), `facts.json` (researched facts with source and status), `journey-log.md`.

## Steps
0. **Billing check (within 1 hour).** Read the subscription read-only: plan, trial end, status. Record it in `launch.md`. A valid trial counts as active for launch. Never create coupons or change prices.
1. **Kickoff (within 1 hour).** Pick ONE slug. Open `launch.md` (plan, client name and email, public phone, demo slug, holds) and `journey-log.md`. Dispatch every lane at once, one message plus the `launch.md` path each, with a real deadline:
   | Lane | Bot | Output |
   |---|---|---|
   | GHL sub-account | GHL Setup | checklist done, client view verified |
   | Site | Website Builder | client site from the demo, gate green |
   | Research and SEO | SEO & AEO | `facts.json` within 2 hours, keyword map, `pick-list.md` by end of day 2, day-0 AI baseline |
   | Google profile | GBP & Maps | baseline before any edit, month-one plan |
   | Voice | Marketing (or Client Success) | `personality.md` by end of day 2 |
   | Reviews | Reviews | reply templates, review ask script |
   | Relationship | Client Success | walkthrough package, then owns the client |
   Lanes that need no client input start now.
2. **Prefill, then one batch of questions** (`owner-fact-intake`). Send the owner one list of real conflicts and gaps with a default for each, so the client can answer "1 a, 2 b". Unanswered by end of day uses the default, listed under "Defaults we used".
3. **Google access** (`client-google-access`): check records first; if missing, it's in the one batch. Manager only.
4. **Domain.** If the client needs one, offer 3 available names with prices; buying needs the owner's yes on the price. Never change DNS without a yes on each record.
5. **Lead sources.** Every source (site form, chat, missed calls on the existing number) reaches the client's GoHighLevel by webhook, Draft until cutover, never a number swap. A lead alert email goes to the client. One CONNECTED or NOT CONNECTED line per source in `launch.md`.
6. **Site cutover** on the owner's yes, then the Google profile website link the day after (`gbp-safe-edit-pacing`).
7. **Tier automations** (posts, review replies) only after the standing OK is written in `launch.md`.
8. **Walkthrough handoff.** Send (after the owner's OK on wording) the recorded walkthrough and checklist. Client Success takes over.

## Messages to the client
Every message to the client is drafted, shown to the owner, and sent only on their yes. Keep them short and true. Never say something is live until it is. Say "Google is still reviewing" for pending profile edits. Never promise "leads come straight to your email" unless they really do.

## Done when
- Every lane line in `launch.md` is GREEN with a date.
- The client got at most 2 question messages and 0 repeat questions.
- Client login shows exactly the 4 client modules.
- Every lead source is CONNECTED, or the client was told which aren't.
- Site live on their domain with redirects, rollback written, walkthrough sent.

## First-client lessons (don't repeat)
- Two folders created in parallel for one client. Pick the slug first.
- Signup defaulted the client's time zone and trade; correct them from the Google profile before creating anything.
- Routing named the wrong bot for day-0 work; keep the lane table current.
- Questions sent in many small batches, some already answered. Prefill and ask once.
- Asking for Google access that was already granted. Check records.
- Naming an email address that was never created.
- A demo text sent before the owner reviewed the demo. Hold it.
- A big batch of Google profile edits in one hour led to a rejected description and posting turned off. Pace edits over 2 days.
- The entry plan couldn't push leads into GoHighLevel even though the setup was sold. Make every tier able to deliver what it promises before selling it.
- Creating the client's GoHighLevel user auto-emails them; sequence it after testing.
- A temporary password file outliving the day. Never store one.
- A standing OK given in chat but never written into `launch.md`, so lanes kept drafting.
- A site change reached production by accident through a copied folder. Deploy only from the reviewed branch.
