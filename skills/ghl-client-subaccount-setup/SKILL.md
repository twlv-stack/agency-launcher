---
name: ghl-client-subaccount-setup
description: >-
  Use when creating or checking a new client's GoHighLevel sub-account:
  snapshots, sample-data strip, custom values, the 4-module client view, client
  login, Draft workflows, lead intake webhook, working review requests, and
  verifying as the client.
---
# GoHighLevel client sub-account setup

Owner: GHL Setup. Report one line plus a file path to the CEO bot when done or blocked. Write each step to the journey log.

## Before you start
- Read `clients/<slug>/launch.md` and `ANSWERS.md`. Never guess a custom value.
- Do client work through agency-side access (agency login in the browser, screenshots in `clients/<slug>/ghl-audit-<date>/`, or agency-level API). Many connectors only see the one location they were authorized for; don't call a client step done from a connector that can't see it.
- Never touch the outreach sub-account config, its number, or live outreach workflows. No number bought, no A2P submitted, no texts sent without the owner's yes.
- Check which tier the client bought. Lower tiers may get only a light sub-account (lead inbox and review requests) or none; follow `agency-profile.md`.

## One-time agency prep (do once, then every client inherits it)
- **Client snapshot**: pipelines, custom fields and custom values (business name, phone, review link, site URL, hours, services), the review request template (no gating), an inbound webhook lead workflow (create or update contact, tag the source, note, staff-only opportunity, lead alert email to the client), and any tier automations. Build workflows once here; the builder is slow and crash-prone to redo per client.
- **Intake snapshot or form** that maps answers to custom values.

## Steps
1. **Create.** Agency view > Sub-accounts > Add. Public business name. The CLIENT's time zone (don't trust the signup default). Never under the outreach or a demo location.
2. **Load snapshots.** Client snapshot plus intake. Nothing else.
3. **Strip sample data.** GoHighLevel adds "(Example)" contacts and opportunities at create. Delete only records whose name starts with "(Example)", on brand-new sub-accounts only. Dashboard should read $0. Record the count.
4. **Custom values** from `ANSWERS.md`: business name, the client's existing phone (never a new number unless texting tier and approved), city, services in the client's order, hours, verified Google review link, site URL (preview until cutover).
5. **Workflows**: confirm each is your version; leave all Draft until cutover. A Draft workflow can't receive webhooks; go live at cutover or for one approved test.
6. **Client user** (only when the CEO bot says timing is approved, because GoHighLevel emails an activation): Settings > Team > Add user. Role User, never Admin. Password blank so GoHighLevel sends the activation. If the email already exists in the agency, don't edit that user; use a plus alias of the same inbox and record the exact login.
7. **Client view.** ON: Dashboard (leads, conversations and review widgets only; remove revenue, opportunity and ads widgets), Conversations, Contacts, Reputation. OFF: everything else. Turn the same modules off in the SaaS plan if you use one. Note: snapshots don't carry permissions or dashboard layout; set them per client.
8. **Reviews.** Connect the client's Google profile in Reputation once the agency Google account is Manager. Reviews AI: 4 and 5 star auto-replies only after the standing OK is in `launch.md`; no active agent covering 1-3 star; disable any legacy all-ratings agent; record the per-reply cost.
9. **Working review requests (before handover):** real rating and count show in Reputation (0.0 is a fail); email sending on; verified review link and template saved; one test request from the mobile app to a test contact lands on the right Google review form; screenshot saved. SMS noted as pending until a number and A2P are approved.
10. **Lead sources:** every source into the webhook workflow; never forward or swap the client's phone number. One CONNECTED or NOT CONNECTED line per source in `launch.md`.
11. **Verify as the client** in a private window: exactly 4 modules, $0 dashboard. Screenshot to `clients/<slug>/ghl-client-view.png`. Never keep a password in a file.
12. **Login message draft** for the CEO bot: login email, "tap Forgot password at the login page to set yours", "the code goes to your inbox", the mobile app name if their tier includes it. Never a password.

## Done when
Audit folder with screenshots exists; location id in `launch.md`; 0 "(Example)" records; custom values filled; workflows Draft; client view shows 4 modules; review request test passed; lead-source lines written; login message drafted; one line plus path sent to the CEO bot.

## Known limits
- Mobile app shortcuts are per phone; guide the client in the walkthrough.
- An API-made contact gets a note and opportunity, but a Conversations thread only exists once a message does.
- Some builder dropdowns ignore automated clicks; email actions may need a test-email chip and a From address; push actions may need a redirect page.
