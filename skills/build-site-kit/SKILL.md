---
name: build-site-kit
description: >-
  Use when the agency needs to build its reusable demo-and-client site
  template (no kit code is included in this pack): what to build, which
  services, and the step order. Quality gates live in local-business-site-build.
---
# Build the demo site kit (guide, not code)

This pack does not include a site kit. Engineering or Website Builder (with a coding agent) builds one to this plan, then uses `local-business-site-build` for every lead and client. Never push to main; use `pr-merge-gate`. No full local builds on a shared box.

## What to build
One reusable template that generates a static, exportable website from a per-client config file (business facts, services, towns, photos, colors, reviews, form settings). After the owner approves a look, it goes into the template with an automated check, never as a one-off patch on a single site.

The kit should produce:
- A unique demo at `{{DEMO_BASE_URL}}<slug>` in minutes from a lead's Google photos, logo, reviews and public facts.
- The same template, later, as the paying client's production site on their domain (town pages and redirects included).
- Pages for a demo: home, one page per main service, a service-areas hub, contact. Production adds town pages and town + service pages as described in `local-business-site-build`.
- A shared contact form with a geofence (see `build-lead-form-and-alert`).
- Real logo and photos, logo-led colors, mobile layout, LocalBusiness schema, tap-to-call, and the quality bar in `local-business-site-build` (gates at 390, 768 and 1440 px, HTTP 200, map tiles, form test).

Do not invent facts, faces, or a logo. Do not deploy to production from a copied folder.

## Which services
- **Code host:** GitHub or equivalent, one repo for the kit, client sites as config (or one repo per client if you prefer, still from the same template).
- **Hosting and previews:** Vercel or an equivalent host with preview deploys on every pull request. Production only after a merge the owner approved.
- **Images:** pulled from the Google profile and the business's public pages (`gbp-photo-and-logo-pull`), stored with the client or lead folder, not hotlinked in a way that breaks.
- **Forms:** your own endpoint or GoHighLevel, per `build-lead-form-and-alert`.
- **Domains:** `{{DOMAIN}}` for marketing and demos; the client's domain at cutover. DNS changes need the owner's yes on each record.

## Step order
1. Agree the stack with the owner (code host, host, domain). Connect the CEO bot's connectors.
2. Build an empty template: config schema, one sample business (synthetic facts, not a real person), home / service / areas / contact.
3. Add logo, color, photo, review, map, and form slots driven only by the config.
4. Wire preview deploys. Add the automated layout, link, form, and `ui-sweep` checks from `local-business-site-build`.
5. Show the owner a sample demo on a real preview URL. Change the look only in the template.
6. Add the demo-host path `{{DEMO_BASE_URL}}<slug>` and a clearly marked demo banner.
7. Only then: a first real yes-lead demo, still on a branch, gates green, owner review before any text goes out.
8. Production path (custom domain, redirects, no demo banner) is a later switch on the same kit, after payment, on the owner's yes.

If a no-code builder is the owner's choice instead, use that hosted template and accept a lower design bar, but keep the same page list, real photos, geofence form, and gates you can still check by hand.
