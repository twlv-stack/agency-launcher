---
name: website-match-check
description: >-
  Use before any lead gets a "no website" opener, and anywhere a website is tied
  to a business: three independent checks prove no site, and a found site only
  counts when it really belongs to that business.
---
# No-website gate and website-to-business match

## A lead is `no_site` only if all three are empty
1. The Google Business Profile website field.
2. A real web search: business name + city, the phone number, and name + trade.
3. Major listings (Yelp, BBB, Facebook, Angi or the trade's directories) show no website link.

- Never guess domains to prove "no site". A domain guess can only find a site, never prove there isn't one.
- A site found anywhere other than the profile is `site_not_on_gbp`: its own bucket, never the no-website opener. (It can get an "already have a site, not linked on your Google profile" angle, after a live check.)
- Any check that errors, is blocked or times out makes the lead `unverified`, never `no_site`.
- Only `no_site` with all checks passed may enter the cold queue.

## Match rule (a site belongs to the business)
A found site counts as the business's site only if it shows a distinctive business-name word in the domain, page title, site name or main heading, or the lead's phone number on the page.
- Generic words never count: llc, inc, co, services, the, and, first, and bare trade words.
- Banks, chains, franchise head offices, directories and portals always count as mismatches.
- A mismatched or unconfirmed site is UNCONFIRMED. It must not reject a no-website lead and must not be scored as a "bad site".
- Keep known false matches as regression tests (for example a lumber distributor matched to a garage door company, or a bank matched to businesses whose names start with the same word). Alert on a sudden jump in "has website" rejects.
