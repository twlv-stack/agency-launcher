---
name: lead-send-guard
description: >-
  Use right before sending any text to a lead or client: a pass/fail check on
  DND, tags, quiet hours, prices, STOP lines, sign-offs, approved wording, and
  demo-before-pricing.
---
# Pre-send check (run before every lead or client text)

Write the body to a file, re-read the live contact, then check each item. Any FAIL means send nothing and log why. This pack does not include a guard script. Engineering can turn this checklist into a small script so it runs the same every time. Until a script exists, check by hand and write the result in the log.

| Check | Fails when |
|---|---|
| DND | The contact is DND on SMS or all channels (search results may show DND fields that a single-contact read hides; check both). |
| Suppression | Tagged stop or suppressed, on the exclude list, or marked in the lead map. |
| Newer inbound | A reply arrived after the one you're answering. Re-classify first. |
| Quiet hours | Outside 8:00 AM to 7:59 PM in the lead's own time zone, or no time zone known. |
| Price | The body has a dollar amount or a plan price (lead texts). |
| STOP line | The body has its own opt-out line (Messaging Compliance adds the one allowed on the first text). |
| Sign-off | A sign-off on anything but the first cold text. |
| Wording | Not an exact approved template with only placeholders filled, and no written owner OK for this exact text. |
| Demo first | A signup, checkout, trial or pricing link while the lead's demo isn't delivered yet. |
| Demo text | The demo text (A2) without the owner's yes on that lead's demo and map. |
| Duplicate | The same template already sent to this lead. |
| Links | A link that isn't your own domain, or a demo link that doesn't return 200. |
| Cap | Today's sends plus this one would pass the location's daily cap minus headroom. |
