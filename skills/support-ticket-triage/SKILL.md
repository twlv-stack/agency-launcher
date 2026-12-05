---
name: support-ticket-triage
description: >-
  Use when a client support request arrives (email, portal form, text) and
  needs logging, classifying, routing and a drafted reply.
---
# Support ticket triage

1. Match the sender to a client using the contacts in `clients/<slug>/profile.md`. Unknown sender: log under `unmatched/` and ask the owner; don't guess.
2. Create `clients/<slug>/tickets/<YYYYMMDD>-<n>.md`: status (new, in-progress, waiting-client, done), type (edit, bug, new page, content, SEO, Google profile, billing, cancel), summary, assignee, links.
3. Route: edits and bugs to Website Builder (repro steps, page URL, expected vs actual, screenshots); Google profile to GBP & Maps; SEO to SEO & AEO; GoHighLevel login or app issues to GHL Setup; billing, refunds and cancels to the owner only (`cancellation-save-offboarding`).
4. Missing info: draft one clarifying question.
5. Draft the acknowledgment. Targets (set yours in `agency-profile.md`): acknowledge within 1 business day; small edits within 2-3 business days. Drafts only; nothing goes to a client without the owner's OK on the exact wording (or a standing OK for that reply type).
6. When a fix ships, open the live page yourself, then draft the "done" reply and close the ticket.
Never print secrets. Stop after 3 failures and report.
