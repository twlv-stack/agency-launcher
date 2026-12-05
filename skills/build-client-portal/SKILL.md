---
name: build-client-portal
description: >-
  Use when the agency needs a simple client portal (no portal code is included
  in this pack): what to build, which services, and the step order. Keep it
  small; GoHighLevel's app may already cover inbox and reviews on some tiers.
---
# Build a simple client portal (guide, not code)

This pack does not include a portal. Engineering builds one only if the owner wants a branded home for paying clients beyond the GoHighLevel mobile app. Keep it simple. Never show one client another client's data. Never put secrets in the browser. Merges follow `pr-merge-gate`.

## What to build
A small signed-in site, for example `app.{{DOMAIN}}`, where a paying client (or trial) can:

- See their live website link and whether the site and forms are connected.
- See recent leads or a clear button into their GoHighLevel inbox, if their tier includes it.
- Download or view the latest monthly report (`monthly-client-report`).
- Open a support request (creates a ticket via `support-ticket-triage`).
- Manage billing through Stripe's customer portal (cancel at period end, update the card). Do not build your own credit-card form.
- Read a short "what's included in your plan" page that matches `agency-profile.md`.

It should not include: other clients, agency revenue, internal notes, raw API keys, edit access to the site kit, or anything a User-role GoHighLevel login is not allowed to see. If a tier only includes a hosted site and not the GoHighLevel app, the portal should not pretend the inbox exists.

A first version can be a single page with those links. Polish comes after the first version works.

## Which services
- **Host and code host:** the same Vercel (or equivalent) team and repo pattern as the marketing site. Preview deploys on pull requests.
- **Auth:** a proven sign-in option the owner approves (magic link to the client's email, or a hosted auth provider). Never store passwords in a file. Never sign in as the client to "test" on their real account without their yes.
- **Billing:** Stripe Customer Portal, already used at checkout.
- **Leads and inbox:** GoHighLevel API or the client's User login, plan-gated. If the entry plan cannot push leads into GoHighLevel, don't show an empty inbox as if it works; fix the plan or the wording first.
- **Reports:** files in `clients/<slug>/reports/`, shown only to that client after the owner has approved the report.
- **Tickets:** a form that writes `clients/<slug>/tickets/` and emails or notifies Support.

## Step order
1. Write a one-page scope with the owner: which tiers get the portal, which links appear, and whether GoHighLevel's app already covers inbox and reviews (if yes, the portal can be thinner).
2. Stand up a blank signed-in page in preview, with one synthetic test login (obviously fake data).
3. Add the site link, plan summary, and Stripe portal link. Test as the test user.
4. Add report view and the support form. Confirm a ticket lands in the right client folder.
5. Add leads only after a test on the real entry-tier path proves leads arrive.
6. Owner review of the preview. Then a first real client, after payment or trial, with their own login (GoHighLevel already emails a user when you create one; sequence portal invites the same way: test first, then invite).
7. Lock down: one client per session, no directory listing of other slugs, no preview URL left public without a login.

If the owner chooses "no portal, GoHighLevel app only" for all texting tiers, skip this build and document that in `decisions.md`.
