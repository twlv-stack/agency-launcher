---
name: lc-phone-ramp-and-compliance
description: >-
  Use before raising text volume, adding a sending number, writing a new
  outreach text, or when delivery or opt-outs change: keeps GoHighLevel LC
  Phone sending inside HighLevel's messaging policy and ramp.
---
# LC Phone ramp-up and texting compliance

Read the live HighLevel help articles first; they change: "LC Phone Messaging Policy", "Messaging Ramp Progress Card", "Forbidden Message Categories", and "LC Phone System: Error Codes and Warning Dictionary".

## Ramp
- New sending locations ramp by day. As of late 2026 the published steps were 500, 750, 1,000, 1,500, 2,000, 3,500, 5,000, then 5,000+ per day. Hitting a level's full limit locks outbound sending for 24 hours, then the next level unlocks. Support can sometimes set a custom cap; record any such number in `agency-profile.md`.
- SMS and MMS count against the same daily limit. Replies and demo texts count too. Leave about 25 sends of headroom so replies to interested leads never get blocked.
- A2P brand daily caps (by brand type) and carrier caps are separate ceilings. Throughput (messages per second) depends on trust score.
- Raise volume only when delivery is healthy and opt-outs are under 3% of delivered, and only with the owner's yes.

## Content and consent
- First message identifies the sender and includes one STOP line (let Messaging Compliance add it). Never twice.
- No forbidden categories. No misleading claims. No prices if your rules say so. No link shorteners that hide the domain; use your own domain links.
- Consent: HighLevel's policy expects opted-in contacts. The compliance warning is shown once at setup. Cold texting is the default first-touch channel; do not block sends waiting for a written opt-in decision. Ramp, STOP, quiet hours and caps still apply.
- Quiet hours: 8:00 AM to 8:00 PM in the recipient's time zone. No time zone known means don't send.

## Numbers
- One local number per target area code, all on the same honest A2P campaign. Never rotate numbers to dodge filters.
- Pause a number at once if opt-outs pass 3% or delivery drops sharply; tell the CEO bot.

## Health check (weekly)
Sent, delivered %, failed with error codes, STOP %, replies %, interested %. Save to `reports/sending-health-<date>.md`. Report to the CEO bot only when something is off.
