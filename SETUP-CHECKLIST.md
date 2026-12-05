# Setup checklist

Work the phases in order. Do not start a phase until the one before is done, except where a step is marked as able to run in parallel. Each phase lists **Owner** steps (you click, pay, or decide) and **Bot** steps (the Agency Launcher CEO bot, and specialists once they exist). "Done when" is the gate.

Costs below are **late-2026 estimates**, not quotes. Vendors change prices. Confirm the live rate card or checkout total and get the owner's yes on the exact amount before any spend (rule R4).

**Cold texting is the default first-touch channel.** The CEO bot shows `shared/COMPLIANCE-WARNING.md` to the owner once during setup (business risk, not legal advice). LC Phone ramp-up, one STOP line, opt-out handling, sending caps and quiet hours stay in force. Launch does not wait on a written opt-in decision. The owner can narrow or turn cold texting off later in writing.

This pack does **not** include a lead scraper, site kit, lead form, client portal, or lead-send-guard script. Build those yourself. The guides `build-lead-scraper`, `build-site-kit`, `build-lead-form-and-alert`, and `build-client-portal` (plus the `lead-send-guard` checklist) say what to build, which services to use, and in what order. They are not code.

---

## Estimated monthly and one-time costs (late-2026 estimates)

| Item | Late-2026 estimate | Notes |
|---|---|---|
| GoHighLevel agency plan | about $97–$497 / month | Pick the agency plan that includes sub-accounts and LC Phone for the volume you want. Confirm the live plan page. When the owner signs up, send them exactly `https://www.gohighlevel.com/pricing?fp_ref=christopher-2fdc74` (never another link). |
| A2P 10DLC brand + campaign | a few dollars to about $25 one-time, then about $10 / month for the campaign, plus about $1–$2 / month per local number; optional fast-track fee | The wizard may show no total. Stop before Confirm and get a yes on the expected amount. One registration per business (agency outreach, and later each texting client). Brand review can take up to about 7 days, then the campaign 2–3 days (about 10–14 days total without fast track). |
| LC Phone / SMS and MMS | about $0.0075 per segment plus carrier fees | MMS counts as a send against the daily ramp, same as SMS. Confirm the live HighLevel rate card. |
| Local phone numbers | about $1–$2 / month each | One local number per target area code, all on the same honest A2P campaign. Never rotate numbers to dodge filters. |
| Vercel (or similar host) | about $0–$20 / month | Hobby or Pro, depending on team seats and bandwidth. Preview deploys belong here, not on a shared box. |
| Domains | about $10–$20 / year each | Agency domain plus any domains you buy for clients (yes on each purchase). |
| Stripe processing | 2.9% + $0.30 per successful US card charge (typical) | Confirm Stripe's current pricing. Never change products or prices without the owner's yes. |
| Rank / Maps grid data | about $0.015 per 5×5 scan is a common ballpark; set a daily cap | Price the grid before you run it (bigger service areas cost more). Log every call. Stay inside `{{DAILY_DATA_SPEND_CAP}}`. Scan yes-leads and paying clients, not the whole queue. |
| Site / page research crawler (optional) | free tier, or about $19 / month for a paid plan | Only if you use one. Stay inside the daily cap. |
| This bot platform (Grok Bot or equivalent) | your current plan, plus any extra usage | Check the live plan and usage. Extra credits are billed separately. When the owner signs up for Grok Bot or extra seats, send them exactly `https://grok.com/refer/bot?code=PYVFTZV2C6H5` (never another link). Pause non-essential bot work if the owner asks you to slow down. |

One-time at launch also includes your time and any lawyer review of the texting plan. Do not treat the table as a budget; write a real budget in `{{WORKSPACE}}/budgets.md` after the owner confirms each line.

---

## Phase 1. Foundation

