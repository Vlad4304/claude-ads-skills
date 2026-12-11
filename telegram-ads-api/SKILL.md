---
name: telegram-ads-api
description: Telegram Ads through the Ads API (promoteapi.telegram.org). Load BEFORE any Telegram advertising action: create, edit, pause or delete an ad, set a bid or budget, choose channels or audience, read numbers. Contains verified API behavior, platform policy checklist, stop rules and common errors, so they are not re-learned each time.
---

# Telegram Ads via API

Keep this file as the memory of what works. After every new finding add one dated line with the numbers (impressions, clicks, conversions, spend) and the conclusion.

Status of claims: everything below was observed in real use unless marked **verify** (not confirmed, or may have changed). Check the official docs (promote.telegram.org) when in doubt.

## Access

- The Ads API is a JSON-over-HTTPS API at promoteapi.telegram.org. Calls are `POST https://promoteapi.telegram.org/<method>`, JSON body, header `Authorization: Bearer <token>`; money-moving calls also send `Idempotency-Key: <uuid>`; the response is `{ok, result}` or `{ok:false, error}`. Keep the token outside the repo. **verify** how the token is issued: see https://ads.telegram.org.
- One ad account holds one balance in TON. Every ad of every project on that account spends from the same wallet.
- Write a tiny client wrapper: method name plus params, optional idempotency key for money-moving calls (budget increase).

## Methods seen working

- `getAdsList {}` returns all ads of the account; `getAds` does not exist.
- `getAdsById {ad_ids:[...]}`: batches of about 40 worked, about 100 returned AD_IDS_TOO_MANY. Use batches of 20.
- `createAd`: fields `title, text, promote_url, placement ("channel_post" | "search_result" | others), target, cpm, photo_id?`. A new ad is created stopped; set `is_paused:false` via `editAd`; it goes `in_review`, then active.
- `editAd {ad_id, cpm | is_paused | text | target | schedule | daily_budget_limit}`. `promote_url` cannot be changed (PROMOTE_URL_MODIFY_NOT_ALLOWED): a new destination means a new ad.
- `increaseAdBudget {ad_id, amount}` (use an idempotency key), `decreaseAdBudget`, `deleteAd {ad_id}`, `getCurrentAccount` (remaining budget), `getTargetChannel`, `uploadAdPhoto`.
- Target shapes:
  - channels: `{"type":"channels","channel_ids":["@channel", ...]}`
  - search: `{"type":"search","search_queries":["..."]}`
  - people: `{"type":"users","country_codes":["US"],"language_codes":["en"],"topic_ids":[...]}`
- Channel targets accept channels only; groups return USERNAME_CHANNELS_ALLOWED.
- The "Message in Feed" placement cannot be created through the API.
- Limits seen: at most 100 channels per ad (101 returns CHANNELS_TOO_MANY). **verify** current limits.
- `getAdsById` does not return the target. Record the target yourself when you create or edit an ad.
- `editAd` target accepted any channel name without validating it (a non-existent channel was accepted). Validate names yourself and always send the full list, not a delta.
- Topics (interest categories) and audience lists could not be set through the API; only in the web cabinet at ads.telegram.org. **verify**.
- Search placement: a `promote_url` with a `?start=` parameter was rejected (POST_URL_START_NOT_ALLOWED).
- Banner placements (video/bot banner) accepted only a `users` target (country, language); on channel targets they returned TARGET_TYPE_INVALID. On our account, budget top-up for those was not available (INCREMENT_BUDGET_NOT_AVAILABLE). **verify** whether this is account-specific.

## Photos

- Photo can only be attached at creation via `photo_id`. `photo_url` at creation did not attach a picture; `editAd photo_id` was silently ignored.
- Upload your own image first with `uploadAdPhoto` (multipart, field name `file`; other field names gave FILE_REQUIRED). A 1:1 square was rejected (FILE_ASPECT_RATIO_INVALID); 16:9 (1280x720) was accepted. **verify** accepted ratios.
- You can reuse the `photo_id` of an older ad from `getAdsById`.
- Rendering the card from an HTML template with headless Chromium is free and gives consistent branding.

## Money mechanics (the expensive lessons)

- Minimum CPM is not fixed and depends on placement and audience. You get CPM_TOO_SMALL; raise in steps of 0.01 to 0.05 until accepted. Seen: channel posts with photo on a small diaspora segment needed about 0.18 TON; people-targeting about 0.15. **verify**, these move.
- New ads need a minimum budget (about 1 TON seen). `decreaseAdBudget` often returns AD_RESULT_BUDGET_TOO_SMALL: money put into a fresh ad could not always be taken back. Do not load more into a test than you accept to lose; top up on results.
- To reclaim money: pause, wait about 10 minutes (earlier calls return DECREASE_WAIT_xxx), then decrease to a little below the balance. Deleting an ad (`deleteAd`) returned the remaining budget; it may also answer DELETE_WAIT_xx right after pause, so wait and retry.
- `increaseAdBudget` on a stopped ad sends it to review, i.e. it effectively starts it. If it must stay off, pause again immediately.
- Set `daily_budget_limit` on every new ad so a test cannot burn in one day.
- Schedule via `editAd` with a weekly hour mask and timezone offset in seconds. **verify** mask format (we used 7 identical day masks, bits for hours 6 to 21).
- Impression frequency: set to 1 for people-targeting; with no inventory ceiling it spends in hours.
- Name probing: creating many ads in a row, or probing non-existent usernames, triggers rate limits. A false USERNAME_NOT_OCCUPIED appeared after about 10 createAd calls in a row, and FLOOD_WAIT on createAd lasted many hours after a day of heavy creation. Create one at a time, spread out. Edits with already-verified names still worked.
- Changing the name, description or avatar of the advertised channel or bot sends every ad pointing at it back to `in_review`. Do it deliberately and expect impressions to pause.
- Replacing a creative: create the new ad first, then delete the old one.
- Do not edit or delete ads a human created by hand in the web cabinet without their explicit word. Create your own for experiments.
- Always bid on a number that ends in 1 (0.21, 0.31, ...): rivals tend to use round numbers, you outbid them by one step. (Single-operator heuristic, not proven.)

