---
name: build-lead-form-and-alert
description: >-
  Use when building the website contact form and the email alert that tells
  the business owner a lead arrived: what to build, which services, and the
  step order. No form or webhook code is included in this pack.
---
# Build the lead form and owner email alert (guide, not code)

This pack does not include form or webhook code. Website Builder and GHL Setup build this once in the site kit and once in the GoHighLevel client snapshot, then reuse it.

## What to build
Two pieces that work together:

1. **The site form** (on every demo and every client site): name, email, phone, service address with a geofence check on blur (polite "outside our usual area" note; fail open if the lookup times out), services, any follow-up questions, and submit. Same component on every page. The A2 text asks the lead to test the geofence, so the demo's town list must really include their town.
2. **The intake path:** a submitted form creates or updates a contact, tags the source, writes a note, opens a staff-only opportunity if you use one, and sends a **lead-alert email** to the business owner at the address they actually read. On a demo, that alert goes to the agency until cutover (or is suppressed if you don't want demo tests in the client's inbox). On a live client site, the alert goes to the client. Never promise "leads come straight to your email" until you have sent a test and seen it arrive.

Also: no gated review ask on this form. Don't swap or forward the client's public phone number. Keep client workflows Draft until cutover, except one approved test.

## Which services
- **Form handling:** a route in your site host (a serverless function) or GoHighLevel's native form / inbound webhook. One destination per site, configured in the client config, not hard-coded.
- **GoHighLevel:** the inbound-webhook workflow in the client snapshot (create or update contact, tag, note, alert email). Build it once in the snapshot so you don't redraw it per client. The builder can be slow and crash-prone; prefer the snapshot.
- **Address / geofence:** a maps or geocoding lookup the owner approves, inside the data cap if it is paid, or a town-list match if you start simpler. The test in A2 must match whatever you ship.
- **Email:** GoHighLevel's workflow email, or the site function sending through a transactional provider the owner already uses. Confirm the From address and that a test lands.

## Step order
1. Draw the form fields and the geofence rule (in-area vs out-of-area) into the site-kit spec. Get the owner's yes on the wording of the out-of-area note.
2. Stand up the submit endpoint in test. Log submissions to a file or test inbox, no client email yet.
3. In the GoHighLevel client snapshot, add the inbound webhook workflow and the lead-alert email (to a custom value, not a hard-coded address). Leave it Draft.
4. Connect one test site (or the sample demo) to a test workflow. Submit an in-area and an out-of-area address. Confirm: geofence behavior, contact created, tag, note, and the alert email arrived where you expected.
5. Only then point demos at the agency test path, and paying-client sites at that client's webhook, still Draft until cutover.
6. Write a CONNECTED or NOT CONNECTED line per source in `clients/<slug>/launch.md`. If a plan tier promises that leads reach the client's GoHighLevel or email, prove it on that tier before you sell it.
7. Cut over on the owner's yes. Send one more test, from the live form, after cutover, and record it.

If a push or in-app notification is part of the plan, it may need a redirect page in GoHighLevel. Don't call that done until a real device received it.
