---
name: pipeline-stage-tracking
description: >-
  Use daily and on every lead reply or step: keep each lead's stage in the lead
  map and the GoHighLevel outreach pipeline in step and flag leads stuck over 3
  days.
---
# Pipeline stage tracking

1. Stages: new lead, opener sent, replied, interested, demo built, demo sent, signup sent, trial started, paid, lost, DND.
2. On each reply or step, update the lead map row (back it up first; take a lock if other bots write it) and create or move exactly one opportunity in the outreach pipeline. Never duplicate. A connector that can't reach opportunities means use the one that can, or log the gap.
3. Daily: list leads stuck in one stage over 3 days with the next action and the owning bot. Send it to the CEO bot only if the list isn't empty.
4. Texting counts twice a day to `reports/texting-<date>.md`: sent, delivered, STOP %, replies, interested, demos sent, signups, tomorrow's queue. Message the CEO bot only when off pace, with the gap, cause and one fix.
5. Never text anyone. Never change DND, tags that control sending, or workflow settings.