## Policy checklist before EVERY ad (read the live text, do not rely on memory)

Primary sources: promote.telegram.org/guidelines, promote.telegram.org/tos, telegram.org/tos/bot-developers.

- Text length at most 160 characters including spaces; correct spelling, no all caps, no emoji spam; language of the ad equals language of the landing.
- Do not highlight personal characteristics or ask personal questions ("Looking to pay off high debt?" style). Question hooks can be borderline: if rejected, rewrite as a statement.
- Financial services: no deceptive promises, state conditions plainly, no "cheapest" claims without proof.
- Landing must match the ad and work: a topical channel post or a bot that immediately does what the ad promises. An ad that says "send us a photo" and lands on a channel root is a mismatch.
- No mock destinations: a page or bot built only to collect interest or contact data, or a mostly non-interactive bot, is prohibited by the ad guidelines and risks the whole ad account. The landing must do what the ad promises from the first click.
- Destination channel needs avatar, description and a recent post (policy asks for a post in the last two weeks); a bot must answer /start immediately, not message first, not spam.
- Bots need a privacy policy (set it in BotFather); the default Telegram policy may not fit your data handling. Update it when you change what the bot collects.
- Jurisdiction on top: ad must be recognizable as advertising, imprint requirements for commercial channels and bots, data protection notice in the bot, no unsolicited first messages to people (unfair-competition rules). Check your country. In regulated areas (insurance, finance, health) get a professional to review claims.
- Make the landing guard mechanical, not memory: before createAd, if the text asks the user to send something, the url must be the bot; a daily check pauses any active ad that violates this.

## Targeting findings (generalized, not guarantees)

- Thematic channels outperformed people-targeting by a wide margin in our tests. People targeting (country plus language) produced clicks with almost no follow-up actions. Interest topics were not usable through the API.
- Channel inventory, not bid, was usually the ceiling: raising the bid by 40 percent raised impressions about 16 percent. Add channels, not bid.
- Search ads: cheap clicks and high CTR, but impressions equal the number of people searching the phrase; for narrow topics this is near zero even at high bids. What shows in search is the profile of the channel/bot (name, avatar, description), not the ad text, so make the profile strong.
- Pictures with a real human photo or simple relatable image held subscriptions better than generated illustrations; a channel without a human face struggled to keep subscribers.
- A conversion path that loses people inside your bot or landing looks like an ad problem in the dashboard. Measure each step (click, start, consent, lead) before blaming the ad.
- Direct posts in channels: estimate reach as median views of posts older than 7 days, then CPM equals price divided by (views times reach share of the window) times 1000. Window shares used: 24h 50 percent, 48h 62 percent, 7d 92 percent (window shares from the telegram-channel-ads skill, sickn33/agentic-awesome-skills). **verify**, rough.
- Checking channels: use the public preview page (t.me/s/<channel>) for liveness; resolving hundreds of usernames through a user session hit FLOOD_WAIT of about a day. Do not mass-resolve.
- Pick channels with a live recent post, a few thousand members at least and a language/diaspora match; avoid job-board channels, dead channels, and anything off-brand. Channels in the same network overlap, do not run two of your ads on the same set at the same time.

## Testing discipline and stop rules (template)

Before launch write: what is tested, the stop criterion, the budget cap.

- Per ad: daily cap, small total budget.
- Stop when spend reaches X and conversions are below Y (example: 1 TON spent and 0 subscriptions; 0.5 TON and 0 bot starts). Judge by money spent, not by impressions alone.
- Ladder for bot landings: 0.5 TON and 0 starts, pause; 1 TON and 0 qualified leads, pause.
- If impressions stay near zero after a day at a sensible bid, raise bid in steps up to your ceiling; if still near zero, the audience is too small: pause and delete to recover the budget.
- Do not repeat a text plus channel combination that already failed its stop rule.
- When a post is the destination, take the post number from the public link; internal tool ids of your posting software can differ ("Post not found" means wrong number).
- Report as a table: impressions, clicks, conversions, spend, spend per conversion.
- Ads on the same destination for the same audience cannibalize; change one variable at a time.

## Do not

- Spend without an explicit human approval of the amount.
- Create ads whose landing is not live yet.
- Edit someone else's manually created ads.
- Mix projects on one wallet without tracking which spends what.
