---
name: client-personality-profile
description: >-
  Use right after a client pays (refresh every 90 days) to build one voice and
  facts profile from their Google profile, reviews, social pages and site, so
  every draft for that client sounds like the owner and never mixes clients up.
---
# Client personality profile

## Rules
- Read-only, from public sources plus what the client gave in onboarding. Never log in to the client's social or Google accounts as them; use public pages and Manager read access.
- Reviewers: first name and praise theme only. No customer phones or addresses.
- Every fact has a source (URL, or "owner, onboarding form, <date>"). Unknown stays "unknown".
- No AI mention to customers. Plain words.
- The owner approves the profile before it's marked `approved`. Until then, drafts using it get reviewed.

## Sources, in order
1. `clients/<slug>/facts.json` and `ANSWERS.md` (owner-confirmed facts).
2. Onboarding form and call notes.
3. Google profile: description, services, Q&A, last 20 posts, last 50 reviews and the owner's replies.
4. Existing site copy and the approved demo copy.
5. Public social and neighborhood-app business pages (last 6 months).
6. Public directory pages for name variants and complaint themes.
7. Competitor teardown (only to say how this client is different; competitor text is never voice evidence).

## Write `clients/<slug>/personality.md`
1. Identity: name variants, owner name and role, years, towns served and not served, licenses or insurance (sourced).
2. Owner story: 3-5 sentences in their words.
3. Voice: formality 1-5, sentence length, humor, emoji use, sign-off, how they address customers, 5 quoted real phrases, words to avoid.
4. Reply style: one positive and one negative owner reply quoted; usual length; whether they name crew.
5. Praise themes with counts ("on time 14/50"), first-name quotes.
6. Complaint themes (top 3) and how they were handled.
7. Provable differentiators, each sourced.
8. Offers and prices with source and date (expire after 90 days unless reconfirmed).
9. Proof assets: albums, videos, testimonials OK to use, awards with proof.
10. Calendar: seasons, busy months, services by month (drives posts and blogs).
11. Do-not-say list: unprovable claims ("#1", "best", "licensed" if unverified), services not offered, towns not served, competitors not to name.
12. Owner preferences: approval contact, channel, quiet hours, who signs posts.

## Use
Every draft (page, blog, post, review reply, promo text) notes the profile version it used. Refresh every 90 days or when prices or services change; log what changed.
