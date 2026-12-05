---
name: lead-discovery-run
description: >-
  Use when finding, refreshing or loading local service business leads that
  have Google reviews but no website: count existing leads first, stay inside
  the data budget, run the no-website gate, keep texting off.
---
# Lead discovery run

## Before anything
1. Read `{{WORKSPACE}}/budgets.md` and the latest `decisions.md` entries. Honor every cap and pause.
2. Count what already exists (your lead table or `leads/identity-map.json`): how many phone-having, unverified, verified no-site, already texted. If enough clean leads exist, import those first. Don't buy data to hit a count.
3. State the source, the expected cost and the expected yield before the first paid call. Money beyond the approved daily cap needs the owner's yes on an exact total.

## Sources (pick what the owner approved)
- Build or run the agency's own scraper to `build-lead-scraper` (DataForSEO Google Maps / business-listings APIs, or an equivalent, inside the daily cap).
- A business data API with Google Maps listings (search by trade + city, read rating, review count, phone, website field, place id, closed status).
- Free: Google Maps in a headless browser for small batches, public directories.
- Never scrape behind a login. Respect site terms.

## Filters
- Target trades and regions from `agency-profile.md`.
- Review floor from `agency-profile.md` (default 10). Keep the floor in ONE config file and read it everywhere.
- Not closed. Public phone in the target area codes. Not on `exclude-list.md`.
- Line type: mobile only for texting (a free or approved line-type check; never spend on lookups without a yes).
- No website, proven by `website-match-check`.

## Running
1. Run in the background with checkpoints every batch, so a dropped session loses nothing.
2. After the run: website gate on every new lead, then record found, new, duplicates, buckets (no_site / site_not_on_gbp / unverified), spend, and any cap stop in `{{WORKSPACE}}/reports/leads-<date>.md`.
3. Import clean leads with `ghl-bulk-lead-import`.
4. No texting until A2P is approved and the owner has approved the copy. Cold texting is the default first-touch channel; do not wait for a written opt-in decision.

## When the pool is small
Widen trades or regions, price it, and ask. Never loosen the review floor, mobile check, no-website gate or DND to hit a number.