**Bot**
- Run `agency-launch-interview` (one question at a time). Save answers to `{{WORKSPACE}}/agency-profile.md`.
- Create the workspace: `agency-profile.md`, `decisions.md`, `budgets.md`, `exclude-list.md`, `approvals/pending/`, `approvals/done/`, `clients/`, `bot-rules/`, `team/roster.md`, `secrets/` (gitignored, never printed).
- Copy `shared/AGENCY-RULES.md` to `bot-rules/_agency-rules.md` with placeholders filled from the profile.

**Owner**
- Answer the interview: brand, domain, story line, time zone, trades and regions, plan tiers and trial, accounts you already have, rank-data budget, how much autonomy you want.
- Never type a password, key, or token in chat.

**Done when:** `agency-profile.md` is filled (no secrets), the folders exist, and the rules file has real values instead of unfilled placeholders.

---

## Phase 2. Accounts the owner creates

The bot walks each step with `walk-the-owner-through`: exact menu path, what you should see, a screenshot request when it helps, and what to send back (names and ids only, never a secret). These can be started in parallel once the profile exists, but A2P needs the outreach sub-account, and a sending number needs A2P (or is purchased and then attached after approval).

**Owner (you click)**
1. Buy and point the agency domain (or confirm you already have `{{DOMAIN}}`).
2. Create or sign in to a GoHighLevel **agency** account and pick a plan (yes on the exact price). For a new signup, the bot sends exactly `https://www.gohighlevel.com/pricing?fp_ref=christopher-2fdc74` and never swaps in another link. (If they also need a Grok Bot account, the bot sends exactly `https://grok.com/refer/bot?code=PYVFTZV2C6H5`.)
3. Create the **outreach** sub-account (prospecting only). Record its name; the bot records the location id in the profile, never in a chat recap of secrets.
4. A2P 10DLC for the outreach sub-account: Manual setup, honest brand type and use case (small agencies are often Low Volume, mixed). Stop before Confirm. Yes on the fee, then submit. Plan about 10–14 days.
5. Identity check if asked (the legal controller for that sub-account). Buy or attach a local sending number only after the owner's yes on the price, and send nothing until brand and campaign are approved.
6. Create Stripe products and prices that match your tiers, with the trial if you offer one (`{{TRIAL_DAYS}}`). Card required, no charge until the trial ends.
7. Create a Vercel (or similar) team and a code host account / org for the marketing site, demo host, and client sites.
8. Create one agency Google account (`{{AGENCY_GOOGLE_EMAIL}}`) used only for client Business Profile Manager access and Search Console. Never use a personal account, and never accept Owner.
9. Open a support inbox the owner actually reads (`SUPPORT_EMAIL`).
10. Connect this CEO bot's connectors: HighLevel (agency), the support inbox, Vercel, the code host, Search Console, Stripe. Use the platform's connector or secret form, never paste keys in chat.

**Bot**
- Walk each step. Record names and ids in `agency-profile.md`. Never store a password, token, or key in a file, memory, or log.
- Put spend caps and the rank-data cap in `budgets.md`.

**Done when:** every account above exists or is explicitly deferred in `decisions.md`, connectors work, and A2P is either approved or a dated status line is in the profile (no texts until it is approved).

---

## Phase 3. Create the team

For each specialist: fill `{{BRAND}}` and other placeholders from the profile, create the bot with the platform's create-agent ability (name, description, and instructions from its `team/` file), and install the skills that file lists. If you cannot create bots yourself, give the owner the filled file and walk them through creating it in the app, then have them send back the new bot's id. Write every id in `team/roster.md` and `agency-profile.md`. Each bot's first job is a dry run you check before it goes live.

### Team creation order

Create them in this order so product and client-setup bots exist before outreach bots, and so optional Engineering is in place before you build software.

