---
name: ui-sweep
description: >-
  Use before any demo or site reaches the owner or a lead, and when a page
  looks wrong on mobile or desktop: screenshot at phone, tablet and desktop
  widths, list concrete issues, fix in the template, re-check.
---
# UI sweep

1. Screenshot the live page at 375 or 390, 768, 1280 or 1440 px (and 1920 or 2560 for a wide check).
2. List concrete issues: sideways scroll, overlap, clipped logo, tap targets under about 44 px, buttons of mismatched size in a group, stranded or orphaned cards, blank gaps, a sticky bar or chat button covering content, a heading hidden under the sticky header, an empty map panel, a second banner.
3. Check against the owner's saved design rules in `{{WORKSPACE}}/design-rules.md` (create it from the first approved demo and add every correction).
4. Fix with the smallest change, in the template when the issue would repeat on other sites. Through a coding agent and a pull request.
5. Re-screenshot every width. Attach the pass/fail list and before/after shots to the build log. A link without a pass doesn't go to anyone.
