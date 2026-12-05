---
name: build-lead-scraper
description: >-
  Use when the agency needs its own lead scraper (no code is included in this
  pack): what to build, which data services to use, the step order, and the
  daily spend cap, without writing the implementation here.
---
# Build the lead scraper (guide, not code)

This pack does not include a scraper. Engineering or Prospector (with a coding agent) builds one to this plan. Never print secrets. Stay inside `{{DAILY_DATA_SPEND_CAP}}` and `budgets.md`. No spend without the owner's yes on the provider and the daily cap.

## What to build
A repeatable job that, given the trades and regions in `agency-profile.md`, produces a clean queue of local service businesses and writes them to `{{WORKSPACE}}/leads/identity-map.json` (and a dated report). Each row should have at least: business name, place id, E.164 phone, line type if known, city, state, time zone if known, trade, rating, review count, Google profile URL, website field (if any), closed status, website-gate result (`no_site`, `site_not_on_gbp`, `has_site`, `unverified`), opener detail, and status (`new`, `queued`, `texted`, `dnd`, `excluded`).

The job must:
- Count existing leads first and not buy data just to hit a number.
- Dedupe by place id and by phone.
- Honor the review floor, target area codes, exclude list, and "not closed" filter.
- Run the three-check no-website gate (`website-match-check`) before a lead is marked `no_site`.
- Import only clean, mobile, no-site leads with `ghl-bulk-lead-import` (no workflows, no texts, never tick the consent box).
- Checkpoint every batch so a dropped session loses nothing.
- Log every paid call's cost and stop before the daily cap is crossed.

It must not send texts, create opportunities, or loosen the checks to hit a quota.

## Which services
- **Listings data (required for any real volume):** a business-data API that returns Google Maps / local listings. A common choice is DataForSEO's Google Maps and business-listings APIs: search by trade + city, and read rating, review count, phone, website, place id, and open/closed status. An equivalent Maps-listings provider is fine if the owner picks one. Confirm the live method names and per-call prices on the provider's current docs; they change. Store the API key only in `{{WORKSPACE}}/secrets/` or the platform vault, never in git or chat.
- **Line type:** a phone-intelligence lookup (the provider's own, or a carrier lookup the owner approves) so landlines and VoIP don't use a send slot. Price it into the same daily cap.
- **Website checks:** the Google profile's website field first, then the public web (a simple fetch or an approved crawler). No login-walled scraping. Respect site terms.
- **Free fallback for tiny tests:** a handful of manual Google Maps lookups. Don't plan to run the agency this way.

## Step order
1. Get the owner's yes on the listings provider, the line-type provider if any, and a daily dollar cap. Write them in `agency-profile.md` and `budgets.md`.
2. Put credentials in the secret store. A short test call on one trade + one city, then check the charge. Stop if it fails twice.
3. Config in one place: trades, cities or area codes, review floor, exclude list path, cap, output path. Every script and bot reads that file.
4. For each trade + city: request a page of listings, normalize fields, dedupe against the lead map, apply closed / review / area-code / exclude filters, and save a checkpoint.
5. Line-type check on new phones still in the budget. Drop non-mobile for SMS.
6. Website gate on the rest (`website-match-check`).
7. Write the lead map (back it up first) and `{{WORKSPACE}}/reports/leads-<date>.md` (found, new, duplicates, buckets, spend, cap stops).
8. Import the clean no-site mobile rows with `ghl-bulk-lead-import`.
9. Tell the CEO bot one line: new queued count, spend today, anything that hit the cap.

If the daily cap would be crossed mid-city, stop, keep the checkpoint, and resume the next day. Never raise the cap yourself.
