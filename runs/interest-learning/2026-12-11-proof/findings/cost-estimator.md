## Cost estimator

Final, after round 2. Prices read 2026-12-15 unless marked "unchanged from 12-10". "Guess" marks a number with no source. Figures written "a / b" are low / high. **A** = proving skills is the main product. **B** = proving skills is a later version on top of the learning app.

**Agreed by:**
- **fit:** the hours table;
- **dev:** stages, build days, session cost, hosting;
- **pricing:** unit costs and margins;
- **legal:** review share, ID-vendor limits, LLC.

### Bottom line

A's v1 costs 50 to 145 of Tom's hours, $10 to $2,900 in cash and $13 to $60 a month at 20 records. Every record must then be reviewed by a qualified person, which costs Tom 6 to 12 hours a month and grows with each user. Reaching paid employer pilots takes about 99 to 283 hours and $1,660 to $13,050 before any bias audit. B's private proof adds 24 to 59 hours, $4 to $58 and $1 to $12 a month to the drill, and stays under $25.

### Estimate table (low / high: build, monthly run, Tom's hours, for v1 and each later version)

Low: things go right and Tom reuses what he has. High: normal friction, one rewrite, and a paid expert who grades the calibration set.

**The settled table**

| Stage | What it is | Tom's hours | Build days (dev) | Build cash | Monthly run |
|---|---|---|---|---|---|
| **A0. Employer test, no code** | Tom runs 5 to 10 conversation tests in Claude, reviews each, writes the records by hand, shows them to 5 to 10 hiring managers, and has someone try to cheat with an AI off-screen. A calls-only version is 4 / 10 hours | 10 / 25 | 0 / 0.5 | $0 | $0 |
| **A1. Proof MVP** | One skill, US adults, records shared only by the person's own link. Typed or spoken answers, sandbox, separate graders, a review queue for every record, a dispute route, evidence page, notices. Calibration on 40 hand-graded transcripts is built in. **No ID check, no badge signing, no webcam** | 25 / 80 | 7 / 12 | inside A3 | $6 / $31 fixed |
| **A3. Known-skill calibration study** | 20 to 30 people of known skill, compared with human grades | 15 / 40 | 2 / 4 | $10 / $2,900 | |
| **A v1 = A0 + A1 + A3** | | **50 / 145** | **9 / 16.5** | **$10 / $2,900** | **$13 / $60 at 20 records** |
| A stage 2, up to the first paid employer pilot | ID check through an FCRA-capable vendor 6 / 15, employer view 3 / 8, legal coordination 5 / 15, adverse-impact check 5 / 20, finding employers and running pilots 30 / 80 (fit's guess) | +49 / +138 | +5 / +8 (my estimate from dev's stages) | +$1,650 / +$10,150, plus an ID vendor nobody has priced | +$71 / +$114 fixed, plus unit costs |
| **A to the first paid pilots** | | **99 / 283** | **14 / 24.5** | **$1,660 / $13,050** | **$84 / $174 at 20 records** |
| B0. Columns-only data rules inside the drill's release 1 | Insert-only attempts, server timestamps, a stable skill ID, practice and assessment modes, a person ID, a child's data never eligible for proof | 0.5 / 1 | 0.25 | $0 | $0 |
| B1. Private mastery record | Drill results that code has already checked, on a page only Tom sees | 3 / 8 | 1 / 2 | $0 | $0 |
| B3. Private conversation test | A1's engine on the drill's accounts, light calibration on 10 transcripts. Tom and Lauren only | 20 / 50 | 5 / 9 | $4 / $58 | +$1 / +$12 |
| **B private proof = B0 + B1 + B3** | | **24 / 59** | **6 / 11** | **$4 / $58** | **+$1 / +$12** |
| Optional: coding exercises run in a sandbox | Needed only if in-app coding is to count. Self-marked quizzes can't | +5 / +12 | +3 / +5 | $0 | $0 |
| B shared by the person's own link | A3, legal's pack, and review of **every** shared record | +17 / +46 | +1 / +2, plus A3's 2 / 4 | as A3 | review hours as A |
| B with employers as buyers | A's stage 2 | +49 / +138 | as A | as A | as A |

- **Build days** are how long the agents take. **Tom's hours** are what he spends himself. They overlap, so never add them.
- Fit's earlier 115 / 305 measured the same scope as "A to the first paid pilots". Fit now quotes 99 / 283.

**Side by side**

