# Lead text templates (examples to adapt, then lock)

These are starting shapes from a working agency. They are NOT approved for your business. The owner rewrites them in their own voice, approves each one in writing, and the CEO bot records the approval in `{{WORKSPACE}}/decisions.md`. Once approved, the Setter sends them exactly as written with only placeholders filled. Do not paraphrase approved copy.

Rules that apply to all of them: no prices, no AI mention, no em dashes, no ranking promises, plain lower-key texting voice, keep each text at 2 SMS segments or fewer (GSM-7: 160 characters for 1 segment, 153 per segment after that; one emoji or curly quote forces UCS-2 and cuts that to 70).

## Text 1: first cold text (story order)
Shape: who you are, a proof point you can back up, why you're texting, one honest detail about them, the offer as a question.

```
hey this is {{OWNER_FIRST_NAME}}. {{STORY_LINE}} my goal is helping other service owners do the same. {detail} want me to build you one free?
```

- `{{STORY_LINE}}` is one true sentence about the owner's own credibility (for example, they run a local service business that shows up well on Google in its area). Never claim #1. Never name a client without written permission.
- `{detail}` is built per lead from public facts, for example:
  - 30+ reviews: "saw {n} reviews and no website, so i built you one with your real reviews. wanna see it?"
  - 10-29 reviews: "saw {n} reviews and no website, both easy to grow, so i built you one. wanna see it?"
  - Recent unreplied reviews: "saw some reviews with no reply and no website, so i built you one. wanna see it?"
- Only say "built you one" if your process really has a demo ready or can build it within minutes of a yes. Otherwise say "want me to build you one?".
- The single sign-off ("- {{OWNER_FIRST_NAME}} with {{BRAND}}") and the single STOP line come from the GoHighLevel workflow or Messaging Compliance, never typed into the body twice.

## Yes-reply pair (after the owner reviews the demo and map)

Text A2, sent as an MMS with the lead's Maps grid image attached:
```
here it is: {demo_url} go through the contact form, we have a geofence set up for you. type in an address in a different area, then one in your area, to see it flag the first. the map attached shows where you show up on Google Maps.
```
Only send A2 if the demo's form really has a geofence and the lead's town is in its service-area list.

Text B1, about a minute later, only after A2 is logged as sent:
```
oh, forgot to mention, we have a {{TRIAL_DAYS}} day free trial so you can get everything set up and see it working before you pay anything. cancel anytime before it bills. learn more or get started: {{PRICING_URL}}
```
Use B1 only if a real free trial exists in your Stripe checkout.

## Short answers (standing-yes candidates)

Signup text, ONLY after the demo is delivered (for "how much" or "how do I get it"):
```
Signup takes about 5 to 10 minutes: {{SIGNUP_URL}} After that we handle the rest. Any questions I can answer first?

Learn more: {{PRICING_URL}}
```

Who is this (a later reply, so no sign-off):
```
This is {{BRAND}}. I built a website for {business} from your Google photos and reviews. Here's the site if you want a look: {demo_url} Happy to answer any questions.
```

Already have a site, not linked on their Google profile (check the live profile first; never invent a linking problem):
```
Nice, looks like you already have a site. I don't see it linked on your Google Business Profile, so people who find you there may never reach it. Here's one I built to compare: {demo_url}
```

Already have a site, linked:
```
Nice, glad you already have one. If you want, you can set the one I built next to yours and see which you like better: {demo_url}
```

Call me (only if your model is text-to-signup):
```
No need for a call. If you like the site, signup takes about 5 to 10 minutes here: {{SIGNUP_URL}} We handle the rest after that. If you have a question, just text it.
```

Plain "no" (they did not type STOP):
```
All good, I'll leave you be. If you want the site later, just text me.
```
Then stop. No drip.

Wrong business:
```
Sorry about that, looks like I reached the wrong business. I won't text again.
```
Then tag so they are never texted again.

STOP / unsubscribe / leave me alone: send nothing. GoHighLevel sends the one carrier confirmation. Set DND. Stay silent.

## Demo follow-up drip (optional)
A light drip for leads who saw their demo but haven't signed up: short texts, no prices, plus one reminder before the trial would end if they started one. Enrol only after A2 is delivered. Never enrol anyone on the exclude list. The owner approves every touch.
