# ClimoCal — log (newest first)

## 2026-12-29 — Nagambie and Johor Bahru added (reader requests)
- Two Instagram messages to Johnny: Nagambie, Victoria, Australia (@littlelakesidelife) and Johor Bahru, Malaysia (@annnn112333333). Added to `data/city-seed.json` (Oceania, Asia), `build-locations.js` (Open-Meteo: pop 1,881, Australia/Melbourne; pop 858,118, Asia/Kuala_Lumpur), and `build-normals.js --budget 700` on the Mac, so both have typical weather from the start (35 seconds, no need to wait for the daily run). 113 calendars generated; both new ones read: 15 forecast days, 351 typical.
- Pushed on Johnny's "Live thank you" (f6d0881). Done from the Planning chat; the live check is in `planning-system/sessions/2026-12-29.md`.

## 2026-12-01 (pm) — City lists A to Z
- Johnny: "should the cities when you click see all be alpha?" Yes: each region's list is now sorted by name in `renderCityList` (61431cf). The Popular row keeps its own order. Pushed on his "Yes, push".

## 2026-12-01 — Buena Park added (reader request)
- An Instagram follower asked Johnny to add ZIP 90620. That ZIP is Buena Park, California (zippopotam.us). Added "Buena Park" to the US list in `data/city-seed.json`, ran `build-locations.js` (Open-Meteo: Buena Park, California, pop 83,270, America/Los_Angeles), generated locally (111 calendars).
- Pushed on Johnny's "Yes, push" (cc107fa, rebased onto the three typical-weather commits). Deploy run 46722240663 green. Live check: `/calendars/buena-park.ics` returns 200 with 15 forecast days in °F; the city is in the live page's list.
- Done from the Planning chat (the ClimoCal session is closed). Typical weather had reached 110/110 (adfaa56); Buena Park's follows from the next daily run.

## 2026-10-29 — Session closed
- JH (Johnny-Brand) session took over the johnnyhockin.com writing template (main 1197a7e, includes 701c78d). Earlier `writing-ascii` rebase note is moot. johnny said push: ClimoCal `main` pushed (fbf2def), deploy green, 110 cities live. Oct 28 + 29 scheduled runs all green (keepalive, generate, deploy, typical weather now 66/110).

## 2026-10-27 — Writing template + blog refresh
- johnnyhockin.com branch `writing-template` (7b533b6, pushed, not merged): typed-lab-note template site-wide on writing pages, image-led index, ClimoCal post refresh with two screen grabs, `scripts/build-writing.js`.
- johnny said go: fast-forwarded johnnyhockin.com main to 7b533b6, Netlify live in ~30s. Spot-checked live: index, post, both unlisted posts, `styles.css?v=2026-10-27`, both images, sitemap lastmod; desktop + 375px, no sideways scroll, button hit-target is the link. Figure images had no width/height and collapsed until lazy-loaded (layout shift); fixed in 701c78d (generator reads each local JPEG/PNG's size; CSS 3:2 fallback), live-verified. johnnyhockin.com branch `writing-ascii` (another session, unpushed) branches from 7b533b6: rebase it and rerun `TZ=UTC node scripts/build-writing.js` to settle the generated HTML.

## 2026-10-27 (evening) — Deployed
- `revival` merged to `main` (7c8ef19), deploy green, spot-checked live: page, status (110 cities), Toronto/LA/Calgary/Auckland feeds (UID date = DTSTART; ≈ events present where backfilled).
- johnny saw a dead page right after deploy: his browser ran cached old `app.js` with the new HTML. Fixed for good by fingerprinting the script URL. Added "DM me on Instagram" (@johnnystagram) feedback links (deployed).
- Drafted a refresh of johnnyhockin.com's ranking post (same URL, updated Oct 27, New/Improved/Fixed labels, how-to sections per app, 7 FAQs). Draft only. Found: the live post's OG image (`/images/writing/hedge-pricing-og.jpg`) is a 404.

## 2026-10-27 (later) — Revival batch: items 2–8
- Live: pushed LA + Shanghai to `main`, re-enabled the workflow, deploy green, issue #1 closed. HTTPS enforced on Pages.
- On `revival` (not deployed): keepalive job; Node 24 actions; batched forecast fetch with retries; stable UIDs, exclusive DTEND, UTC dates, units converted before rounding, mph/inches for US, null day-16 dropped; rain % and sunrise/sunset; 110 cities from a geocoded seed; typical weather (≈) to 12 months from 10-yr ERA5 with a self-finishing backfill workflow; generated feeds no longer committed; `serve` dropped (0 audit findings).
- Landing page rebuilt per johnny ("less brash, more immediate, SO clear where to press"): headline, a live week of real forecast chips, then step 1 (which calendar) and step 2 (tap your city), with text that says exactly what happens per app. Story and FAQ below. Checked at desktop and 375px, no console errors.
- Independent review caught a blocker: with a calendar `timezone` set, ical-generator writes all-day dates in the build machine's local time, so Toronto-time CI put every event a day early. Fixed by dropping the option; `checkFeed()` now fails the build on any date drift (negative-tested). Also: backfill skips bad cities, CI rebases before push, region search by prefix.
- City list calmed per johnny ("too busy"): 12 popular cities, then each region folded behind "See all N". Typical weather: 30/110 cities done; CI adds ~18/day.

## 2026-10-27 — Resurrection pass, LA + Shanghai
- Cloned fresh. The live site serves, but the daily workflow has been `disabled_inactivity` since 2025-12-27, so every feed is stuck at that date. Last green run: 2025-12-27.
- Added Los Angeles (user request) and Shanghai (issue #1). Fixed the Sunday tag landing on Monday (UTC date parsing) and the "Los angeles"/"New york" names. Generated and checked all 8 feeds, plus the page in a browser. Committed locally, not pushed (a push deploys).
- Lean hub created; `PROJECT_SPEC.md` kept as deep dive (2025 history lives in its changelog).
- Improvement list, ranked (fixes first):
  1. Revive: push + `gh workflow enable` (needs go).
  2. Stop the 60-day auto-disable: a monthly keepalive commit job, no third-party action.
  3. Mobile: copying the feed URL needs right-click, which phones don't have, so Google/Outlook users on a phone are stuck.
  4. Feed correctness: all-day DTEND = DTSTART (should be the next day); UIDs are random on every run (ical-generator v7 ignores `uid`, it wants `id`); orphan calgary/ottawa feeds frozen since Aug 2025; °F converted from already-rounded °C (±1°F); US wind shown in km/h.
  5. Hygiene: Node 20 (EOL 2026-04) → 24, `npm ci --production` → `--omit=dev`, enforce HTTPS on Pages, failure alerting, `serve` dev dependency has audit advisories (dev only, never deployed). The hero "23°/10°" is a static placeholder, not live weather.
  6. Win: any city. Short term: ~100 big cities + a search box (stays static). Long term: an on-demand `?lat=&lon=` feed via a Worker (breaks the static-only rule, needs approval).
  7. Win: climate normals past day 16, the "Climo" in the name: the typical high/low for every day up to 12 months out, precomputed from the Open-Meteo archive. Fits the "planning shoots months ahead" story.
  8. Win: richer events (rain % in the title when it's likely, sunrise/sunset), one-click Google Calendar subscribe, a working "request a city" link, page SEO for "add weather to apple calendar".
