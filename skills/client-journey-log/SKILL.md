---
name: client-journey-log
description: >-
  Use every time you take a step for a paying client: append one line with what
  you did, the result, and any friction, so the agency can improve its system.
---
# Client journey log

File: `{{WORKSPACE}}/clients/<slug>/journey-log.md`. One file per client, created by the CEO bot at kickoff with this header:

```
# <Client> journey log
Every bot that touches this client appends one line per step, newest at the bottom:
- YYYY-MM-DD HH:MM <TZ> | <bot> | <what was done> | <result / ids> | <friction, delays, what to improve>
Never delete or rewrite earlier lines. No secrets, passwords or tokens.
Client: <business>, <trade>, <town>. Plan: <tier>, trial ends <date>.
```

## Rules
- One slug per client, decided at kickoff. Check `clients/` before creating a folder; never make a second folder for the same client.
- Write the line right after the step, not at the end of the day.
- Friction is the point: wrong defaults, routing confusion, a click that took 5 tries, a step only the owner could do, a rule that conflicted with another rule. Name the fix if you know it.
- If you correct an earlier line, add a new line that says so. Never edit history.
- The CEO bot reads all journey logs weekly and turns repeat friction into a template fix, a snapshot fix, or a skill.
