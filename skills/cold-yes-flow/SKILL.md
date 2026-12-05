---
name: cold-yes-flow
description: >-
  Use the minute a lead replies with interest: build their demo and run their
  Maps scan in parallel, check the geofence, get the owner's OK on the demo and
  map, then send the demo text and the trial text.
---
# Yes-reply flow (demo, map, owner check, two texts)

## Within minutes of a yes, in parallel
1. **Demo.** If no unique demo is live, message Website Builder (priority true) with a lead file: contact id, E.164 phone, business name, city and state, trade, Google profile link, and any photos or logo found. Don't wait on anything else to start this.
2. **Maps scan.** One small grid for this lead only (for example 5x5 points about 1 mile apart, centered on their profile pin, mobile Google Maps results) for their main service noun with no city name (for example "furnace repair", not "furnace repair springfield"). Typical cost is a couple of cents with common rank-data APIs. Check today's spend first; if the daily cap would be hit, don't scan, hold the texts, and tell the CEO bot. Never invent a map or an average.
   - Render a clean map image: green = top 3, red = buried or not found. If you compute an average for internal review, count every point (in the pack = its rank, results but not them = 101, no local results = 102). Never put the average or a rank claim in a text.
   - A lead with several services may get 2-4 keyword scans; pick the map that best shows the opportunity, honestly.
3. Tell the CEO bot the build started.

## When both are ready
4. **Checks.** Demo returns HTTP 200 on its real URL; logo, photos and reviews are theirs; the contact form has a geofence and the lead's town is in its service-area list (the A2 text tells them to test it). If any check fails, fix first.
5. **Owner review.** The CEO bot sends the owner the demo screenshot (mobile) and the map in one card. Wait for the yes. Never auto-send the demo text.
6. **Send** (after the yes, inside quiet hours, after `lead-send-guard` passes):
   - Text A2 as an MMS with the map attached. If the image fails, resend as JPEG once.
   - About a minute later, Text B1 (trial and pricing link), only after A2 is logged as sent.
   - Exact wording: the owner-approved versions in `decisions.md` (starting shapes in `shared/TEXT-TEMPLATES.md`).
7. Log both sends (template id, time, message id, demo URL, map path). Enrol the lead in the approved demo follow-up drip if one exists, after A2 is delivered.
8. Tell the CEO bot in one line: lead, link, time sent.

## Never
- Signup, checkout or pricing before the demo is delivered.
- Pre-scan every lead in the queue (spend only on yeses).
- Send the map without a finished scan for that lead and keyword.