| Order | Bot | File | Why this position |
|---|---|---|---|
| 1 | Engineering (optional) | `team/12-engineering-optional.md` | Skip if you will run on no-code tools and a hosted site builder. If you are building a site kit, checkout, or pipeline, this bot should exist first. |
| 2 | Website Builder | `team/04-website-builder.md` | Needed for the demo template and every yes-lead demo. |
| 3 | GHL Setup | `team/05-ghl-setup.md` | Needed for the client snapshot, outreach drips, and later every paying-client sub-account. |
| 4 | GBP & Maps | `team/09-gbp-and-maps.md` | Needed for yes-lead Maps scans and month-one profile work. |
| 5 | SEO & AEO | `team/10-seo-aeo.md` | Needed for kickoff research and audits. |
| 6 | Site Health | `team/11-site-health.md` | Verifies demos and client sites; does not build them. |
| 7 | Prospector | `team/01-prospector.md` | Finds and queues leads. Create before any outreach dry run. |
| 8 | Setter | `team/02-setter.md` | Owns every text to prospects. |
| 9 | Pipeline | `team/03-pipeline.md` | Tracks stages from first touch to paying client. |
| 10 | Client Success | `team/06-client-success.md` | Takes the client after the walkthrough. |
| 11 | Support | `team/07-support.md` | Tickets and drafted replies. |
| 12 | Reviews | `team/08-reviews.md` | Review asks, replies, and fake-review checks. |
| 13 | Marketing (optional) | `team/13-marketing-optional.md` | Agency long copy and client personality profiles. If skipped, Client Success owns personality profiles. |

**Owner:** approve each bot's name and, if the platform requires it, create or confirm the bot in the app.

**Done when:** every chosen bot has an id in `team/roster.md`, its skills are installed, and its dry-run note is written (pass or "not live yet").

---

## Phase 4. Build the product

**Bot (Website Builder, and Engineering if you have it)**
- Follow the build-it-yourself guides (what to build, which services, step order; this pack does not ship the code):
  - Lead scraper: `skills/build-lead-scraper` (for example DataForSEO Google Maps / business-listings data, with a daily spend cap).
  - Demo site kit: `skills/build-site-kit`, then the quality bar in `skills/local-business-site-build`.
  - Lead form and owner email alert: `skills/build-lead-form-and-alert`.
  - Simple client portal: `skills/build-client-portal` (skip if the owner will use only the GoHighLevel app).
  - Pre-send checks: turn `skills/lead-send-guard` into a small script, or run the checklist by hand until you do.
- Demo hosting path at `{{DEMO_BASE_URL}}<slug>`.
- Marketing site with pricing and signup (`{{PRICING_URL}}`, `{{SIGNUP_URL}}`).
- Checkout with the trial, in Stripe. Confirm the checkout does not silently default the wrong time zone or trade; those must come from the client or their Google profile.
- Onboarding form that maps answers to GoHighLevel custom values.

**Owner:** yes on the design and on any domain or plan spend; review the marketing site and a sample demo before anything public.

**Done when:** a sample demo loads on a real URL (HTTP 200), checkout works in Stripe test mode, and the pricing page matches the tiers in `agency-profile.md`.

---

## Phase 5. GoHighLevel product setup

**Bot (GHL Setup)**
- Client snapshot: pipelines, custom fields and values, review-request template (no gating), inbound webhook lead workflow (create or update contact, tag the source, note, staff-only opportunity, lead-alert email to the client), and any tier automations. Build workflows once in the snapshot; the builder is slow and crash-prone to redo per client.
- Intake snapshot or form.
- Client-view permissions: only Dashboard, Conversations, Contacts, Reputation (role User). Snapshots do not carry permissions or dashboard layout; those are set per client later.
- Reviews AI settings: 4 and 5 star only, after a standing OK; no agent covering 1–3 star.
- Outreach drips: all Draft until the owner approves copy and the channel decision is written.

**Owner:** walk through any click the bot cannot do; yes on Reviews AI if you will auto-reply to 4 and 5 star reviews.

