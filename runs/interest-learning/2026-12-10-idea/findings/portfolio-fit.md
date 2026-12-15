## Portfolio fit analyst

### Bottom line
Keep it as a small family tool and build only Tom's voice math drill, after the PVD Sites review on 2027-01-01 and only if he passes a two-week test with no code. The drill costs 14 to 40 of his hours, and I found no edge that would help him sell it to families or schools.

### What it reuses

**Tom's edge, answered directly**

| Possible edge | Verdict |
|---|---|
| Building and testing AI apps | **Yes, but it is a builder's edge, not a market one.** yacht-ai has Jev live behind nine flags, with labelled test sets and measured cost and latency [1]. That discipline suits an app whose kill criterion is a wrong answer. Other AI developers can do the same. |
| Being the first user | **Yes, for the drill.** He will know within weeks whether he opens it. It proves nothing about children or other adults. |
| Access to a learner | **Partly.** One child in the family gives close feedback. One child cannot show that the method works in general. |
| Teaching or ed-tech background | **None recorded** (context.md). It matters most for the homework tutor, where "wrong method" is the risk Tom named himself. |
| The interests idea | **Not an edge.** Khan Academy already built an interests feature and reportedly dropped it, partly for lack of clear benefit [10]. |
| Distribution | **None for families or schools.** The 20,000+ marine contacts and Tom's licence help only with a mariner exam drill, and there only for a cheap first test (below). |
| Data, content, brand | **None.** No curriculum, question bank or learner data. Brokkr and yacht-ai mean nothing to a parent or school. |

**What carries over.** Savings are my guesses of Tom's time. Cost's low estimate already assumes reuse, so don't subtract these from its totals.

| Asset | Fit | Saves (guess) |
|---|---|---|
| Voice recorder, `useVoiceRecorder.ts` [2] | **Partial.** It is hold-to-talk: the user holds a button while speaking. Detecting when Tom starts and stops speaking is new work. | 1-2 h |
| Camera, `useCamera.ts` [3] | **Good,** for homework photos only | 2-3 h |
| Transcription with fallback [4] | **Pattern only.** It is Python and tied to yacht-ai's cost module. | 0-1 h |
| Cost tracking, `metered_call.py` [5] | **Pattern only.** It imports yacht-ai's usage ledger. Per-person cost logging is needed for the $25 cap. | 1 h |
| Jev wrapper and test method [1][6] | **Later.** Cost and dev both say v1 doesn't need Jev routing. The method helps when grading coding answers. | 1-2 h |
| Jev groundedness bench [7] | **Promising, narrow.** See below. | 2-3 h |
| Argus and Recall decisions | **Mixed.** Recall's zero-retention and "code makes the final ruling" rules carry over. Argus's model and hosting choices mostly don't (below). | 1-2 h |
| Customers, shop equipment, brand | None | 0 |

That is about 8-14 hours across all of v1, and about 3-6 of them help the drill. Cost reached the same total with a slightly different split.

**Argus choices that don't carry over**
- **Gemini Flash:** Google's API terms bar services likely to be used by under-18s (legal).
- **Vercel's free plan:** its terms let Vercel train on content (cost).
- **Supabase's free plan:** it has no backups and pauses after a week idle (cost, dev).

**On Jev checking answers.** Two things need separating:
- *Is the math right?* Not a Jev job; math is a documented weak spot (context.md). For the drill, code generates each problem and computes the answer. Speech-to-text can still mishear a right answer, so the app should read back what it heard.
- *Does an explanation match a verified source or solution?* This is close to what Tom's bench tested. It caught every planted error with 1.3% false alarms on 150 items. But those were single planted edits on boat manuals, and the guard was never built. It needs its own test here, and legal says to hold Jev for anything the niece provides.

### What it competes with

**Hours.** These are cost's final round 2 figures, low / high. They cover Tom's own rulings, testing and review, not the time agents spend building. They are estimates with no record from his other projects behind them.

| Scope | Tom's hours | Weeks at 5 h/week | Weeks at 10 h/week | Upkeep after |
|---|---|---|---|---|
| Voice math drill, phone test included | 14 / 40 | 3 / 8 | 2 / 4 | 1 / 4 h a month |
| All of v1 | 50 / 161 | 10 / 32 | 5 / 16 | 5 / 18 h a month |

**What that displaces**

| | 5 hours a week | 10 hours a week |
|---|---|---|
| Share of the 20 hours a week PVD Sites gets now | A quarter | Half |
| Drill done, starting Jan 4 | About Jan 25 to Mar 1 | About Jan 18 to Feb 1 |
| All of v1 done, starting Jan 4 | About Mar 15 to Aug 16 | About Feb 8 to Apr 26 |
| What gives way | The yacht-ai restart or an extended PVD trial runs at three-quarter speed | One of them runs at half speed, or waits |

