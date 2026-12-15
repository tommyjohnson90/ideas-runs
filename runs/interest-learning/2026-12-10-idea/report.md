## Synthesizer

*Nothing has been built or tested. Hours, build days and dates are estimates. "Tom's hours" are the hours he spends himself. "Build days" are how long the agents take. They overlap, so never add them.*

### Bottom line
Don't build yet: spend 14 mornings doing spoken drills with a tool you already have and a blocker on your feed. If you win 10 of 14 and can name what that tool couldn't do, build only the voice math drill in January, and get the niece help now without waiting for an app.

### Verdict (Go / Go with conditions / Not yet / No-go, and the deciding reason)
**Not yet.**

**The deciding reason:** you already have Claude on hand and you still scroll. So nothing yet shows that a missing app is the problem. Two weeks and no build hours can settle that.

**Trigger to revisit:** both of these are true.
1. You win at least 10 of 14 mornings, and you can name something the existing tool couldn't do.
2. The PVD Sites review on January 1 is done.

When both are true, this becomes a Go for the voice math drill only. It is not a Go for "v1 = everything".

**The no-code test** (proposed by the team, not decided by you)
- **Baseline:** screenshot the last 7 days of Screen Time before the blocker goes on.
- **Setup:** block your most-used feed. Keep one voice tool a tap away, and use the same one throughout.
- **A win morning:** at least 10 minutes of drill and no more than 5 minutes of scrolling, in a time window you fix first. Missed mornings count as misses.

| Wins out of 14 | What to do |
|---|---|
| 10 or more, and you can name what the tool couldn't do | Build the drill after the January 1 review |
| 10 or more, and the tool was fine | Keep using it and build nothing |
| 5 to 9 | Fix what got in the way and run one more week, once. 5 of 7 passes, if an app would remove that obstacle |
| 4 or fewer | Don't build |

### Cost to implement (low / high table)

| | Low | High |
|---|---|---|
| **Recommended v1: phone test and voice math drill** | | |
| Tom's hours | 14 | 40 |
| Build days (agents) | 2.5 | 4 |
| Cash to build | $0 | $0 |
| Monthly running cost, Tom only | $5 | $7 |
| Weeks to build at 5 hours a week | 3 | 8 |
| Tom's upkeep hours a month | 1 | 4 |
| **What you asked for: everything in v1** | | |
| Tom's hours | 50 | 161 |
| Build days (agents) | 16.5 | 25 |
| Cash to build | $28 | $685 |
| Monthly running cost, two adults and one child | $10 | $32 uncapped, $25 with caps |
| Weeks to build at 5 hours a week | 10 | 32 |
| Tom's upkeep hours a month | 5 | 18 |

- **Rewrites:** the high hours include one rewrite. The build days don't. Dev guesses a rewrite could double the release it hits.
- **Where the cost sits:** the niece's two releases take 29 of the 50 low hours, 101 of the 161 high hours, and nearly all the cash.
- **The $25 limit needs enforced caps:** $5 hosting, $5 for each adult and $10 for the niece.
- **Shakiest number:** the cost of one homework problem. The plan uses $0.15, but cost's own heavier count is $0.32. At $0.32, all of v1 costs about $48 a month uncapped.
- **Which estimate I used:** the set that cost and dev both hold now. During the review they moved between two sets. The other had 51 to 174 of Tom's hours, 16.5 to 43 build days including a rewrite, and $13 to $23 a month at light use. No independent evidence favors either. The totals are close enough that the verdict is the same.

### MVP v1 (scope, market question, pass mark, kill criteria, weeks)

**Market question:** does a hands-free drill replace Tom's morning scrolling on most days?

**Scope**
1. **A phone test first.** Agents build one page in about half a day. You spend about an hour trying it on your phone and earbuds. It matters because iPhone web apps opened from the home screen ask for the microphone at every launch, per an open bug report.
2. **The voice math drill.** You tap once, hear or see a problem, and say the answer. Code creates each problem and works out the answer, so no AI model decides what is right.
3. **Misheard answers get read back,** not marked wrong.
4. **A simple count:** "drill mornings this week", plus a log and a spending cap.

**Before daily use:** 100 of your spoken answers, with at least 98 heard right and none marked wrong without a read-back.

