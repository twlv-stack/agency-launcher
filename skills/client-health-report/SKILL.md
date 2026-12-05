---
name: client-health-report
description: >-
  Use monthly (or when asked) to flag at-risk clients from tickets, response
  times and sentiment. Internal only.
---
# Client health report

1. For each `clients/<slug>/`: tickets opened this month, open tickets past the response target, revisions used, negative-sentiment messages, cancel talk, failed payments, lead volume vs last month.
2. Green, yellow or red. Red = more than 2 tickets, a missed response target, cancel talk, a failed payment, or negative sentiment.
3. Update the health field in `profile.md`.
4. Output a short internal list: client, color, reason, suggested next step (call, fix, save offer).
Use a script for the counting; the model only writes the summary. Client-facing numbers belong in `monthly-client-report`, not here.