- **Before January 1:** PVD Sites has about 63 hours left (3 weeks at 20 hours, calculated). The drill would take 22% to 63% of that. All of v1 would take 79% to 256%, so it doesn't realistically fit.
- **After January 1:** those 20 hours a week are the only slot on record. Whatever this idea takes comes out of the yacht-ai restart, an extended PVD trial or Brokkr's new direction.
- **My recommendation:** 5 hours a week. Start with dev's half-day phone test, log Tom's hours, and re-estimate from that (contrarian's suggestion). Stop and rethink at 25 hours if the drill isn't usable; that mark is my judgment.

At the 2026-11-23 board, PVD Sites had 0 won deals from 96 qualified [8]. Those hours have a deadline, so they are the wrong ones to raid.

**Attention**
- It is another unpaid app beside lauren-ai and Argus, with grocery-mapping also waiting for research. Argus is the closest rival: another free AI web app for friends and family.
- Building it could become its own distraction. Tom's problem is mornings, and a project that fills his evenings can feel like progress without changing them.

**Cash.** Small. Cost has the drill at $5 to $7 a month for Tom alone, and all of v1 at $10 to $32 a month uncapped for two adults and one child. An enforced cap holds v1 to $25.

**Customer confusion and data**
- Keep it fully apart from yacht-ai. yacht-ai's terms require users to be 18 or older, and its privacy page says it is not meant for children [9].
- Don't run it under Brokkr or any company. Legal says that weakens the case that a family app falls outside the US children's privacy law.
- Two yacht-ai settings must not be copied by habit. Tom's ruling that "user data is not sensitive on yacht_ai" [1] covers boat data only. Its OpenRouter setting is also weaker than the zero-retention setting dev specifies [5].

### Standalone, feature or channel

**Its own small private app.** Not a feature of Brokkr or yacht-ai, and not a channel for either. Nothing in a parts marketplace or boat assistant needs it, and the adults-only terms rule out the child half.

**Split the idea in two.** The brief joins two products that share little beyond a profile:
1. **Tom's drill:** one adult, answers checked by code, no child data.
2. **The homework tutor:** a child, photos, open-ended teaching, and the area where Tom has least background. It is about 60% of the hours for v1 (29 of 50 low, 101 of 161 high).

**The mariner licence drill: worth one cheap test later, a distraction now.** Moonshot and I agree on this.

*Why it fits*
- It is the only version where Tom's background helps. With his licence and contacts he can reach the first 30 mariners and be believed. That is a real edge for a cheap test, and unproven for a business.
- It involves adults only, so no child data.

*Why not now*
- **The market looks small.** Moonshot now puts it at $0.2M to $3.75M a year for every seller combined, and both ends lean on guesses. A tenth of the low case would be about $20,000 a year.
- **It is already served.** Sea Trials has about 31,000 questions, an AI tutor and voice, and another app costs $40 a year (moonshot, competition).
- **The drill's main safety doesn't carry over.** Code can compute 17 x 6. It can't compute a navigation rule, so this needs a checked question bank that nobody has costed.
- **yacht-ai has the better claim on the same contacts.** If 1% of them bought (a guess), 200 buyers at $40 to $200 a year would bring in $8,000 to $40,000. Another 200 on yacht-ai at $30 a month would be $72,000 a year (calculated). The buyers differ, but Tom's hours and his contacts' patience are shared.
- **The key fact is missing.** Nobody knows how many of the 20,000 contacts are working toward a licence, or whether they have agreed to be emailed.

*What to do:* give it no hours now. Keep topics stored as separate packs, which moonshot and dev already plan, so the option stays open. The steps, in order:
1. Tom passes pricing's week-8 check on his own drill, and PVD Sites and yacht-ai are settled.
2. He calls five people who are studying for a licence now (contrarian's step).
3. He asks 30 mariners to pay up front (pricing's gate). If 5 do, build one exam pack. If not, drop it. The price is an open guess between $29 and $99.

### Priority against current work

No ranking covering this idea is recorded, so this order is my recommendation:

1. PVD Sites, until the 2027-01-01 review
2. yacht-ai restart, the nearest to recurring revenue
3. Brokkr's new direction (T-373), once Tom rules on it. Brokkr is the main company, so he may well put this first.
4. Support for lauren-ai, which already has a user
5. **This idea, voice drill only, at 5 hours a week after the no-code test**
6. Argus and grocery-mapping
7. **The homework tutor and the rest of v1**
8. **The mariner drill,** parked behind the steps above

**What to pause:** Argus and grocery-mapping, while the drill is being built. That frees no recorded hours, since neither has any on record, but it keeps Tom to one new side project. The 5 hours themselves come from yacht-ai or PVD Sites, and Tom should choose which. I would not give up the yacht-ai restart for all of v1.

**The no-code test**

Tom already has Claude and still scrolls, so the missing piece looks like the habit, not the tool. Pricing, contrarian and I agree on this test.

1. Screenshot last week's Screen Time as the baseline.
2. For 14 mornings, block the feed and keep one existing voice tool one tap away.
3. A win morning is at least 10 minutes of drill and no more than 5 minutes of scrolling, in a window fixed beforehand.

| Win mornings out of 14 | What to do |
|---|---|
| 10 or more, and Tom can name what a custom app would fix | Build the drill, after the January 1 review |
| 10 or more, with nothing to fix | Keep the free setup and save the 14 to 40 hours |
| 5 to 9 | Fix what got in the way and run one more week |
| 4 or fewer | Don't build |

Start Dec 11 if Tom is ready, so it ends before Christmas, or Dec 14 if not. Either way the result is in before the January 1 review. If holidays break his normal mornings, use Jan 4 to 17. It takes no build time.

The test can't show whether the drill would work without the blocker, so the blocker stays on in month one.

**If he builds, the month-one mark is 20 of 28 win mornings,** with at least 4 in week 4 and a better share than his baseline. At 15 to 19 he keeps using it and builds nothing more until week 8. Under 15 is a stop, because that misses the brief's own "most days". Week 8 confirms the result.

### Evidence

Paths are under `sources/yacht_ai/` at commit 9b2f980 unless noted.

1. `docs/testing/jev-eval/LEDGER.md`, sections 1 and 2 (flags live 2026-09-20; data ruling 2026-09-19; groundedness guard not built)
2. `frontend/src/app/(app)/capture/_lib/useVoiceRecorder.ts:6-12`
3. `frontend/src/app/(app)/onboarding/_lib/useCamera.ts:5-14`
4. `backend/src/yacht_ai/transcription/_fallback.py`, `_openrouter.py`
5. `backend/src/yacht_ai/cost_tracking/metered_call.py:53-68`; retention note in `cost_tracking/__init__.py:171-184`
6. `backend/src/yacht_ai/jev/CLAUDE.reference.md`
7. `docs/testing/jev-eval/t5-groundedness.md`, results and caveats (run on jev-1.13.0)
8. `runs/business-websites/2026-11-23-board/minutes.md`, position at the start of the meeting
9. `frontend/src/app/terms/Terms20261111.tsx:140`; `frontend/src/app/privacy/page.tsx:1164-1169`
10. `findings/competitive-analyst.md`, citing Education Week, May 2026. Competition has not confirmed it in the product.

Teammates' figures, which I did not recheck:
- **Cost:** hours, weeks and running cost are cost's estimates as the lead settled them at the end of round 2; `dev-architect.md` shows the same totals. Upkeep is from `cost-estimator.md`. The dates and percentages are my arithmetic.
- **Pricing:** the week-8 check and the 5 of 30 gate from `pricing-gtm.md`, as updated in round 2.
- **Lead:** the 20 of 28 month-one mark and the $29 to $99 price range, as ruled in round 2.
- **Moonshot and competition:** mariner market and apps from `moonshot.md` and `competitive-analyst.md`, as updated in round 2.
- **Contrarian:** the two-week test, and the Dec 11 start from `contrarian.md`; the five calls as reported by moonshot.
- **Legal and dev:** provider and company limits from `legal-regulatory.md`; release order and packs from `dev-architect.md`.

Tom's projects and decisions come from `context.md`.

### Confidence and gaps

- **High:** keep it separate from yacht-ai; no teaching or distribution edge for families; the recorder does not do hands-free.
- **Medium:** the priority order, since Tom has not ranked these himself. Parking the mariner drill, since no mariner has been asked.
- **Low:** the hours. Cost had no build record from Tom's other projects to check against.
- **Still open:** the mariner test price. No mariner has been asked what they would pay.
- I read the code but ran none of it, and did no web research.
- PVD Sites' numbers are from 2026-11-23 and were not rechecked. Whether its trial will be extended past January 1 is unknown.

### Questions for Tom

1. Is this a family tool for good, or do you want it to become a business? If it is a business, the lack of an edge matters a lot more.
2. Will you run the 14-morning test before any code is written?
3. Can the drill have 5 hours a week from January, and does that come from yacht-ai or PVD Sites?
4. Would you ship the drill alone first? The brief says v1 is everything.
5. Roughly how many of your marine contacts are studying for a licence or an upgrade? What did you use when you studied for yours?

### Changed after team review

- **Hours (cost):** replaced my guesses of 6-10 for the drill and 40-70 for v1 with cost's final figures, 14/40 and 50/161. Mine left out setup, the speech and homework checks, and the rewrite risk. I also replaced my upkeep guess of 3-5 hours a week with cost's 5-18 a month for all of v1.
- **Displacement (contrarian):** withdrew "pause nothing if the drill stays within 10 hours", because cost's low case is already 14. Added what 5 and 10 hours a week take from current work, and a phone test with logged hours first.
- **No-code test (pricing, contrarian):** dropped my seven mornings, because its middle result decided nothing. The three of us now use one 14-morning test with the same win rule, bands, baseline and "what would an app fix" condition.
- **Mariner drill (moonshot, pricing):** narrowed "a true edge" to a real edge for a cheap test, unproven for a business. Added the market range, the rivals and the steps before any build.
- **Reuse (legal, cost, dev):** cut the saving from 12-20 hours to 8-14. Argus's Gemini and free hosting choices don't suit this app, and Jev routing isn't needed in v1.
- **Company (legal):** added that it should not run under Brokkr.
- **Interests (competition):** added that Khan Academy reportedly dropped a similar feature.