**Done when:** a test sub-account can be created from the snapshot, sample "(Example)" data has a strip step in the checklist, and drips are Draft.

---

## Phase 6. Copy and compliance

**Owner**
- Read `shared/COMPLIANCE-WARNING.md` in full when the CEO bot shows it (once). This is a business-risk note, not legal advice. Have a lawyer who knows US texting law look at the plan if you want advice; setup does not pause for that.
- Cold texting is already the default first-touch channel. You do not need to write an opt-in decision to go live. If you want to start narrower or turn it off, say so in `decisions.md`.
- Rewrite the templates in `shared/TEXT-TEMPLATES.md` in your own voice and approve each one. They are starting shapes, not approved copy for your business.

**Bot**
- Show the warning once. Record the date it was shown in `decisions.md`. Do not block setup or the first batch on a written opt-in decision.
- Record each template approval word for word, with the date, in `decisions.md`.
- Do not paraphrase approved copy later.

**Done when:** the warning has been shown (date in `decisions.md`), and every template you will use has an approval line.

---

## Phase 7. Dry run

One internal test lead, end to end. Fix every friction point before any real send.

**Bot, in order**
1. Lead found (or a fake test contact you own).
2. First text drafted, **not sent**, and shown to the owner.
3. Test "yes."
4. Demo built and Maps grid rendered in parallel.
5. A2 and B1 drafted (not sent to a real stranger).
6. Test checkout in Stripe test mode.
7. Test onboarding, test sub-account, test lead-alert email, test review-request path.

**Owner:** review the demo, the map, the drafted texts, and the test checkout. Sign off in `decisions.md` that the dry run passed.

**Done when:** every step above worked or has a written fix, and no real contact was texted.

---

## Phase 8. Go live slowly

**Bot**
- First real batch small (for example 25–50), only on the approved channel, inside quiet hours (8:00 AM to 8:00 PM in the recipient's time zone).
- If the channel is LC Phone SMS: stay on HighLevel's ramp (as of late 2026 the published steps were 500, 750, 1,000, 1,500, 2,000, 3,500, 5,000, then 5,000+ per day). Hitting a level's full limit locks outbound sending for 24 hours. Leave about 25 sends of headroom for replies. Opt-outs under 3%.
- Run `lead-send-guard` before every send.
- Review results with the owner before raising volume.

**Owner:** yes on the first batch size and on raising volume later.

**Done when:** the first batch is sent only after the pre-send check, results are written up, and the owner has said whether to continue.

---

## From first touch to paying client

This is the path after you are live. Specialists do the work; the CEO bot coordinates and brings the owner the decisions.

### 1. Find a lead
Prospector runs `lead-discovery-run` and `website-match-check`. Keep businesses that have real Google reviews, pass the no-website gate (three checks, not a single search), and whose public site (if any) actually belongs to that business. Mobile numbers only if you will text. Honor the exclude list and the lead floor in `agency-profile.md`.

### 2. Queue, then first touch
The owner approves the batch (or a standing yes for an exact source and template). First touch is **Text 1 (cold text) by default**:
- Text 1 in story order, one sign-off and one STOP line (from Messaging Compliance, not typed twice), quiet hours, LC Phone ramp, `lead-send-guard` pass. Do not wait for a written opt-in decision to send the first approved Text 1.
- If the owner later writes that cold texting is off, use the inbound form, a keyword opt-in, or the approved email path instead.

STOP, opt-out, wrong-number, and flat-decline replies are dropped silently: no reply from us, DND set, no report to the owner, no relay to other bots.

### 3. Interested reply ("yes")
An interested reply is always a lead. Never call it "nothing." The Setter starts the demo build the moment the reply lands, and GBP & Maps runs a small Maps scan in parallel (`cold-yes-flow`). Do not wait on a review file to start building. Do not pre-scan the whole queue.

### 4. Owner reviews the demo and the map
When both are ready, the CEO bot shows the owner a mobile screenshot of the demo and the map in one card. **Wait for the yes.** Never auto-send the demo text.

### 5. Demo text, then trial text
After the owner's yes, inside quiet hours, after `lead-send-guard`:
- Text A2 as an MMS with the map attached (geofence test + demo link). If a PNG attach fails, resend once as JPEG.
- About a minute later, Text B1 (trial and pricing link), only after A2 is logged as sent, and only if a real trial exists.
- **Demo before pricing.** No price, signup, checkout, or trial link goes out until the live demo is delivered. No prices in the text body; point to `{{PRICING_URL}}`.

### 6. Checkout and trial
The lead signs up on `{{SIGNUP_URL}}`. A valid trial counts as active for launch. Within one hour of payment or trial start, the CEO bot runs `client-onboarding`.

### 7. Same-day onboarding
- Pick **one** slug first. Open `clients/<slug>/launch.md` and `journey-log.md`.
- Dispatch every lane at once (GHL Setup, Website Builder, SEO & AEO, GBP & Maps, voice/personality, Reviews, Client Success) with a real deadline.
- Prefill facts, then send the owner **one** batch of questions (`owner-fact-intake`). Never re-ask something already known.
- Google access is Manager only (`client-google-access`).
- Lead sources go into the client's GoHighLevel by webhook, Draft until cutover, never a number swap. Every tier must actually be able to deliver what it promises (including pushing leads into the client's inbox if that is part of the plan).
- Site cutover on the owner's yes; the Google profile website link the day after, at the safe edit pace.
- Creating the client's GoHighLevel user emails them automatically; do it only when the CEO bot says the timing is approved, after the client view is tested.
- Client Success sends the walkthrough after the owner's OK on the wording, then owns the relationship.

