# Agency profile (filled in by the CEO bot during the setup interview)

Save the filled copy as `{{WORKSPACE}}/agency-profile.md`. Every bot reads it. No secrets in this file.

## Links the template creator fills in before sharing
Copy these into every owner's `agency-profile.md` unchanged. Bots must use these exact values and must never swap in another link. If a value is still a placeholder, the bot stops and says the signup link is missing.
- GHL_AFFILIATE_LINK: 
- GROKBOT_REFERRAL_LINK: 

## Brand
- BRAND: 
- BRAND_SLUG (lowercase, hyphens): 
- DOMAIN: 
- WORKSPACE: /workspace/<BRAND_SLUG>
- OWNER_NAME / OWNER_FIRST_NAME: 
- OWNER_TZ (IANA, e.g. America/Chicago): 
- STORY_LINE (one true credibility sentence for Text 1): 
- SUPPORT_EMAIL (a real inbox the owner reads): 
- AGENCY_GOOGLE_EMAIL (one Google account used only for client GBP Manager and Search Console access): 

## Niche and region
- Trades to target (e.g. HVAC, plumbing, roofing, lawn care, cleaning): 
- Regions / area codes to target: 
- Lead floor (minimum Google reviews, default 10): 
- Exclude list (businesses never to contact): see `{{WORKSPACE}}/exclude-list.md`

## Plans (example structure from a working agency; set your own)
| Tier | Example price | Includes |
|---|---|---|
| TIER_1 (e.g. Starter) | ~$97/mo | Hosted website from the demo, domain link, one-time month-one Google profile optimization, basic monthly Maps check. No texting, no GHL app. |
| TIER_2 (e.g. Growth) | ~$297/mo | Tier 1 plus GoHighLevel inbox and mobile app, missed-call text-back and chat after A2P, weekly Google posts, automatic 4 and 5 star review replies, fake-review reporting, monthly leads and AI-search report, one blog post or refresh a month. |
| TIER_3 (e.g. Pro) | ~$597/mo | Tier 2 plus monthly town and service pages until the area is covered, priority same-day edits, quarterly competitor report. Only list what you can deliver today. |
- Yearly option (e.g. 2 months free): 
- TRIAL_DAYS (card required, no charge until it ends; 0 for none): 
- One-time option for price-sensitive leads (optional): 
- PRICING_URL: 
- SIGNUP_URL: 
- DEMO_BASE_URL (e.g. https://{{DOMAIN}}/demo/): 

## Accounts (names and ids only, never keys)
- GoHighLevel agency plan: 
- OUTREACH_LOCATION (GHL sub-account used for prospecting): 
- OUTREACH_NUMBER(s): 
- A2P status (brand, campaign): 
- SNAPSHOT_NAME (client snapshot) and INTAKE_SNAPSHOT: 
- Stripe account (products and price ids file path): 
- Vercel team: 
- Code host and repos: 
- Database (if any): 
- Rank data provider and DAILY_DATA_SPEND_CAP: 

## Team roster
Agent name -> agent id, filled as each bot is created. Also kept in `{{WORKSPACE}}/team/roster.md`.

## Standing OKs
Copy each one from `decisions.md` with the owner's exact words and date.