**Pass mark** (the team's proposal): 20 of 28 win mornings, with at least 4 in week 4. Your share of win mornings must also beat your share of low-scroll mornings in the baseline week. Keep the same blocker on throughout. Days 29 to 56 repeat the 20 of 28 mark as the real verdict.

| Win mornings in 28 | What to do |
|---|---|
| 20 or more, with both other conditions met | Pass. Start v2 |
| 15 to 19, or 20 or more without the other conditions | Keep using it, fix one thing, build nothing new until day 56 |
| Under 15 | Stop |

**Kill criteria**
- You win under 15 of 28 mornings.
- Two wrong answers or methods with separate causes are confirmed within 28 days. One confirmed error pulls that topic the same day.
- The phone test fails both in the browser and from the home screen. Then stop and choose between one tap per answer and a native app.
- You have spent 25 hours and the drill still isn't usable. Then stop and rethink.

**Weeks to a result**

| Result | When | Dates, if the build starts Jan 4 at 5 hours a week |
|---|---|---|
| No-code answer | 2 weeks | Dec 27, if you start Dec 14 |
| Drill ready | 3 to 8 weeks of building | Jan 25 to Mar 1 |
| First read, day 28 | 7 to 12 weeks from build start | Feb 22 to Mar 29 |
| Verdict, day 56 | 11 to 16 weeks from build start | Mar 22 to Apr 26 |

If you run the no-code test January 4 to 17 instead, the build dates move about two weeks later.

**Where this differs from what you asked for**

Each row is your choice. Nothing here has been decided for you.

| You asked for | The team proposes | Why |
|---|---|---|
| v1 = everything | v1 = your voice math drill only | Your first test is your mornings. The rest doesn't help answer it |
| Coding quizzes in v1 | A later version, with approved questions and you marking yourself | Spoken explanations have no single right answer |
| Teach any topic | Teach only what it can check | This is how it avoids teaching a wrong method |
| Homework photos in v1 | Checked practice problems first, photos last | Photos carry the most cost, privacy work and error risk |
| Learning style | One question: show me, tell me, or let me try | Research on matching lessons to a style is weak |
| Streaks compared with others | Opt-in for adults, off for the niece | In a small group, a struggling child may always be last |
| 20 hours per interest | One line of text, hidden for the niece | At 10 to 15 minutes a day it takes 80 to 120 days |
| Topic achievements | One line when a mark is met | Cheap to keep, but not a measure of success |
| Tutoring without giving answers | Keep that for her own problem, but show a worked *similar* problem when she is stuck | In a school trial, many students stopped using a tutor that only asked questions |
| Test: replaced scrolling most days | 20 of 28. "Most days" would be 15 | It takes more to earn more building than to keep the app |
| Test: niece's math improves in a month | A signal at 4 weeks and a verdict at 8, on paper without the app | Four weeks is too short to show it |
| Test: family uses it unprompted | 3 of 5 people, in two weeks with no reminders | You gave no number |
| Kill: wrong answers | One error pulls the topic. Two separate causes in 28 days stop the project | Read literally, yours ends the project at the first error |
| Kill: Tom loses interest | Under 15 of 28 mornings | Same idea, with a number |

### Version map (v2 onward, each with the market result that unlocks it)

"My proposal" marks a gate I set because the team gave a date or nothing at all.

| Version | What it adds | Market result that unlocks it | Tom's hours (low / high) | Build days (low / high) |
|---|---|---|---|---|
| **v2. Practice for the niece** | Problems built around her interest, from checked templates. No AI model, photo or voice | You pass day 28, the paper test favors the interest problems, and her parent signs the consent | 10 / 34 | 3 / 4 |
| **v3. Coding quizzes and other adults** | About 100 approved questions, adult profiles, and the light versions of streaks, achievements and the 20-hour goal | You pass day 28 if this is built second. If it is built third, you pass day 56 (my proposal) | 7 / 20 | 4 / 6 |
| **v4. Homework photos** | Photo reading, live tutoring, checks and child safeguards | At her day 28 the paper checks read "promising", and she has started it herself on two or more days in each of weeks 3 and 4 (my proposal). If it reads flat, wait for day 56 | 19 / 67 | 7 / 11 |
| **v5. Adult friends** | Up to four people, each with a cap or their own key | 3 of 5 people other than you start it unprompted on two or more days in each quiet week | Not estimated | Not estimated |
| **v6. Free-form topics** | "Teach me X", beyond the approved banks | Two adults use up the approved questions and ask for more (my proposal) | Not estimated | Not estimated |
| **Native app** | iPhone and Android versions | You pass day 56, and your log shows the microphone or browser as the main cause of lost mornings (my proposal) | 15 / 60 | Not estimated |
| **Mariner exam drill** | A separate, adults-only product | See Moonshot path | Not fully estimated | Not fully estimated |
| **Public, school or tutoring version** | Other people's children | Five families outside your circle ask to pay, or a school asks you first. A lawyer's review comes before either | 40 / 150 | Not estimated |

- **If the paper test says no,** or her parent does, v3 goes second and the interest layer is dropped.
- **v4 has three more gates:**
  - a new signature from her parent
  - a 50-problem trial of the checker before building, with no confident wrong answer and no more than 10 "can't check"
  - a 300-problem test before she uses it, with no wrong verdict shown
- **Public version cost:** $1,500 to $8,000 upfront and $75 to $300 a month, plus about $4 to $15 per child. The upfront and fixed monthly figures are guesses.

### Market and competition

- **As a business for families, this market is crowded.**
  - **Khanmigo** is the price to beat: $4 a month or $44 a year for up to 10 children. It tutors without giving the answer.
  - **Brilliant** has changed since you described it. Its tutor, Koji, now adjusts to level and gaps, speaks, and takes homework uploads. Its help page doesn't mention interests.
  - **ChatGPT and Gemini** have free study modes.
- **Voice math drills exist too,** from free to $10. That is another reason to test before building.
- **The opening is narrow.** The team found nobody combining a hands-free adult drill with a family profile that also serves a child. That rests on about 20 searches, and it is a gap in convenience, not a proven market.
- **Teaching through interests is an open question.**
  - *Against:* Education Week reported in May 2026 that Khan Academy dropped a similar feature, partly because it saw no clear benefit. Nobody here found Khan Academy confirming it.
  - *For:* in a study of 145 ninth graders, interest-based algebra problems helped most for students who struggled most.
  - *The likely difference:* the interest has to supply the numbers, such as how far the cat roams. Swapping "apples" for "cats" probably won't help.
- **Price:** free for family and friends. The team withdrew a $99-a-year family plan because it could lose money.

### Customer experience

**Tom's hardest moment is the second morning,** when his thumb heads for the feed. A good tool alone hasn't beaten that so far. The drill also has to avoid long pauses, false "wrong" marks and repeated microphone prompts.

**The niece's hardest moment is being stuck and getting another question.** In a two-year trial in 18 Tennessee middle schools, 96% of students tried Khanmigo. They messaged it in only 17% of the sessions where they made a mistake. So she gets one question, then a hint, then a worked similar problem.

**Help for her now, with no app from you**
1. **Paper test.** Her parent asks about her interest. An adult writes and checks 10 problems in five pairs, one plain and one built on the interest. Her parent notes which she finishes and which she picks, and tells you only the result.
2. **Then an existing tutor.** Her parent can try Khanmigo with her for a month at $4, on the parent's own account. This comes after the paper test, so you can tell which one helped. She may quit it, as many students in the trial did.

Both should finish before she starts your app.

**The moment worth telling a friend about:** "It did her math with her cat." Treat it as a reason she might start, not proof she will learn more. If the paper test falls flat, drop it.

### Risks (legal, contrarian, build)

**Legal** (not legal advice)
- **Your own drill can start without the child rules.** It involves no child data.
- **The niece needs her parent's written consent.** You and Lauren can't give it unless one of you is her legal guardian.
- **The family version probably falls outside COPPA,** the US privacy law for children under 13, because it isn't commercial. That is legal's reading, not a ruling. Taking money or running it under Brokkr weakens it.
- **AI company rules still apply to a family app:**
  - Google's terms rule out Gemini.
  - Claude is allowed with safeguards. For her, it should be called directly from Anthropic, not through OpenRouter.
  - Nothing of hers goes to Jev.
  - She types and taps. There is no child voice.
- **Photos aren't kept by the app,** but Anthropic may hold them for up to 30 days, and flagged content for up to 2 years. The consent form should say so.
- **A public children's version needs a lawyer first.**

**Contrarian**
- **The main risk is that people don't use it.** More features don't fix that.
- **The no-code test can't separate the blocker from the drill.** That is why the blocker stays on in month one.
- **Building it could become its own distraction.**

**Build**
- **Microphone, earbuds and speed are untested** on your phone.
- **Homework can't be promised error-free.** Code can check the math, but the AI can still misread the photo or the word problem. The honest promise is "we only mark what we have checked".
- **Too many "I can't check this" replies could make it useless.** Nobody has measured how often that would happen.
- **Jev should not check math.** Its own documentation lists math as a weak spot. With so few users, v1 doesn't need Jev routing either.

### Fit with Tom's work

- **Your edge is building and testing AI apps, and being the first user.** No teaching background is on record, and no way to reach families or schools. This fits as a family tool, not as a business.
- **It competes for hours.** Before January 1, the drill alone would take 22% to 63% of the roughly 63 hours PVD Sites has left. Wait for the review.
- **After January 1,** the suggested limit is 5 hours a week. Those hours come from PVD Sites, the yacht-ai restart or Brokkr. You choose which.
- **Suggested order:** PVD Sites until the review, then yacht-ai, Brokkr's new direction, lauren-ai support, then this drill. Put Argus and grocery-mapping on hold while you build it. This is fit's order, and no ranking from you is on record.
- **Reuse saves about 8 to 14 hours across all of v1,** already counted in the low estimate. The yacht-ai voice recorder is hold-to-talk, so hands-free is new work.
- **Keep it separate** from yacht-ai, whose terms are for adults only, and from any company.

### Moonshot path

**A tutor for every child** is a huge market with strong, cheap rivals. You have no recorded edge there. Stay out unless the public-version gate above is met.

**A hands-free licence drill for mariners** fits you better. Your licence and contacts could get you a first hearing.
- **The market looks small:** roughly $0.2 million to $3.75 million a year for all sellers combined. Both ends lean on guesses.
- **It is already served.** Sea Trials gives away its question bank and sells an AI tutor with voice. License to Sail costs $39.99 a year.
- **The gap is thin.** No listing the team read claims spoken answers with no touching, but Sea Trials looks one feature away.
- **Code can't work out a navigation rule.** Every question needs checking against its source. Dev's rough guess for 100 questions is 5 to 12 of your hours, without the separate app.

Give it no hours now. The steps, in order:
1. You pass day 56, and PVD Sites and yacht-ai are settled. yacht-ai gets the first ask of your contacts.
2. Call five people studying for a licence now. If most are happy with what they use, drop it.
3. Ask 30 mariners to pay upfront. Build only if 5 do, and refund them if you don't deliver. The price is an open guess between $29 and $99.

### Where the team disagreed

**Still open**

| Question | Who says what | My call |
|---|---|---|
| **What gets built second?** | Contrarian, customer experience, dev and pricing: the niece's practice, if the paper test works and her parent agrees. Moonshot lists Lauren before the niece. Fit ranks all her work near the bottom, without rating practice separately | The niece's practice, on those conditions. Her need is real, and it is the cheaper half of her release |
| **Should the drill come first at all?** | Contrarian argued the other side: the niece has the real need, the drill is the least original part, and "last" can become "never". Contrarian still kept the drill first in code | Drill first in code. Her help starts now, on paper |
| **Cost of one homework problem** | Dev: $0.15. Cost's heavier count: $0.32 | $0.15 for planning, with $0.32 as the warning. Log the first 20 real problems and reset the cap |
| **Shared streaks and the 20-hour goal** | Customer experience: keep light versions. Contrarian: show private "days this month" and leave the 20-hour goal out of the month-one test | Private count in v1. Light versions in v3, since they take only 2 to 5 hours in all |
| **How strong is the case for interests?** | Competition and contrarian weigh Khan Academy's reported retreat against the studies. Customer experience still sees it as the moment that gets her started, with less confidence than before | Open. The paper test comes before any code |

**Where teammates changed their minds**
- **Month-one mark:** pricing started at 16 of 28 with a stop under 10. Contrarian first thought 16 was about right. Pricing and moonshot argued for 16 during part of the review. The lead set 20 with a stop under 15, and their files now use it. I agree, but it is stricter than your "most days".
- **Khan Academy's interests feature:** contrarian first called it live, then found the report that it was dropped.
- **The four lighter must-haves:** customer experience first wanted to cut them, then backed light versions because cutting saves little.
- **Mariner drill:** moonshot's single figure of about $4 million became a range. Fit no longer calls your position "a true edge", only a real edge for a cheap test.
- **Claude for the niece:** legal first approved OpenRouter, then moved to calling Anthropic directly.
- **Homework accuracy:** contrarian called a zero-error promise fatal. Dev changed the promise to marking only what is checked, and contrarian accepted that.

**Set by the lead, not by you:** the 10 of 14 no-code mark, the 20 of 28 month-one mark with a stop under 15, and the $29 to $99 mariner price range.

### Evidence

**Stronger: pages the team opened**
- Prices for Khanmigo, Brilliant, Synthesis, Claude and Cloudflare, and the mariner app listings.
- Google's rule against under-18 use, Anthropic's rules for minors, and OpenRouter's 18+ wording. These were read through a tool that returns extracts, so check the exact wording before relying on it.
- The Khanmigo trial, through its abstract and two news reports. Nobody read the full paper.
- The iPhone microphone bug reports.
- Jev's current documentation.

**I checked these myself** in the yacht-ai copy: the voice recorder is hold-to-talk, Jev's earlier test caught every planted error with 1.3% false alarms on 150 items, and the privacy page says yacht-ai isn't meant for children. That Jev test used boat manuals, not lessons.

**Weaker: rests on search summaries, or pages nobody could open**
- **Khan Academy's terms, privacy policy and help pages** would not load. How it handles under-13 and school accounts comes from search summaries.
- **Khan Academy dropping interests** rests on one news report.
- **App drop-off rates, school buying cycles and tutor prices** come from search summaries.
- **The mariner count** rests on a forum copy of a Coast Guard reply. The Coast Guard's own site refused the page.
- **The "Mnemo" trademark filing** comes from a third-party tracker. Avoid that name for anything public, because several learning apps already use it.
- **Some interest and learning-style studies** were read only as abstracts, in part, or in news coverage.

**Where the detail is:** every source link is in `/home/tommybrokkr/Dev/ideas/runs/interest-learning/2026-12-10-idea/findings/`, one file per teammate.

### Confidence and gaps

| Claim | Confidence |
|---|---|
| Test before building, and "v1 = everything" is too big for its own test | High |
| Code can own the right answers in the math drill | High |
| The family tutoring market is crowded, with no recorded edge for you | High |
| The family version falls outside COPPA | Medium |
| Monthly cost of the drill | Medium |
| Homework checking for plain arithmetic and early algebra | Medium |
| Interests will help the niece learn or come back | Low |
| Tom's hours, build days and every date | Low. No past build record backs them |
| Cost of homework help | Low. Usage amounts are guesses |
| Mariner market size and price | Low. No mariner has been asked |

**Gaps that matter most**
- The niece's age, grade and state. The plan assumes she could be under 13.
- Which phones and earbuds the family uses. The team assumed iPhones.
- How many hours a week you will give this.
- Whether Anthropic's commercial terms fit a private family app. Ask its support team before v4.
- PVD Sites' status, which was last checked November 23.
- The pass marks are the team's judgment, not published standards. With so few people, they can show failure or earn more time, but they can't prove the method works.

### Questions for Tom

**Now**
1. Will you run the 14-morning test before any code is written? Start December 11, December 14 or January 4?
2. Which apps count as scrolling, what is your morning window, and where are you when you do it?
3. Would the niece's parent run the 10-problem paper test, then try Khanmigo with her?
4. Is this a family tool for good, or do you want a business from it?

**Before the build**

5. Do you accept the voice math drill alone as v1, instead of everything?
6. Is 20 of 28 mornings a fair pass, with under 15 as a stop?
7. Should one wrong answer end the project, or pull that topic until it is fixed?
8. Can this have 5 hours a week from January, and which project gives them up?
9. Which phone, iOS version and earbuds do you use? Do you already pay for Cloudflare?
10. Is $25 a month a hard stop or a target?

**Before v2 and later**

11. If the paper test works, can the niece's practice come before coding quizzes, with homework photos last?
12. How old is she, what grade and state is she in, and who is her legal guardian?
13. Do you accept "only teaches what it can check" for now, instead of any topic?
14. Do you want the light or full version of learning style, shared streaks, the 20-hour goal and achievements?

### Changed after team review

- **v1 got smaller.** It went from everything at once to the phone test and voice math drill.
- **The no-code test became one test.** Three teammates had different versions. They now share 14 mornings, a baseline and a result that can say "build nothing".
- **The niece no longer waits for an app.** Paper problems and an existing tutor come first.
- **Her release split in two.** Practice from checked templates comes first and homework photos later.
- **Cost changed.** All of v1 went from 48 to 166 of Tom's hours to 50 to 161. The monthly high fell from $111 to $32, partly because it now counts three users, not five.
- **Hosting and AI choices changed.** Cloudflare replaced Supabase, and Claude replaced Gemini.
- **Each release got its own clock.** Nothing after the drill can be judged in the first month.
- **The mariner idea shrank** to one cheap test later, behind yacht-ai.
- **Added in this report:** the gates marked "my proposal" in the version map. No teammate has reviewed those.