| | A v1 | B: drill (unchanged from 12-10) | B: private proof added | B: both together |
|---|---|---|---|---|
| Tom's hours | 50 / 145 | 14 / 40 | +24 / +59 | 38 / 99 |
| Build cash | $10 / $2,900 | $0 | +$4 / +$58 | $4 / $58 |
| Monthly run | $13 / $60 | $5 / $7 | +$1 / +$12 | $6 / $19 |
| Inside $25 a month? | Low yes, high no | Yes | Yes | Yes |
| Tom's hours a month after launch | 6 / 12 at 20 records: every shared record reviewed | 1 / 4 | +0.5 / +2 | 1.5 / 6 |
| Weeks at 5 hours a week | 10 / 29 | 3 / 8 | +5 / +12 | 8 / 20 |
| Weeks at 10 hours a week | 5 / 15 | 2 / 4 | +3 / +6 | 4 / 10 |
| Tom's time at $100 an hour (placeholder) | $5,000 / $14,500 | $1,400 / $4,000 | +$2,400 / +$5,900 | $3,800 / $9,900 |
| Children involved | No | No | No (B0 rule; legal confirms) | No |

If B's proof is added on top of all of yesterday's v1 instead of the drill alone, Tom's hours are 50 / 161 + 24 / 59 = **74 / 220**.

**A1: where Tom's hours go**

| Item | Hours |
|---|---|
| Setup, magic-link sign-in on D1, cost log, caps | 2 / 5 |
| Rubric and starter templates for one skill | 4 / 12 |
| Examiner: chat, sandbox, timer, paste flag, typed path with extra time | 4 / 12 |
| Two graders, fixed thresholds in code, a review queue for every record, a dispute route | 3 / 8 |
| Calibration on 40 hand-graded transcripts (low raised to 15 minutes each, after contrarian) | 6 / 12 |
| Evidence page and share link | 2 / 8 |
| Basic cheating checks: fresh tasks from templates, paste and focus logs | 1 / 4 |
| Legal's pack: 18+ and US only, an AI notice, wording that avoids "certified" | 2 / 6 |
| One rewrite | 1 / 13 |
| **Total** | **25 / 80** |

The 40-transcript calibration is split: A1 builds and runs the grading, and A3's 15 / 40 covers the hand grades and the known-skill people. The two lines together make up the 12 / 24 hours I agreed with contrarian, plus dev's study.

**Cash**

| Line | A v1 | A stage 2 | B private |
|---|---|---|---|
| Calibration runs | 30 x $0.35 = $10.50 / 30 x $1.45 x 4 rounds = $174 | | 10 x $0.35 = $3.50 / 10 x $1.45 x 4 = $58 |
| Expert grader: Tom does it, or 20 hours at $100 | $0 / $2,000 | | $0 |
| Thanks for known-skill volunteers, 30 x $25 (guess) | $0 / $750 | | |
| Lawyer (guess) | $0. Legal says a terms review is optional at this stage, $0 / $1,500, and it isn't in the total | $1,500 / $10,000, including an FCRA opinion | $0 |
| LLC, separate from Brokkr and yacht-ai (legal confirms) | | $150 | |
| ID check | $0, none in v1 | FCRA-capable vendor, **not priced** | |
| **Total** | **$10 / $2,924, rounded to $2,900** | **$1,650 / $10,150 plus ID** | **$4 / $58** |

**Monthly run**

| Line | A v1, 20 records | Stage 2 adds | B private, 4 to 8 sessions |
|---|---|---|---|
| Hosting: Workers $5 plus a domain at about $1 (guess). The high case adds Supabase Pro at $25, which dev says is a preference, not required | $6 / $31 | | In the drill's $5 |
| Sessions: 20 x $0.35 / 20 x $1.45 | $7 / $29 | | 4 x $0.35 = $1.40 / 8 x $1.45 = $11.60 |
| Tech E&O insurance | | $67 / $110 (Insureon averages, search summary) | |
| RI annual report | | about $4 ($50 a year) | |
| **Total** | **$13 / $60** | **+$71 / +$114** | **+$1 / +$12** |

**NYC bias audit:** stage 2 only, when an employer screens for NYC jobs (legal). It costs $1,950 / $75,000 a year.

**B's other later versions** (the niece's practice, coding, homework, native app, public version): unchanged from 12-10.

### Assumptions behind the numbers

