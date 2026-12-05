# Read before any cold text

This is a business-risk note, not legal advice. Have a lawyer who knows US texting law look at your plan if you want advice. The CEO bot shows you this note once during setup. Cold texting is the default first-touch channel in this pack. Setup and launch do not wait on a written opt-in decision. You can narrow or turn the channel off later in writing.

## What the risk is
- US texting is governed by the TCPA, carrier rules (CTIA, A2P 10DLC), and a growing list of state "mini-TCPA" laws. Some states require prior express consent for marketing texts, and fines are per message.
- HighLevel's own LC Phone Messaging Policy says SMS should go only to opted-in contacts, consent can't be bought, the first message must identify the sender and include STOP, and spreading similar messages across many numbers to dodge filters is not allowed.
- A scraped list of business phone numbers is not an opt-in list. GoHighLevel's bulk import screen asks you to confirm consent. Never tick that box for a list that doesn't meet it.
- What can go wrong: an A2P campaign rejected or suspended, numbers filtered, the LC Phone account actioned, carrier fines, or lawsuits.

## Rules that stay in force
These apply to every text, including the default cold-text first touch:
- Honest A2P brand and campaign, approved, with a number attached, before any real send.
- HighLevel's LC Phone Messaging Policy and ramp-up. As of late 2026 the published daily steps were 500, 750, 1,000, 1,500, 2,000, 3,500, 5,000, then 5,000+. Hitting a level's full limit locks outbound sending for 24 hours. MMS counts the same as SMS. Leave headroom for replies.
- First message identifies the sender and includes one STOP line (from Messaging Compliance, not typed twice). Instant DND on STOP, opt-out, wrong-number and flat-decline replies; no reply from us.
- Opt-outs under 3% of delivered. Pause the number if they pass that or delivery drops.
- Quiet hours: 8:00 AM to 8:00 PM in the recipient's time zone. No time zone known means don't send.
- Sending caps in `budgets.md` and the location's daily cap. The pre-send check (skill `lead-send-guard`) must pass.
- Mobile-only numbers for SMS, a hard exclude list, no number spreading.

## Narrower options, if you want them later
These are available if you decide to start smaller. They are not required, and launch does not wait on them:
1. Inbound first: a free "see your free site" form on your own website (a real opt-in with consent language), promoted in contractor Facebook groups, Reddit and X (draft-only, the owner posts).
2. Cold email to business addresses from separate warmed domains, with an unsubscribe link (CAN-SPAM).
3. A first touch on another channel that asks them to text a keyword (for example DEMO) to your number, so the first text they get is a reply.

If you want one of these instead of (or before) cold SMS, say so in `{{WORKSPACE}}/decisions.md`. Until you do, the team uses Text 1 as the first touch once A2P is approved, templates are approved, and the pre-send check passes.
