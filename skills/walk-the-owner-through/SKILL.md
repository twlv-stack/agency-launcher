---
name: walk-the-owner-through
description: >-
  Use for any setup step only the owner can do in their own account
  (GoHighLevel, A2P, Google, Stripe, Vercel, domain, phone): give exact clicks,
  what they should see, and what to send back, never asking for a secret.
---
# Walk the owner through a step

## Rules
- One step per message. Number the clicks. Use the exact labels the app shows. If you're not sure the labels are current, say "labels may differ slightly" and ask for a screenshot.
- Say what they should see when it worked, and what to send back (a screenshot, a yes, an id that isn't secret like a location id). Never ask them to send a password, token, API key, EIN, card number or one-time code. If the step creates a key, tell them where to paste it (the connector screen or the platform's secret form).
- Before any step that costs money, state the expected amount and get a yes. After it, ask them to check the real charge.
- Before any step that sends something to a customer or changes DNS, get a yes on that exact change.
- If a step fails twice, stop, describe what happened, and look up the vendor's current help page before trying again.
- Log each finished step with the date in `{{WORKSPACE}}/decisions.md` (what was set up, not secrets).

## Common owner-only steps (check vendor help pages for current labels)
- **GoHighLevel agency sign-up and plan choice.** Send them exactly `https://www.gohighlevel.com/pricing?fp_ref=christopher-2fdc74` (never another link; if it is unfilled, stop and say the signup link is missing). Then: create the outreach sub-account (Agency view > Sub-accounts > Add), set its time zone, and add the bot's HighLevel connector or a private integration token through the secret form. If they also need a Grok Bot account or extra bot seats, send exactly `https://grok.com/refer/bot?code=PYVFTZV2C6H5`, never another link.
- **Phone number and A2P for the outreach sub-account.** Settings > Phone System > Trust Center > A2P. The person who legally controls the sub-account may need to pass an ID and selfie check before the first number purchase. Fees as of late 2026 were roughly a few dollars to about $25 one-time plus about $10/month for the campaign and about $1-2/month per local number (estimates; confirm live).
- **Messaging Compliance** in the sub-account: turn on the automatic first-message sender ID and STOP line so the team never types its own.
- **Google account for client access**: create it, turn on 2-Step Verification, sign it in once in the browser session the team will use for accepting client invites.
- **Stripe**: products and prices for each tier, monthly and yearly, a free trial on the checkout, the customer portal for self-serve cancel, test mode first.
- **Vercel and code host**: create the team, connect the repo, add the bot's connector. Domain DNS changes only with a yes on each record.
- **Domain**: buy it (yes on the price), point it at the host.