**A proof session (dev's figures)**
- 30 minutes.
- $0.35 low: text only, cached Sonnet 5.5.
- $1.45 high: voice and Aura-2, no ID check.
- $2.95 with an ID check applies only once a lawyer clears an ID vendor.
- My own 20-minute arithmetic gave $0.15 / $1.17 (Evidence), and NYU's $0.42 a student (cx) sits between them.
- The code sandbox costs about $0 at this volume.

**Review (legal, from the full text of Anthropic's policy)**
- **Shared records:** a qualified person reviews every AI-graded record before it is issued, once anyone else can see it, including through the person's own link. The "wholly favorable" exception doesn't cover credentials.
- **What that costs:** at dev's 15 to 30 minutes a record and 20 records a month, that is 5 / 10 hours, plus 1 / 2 hours of support, so **6 / 12 hours a month**.
- **Exempt:** records built only from code-checked results.
- **Two cases for A v1 (dev's lever, pending legal's confirmation):**

  | Case | Review share | Tom's hours a month at 20 records |
  |---|---|---|
  | Claims judged by a model (explanations, conversation) | 100% | 6 / 12 (5 / 10 of review plus 1 / 2 of support) |
  | Coding claims decided only by hidden tests in the sandbox, with no model judgment | Disputes only, 10% to 25% | 1.5 / 4.5 (20 x 10% x 15 min = 0.5, up to 20 x 25% x 30 min = 2.5, plus 1 / 2 of support) |

  The second case narrows what the record can claim to "passed these tests". The model's conversation could then shape only practice, not the record.
- **Private B records:** reviewed only on dispute, at 0.5 / 2 hours a month.

**Legal's blocking items, as priced**
- **Typed answers always offered:** inside the examiner line.
- **Dispute route and AI notice:** inside A1.
- **No biometrics:** no ID check in v1.
- **No employer accounts or search before a lawyer:** A v1 stops at links the person shares.

**Stripe Identity**
- **Where it can be used:** only privately or on self-shared records, until Stripe agrees in writing. Its page lists employment-eligibility and FCRA uses as unsupported (legal).
- **At stage 2:** an FCRA-capable vendor is needed, at a price nobody has found.
- **A vendor ID check at stage 1** is acceptable without a lawyer only if all four of legal's conditions hold:
  - the vendor collects written biometric consent;
  - its terms allow showing "ID checked" to others;
  - Tom keeps only the result;
  - a retention policy is published.

  Stripe's terms don't clearly meet the second, so v1 stays without an ID check.

**Who pays**
- **Candidates pay $0** (pricing). This is consistent with legal's note that the Maritime Labour Convention bars crew from paying for checks that gate a job.

**Hosting**
- **A:** D1 with magic link for 20 to 50 users (dev). Supabase Pro is the high case.
- **B:** stays on the drill's D1.

**Who uses each direction**
- **A v1:** Tom plus testers, 20 records a month.
- **B:** Tom and Lauren. Adults only in both.

**Build or buy: build.** Vendors charge $0.99 to about $6 per AI interview (competition). That is more than my cost per test, and none of them gives the candidate a record they own.

**Reuse:** unchanged from 12-10, 8 to 14 hours, inside the low case.

**Not counted:** Tom's Claude subscription, which covers A0.

### Biggest cost risks

1. **Reviewing every shared record is A's cost that grows with users.**
   - At pricing's $25 a record:
     - a paid reviewer at $40 to $60 an hour leaves +$13.62 to -$8.98;
     - Tom at his $100 placeholder leaves -$1.38 to -$29.
   - Legal has ruled that shared records need 100% review, so pricing's dispute-only case (+$17.50 to +$23) doesn't hold.
   - The same applies to B the moment a record leaves the family.
2. **Whether employers trust the record is untested.** A0 answers it for 10 to 25 hours (4 to 10 for calls only) and $0. Every later line depends on that answer.
3. **Stage 2 costs more than A v1 itself.** Before the first paid pilot, it adds:
   - 49 to 138 hours;
   - $1,650 to $10,150;
   - $71 to $114 a month in fixed costs;
   - an ID vendor nobody has priced;
   - a possible NYC audit.
4. **The skill may not be Tom's.** He then can't grade or review. That brings in the $2,000 expert and a paid reviewer at $10 to $30 a record. Marine systems would need a certified technician (pricing).
5. **Hours clash with paid work.** PVD Sites has about 49 hours left from December 15 (fit).
   - A v1's low case of 50 hours is more than that.
   - The drill takes 29% to 82% of it.
   - B's proof adds nothing before January 1.
6. **Cheating defences are not what breaks the budget.**
   - Fresh tasks from templates cost about $0.
   - The ID check is out until stage 2.
   - Webcam proctoring is ruled out.

**Costs that grow with each user**

| Unit | Low | High | A or B |
|---|---|---|---|
| One 30-minute session | $0.35 | $1.45 | Both |
| Qualified review per shared record | 15 min ($10 paid, $25 at Tom's $100) | 30 min ($30 paid, $50 at Tom's $100) | A, and B once shared |
| ID check per person | $0 (v1) | Unpriced FCRA-capable vendor (stage 2) | A |
| Card fee per paid record | 2.9% + $0.30 ($1.03 on $25) | Same | A, stage 2 |
| Support | 1 hour a month | 2 hours a month at 20 records | Both |

### Evidence

Read 2026-12-15 on vendors' own pages unless marked otherwise.

| Fact | Source |
|---|---|
| Sonnet 5.5 $2/$10, Opus 5.5 $4/$20 per M; 5-minute cache write 1.25x; cache hits $0.10 and $0.20 per M; code execution free to 1,550 hours a month | https://platform.claude.com/docs/en/about-claude/pricing |
| Whisper $0.0005/min, Nova-3 $0.0092/min live, Aura-1 $0.015 per 1,000 characters (unchanged from 12-10, reread) | https://developers.cloudflare.com/workers-ai/platform/pricing/ |
| Stripe Identity $1.50 per completed check; cards 2.9% + $0.30 | https://stripe.com/identity , https://stripe.com/pricing |
| Accredible Launch $45 a month for 50 recipients a year (not needed) | https://www.accredible.com/pricing |
| Bias audit $20,000 to $75,000 (Pandologic, March 2024) | https://shrm.org/topics-tools/news/technology/ai-bias-audits-are-coming |
| Bias audit $1,950 flat: **search summary only**, page would not load | Web search, 2026-12-15 |
| Tech E&O averages $67 and $110 a month: **search summary only** | https://www.insureon.com/technology-business-insurance/cost |
| RI LLC filing $150 (statute); annual report $50 (secondary) | https://webserver.rilegislature.gov/Statutes/TITLE7/7-16/7-16-65.htm |
| Python freelancers $20 to $82 an hour: **search summary only** | https://www.upwork.com/freelance-jobs/us/python/ |

**My cross-check of one test, 20 minutes** (token counts are my guesses)
- **Low:** examiner $0.056 + graders $0.074 + Whisper $0.01 = **$0.15**.
- **High:** examiner $0.373 + Sonnet and two Opus graders $0.455 + Nova-3 and Aura-1 $0.32 = **$1.17**.

Scaled to 30 minutes, these land near dev's $0.35 / $1.45, which I use.

**From teammates:**
- **dev** (`findings/dev-architect.md` and messages): stages, build days, session cost, D1 in place of Supabase, review minutes.
- **fit** (`findings/portfolio-fit.md` and messages): scope, the selling hours, PVD's 49 hours.
- **legal** (`findings/legal-regulatory.md` and messages): 100% review of shared records, Stripe's unsupported uses, the stage 2 triggers, the LLC, the Maritime Labour Convention.
- **contrarian** (`findings/contrarian.md` and messages): review scope, the calibration low.
- **pricing** (`findings/pricing-gtm.md` and messages): $25 a record, $40 to $60 an hour for a reviewer.
- **cx** (`findings/customer-experience.md`): NYU's $0.42; self-marked quizzes don't count.
- **competition** (`findings/competitive-analyst.md` and message): vendor prices per interview.

**Carried forward:** the drill, the $100 placeholder, reuse and the Claude credit (`../2026-12-10-idea/findings/cost-estimator.md`).

### Confidence and gaps

- **High:**
  - vendor unit prices;
  - that review time is A's growing cost;
  - that B's private proof stays under $25.
- **Medium:**
  - cost per session, within a factor of 2;
  - the stage scopes, now agreed with fit, dev, pricing and legal.
- **Low:**
  - every hour figure, with no build record behind them;
  - review minutes;
  - 20 records a month;
  - fit's 30 to 80 hours of selling.
- **Very low:** stage 2 figures. The lawyer is a guess, the audit and insurance figures come from search summaries, and the FCRA-capable ID vendor has no price.
- **Open:**
  - the first proof user and the first skill;
  - Stripe's written answer;
  - Tom's measured time to grade one transcript. Timing 3 transcripts in A0 resets both the review and calibration lines.

### Questions for Tom

1. Who takes the first proof test, and in which skill? If the skill isn't yours, add $10 to $30 per record for a reviewer and up to $2,000 for calibration.
2. Will you review every shared record yourself? That is 6 to 12 hours a month at 20 records, and more with every user.
3. Does $25 a month apply to A, or does A get its own budget?
4. Will you run A0 before any proof code: 10 to 25 hours, or 4 to 10 for calls only, $0 either way?
5. Unchanged from 12-10: what hourly rate should I use, and which Claude plan and API credit do you have?

### Changed after team review

During round 2, my messages crossed with fit's and dev's twice. For about an hour I held a second set: A v1 at 34 / 106, sessions at $0.15 / $1.17, B at 19 / 67. **It is withdrawn.** Fit and pricing use the set below.

Dev's last message adopted the withdrawn set, so dev's file may show it. The two sets describe the same work cut differently:
- **Dev's "A v1, 34 / 106"** is my A1 plus calibration on 40 transcripts. It leaves out A0 (10 / 25) and moves the known-skill study (15 / 40) to v2. Add those back and the total is about 50 / 145 under either cut.
- **Dev's $0.15 / $1.17** is a 20-minute test. My $0.35 / $1.45 is a 30-minute session. The cost per minute is about the same.
- **Dev's review figure of 12 / 24 hours a month** assumes 44 records. Mine, 6 / 12, assumes 20.
- **Dev agrees** that Supabase is not required and that D1 is A's $6 low case.

Added after "final", from dev and legal:
- the code-only case for review, at 1.5 / 4.5 hours a month;
- legal's four conditions for an ID check at stage 1.

| What changed | Round 1 | Final | Why |
|---|---|---|---|
| A v1 scope | Build and calibration only | A0 + A1 + A3 | Dev's stages. Contrarian and fit showed three teams' figures measured different scopes |
| A v1 hours | 31 / 110 | 50 / 145 | The employer test (A0) added, and dev's known-skill study (A3, 15 / 40) added. Calibration low raised after contrarian |
| A to the first paid pilots | Not totalled | 99 / 283 hours, $1,660 / $13,050 | Itemized against fit's 115 / 305. Fit now quotes these |
| A v1 build days | My guess, 6 / 10 | 9 / 16.5 | Dev: A0 0 / 0.5, A1 7 / 12, A3 2 / 4 |
| Per session | $0.15 / $1.17 for 20 minutes | $0.35 / $1.45 for 30 minutes, no ID | Dev's longer session, confirmed last. NYU's $0.42 (cx) sits inside it |
| A's fixed monthly cost | $5 | $6 / $31 | A domain. Supabase Pro is the high case only: D1 handles 20 to 50 users (dev) |
| A v1 cash | $6 / $3,700 | $10 / $2,900 | Legal: no ID ($30) and no required lawyer ($1,500) in v1. Volunteer thanks added ($750, guess) |
| Review after launch | 2 / 8 hours a month, 10% to 25% of tests | 6 / 12 at 20 records, **every shared record** | Legal read the full policy: the "wholly favorable" exception doesn't cover credentials. Dev's 15 to 30 minutes each |
| Pricing's dispute-only margin | | Doesn't hold for shared records | Same ruling. Pricing's $25 margins stand: +$13.62 to -$8.98 with a paid reviewer |
| ID check at stage 2 | Stripe Identity, $1.50 | An FCRA-capable vendor, not priced | Legal: Stripe lists employment and FCRA uses as unsupported |
| LLC and E&O | Possible | Required for A's first employer pilot | Legal confirms A runs in its own LLC |
| B's private proof | 25 / 94 hours, $6 / $2,136 | 24 / 59 hours, $4 / $58 | Dev's split (B0, B1, B3). Light calibration while private, no paid expert. Build days 6 / 11 |
| B0 data rules | Not costed | 0.5 / 1 hours | Dev, accepted by contrarian and moonshot |
| B shared by link | Part of the v2 line | +17 / +46 hours, plus 100% review | Legal: sharing triggers review of every record |
| B and children | Assumed safe | Confirmed | Legal: a separate adults-only store keeps B's proof outside the children's rules |
| Build or buy | Asked | Build | Competition: vendors charge $0.99 to $6 per interview, and none gives a record the candidate owns |
| PVD hours left | 63 | 49 from December 15 | Fit |
