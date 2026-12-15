## Pricing and go-to-market strategist

### Bottom line
Keep v1 free, and before any code is written have Tom try 14 mornings of spoken drills with a feed blocker and a tool that already exists: 10 of 14, plus a clear reason the existing tool wasn't enough, earns the build. After that each release gets its own four-week clock, with 20 of 28 mornings as Tom's month-one pass and week 8 as the real verdict.

### Price and model for v1
**$0, by invitation, for family and a few friends.** No card, no trial.

- Nobody is asking to pay, and the budget is under $25/month in total (brief). Charging family would buy no useful evidence.
- Family will say nice things about a free app. So v1 is judged on logged behavior, not compliments.
- Keep it personal. Legal notes that taking money, or running it under Brokkr, weakens the case that a family app falls outside COPPA (`legal-regulatory.md`).

**Price anchor: Khanmigo's parent plan, $4/month or $44/year for up to 10 children** [1]. Competition's file uses the same anchor.

| Alternative | Price | Covers |
|---|---|---|
| **Khanmigo, parent plan (the anchor)** | **$4/month or $44/year** | up to 10 children [1] |
| Synthesis Tutor, family plan | $29/month or $119/year | up to 7 children, ages 5-11 [2] |
| Brilliant Premium | $20/month, or $16/month billed annually; family of 6 at $40 or $32/month | from `competitive-analyst.md`, source 5 |
| IXL, one subject | about $9.95/month or $79/year | one child; third-party figures [3] |
| Private math tutor | roughly $25-70/hour | third-party figures [4] |

Anything sold to parents later would have to beat $4 on something other than price. Interests alone may not do it: Education Week reports that Khan Academy dropped that feature from Khanmigo, partly because it saw no clear gain in learning or involvement [5].

### First ten customers and how to reach them
These are users, not buyers. Family members are listed by role only, under the run's privacy rule.

| # | Who | How Tom reaches them | When |
|---|---|---|---|
| 1 | Tom | Himself | No-code test now, then release 1 |
| 2 | Lauren | In person | Release 2 |
| 3-5 | Three more adults in the family | One personal invite each: "use it if you feel like it" | Release 2 |
| 6 | The niece | Through her parent, never directly | Release 3a, after its gate and her parent's written consent. She moves ahead of 2-5 if the paper test below works. |
| 7-10 | Four adult friends who already want to learn something | A text from Tom, one at a time | Only after the family test passes |

- **Help the niece now, without waiting for the build.** Her release is months away. First, her parent could try contrarian's 10-problem paper test of plain against interest-based problems. After that, they could try Khanmigo together for a month at $4, on the parent's own account (competition). Both should finish before her clock starts, or we can't tell which one helped.
- **No broadcast to the 20,000 marine contacts.** A wrong answer in front of that list would cost Brokkr and yacht-ai too.
- **The first hundred, if it ever goes there,** is adults in the marine trades, not children. Nobody has been asked yet.
- **Schools are a poor next step.** Published estimates of district buying cycles run about 6 to 18 months, mostly from vendor blogs [6].

### Market test for v1 (offer, sample, pass mark, weeks)

**The brief's tests and kill criteria, and where my marks differ**

| The brief says | My mark | Tighter or looser? |
|---|---|---|
| Tom replaced scrolling most days | 20 of 28 mornings, at least 4 in week 4, and better than his baseline week | **Tighter.** "Most days" is 15 of 28. At 15 to 19 he has met his own test, so he keeps the app, but it hasn't earned more building. |
| His niece's math improves | Signal at 4 weeks, verdict at 8, on paper without the app | **Tighter and later.** Four weeks can't show it. |
| Family keeps using it unprompted | 3 of 5 people, after two weeks of no reminders | **Tighter.** The brief gives no number. |
| All read after month one | Each release has its own month | **Later** for the niece and family, because their releases ship later |
| Kill: wrong answers | One confirmed wrong answer or method pulls that topic the same day. Two separate causes within 28 days stops the project. | **Looser than a literal reading,** which would stop at the first. Tom should rule on this. |
| Kill: Tom losing interest | Under 15 of 28 mornings | **Same idea, with a number:** he didn't manage "most days" |

