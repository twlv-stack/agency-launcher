---
name: client-google-access
description: >-
  Use when a client needs to give the agency Google access, says they sent the
  Business Profile invite or added you in Search Console, or a Google
  invitation email arrives: client steps, accepting as Manager only, and the
  handoff.
---
# Client Google access

The agency's one Google account (`{{AGENCY_GOOGLE_EMAIL}}`) gets **Manager** on the client's Business Profile and **Full** in their Search Console. The client stays the owner of both.

## Guards (every time, in order)
1. **Manager only.** Never accept an Owner invite or ownership transfer. If it says Owner, don't accept or decline; report it so the client can resend as Manager.
2. **Known clients only.** The business must match a paying or trial client on file. No match: don't accept or decline; report.
3. **Never sign in to the client's Google.** Never ask for their password.
4. **Live profile edits need the owner's OK.** Accepting isn't an edit. After accepting, audit and draft only.
5. **No sends** to the client without the owner's OK.

## Client steps (send only after the owner OKs the wording)
Business Profile, about 1 minute: sign in with the account that owns the profile; open the profile (search the business name on Google, or business.google.com, or Google Maps app > profile picture > Your Business Profile); three dots > Business Profile settings > People and access > Add; paste `{{AGENCY_GOOGLE_EMAIL}}`; access Manager; Invite. Google shows it pending until we accept. Labels change; check Google's help page.

Search Console, about 1 minute: search.google.com/search-console/users > pick the site > Add user > paste the address > Permission Full > Add. No accept step on our side.

## Accepting (only the bot or person holding the agency Google browser session)
1. The trigger is the invitation email in the agency inbox ("<Name> invited you to manage <Business>" from Google Business Profile). Don't hunt on the locations page; it shows nothing before the accept.
2. Run guards 1 and 2.
3. Open the email's accept link in the agency session. Read the page first: it must say "Become a manager of <Business>" and "Accept as {{AGENCY_GOOGLE_EMAIL}}". Anything else: don't click; report.
4. Click Accept once.
5. Confirm in People and access: client as Primary owner, agency as Manager, no pending row.
6. Record it: `clients/<slug>/gbp-config.yaml` (access: manager, date) and a journey-log line.

## Handoff
- GBP & Maps: baseline, then month-one plan (`gbp-safe-edit-pacing`).
- SEO & AEO: Search Console pass and Bing Webmaster import.
- GHL Setup: connect the profile in the client's sub-account for Reputation and Social Planner.

## Friction seen (plan for it)
- A browser signed in to several Google accounts lands on the wrong one; use a dedicated browser profile for the agency account.
- People and access sits under several menus inside an overlay; Escape closes overlays that block clicks.
- Sign-in from automated browsers can be blocked; the owner may need to sign in once to set up the session.
