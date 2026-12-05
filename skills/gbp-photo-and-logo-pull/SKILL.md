---
name: gbp-photo-and-logo-pull
description: >-
  Use when pulling a local business's real logo, owner photos and 5-star review
  photos from its own Google Business Profile (and its own site) for a demo or
  client site, including a gallery.
---
# Real photo and logo pull

## Rules
- Only the business's own media: owner uploads and photos attached to its 5-star reviews on its own verified profile, its own website, or its own public Facebook or Yelp page. Never a competitor's photos, never stock people, never reviewer avatars or customers' faces as the subject.
- Download and self-host. Never hotlink Google image URLs.
- Paid business-data lookups only inside the approved budget; free path first. Never print API keys.
- No usable logo or photos: clean typography and graphics, never fakes.

## Steps
1. **Find the right listing.** Search name + city + state + phone in a headless browser, or open by place id. Only trust a listing whose name, phone and address match.
2. **Owner photos.** Open Photos ("By owner" tab when present, then All), scroll, collect full-size image URLs (request large sizes; the hero needs 1600 px+ wide).
3. **Their own website**, if any: every page's images, logo, and any hero background video (largest originals). Flag stock (stock file names, the same model everywhere) and never caption stock as their work.
4. **5-star review photos**: sort reviews by highest, collect attached photos (not avatars) with the reviewer's first name and text if a quote will sit next to it. Aim for 20+ candidates.
5. **Filter**: reject Google avatars (often a generic silhouette shared by unrelated businesses), Street View, map tiles, screenshots, text-only images, tiny or blurry files. A rejected avatar doesn't mean there's no logo; keep looking (profile Logo tab, cover photo, Facebook, Yelp, BBB, truck photos).
6. **Download, dedupe** (hash plus a look), open each image to confirm it's theirs, sharp and on-topic. Rank best first. Crop a clean logo from a business card or truck decal if that's the only source.
7. **Place**: hero = strongest wide work photo; service cards = a photo that truly shows that service; gallery = 4, 6, 8 or 12 of the rest. Before/after only for confirmed pairs.
8. **Verify** 200 on the page and every image after deploy; check 390, 768 and 1440 px screenshots.
