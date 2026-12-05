---
name: owner-fact-intake
description: >-
  Use when a client's site, Google profile or copy needs business facts
  (prices, hours, guarantees, licensed vs insured, area, equipment, photos):
  prefill from what's already known, then ask the owner one batch of only the
  real conflicts and gaps.
---
# Owner fact intake (one batch, prefilled)

Only the CEO bot asks the owner (who asks the client if needed). Output: `clients/<slug>/ANSWERS.md`.

1. **Gather.** `facts.json` (kickoff research, each fact with a source and a status: found, prefilled, confirmed, conflict, unknown, owner_declined), the Google profile, any live site, the intake form, the client folder, and earlier answers.
2. **Fill the sheet.** For each line mark `prefilled (source, date)`, `conflict (A vs B, sources)` or `missing`: services with price or free quote; hours; licensed and insured or insured only; guarantees word for word; towns served and left out; equipment; commercial yes or no; seasonal dates; real photos and logo; street address shown or hidden; crew or owner claims; Google access status; automation OK for posts and 4-5 star replies; free directory listings yes or no.
3. **Ask once.** One numbered list of only conflicts and missing items, each with two options and a default, so the answer can be "1 a, 2 b". Open with: "Everything else is already set from your site and Google profile."
4. **Never re-ask** something already answered; write it as prefilled with its date.
5. **Write answers at once**: exact words and time in ANSWERS.md, one line in `launch.md` so every lane re-reads it.
6. **No answer by end of day**: use the defaults, list them under "Defaults we used" for correction at preview.
7. Never invent a fact. Unconfirmed claims stay off the site and profile.