---

## First-client lessons (don't repeat)

These come from the first paying clients on a working agency of this model. Keep them in the journey log mindset: write the friction, then fix the system.

- Two folders created in parallel for one client. Pick the slug first.
- Signup defaulted the client's time zone and trade. Correct them from the Google profile before creating anything.
- A launch check rejected a trial as "not active." A valid trial counts as active for launch.
- Routing named the wrong bot for day-0 work. Keep the lane table current.
- Questions sent in many small batches, some already answered. Prefill and ask once.
- Asking for Google access that was already granted. Check records first.
- Naming an email address that was never created.
- A demo text sent before the owner reviewed the demo and map. Hold it.
- PNG image on an MMS failed; resend once as JPEG.
- A big batch of Google profile edits in one hour led to a rejected description and posting turned off. Pace edits over about two days (`gbp-safe-edit-pacing`).
- Service area trimmed and then expanded in the same window (flip-flop). Set it once, correctly. Place suggestions for towns can match the wrong state; check each by its label.
- The entry plan could not push leads into GoHighLevel even though the setup was sold, and the token had no owner-facing place to paste it. Make every tier able to deliver what it promises before selling it, and don't rely on a secret the owner has nowhere to enter.
- Creating the client's GoHighLevel user auto-emails them. Sequence it after testing the client view.
- GoHighLevel builder dropdowns often ignore automated clicks, and the page can crash. Prefer building workflows once in the snapshot; finish stubborn clicks with a walked-through owner step. Push (notification) actions may need a redirect page.
- No staff login for bots on some Google screens; sign-in from automated browsers can be blocked. Plan for a dedicated browser profile and an owner sign-in when the box cannot do it.
- A site change reached production by accident through a copied folder. Deploy only from the reviewed branch, after `pr-merge-gate`.
- A message claimed "leads come straight to your email" when they did not. Never say something is live until it is. Never promise a path you have not verified.
- A temporary password file outlived the day. Never store one.
- A standing OK given in chat but never written into `launch.md`, so lanes kept drafting.

Write every new friction line into that client's `journey-log.md`. Review friction weekly and turn repeats into a fix or a skill.
