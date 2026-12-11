---
name: meta-lead-ads
description: Meta (Facebook/Instagram) lead-generation ads through the Marketing API: creatives, Instant Forms, thank-you actions, launch, pause, reading insights. Load BEFORE any Meta ads action: new or edited creative, new lead form, turning an ad on or off, budget change, reading numbers. Contains the lead path from ad to follow-up, a launch checklist and mistakes to avoid.
---

# Meta lead ads: launch discipline

Keep this file as the memory of mistakes already made. After each finding add one dated line with numbers and the conclusion.

Claims were observed in real use unless marked **verify**. Check the Marketing API reference for current field names and versions.

## The lead path (what a person goes through)

1. Ad (4:5 image in feed, 9:16 in Stories/Reels) leads to an Instant Form (name, phone, company, a field or two, a consent checkbox if you will message them on a specific channel). Instant Forms require a privacy policy URL (verify current requirement).
2. Form "thank you" screen with a button. Never leave the button action as `NONE`: a dead end screen loses people. Useful actions: `CALL_BUSINESS` (call button, if a live demo line exists) or `VIEW_WEBSITE` (a page of yours that already returns 200). **verify** action names against current docs.
3. The lead reaches you via webhook or polling (leadgen). If you use an automation tool in between, check what it forwards: in our case it sent the form name as a text and dropped the consent checkbox, so each new form id had to be registered in a lookup table; otherwise the lead was mislabeled with the wrong product and the wrong message template, and consent was read as missing.
4. A human follows up. Notification should carry a draft and the product the lead asked for.
5. Promises in the ad must hold at the end of the chain. If the ad promises a language or a deliverable, the setup step that makes it true cannot be a manual step someone forgets.

Rule: a broken step anywhere means the ads for that product go to paused until it is fixed.

## Watcher (automation worth building)

A cron job every 30 minutes that checks, via API:

- Money: a single ad above a spend limit with no lead gets paused; a whole campaign above a spend limit with fewer than N leads gets paused.
- Path: the form is known to your receiver, the thank-you button is not `NONE`, the landing page returns 200, the automation scenario is on, creatives respect safe zones, frequency not above a limit.
- Two consecutive failed checks, then pause the ad and notify a human. Pausing is the only write the watcher does. Turning back on, budget and new ads stay human decisions.
- Also check that the watcher itself is alive (a dead watcher is a silent hole).

## Creative rules

- Do not rewrite a winner. If one creative clearly beat the rest, record what it contains (the list of audiences, the pain, the promise), and change only what a rule requires (dates, claims, channels). New variants keep the same look and change one thing at a time.
- "New creative" means a new idea and a new format, taken from long-running competitor ads (Ad Library, 60+ days live) with a note on whose: take the format, never the text or design. A two-word edit of the winner is a variant, not a new creative.
- 9:16: keep all text between about 13 percent and 66 percent of the height. The top holds the profile header, the bottom the caption and the Reels buttons. Verify by pixels, not by eye.
- Render creatives from one HTML template with headless Chromium so fonts and layout stay identical.
- Copy: no dashes if your style bans them; promise only what your product does; show the full price if you show a price; no invented reviews or star ratings (unfair-advertising law); sample pages with a visible "fictional company" note.
- Avoid wording a competitor has used for years that the audience is tired of as your main hook.

## Launch checklist (verify each by running it, not by reading)

1. The thank-you page is deployed; a fetch returns 200; open it on a 375 px wide screen.
2. Create the form via script; GET the form: the thank-you button is not `NONE`, the number or url is correct, the consent field is required, privacy policy link present. API calls (**verify** names against the current reference): create and read forms via the page edge `leadgen_forms`; the thank-you button is `thank_you_page.button_type`.
3. Form id is registered in your receiver, the receiver self-test is clean, the receiver is deployed (grep the new id on the server).
4. Ad created PAUSED. Independent review of images (4:5 and 9:16), text, headline, form.
5. Explicit human approval of this variant and its budget. No approval means the ad stays PAUSED and the item goes to a waiting list.
6. Turn on. Run the watcher in dry-run: no findings.
7. After 20 to 60 seconds, re-read the status by API: it must be ACTIVE. One ad did not switch on the first time.
8. While any step is being repaired, ads of that product stay paused.

## Reading numbers

- Take numbers only from the API for a dated window (`insights` with `level=ad`, `fields=actions,spend`; **verify**), not from memory.
- Count leads only where `action_type == "lead"`. The variants `onsite_conversion.lead_grouped` and `leadgen_grouped` report the same event again; summing all three tripled the count. **verify** current action types.
- Lead in form is not answered lead, not a demo, not a payment. Keep the funnel steps separate.
- Do not count your own checks and platform bots as site visits.
- Fatigue: frequency over 2.5 in 7 days, or CTR down 20 percent week over week (look by hand; a simple watcher does not compute it): new image in the same style, not a new hook.

## Structure findings

- New ads placed in the same ad set as a winner got almost no delivery (a handful of impressions in 20 hours next to thousands for the winner). Test in its own ad set. **verify** with your budget setup (ad-set budget vs campaign budget).
- For a dated test, use a separate ad set with `start_time` and `end_time`: the end time acts as a cap.
- Do not edit a live ad (resets learning). Put the new ad beside it.
- Changing too much too often produced noise, not learning: one change per week at most, each logged (date, what changed, leads for 7 days before and after). A change is: switch on or off, pause, budget, new or edited ad, ad set, creative. Watcher pauses and platform-driven stops are not changes.
- Before any action look at the current table of ads and statuses, not at what you remember.

## Stop rules (template)

- One ad above X with no lead: pause.
- Whole campaign above Y (including tax if you count it) and fewer than N real people reaching the next funnel step: pause and analyze by hand.
- Choose X, Y, N before launch and write them down.

## Do not

- Start an ad or spend without explicit human approval of the variant and the budget.
- Leave a form thank-you button empty.
- Launch a form that the receiving system does not know.
- Promise in the ad something the product does not do (for example an integration that is not live).
- Store access tokens in a skill, a repository or a chat.
