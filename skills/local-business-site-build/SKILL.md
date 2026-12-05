---
name: local-business-site-build
description: >-
  Use when building or fixing a local service business's demo or production
  website from its real Google profile, photos, reviews and confirmed facts,
  through a pull request with a preview deploy and quality gates.
---
# Local business site build

The agency runs on one reusable site template (a "site kit"): a static-exportable site generated from a per-client config file (business facts, services, towns, photos, colors, reviews, form). Every look the owner approves goes into the template with an automated check, never hand-patched onto one site. Build the template once (Engineering or Website Builder with a coding agent), then every demo is config plus photos.

> Not included in this pack: the site-kit code. Build it yourself with `build-site-kit` (what to build, which services, step order). The spec below is the quality bar the kit must meet.

## Steps
1. **Read** the client or lead file, `facts.json` (only confirmed and non-sensitive prefilled facts), `ANSWERS.md`, `personality.md`. Note name, address, phone exactly as on the Google profile, services, towns.
2. **Logo and colors first.** Find the real logo: the Google profile's logo and owner photos, then Facebook, Yelp, BBB, their own site, truck or business-card photos. A Google account avatar (letter circle or generic silhouette) is NOT a logo. Record every source checked in `_inputs/logo-search.json`. Cut a transparent version and an on-dark version. Take the palette from the logo (keep AA contrast; never white text on yellow). No logo anywhere: a clean text wordmark, and note "no logo found" so the offer can include logo design. After deploy, check the logo shows in header and footer and the palette came from it.
3. **Photos** with `gbp-photo-and-logo-pull`.
4. **Page plan.** Demo: home, service pages, a service-areas hub with towns as plain text, contact. Production: also a page for every listed town (`/<town>/`) and town + service pages (`/<town>/<service>/`) for the 2-3 main money services. Keep or 301 every existing live URL.
5. **Branch and pull request.** Never push to main. Check no other open PR touches the same files.
6. **Build on CI or a scratch preview host**, not locally on a shared box.
7. **Gates before any link goes to anyone:**
   - Layout at 390, 768 and 1440 px: no sideways scroll, no clipped logos, no orphaned cards, no big blank gaps, chat and sticky bars never cover buttons or the footer logo.
   - Every page and image returns 200. Map renders with color tiles and the service-area polygon (static exports can miss lazy-loaded map chunks; check them).
   - Lighthouse mobile about 90+, schema validates, tap-to-call works in one tap.
   - Exactly one demo banner.
   - The form's geofence flags an out-of-area address and accepts the lead's own town.
   - `ui-sweep` pass.
8. **Independent review** of the diff (not you). Fix findings.
9. **Log** PR link, preview link, gate report path in `clients/<slug>/build-log.md` and the journey log.
10. Stop and report after 3 failed attempts at any step.

## Design standard (defaults in the template)
- Logo-led colors. One corner radius everywhere (no pills); only the chat launcher is a circle.
- Hero: the strongest real wide work photo, full-bleed; Google G + exact rating + "(N) Google reviews"; exactly 3 real badges (Since YEAR, Licensed and insured, Veteran owned, Family owned, Free estimates only if stated, Top rated only at 4.5+ with 10+ reviews). Never a town or service as a badge. Never weekday hours as a badge.
- Mobile: Call, then Get a quote (same size), then the reviews line, then badges. Sticky Call / Get a quote bar.
- One quote form per page, same component everywhere: (1) name, email, phone, service address with a geofence check on blur (polite "outside our usual area" note, fail open if the lookup times out), (2) services, (3) questions for those services (production), (4) review and submit. Desktop: the hero card is the form. Mobile: a bottom sheet.
- Real Google reviews, verbatim, "Google reviews (N)" header. Never a self-rating schema.
- Why us: three real points beside one sharp real photo.
- Service cards use the business's own photo for that service. If none exists, a realistic illustrative photo may be generated, labeled as an example, only on that service's card and page, never in hero, gallery, schema or social previews, and the owner approves generated images before they go live. No stock people, no fake trucks, no AI hero videos.
- Gallery from real photos only (4+). Before/after only for confirmed pairs (same place, fixed landmarks, checked by eye).
- Color street map with the service-area polygon and the full town list beside it. No fake maps, no pins.
- Footer: real logo, NAP matching the profile, services in columns, phone. No repeated contact-card blocks.
- FAQ with plain answers. Prices and towns in plain HTML.
- Town pages use the home layout themed for the town, with at least 3 sourced local facts and a 150+ word town-specific section; keep shared copy with sibling pages low (a find-and-replace of the town name fails). Town + service pages need at least 2 town-specific facts about that service, or they aren't built.
- Title `[Main service] in [Town], [ST] | [Business]`. LocalBusiness schema with one id, areaServed, sameAs. FAQ schema only for visible FAQs.
- Never claim licensed, insured, guarantee, 24/7, emergency, #1 or best unless confirmed.
