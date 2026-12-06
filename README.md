# Agency Launcher

Start your own local-business growth agency: free demo websites, Google Maps work and GoHighLevel automations, sold by text on a monthly plan, run by a team of AI bots under your own brand and accounts.

## How to use it

Give this repo's link to your AI assistant (Grok Bot, Claude, ChatGPT or similar) and say: "Read BOT.md in this repo and set up my agency." It will interview you, then walk you through every step in SETUP-CHECKLIST.md.

- On Grok Bot? Add the ready-made bot in one tap: [Agency Launcher template](https://x.ai/bot/NVuFAF0zKg5uqFGO91PTU).
- Best on [Grok Bot](https://grok.com/refer/bot?code=PYVFTZV2C6H5), which can run the whole bot team for you.
- You'll need a [GoHighLevel](https://www.gohighlevel.com/pricing?fp_ref=christopher-2fdc74) account.

Disclosure: the GoHighLevel and Grok Bot links above are referral links, so the author may earn a commission if you sign up through them, at no extra cost to you.

No code is included. Your AI builds your own lead finder, demo site kit, lead form and client portal from the guides in `skills/build-*`. You are responsible for following texting laws and each platform's rules; see `shared/COMPLIANCE-WARNING.md`.

---

# Agency-in-a-box (shareable bot pack)

A Grok Bot template pack that helps someone set up and run a local-business growth agency under **their** brand: free demo websites, Google Maps work, and GoHighLevel automations, sold on a monthly plan, with a team of specialist bots.

This folder is content only. It does not create a bot, a share link, a routine, or a skill in any account. The person who uses it imports or pastes it into their own Grok Bot (or equivalent) and runs Agency Launcher there.

## What this is

- **Agency Launcher** (`BOT.md`): the CEO bot. It interviews the new owner, walks the account setup, creates the specialist team (or walks the owner through creating each bot), and then coordinates the agency.
- **Specialist instructions** in `team/`: one file per bot, ready to fill with the new brand and install.
- **Skills** in `skills/`: step-by-step playbooks the specialists follow.
- **Shared rules, compliance note, text shapes, and a profile template** in `shared/`.
- **SETUP-CHECKLIST.md**: the ordered launch path, estimated costs, team creation order, and the path from first touch to paying client.

## What this is not

- Not legal advice, and not a substitute for a lawyer who knows US texting law. Cold texting is the default first-touch channel. The CEO bot shows `shared/COMPLIANCE-WARNING.md` once during setup. LC Phone ramp-up, STOP and opt-out handling, sending caps and quiet hours stay in force. Launch does not wait on a written opt-in decision.
- Not a dump of private code. The lead scraper, site kit, lead form, client portal, and lead-send-guard script are not in this pack. Buyers build their own. The guides `build-lead-scraper`, `build-site-kit`, `build-lead-form-and-alert`, and `build-client-portal` say what to build, which services to use, and in what order; they are not code.
- Not live credentials, customer lists, or account ids.

## How to use it

1. Read `SETUP-CHECKLIST.md` and `shared/COMPLIANCE-WARNING.md`.
2. Before you share this pack, fill `https://www.gohighlevel.com/pricing?fp_ref=christopher-2fdc74` and `https://grok.com/refer/bot?code=PYVFTZV2C6H5` in `shared/agency-profile-template.md`. The running bot must use those exact links when it tells an owner to sign up for GoHighLevel or Grok Bot, and must never swap in another link.
3. Create a Grok Bot (or equivalent) from `BOT.md`. If you need a Grok Bot account, use exactly `https://grok.com/refer/bot?code=PYVFTZV2C6H5` once it is filled in. Pack every skill in `skills/`. Put the `team/` files and `shared/` files where the CEO bot can read them (the getting-started skill `agency-launch-interview` is the intended bundle point).
4. Talk to Agency Launcher. It interviews you, writes `agency-profile.md`, and works the checklist phases.
5. After setup you may rename the CEO bot to "<Your brand> CEO".

Placeholders such as `{{BRAND}}` and `{{DOMAIN}}` are filled during the interview. `https://www.gohighlevel.com/pricing?fp_ref=christopher-2fdc74` and `https://grok.com/refer/bot?code=PYVFTZV2C6H5` are filled by the template creator before sharing. The full list is in `SCRUB-REPORT.md`.

## File map

```
BOT.md                          Agency Launcher name, description, and system instructions
SETUP-CHECKLIST.md              Ordered launch path, costs, team order, client journey
SCRUB-REPORT.md                 Audit of names, ids, and secrets removed from this pack
README.md                       This file

shared/
  AGENCY-RULES.md               Standing rules R1–R18 every bot reads first
  COMPLIANCE-WARNING.md         Cold-text legal and platform risk; required reading
  TEXT-TEMPLATES.md             Starting shapes for lead texts (not approved copy)
  agency-profile-template.md    Brand, plans, accounts, affiliate/referral links, roster, standing OKs

team/                           Specialist bots, in file-number order
  01-prospector.md              Finds verified no-website local leads
  02-setter.md                  Owns every text to prospects
  03-pipeline.md                Tracks lead stages to paying client
  04-website-builder.md         Demo sites and paying-client sites
  05-ghl-setup.md               GoHighLevel snapshots and client sub-accounts
  06-client-success.md          Retention, reports, walkthroughs
  07-support.md                 Tickets and drafted replies
  08-reviews.md                 Review asks, replies, fake-review checks
  09-gbp-and-maps.md            Google Business Profile and Maps grids
  10-seo-aeo.md                 Local pages, citations, AI-answer visibility
  11-site-health.md             Monthly and pre-launch site checks
  12-engineering-optional.md    Agency software via reviewed pull requests
  13-marketing-optional.md      Agency copy and client personality profiles

skills/                         One folder per skill, each with a SKILL.md
  agency-launch-interview       First conversation; writes the agency profile
  walk-the-owner-through        Menu-path walkthroughs for owner-only clicks
  client-journey-log            Step and friction log for each paying client
  client-onboarding             Same-day launch lanes after payment or trial
  owner-fact-intake             One prefilled question batch
  build-lead-scraper            Build-it-yourself: listings scraper (e.g. DataForSEO), daily cap
  build-site-kit                Build-it-yourself: reusable demo and client site template
  build-lead-form-and-alert     Build-it-yourself: site form, geofence, owner email alert
  build-client-portal           Build-it-yourself: simple signed-in client home
  lead-discovery-run            Finding and cleaning a lead list
  website-match-check           Three-check no-website gate and site-to-business match
  ghl-bulk-lead-import          Importing a list without ticking a false consent box
  lc-phone-ramp-and-compliance  HighLevel messaging policy and daily ramp
  outreach-reply-triage         Sorting inbound prospect replies
  cold-yes-flow                 Demo + map, owner review, A2 then B1
  lead-send-guard               Pre-send checks before any lead or client text
  pipeline-stage-tracking       Stage names and stale-lead rules
  local-business-site-build     Quality bar for demos and client sites
  gbp-photo-and-logo-pull       Pulling a business's real photos and logo
  ui-sweep                      Mobile and visual pass on a preview or live page
  ghl-client-subaccount-setup   New client sub-account checklist
  ghl-a2p-per-client            A2P brand and campaign in a client sub-account
  client-google-access          Manager-only Business Profile and Search Console access
  gbp-safe-edit-pacing          Two-day edit pace and recovery from rejected edits
  gbp-month-one-optimization    Baseline, draft change set, then paced edits
  gbp-weekly-posts              Weekly Google posts from real job photos
  local-rank-check              Maps grid vs the starting point
  review-reply-and-fake-review-check
  monthly-client-report         Numbers-first one-page report
  client-personality-profile    One voice-and-facts file per client
  cancellation-save-offboarding One save offer, then owner-approved offboarding
  client-health-report          Internal at-risk flag list
  support-ticket-triage         Log, classify, route, draft
  local-seo-audit               Onboarding or quarterly local-search audit
  ai-answer-visibility-check    Whether AI assistants name the client
  pr-merge-gate                 Go/no-go before asking to merge to production
```

## After import, the new owner's workspace

The CEO bot creates (not in this pack) a live workspace such as `/workspace/<brand-slug>/` with `agency-profile.md`, `decisions.md`, `budgets.md`, `exclude-list.md`, `approvals/`, `clients/`, `bot-rules/`, `team/roster.md`, and a gitignored `secrets/` folder.
