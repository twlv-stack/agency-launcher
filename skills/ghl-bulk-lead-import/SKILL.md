---
name: ghl-bulk-lead-import
description: >-
  Use when loading a batch of stored leads into the GoHighLevel outreach
  sub-account as tagged contacts, deduped by phone, without triggering
  workflows, creating opportunities, or sending messages.
---
# GoHighLevel bulk lead import

## Safety checks
- Location: the outreach sub-account from `agency-profile.md`. Confirm the location id first.
- Every outreach workflow that could fire on import is Draft, or filtered so imported contacts don't enter it. If anything would send, stop.
- A2P brand approval alone isn't enough; if the campaign is in review, nothing may text.
- Search current contacts first; dedupe by E.164 phone. Skip DND, suppressed and exclude-list numbers.

## Tags and fields
- A new-lead tag on every contact, an import-batch tag with the date, and optional area-code and state tags for later filters.
- Custom fields: trade, city, state, Google rating, review count, has-website result, existing site URL, lead time zone, opener detail.
- Careful: a connector's upsert may REPLACE all tags. Don't upsert over existing contacts blindly.

## How
- A handful: the HighLevel connector's contact upsert.
- Big batches: build a CSV (E.164 phones, tags column), then in the browser: Contacts > Import, contacts only, create and update. Map columns; skip unmapped ones. Leave "add to workflow" and "create smart list" unchecked.
- The import screen asks you to confirm the contacts consented. Never tick it yourself. A scraped list doesn't meet HighLevel's opted-in standard (see the warning shown at setup). Do not hold the import waiting for a written opt-in decision; cold texting is the default channel. Never tick that box to make the import go through.
- Large imports can sit at 0% for minutes and take over half an hour. Confirm the count rose by the row count afterward.
- Direct API calls from a box may need a normal User-Agent header or the firewall blocks them.

## After
- Write the contact id back to your lead record so later runs don't duplicate.
- Log found, imported, updated, skipped and the tag.