**What counts as a win morning** (the same rule in every test of Tom)
- At least 10 minutes of drill, and no more than 5 minutes of scroll apps, inside a window Tom fixes first, such as the hour after waking.
- The drill minutes come from the app's log. The scrolling comes from iPhone Screen Time, because the app can't see it, and self-reported use rarely matches logged use [7].
- Apple's guide says Screen Time shows app use by time of day, for today or the past week [8]. It is an iOS 13 guide, so check Tom's phone. If it holds, **a screenshot today gives a baseline week for free**, then one every Sunday.
- If the drill runs in a Safari tab, Screen Time may file it under Safari (customer experience's inference). Track Safari separately, so drill time isn't counted as scrolling.
- Missed mornings count as misses, including any lost to a bug or a spending cap.

**Step 1: the no-code test, 14 mornings**

This merges the tests from contrarian, fit and me. It takes no build hours, so it doesn't touch PVD Sites. Tom picks the dates before starting. Dec 14-27 is the example, Dec 11 is the earliest start (it would end before Christmas Day), and Jan 4-17 suits him better if the holidays will break his mornings.

1. Put a blocker on the feed Tom opens most.
2. Put one existing voice tool a tap away: Claude with a saved drill prompt, or a voice math app. Use the same one throughout.
3. Count win mornings. Tom times the drill himself, since there is no app log yet.

| Result | What to do |
|---|---|
| 10 or more of 14, **and** Tom can name what the existing tool couldn't do | Build release 1, once the PVD Sites review on Jan 1 is done |
| 10 or more, but the existing tool was fine | Keep using it and save the build hours |
| 5 to 9 | Fix what got in the way and run one more week, once only. 5 of 7 passes, if the app would remove that obstacle. |
| 4 or fewer | Don't build |

This is the same 5-in-7 rate as month one.

**Step 2: the gates, before each release is used for real**
- **Release 1, the drill (dev's gate):** 100 of Tom's spoken answers, at least 98% heard right, none marked wrong without reading back what was heard. Automated tests cover every problem template.
- **Release 3a, the niece's practice problems:** the same template tests, an adult's review of the problems and hints, and her parent's written consent.
- **Release 3b, homework photos (one gate, the same in dev's file and mine):** 300 problems with known answers, 100 photographed and 200 typed, a third with planted wrong answers or methods. **Zero wrong verdicts shown.** "Can't check" is allowed, but above about 20% the niece will probably give up (dev's guess). Adults write out the photographed sheets, not the niece.
- A clean result still allows a true error rate of up to about 3% on photos and 1% overall. So the "that's wrong" button stays on afterwards.

**Step 3: three clocks, one per release**

| Clock | Starts | First read | Verdict | At 5 hours a week |
|---|---|---|---|---|
| **A. Tom** (release 1, math drill) | First Monday after the release 1 gate passes on his phone | Day 28 | Day 56 | Starts Jan 25 to Mar 1; verdict Mar 22 to Apr 26 |
| **B. Other adults** (release 2) | Each person's own first day. Release 2 goes live only after Tom passes day 28. | Day 28 each | Day 28 each | If built second: starts Mar 8 to Apr 26 |
| **C. The niece** (release 3a, practice; photos no earlier than day 28) | Her first session after the 3a gate, with paper checks the week before | Day 28, a signal only | Day 56 | If built second: starts Mar 8 to May 17; verdict May 3 to Jul 12 |

The dates are my arithmetic from a Jan 4 start and fit's suggested 5 hours a week, which Tom hasn't confirmed. At that pace the phone test and drill take 3 to 8 weeks and all of v1 takes 10 to 32. Releases after the first wait for Tom's day 28.

**When the niece gets her verdict, by build order**

| Order | Her clock starts | Verdict |
|---|---|---|
| Practice (3a) straight after the drill | Mar 8 to May 17 | May 3 to Jul 12 |
| Adults' release, then practice (3a) | Mar 22 to Jun 14 | May 17 to Aug 9 |
| Adults' release, then all of release 3 before she starts | Apr 19 to Sep 20 | Jun 14 to Nov 15 |

These use 10 to 34 of Tom's hours for 3a and 19 to 67 for homework photos (3b). Starts are rounded up to the next Monday. All of these dates assume her paper checks overlap the last week of building.

**Who comes second?** I agree with contrarian, customer experience and dev: build the niece's practice (3a) second if the paper test favors the interest problems and her parent says yes. Otherwise the adults' release comes second. Going second saves her about two to four weeks, and practice works in summer when there is no homework. Homework photos stay later either way. The order is Tom's call.

**Clock A: Tom's mornings (the one that decides)**

Keep the same blocker on as in the no-code test, and add no automatic redirect to the drill before day 56. Otherwise we can't tell the app's effect from the setup's.

| Win mornings in 28 days | Reading |
|---|---|
| 20 or more, with at least 4 in week 4, and a better rate than low-scroll mornings in the baseline week | Pass. Start the next release. |
| 15 to 19, or 20 or more without the other two conditions | Keep using it and fix one thing. Build nothing more until day 56. |
| Under 15 | Stop. He didn't replace scrolling on most days. |

Day 56 applies the same 20-of-28 rule to weeks 5 to 8. The second look matters because in a 14-week study of 756 students, the effect of game-style features began to fall after four weeks [9].

**Clock B: family, unprompted**
- In each person's weeks 3 and 4, there are no reminders or automatic redirects, and Tom doesn't mention the app. The app can't know if he does, so he notes any slip. A session within 24 hours of a nudge counts as prompted.
- **Pass:** at least 3 of the 5 people other than Tom start it themselves on two or more days in each quiet week. The niece is one of the five, so the final count waits for her clock.
- Report "3 of 5", not a percentage.

**Clock C: the niece**
- Four weeks is too short for a verdict. Published growth in math computation is about 0.3 to 1.2 correct digits a week on a two-minute check, depending on grade [10]. Vanderbilt's IRIS Center wants at least five weeks of scores before calculating a trend [11]. In the Khanmigo trial, gains over a whole school year were under a tenth of a standard deviation (`contrarian.md`, source 1).
- In-app scores flatter. In one experiment a guarded AI tutor raised practice scores 127%, but those students did about the same as the control group on the exam without it [12].
- **The method:** her parent picks two skills she finds hard, A and B. Both should be older gaps that class isn't teaching now, or a rise could be school. For the first four weeks the app covers only A. Each skill gets a 10-problem paper check with no app and no help: three before the start (take the middle score), then one a week.
- **This needs practice before photos.** The customer experience lead pointed out that assigned homework won't stay on one skill. So her first four weeks use interest-based practice problems from checked templates (dev's release 3a), and homework photos (3b) switch on after that, logged by skill. The brief puts photos in v1, so the order is Tom's call.
- **Promising at day 28:** A is up by 3 or more out of 10, and by at least 2 more than B. If both rise together, it was probably school. Then the app adds B, and day 56 shows whether B rises too.
- Say "promising", "flat" or "worse" at day 28, never "improved". If she doesn't want to do it, stop. Her scores stay on paper with her parent.

**What the app must log:** session start, active minutes, the skill practiced, mornings lost to a bug or cap, and misheard answers counted apart from wrong teaching.

**What won't count:** sign-ups, total minutes, streaks, badges, in-app accuracy or compliments. The 20-hours-per-interest goal can't be read in month one either: at 10-15 minutes a day it takes 80 to 120 days.

### Pricing by version
| Version | Price | What has to be true first |
|---|---|---|
| Releases 1 to 3, family | $0 | The gates above |
| Adult friends | $0, with a spending cap or their own API key | Family test passed |
| Mariner exam drill, adults only, a separate product, and only an option | Open guess, $29 to $99 one-time | Tom passes day 56, PVD Sites and yacht-ai are settled, five calls show candidates aren't happy with what they use (contrarian), and then 5 of 30 contacted mariners pay up front |
| Family plan for other people's children | **Not priced; don't offer it** | Current costs leave a small margin at best and a loss at worst (see below), and legal says stop and see a lawyer first |
| Schools or tutoring | Not priced | An inbound request, and a lawyer |

The mariner price is open because nobody has been asked. From moonshot's listings, $29 is near Sea Trials' $29.99 entry month, and Sea Trials already has voice and an AI tutor. $99 sits between CaptainsGround's $79 and $149 passes, but well above License to Sail at $39.99 a year. The five calls should set the number. Refund anyone who pays if the drill isn't delivered. The question bank comes after the payments, because every answer needs checking and nobody has costed that.

### Unit economics
Hours and monthly totals are the lead's final figures. Per-user costs are the cost estimator's, on the same basis. The arithmetic on top is mine.

- **Tom alone on release 1:** $5 to $7 a month.
- **Two adults and the niece, all of v1:** $10 to $32 a month uncapped, capped at $25.
- **Each user per month, before the fixed $5:** an adult costs $0.41 to $5.53, a child using homework photos $3.60 to $15.12. The niece's practice release adds no model cost (dev).
- **My six-person test,** five adults and the niece, costs about $11 to $48 a month uncapped, so it needs caps. With $5 fixed and $10 for the niece, $10 is left, or $2 for each of five adults. That covers light use only.
- **Homework help costs about the same as Khanmigo at best,** and Khanmigo's $4 covers 10 children. On cost alone, building doesn't beat buying for the niece.
- **I withdrew the $99/year family plan.** It brings in about $8 a month. One adult and one child cost about $4 to $21, so it leaves about $4 at best and loses about $13 at worst, before hosting and Tom's time.
- **Mariner test:** 5 sales bring in $145 to $495. It tests demand and won't pay for the build.
- **The scarce cost is Tom's time:** 14 to 40 hours for the phone test and drill, and 50 to 161 for all of v1. With no revenue there is no payback to calculate. The return is better mornings and help for the niece.

### Evidence
Pages marked (search) were read only as search-result extracts.

1. Khanmigo parent plan: https://www.khanmigo.ai/parents
2. Synthesis Tutor: https://www.synthesis.com/tutor. Individual plans are $119/year (Basic) and $239/year (Pro).
3. IXL (search): https://brighterly.com/blog/ixl-cost and https://www.thepricer.org/how-much-does-ixl-cost/
4. Tutor rates (search): https://preply.com/en/blog/math-tutor-cost/ and https://www.cuemath.com/blog/online-private-math-tutors/
5. Khan Academy dropping the interests feature: https://www.edweek.org/technology/personalized-learning-in-math-has-proved-elusive-and-overhyped-can-ai-offer-a-breakthrough/2026/05
6. School buying cycles (search): https://everything-pr.com/district-procurement-decoded and https://www.saashero.net/strategy/edtech-marketing-school-cycles-2026/
7. Parry et al. 2021, logged versus self-reported use (search): https://www.nature.com/articles/s41562-021-01117-5.pdf
8. Apple Screen Time summary, iOS 13 guide: https://support.apple.com/en-asia/guide/iphone/view-your-screen-time-summary-iph24dcd4fb8/13.0
9. Rodrigues et al. 2022, novelty effect (search): https://link.springer.com/article/10.1186/s41239-021-00314-6
10. Growth rates by grade, a slide crediting Fuchs et al. 1993: https://www.slideshare.net/slideshow/the-abcs-of-cbm-for-maths-spelling-and-writing/13229630
11. IRIS Center, five-week minimum: https://iris.peabody.vanderbilt.edu/module/rti-math/cresource/q1/p06/
12. Bastani et al., AI tutors and unassisted exams: https://knowledge.wharton.upenn.edu/article/without-guardrails-generative-ai-can-harm-education

In favor of interests: a 2024 meta-analysis reports medium effects on retention (g = 0.48) and transfer (g = 0.36), though transfer rests on six effect sizes and retention effects were larger in the weaker study designs (search): https://ouci.dntb.gov.ua/works/4OoNwAN4. It sits against Khan Academy's experience, so the question is open.

Teammates' files are named where used. Mariner app prices are in `moonshot.md`. Tom's projects and hours come from `context.md`.

### Confidence and gaps
- **High:** v1 should be free; $4 is the price to beat; the niece can only be judged on work done without the app.
- **Medium:** week 8 as the verdict. The novelty study was on college students, not families.
- **Low:** the mariner price range and every date. No one has been asked to pay, and Tom's weekly hours are unknown.
- The pass marks are our judgment, not published standards. Their value is being fixed before the data arrives.
- **Where the team stands:** the lead ruled on the no-code test, 20 of 28 and the mariner price range, and contrarian, fit, moonshot and customer experience use the same marks. Competition proposed the same $4 anchor. Dev's file has the same gates and puts practice before photos.
- The no-code test can't separate the blocker's effect from the drill's. That is why the same blocker stays on in month one.
- With one niece and a handful of relatives, nothing here is statistical proof. It can show the app failing or earn it more time.
- Assumed: six people in total (cost and dev plan for three), Tom on an iPhone, and the niece in elementary or middle school.

### Questions for Tom
1. Will you run the 14-morning test before any code is written, and which start date: Dec 11, Dec 14 or Jan 4? Please screenshot this week's Screen Time first.
2. What is your morning window, and which apps count as scrolling?
3. Is 20 of 28 mornings a fair pass, with under 15 as a stop?
4. Should one wrong answer end the project, or pull that topic until it is fixed? I assumed the second.
5. If the paper test works, can the niece's practice problems be built second, ahead of the other adults, with homework photos later?
6. Would her parent run the paper test, then try Khanmigo with her, and later give a short weekly paper check?

### Changed after team review
- **No-code test:** was five mornings as a warning sign. Now 14 mornings with a feed blocker, a 10 of 14 mark and a build decision attached (contrarian, fit, competition).
- **Month-one mark:** was 16 of 28 with a stop under 10. Now 20 of 28 with a stop under 15, plus contrarian's condition that it beats the baseline week. The old stop line let Tom fail his own "most days" and carry on. I went back and forth on this during the round, and the lead ruled for 20.
- **Clocks:** was one calendar for everyone. Now one per release, because dev ships the drill, the adults' release and homework at different times.
- **Gates:** my separate 100-photo check is now part of dev's 300 homework problems, and dev's drill gate replaces my 300 drill items.
- **Wrong answers:** one confirmed error now pulls the topic, for anyone using it. It used to pause only the niece. Two separate causes still stops the project.
- **The niece's test:** practice problems come before homework photos, because the two-skill comparison can't work on assigned homework, and both skills are older gaps that class isn't teaching (customer experience).
- **Build order:** was the adults, then the niece. Now her practice comes second if the paper test works and her parent agrees (contrarian, customer experience, dev).
- **Help for the niece now:** added the Khanmigo month (competition) and the paper test (contrarian).
- **Baseline:** was a separate week. Now a Screen Time screenshot of the week already past.
- **Brief's tests:** added a table showing where my marks are tighter, later or looser.
- **Price anchor:** Khanmigo at $4. I replaced my third-party Brilliant figure with competition's, read from Brilliant's own page.
- **Family plan at $99/year:** withdrawn, after the cost estimator's per-user costs and legal's advice on public children's products.
- **Mariner drill:** was $99 against a $695 course. Now an open guess of $29 to $99 against rival apps (moonshot, lead's ruling), held until PVD Sites and yacht-ai are settled, and starting with contrarian's five calls. The gate is still 5 of 30.
