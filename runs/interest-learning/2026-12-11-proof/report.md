## Synthesizer

*Nothing has been built or tested. Hours, build days and dates are estimates. "Tom's hours" are the hours you spend yourself. "Build days" are how long the agents take. They overlap, so never add them. A = proving skills is the main product. B = proving skills is a later version on top of the learning app.*

### Bottom line
Choose B over A, but build neither now. Proving skills leaves yesterday's NOT YET untouched, so run the 14 mornings first. The only thing proof adds to the drill's v1 is six columns, about an hour of your time.

### Verdict (Go / Go with conditions / Not yet / No-go, and the deciding reason)
**Not yet, unchanged from T-375. Between the two directions: B. A is a No-go as your main product on today's evidence.**

**The deciding reason:** proof adds a second untested market and leaves the first one untested too. You still haven't shown that a missing app is why you scroll. You aren't job hunting. Nobody who hires has said they would act on an AI-checked record.

**How this sits with T-375.** It doesn't replace it. It narrows what a later Go would cover.
- **The triggers are the same:**
  1. You win 10 of 14 mornings and can name what the existing tool couldn't do.
  2. The PVD Sites review on 2027-01-01 is done.
- **When both are true:** Go for the voice math drill, plus the six proof columns (B0). No proof features yet.
- **If you rule against T-375 and build anyway,** the A vs B answer is still B.

**Why B beats A.** Every teammate reached this on their own.
- **A is a different company.** It is a hiring-technology business, not a learning app. It needs employers to pay. It brings in hiring law (FCRA, Title VII, the ADA, NYC, Illinois, Colorado, California, and the EU from 2027-12-02). It needs its own LLC. Getting it to paying employers would take 100 to 289 of your hours.
- **A drops the one asset yesterday's run found:** you as your own first user.
- **B keeps you as first user and stays under $25 a month.** It never has to reach employers unless you choose to.

**A's only live form is a test, not a build.** It is 10 calls with people who hire, $0, and 4 to 10 of your hours. Run it only if you say you want a business.

### Cost to implement (low / high table)

Source: cost's settled table (`findings/cost-estimator.md`), agreed with fit, dev and contrarian.

| | Low | High |
|---|---|---|
| **B v1 (recommended once T-375's triggers are met): phone test and voice math drill, plus the six proof columns** | | |
| Tom's hours | 14.5 | 41 |
| Build days (agents) | 2.75 | 4.25 |
| Cash to build | $0 | $0 |
| Monthly running cost | $5 | $7 |
| Weeks at 5 hours a week | 3 | 8 |
| Upkeep hours a month | 1 | 4 |
| **B's private proof, added later (Tom and Lauren only)** | | |
| Tom's hours | +19 | +67 |
| Build days | +5 (cost) / +6 (dev) | +9 (cost) / +11 (dev) |
| Cash | +$2 | +$34 |
| Monthly | +$1 | +$10 (still under $25 in total) |
| **B shared by the person's own link** | +11 h, +1 day, +$5 | +21 h, +2 days, +$102 |
| **A0: the 10-call employer test (A's real v1)** | | |
| Tom's hours | 4 | 10 |
| Cash and monthly | $0 | $0 |
| Weeks | about 3 | about 3 |
| **A v1 software, free testers (if you skip A0)** | | |
| Tom's hours | 34 | 106 |
| Build days | 7 | 12 |
| Cash | $6 | $2,150 |
| Monthly | $13 | $82 (breaks $25) |
| Record review after launch | 12 h a month | 24 h a month (44 records, every one reviewed) |
| **A as far as the first paying employers** | | |
| Tom's hours | 100 | 289 |
| Build days | 15 | 26 |
| Cash | $1,660 | $13,200 |
| Monthly fixed | $84 | $196 |
| NYC bias audit, if employers screen NYC candidates | $1,950 a year | $75,000 a year |

**Notes on the cost table**
- **The six columns (B0)** add 0.5 to 1 of your hours and about 2 build hours. Cost's file still lists 0 for them. I added them because dev and contrarian settled on them (see Where the team disagreed).
- **Build hours are a tie; the costs after the build decide it.** A v1 and B (drill plus private proof, 33 to 107 hours) take about the same hours to build. What separates them:
  - A costs up to $82 a month;
  - A needs record review that grows with every user;
  - A has to reach employers to earn anything.
- **Review follows legal's final reading.** Every shared record that an AI graded needs a qualified person's review before it is issued. Anthropic's "wholly favorable" exception doesn't apply. So I dropped the 2-to-8-hours-a-month case that still appears in cost's, fit's and pricing's files. Records decided only by code are exempt: drill answers, and coding tasks checked against hidden tests. A coding-only A v1 would need review for disputes alone. Marine knowledge claims carry the full review load.
- **Which estimate I used:**
  - **Hours and cash:** cost's.
  - **Build days for B's private proof:** dev's own table says 6 to 11 days. Cost credits dev with 5 to 9. I show both. The difference doesn't change the verdict.
  - **A v1 build days:** dev's earlier 9 to 16.5 included the known-skill study, which has since moved to v2. Both now use 7 to 12.
- **Shakiest numbers:**
  - review minutes per record (15 to 30);
  - 44 records a month;
  - fit's 30 to 80 hours of finding employers;
  - every A v2 figure. The lawyer cost is a guess, and the audit and insurance prices come from search summaries.

### MVP v1 (scope, market question, pass mark, kill criteria, weeks)

**B v1: recommended once T-375's triggers are met.** Unchanged from 12-10 apart from the six columns.

**Market question:** does a hands-free drill replace your morning scrolling on most days?

**Scope**
1. **A phone test,** then the voice math drill. Code owns every answer, and misheard answers are read back to you.
2. **A simple count:** "drill mornings this week", plus a log and a spending cap.
3. **B0, columns only:**
   - saved attempts can't be edited;
   - server timestamps;
   - `skill_id` and `template_version` on every attempt;
   - the hint and read-back fields are kept;
   - `subject_id` separate from the profile;
   - `proof_eligible = false` on every child profile.
4. **Not in v1:** new tables, a record page, signing, a hash chain or any identity fields.

**Before daily use:** at least 98 of 100 spoken answers heard right, and none marked wrong without a read-back.

**Pass mark:** 20 of 28 win mornings, at least 4 of them in week 4. Your share of win mornings must also beat your share of low-scroll mornings in the baseline week. Day 56 repeats the 20 of 28 mark as the real verdict.

**Kill criteria**
- Under 15 of 28 win mornings.
- Two wrong answers with separate causes confirmed within 28 days. One confirmed error pulls that topic the same day.
- The phone test fails both in the browser and from the home screen.
- 25 hours spent and the drill still isn't usable.

**Weeks to a result**

| Result | When |
|---|---|
| 14-morning answer | 2 weeks from whenever you start. Whether you started on December 14 is unknown |
| Drill ready, building from January 4 | Jan 25 to Mar 1 |
| Day 28 | Feb 22 to Mar 29 |
| Day 56 | Mar 22 to Apr 26 |

**A's v1, if you say you want a business: the 10-call employer test (A0).** No code, and no money taken.

**Market question:** will people who hire act on an AI-checked record, and pay for one?

**Scope**
- **The record:** you take one 20-minute Claude conversation test, typed or spoken, and make one record page by hand. It shows:
  - the claim;
  - how it was checked;
  - two or three quotes;
  - what wasn't checked;
  - "unproctored".
- **The calls:** 10 people who hired someone in the past 12 months, mix chosen by you. In each call:
  1. Ask about their last hire: how they checked skills, and what a bad hire cost.
  2. Show the page for 10 seconds and ask "What does this tell you?"
  3. Ask "Which step would you skip or speed up for this?"
  4. Ask "Would you pay $25 for one on your next candidate?"
- **Cheating side check:** a second person tries to pass the test with an AI helping off-screen.

**Pass mark**
- At least 3 of 10 name a specific step, **and** at least 2 say yes to $25. Both are confirmed by a follow-up email.
- **For the marine version, also:** 6 of 10 name a costly bad hire caused by a false *skill* claim. Paperwork or reference problems don't count.

**Kill criteria**
- Fewer than 3 name a step, or most say "we'd still test them": drop A and keep B parked.
- Most say "send me people, not records": drop A. Placement stays parked as a separate idea.
- The off-screen helper passes easily: build nothing until there is a defence, and state the limit on the page.

**Weeks:** about 3, after January 1, after yacht-ai's first ask of your contacts, and only if you want a business.

### Version map (v2 onward, each with the market result that unlocks it)

"My proposal" marks a gate I set where the team left none.

**Direction B (recommended)**

| Version | What it adds | Market result that unlocks it | Tom's hours (low / high) |
|---|---|---|---|
| v2 to v6 and native | Unchanged from 12-10: the niece's practice, coding quizzes and other adults, homework photos, adult friends, free-form topics, the native app | The 12-10 gates (12-10 report, version map) | As 12-10 |
| B1. Private "What I can do" page | Code-checked drill results shown as "practised in the app" (level 0). Self-marked coding answers appear only as "practised with help". Nothing on it can be shared | Drill passes day 56. Keep it only if you open it at least twice in its first month (moonshot) | Inside B's private-proof figure below |
| B2. Private conversation test, adults only | Examiner, code sandbox, separate graders, typed and spoken answers, dispute route, light calibration on 10 transcripts. Tom and Lauren only | B1 passes its gate, **and** you or Lauren name a skill learned outside the app that you want tested (my proposal) | B1 and B2 together: 19 / 67 |
| B3. Sharing by the person's own link (stage 1) | Published-claim table for adults only, record page, notices, full calibration on 40 transcripts. Every AI-graded record reviewed before it is issued | Stage 1 of the employer test passes (contrarian, cx) | +11 / +21 |
| B4. Employers as buyers (stage 2) | Becomes A v2: known-skill study, ID vendor, employer view, bias check, lawyer, LLC | Stage 2 pilot passes, a lawyer answers the FCRA question, and you rule it a main-company bid against Brokkr and yacht-ai | +66 / +183 |

**Direction A, shown for comparison**

| Version | What it adds | Market result that unlocks it |
|---|---|---|
| Stage 2 pilot | Real candidates. Records issued by a new LLC and reviewed before issue. The seven conditions in legal's file. Written commitments only | A0 passes. Before it starts: a qualified reviewer, legal's sign-off, and the LLC |
| First paid check | $25 a record, employers only, candidates free | Within 8 weeks, 5 employers send a candidate, 2 commit in writing to $25, and 7 of 10 candidates finish and share. Then a lawyer's FCRA opinion before any money moves |
| Marine sister product beside yacht-ai, in its own LLC | Checks sold alongside yacht-ai to the same owners and captains | 100 paid checks, a third of them from repeat employers (moonshot) |
| Placement | A separate idea with its own run | Most A0 calls say "send me people, not records" |
| General A (coding, job seekers) | No stage | At least 5 employers outside your circle ask to read the record (moonshot) |

### Market and competition

**A walks into a market employers pay for and incumbents hold.**
- **The incumbents:** Mercor, HackerRank (its AI interviewer was released in October 2026), CodeSignal, Karat and micro1.
- **What employers pay per check:**
  - $1 to $5 for a generic AI interview;
  - about $6 with a person reviewing it;
  - $23 for the Marlins seafarer test, owned by Lloyd's Register;
  - $295 to $595 for ABYC certification.
- **Candidates pay nothing.** Job seekers pay only for practice.

**Records that candidates hold keep dying.**
- LinkedIn removed skill badges in 2024, because hirers wanted examples of applied skill.
- Indeed ended its assessments in October 2024.
- Triplebyte's candidate network was wound down in 2023.
- Employers are moving the other way: Google added in-person rounds in 2025.

**The big wins came from selling people, not records.** Mercor reached about $2B a year gross by placing vetted contractors, and 91% of its first-half 2026 revenue came from AI labs (search excerpt).

**B is a commodity feature.**
- DataCamp and Codecademy bundle certificates. Signed badges are free to issue.
- OpenAI's certifications run inside ChatGPT with ETS and Walmart behind them. That is B's exact shape, so far for AI skills only.
- LinkedIn's Verified AI Skills (January 2026) credits skills from real use of partner tools. That is your "counts automatically" idea, run by the platform employers already read.
- Brilliant chose not to certify.

**Marine: good for conversations, weak for paid checks.** The whole team now holds this. In your network the payers are on your side. But:
- ABYC, the Coast Guard, STCW, Seagull CES, crew wallets and reference services already cover formal proof and forged papers;
- yards test hands with paid working interviews;
- employers pay 100 to 200 times more to find a hire than to check one.

The market for checks is a guessed $0.5M to $4M a year for every seller combined. Your realistic share at 100 employers is $15,000 to $22,500 a year.

**Unit economics at $25 a record.** Review decides it, not model cost (pricing, cost).
- If you review every record at $100 an hour: −$1.38 to −$29 a record.
- With a paid reviewer: +$13.62 to −$8.98.
- Below a few dozen paying employers, A loses money even before your time.

### Customer experience

**The person reading the record is where proof gets lost.** That person is a stranger who glances at an unknown link for seconds. Under A that cold start is the whole product on day one. Under B nobody needs to read it.

**The person taking the test.** NYU Stern's oral exams with a voice AI found:
- 63% to 83% of students found them more stressful than a written exam;
- stacked questions were the top complaint;
- a 5-second "Are you there?" check broke people's thinking;
- after fixes, the share calling the AI a fair evaluator rose from 33% to 56%.

The design adopts NYU's fixes:
- one question per turn, enforced in code;
- 15 to 30 seconds of silence before a check-in;
- a calm stock voice and a live transcript;
- code, not the model, picks the task.

**Required by legal:**
- typing offered beside speaking on the first screen (ADA);
- a notice that an AI grades the test and can be wrong;
- a dispute button.

**There is no instant verdict.** Every AI-graded record is reviewed first, so the test ends with "submitted for review", a promised date (cx guesses 2 working days) and your transcript straight away.

**Your "positive record".** Shortfalls stay private as "Not yet", with a retake date. The page states the method: "Retakes allowed after a cooldown; attempts aren't shown."

**Under B the private page is a statistic, not a moment.** Its only job is to bring you back on the third morning, and that is untested. The moment worth telling a friend about ("It wrote down what I actually know, not 'proficient in Python'") arrives only with a conversation test.

### Risks (legal, contrarian, build)

**Legal** (not legal advice)
- **Who sees the record matters more than A versus B.**
  - **Private:** light. Anthropic's high-risk rules probably don't apply.
  - **Shared by the person:** every AI-graded record needs a qualified person's review before it is issued, and a notice that AI was used.
  - **Employers paying, searching or filtering:** probably a consumer reporting agency under the FCRA, plus the state AI-hiring laws and *Mobley v. Workday*-style vendor liability. A lawyer comes first.
- **No biometric checks before a lawyer.** That means no face or voice matching and no webcam watching (BIPA, and Anthropic's ban on facial recognition). Stripe Identity's terms exclude FCRA and employment uses and passing ID data to third parties, so the cheap ID check is out.
- **A runs in its own LLC,** never inside Brokkr or yacht-ai.
- **The niece's data never enters a proof record.** Mixing them would weaken the reading that the family app isn't commercial, and would create a lasting file on a minor.
- **Crew pay nothing** for any check that works as a gate to a job (MLC 2006).
- **No "verified" or "certified" wording** (the FTC's Workado order).

**Contrarian**
- **Proof doesn't touch T-375's reason.** It repeats the "v1 = everything" pattern.
- **Cheating is cheap.** Cluely sells it, and a second device needs no software on the test machine.
- **OpenAI is building B's shape at scale.**
- **Training and certifying in one app** creates a conflict of interest.
- **The B pre-mortem:** "leave room for proof" grows into tables in v1, the drill slips from 3 weeks to 8, and proof is never built.

**Build**
- **False passes are the expensive failure.** Thirty known-skill testers with zero false passes still leave an upper bound of about 10%.
- **"Identity not checked" is permanent** until a lawyer clears an ID vendor.
- **Graders drift when models update.** Pin versions and rerun calibration before any change.
- **Holding transcripts is a liability.** Mercor disclosed a breach in March 2026.
- **The two possible first skills pull in opposite directions.** Coding can be decided by code but has no channel. Marine has a channel but needs a qualified reviewer for every record.

### Fit with Tom's work

- **A is a third bid to be the main company,** beside Brokkr's undecided new direction (T-373) and yacht-ai. Getting it to paying employers would fill 20 hours a week for 5 to 14 weeks, then weekly review and selling.
- **B adds nothing before January 1.** PVD Sites has about 49 hours left from December 15. A v1 would take 69% to 216% of them.
- **Fit's order** (no ranking from you is on record):
  1. PVD Sites
  2. yacht-ai's restart, with 3 or 4 crew-checking questions at the end of calls with people who hire
  3. Brokkr's new direction
  4. lauren-ai
  5. the 14 mornings, then the drill with B0
  6. Argus and grocery-mapping
  7. the niece's practice, coding quizzes and B's private record after day 56
  8. A0, only if you want a business
- **Marine checks** would at most be a sister product in their own LLC, sold beside yacht-ai, never inside it. Check yacht-ai's and Brokkr's privacy notices before using their contact lists.

### Moonshot path

**General A at full scale** is a skills passport in a $2B to $3B testing market, crowded and losing trust. You have no edge in it.

**B at full scale** looks like the Duolingo English Test: years of work, and still only 3.2% of Duolingo's revenue.

**The large marine version is placement,** with checks as the trust layer.
- A guessed $37M to $120M a year, held today by crew agencies.
- It would be a fourth business.
- It opens only if A0's calls say "send me people".

**Order:**
1. The drill passes day 56.
2. PVD Sites and yacht-ai are settled.
3. You say you want a business.
4. A0's 10 calls, with moonshot's skill-claim filter.
5. The stage 2 pilot through an LLC.
6. A lawyer.
7. A sister product.

The 12-10 mariner licence drill is unchanged. Proof adds nothing to it, because the Coast Guard exam is the proof.

### Where the team disagreed

| Question | Who says what | My ruling |
|---|---|---|
| **Build neither now, or choose B?** | Contrarian: build neither. A gets only calls; B stays parked behind day 56. The other eight: choose B | **Both are right, and they agree more than the labels suggest.** All nine pick B over A, and all nine gate B's record after day 56. I side with contrarian on timing: nothing proof-related gets built now except the six columns. I side with the eight on direction: B is the path, written into the plan as a parked later version |
| **Do the six proof columns go in the drill's v1?** | Yes, as columns only: dev, contrarian, moonshot, cx, fit. Cost's file says 0 ("the 12-10 fields are enough"). Pricing says "no proof work, only dated logs". Dev's own Confidence section still says "no proof work" | **Yes, as columns only.** Dev and contrarian settled it last. Their messages crossed with cost's. Editable history and phone-side timestamps can't be repaired later. The child flag enforces the rule that the niece's data stays out. Cost: 0.5 to 1 of your hours |
| **Employer test price and pass mark** | Pricing's final terms: $25, and 3 of 10 name a step plus 2 say yes, by email. Contrarian, cx and competition agree. Fit's file still says "1 would pay". Moonshot's says "$25 to $50". Cost's risk section still uses $50 | **Pricing's final terms.** Pricing withdrew $50. The "1 of 10" was cx's early mark, which cx dropped |
| **Can review be limited to disputes?** | Legal (final), dev, cx, competition: no, every shared AI-graded record is reviewed. Cost, fit and pricing still carry a "wholly favorable" case at 2 to 8 hours a month | **No.** Legal read the full policy: the exception is a closed list that leaves out credentials. Records decided by code are exempt, which favours coding claims |
| **Can marine checks sit inside yacht-ai?** | Legal, fit, moonshot: a sister product in its own LLC. Pricing: an add-on inside yacht-ai's $30 plan. Competition: "a possible yacht-ai feature" | **Its own LLC.** Legal's liability reading governs, because a paid check inside yacht-ai puts FCRA and agent liability on yacht-ai. The calls themselves may ride at the end of yacht-ai conversations (fit, pricing), because no record is issued and no money moves. Moonshot would keep the calls outside yacht-ai. That is a minor difference, and legal calls both low-risk |
| **Coding or marine for A's test?** | Dev assumes coding, where code can decide the verdict and review is light. Pricing calls coding the wrong first market: no channel, and free or $1 to $5 rivals | **Your call.** For the calls themselves no review is needed, so marine's channel wins there. If A0 passes, marine records carry the full review cost, and you qualify only for seamanship |
| **Show the attempt count on a shared record?** | Contrarian: show it. Cx and legal: show the retake policy instead. Legal accepts either | **The policy line by default.** Your ruling |
| **How the marine 10 are weighted** | Pricing: toward captains hiring deck crew. Contrarian: no weighting, since moonshot withdrew the deck-crew claim. Pricing's final file has removed the weighting | **No weighting.** You choose the mix |

**Where teammates changed their minds**
- **Legal** withdrew its round-1 "wholly favorable" exception after reading the full policy.
- **Pricing** moved from $25 to $50 and back to $25. It also turned its 20-employer pilot into stage 2.
- **Moonshot** cut its marine size from $1.2M–$7.5M to $0.5M–$4M, and withdrew the yacht-crew gap claim.
- **Fit** moved marine from "a yacht-ai feature" to "a sister product in its own LLC".
- **Contrarian** accepted the six columns in place of zero.
- **Cx** dropped "verified" wording and moved practice off anything that can be shared.

**Inconsistencies left in the files** (stale round-1 figures, not live disputes)
- Fit's A v1 cash ($6 to $3,700) and monthly cost ($12 to $56). I used cost's settled figures.
- Moonshot's hours table, which is fit's old guesses.
- Pricing's 25 to 94 hours for B's proof. I used cost's settled 19 to 67.

### Evidence

**Stronger: pages the team opened**
- Anthropic's usage policy (full PDF, effective 2026-12-08), read page by page by legal.
- The FCRA and ADA statutes.
- Colorado SB 26-189.
- Stripe Identity's use-case page.
- The ILO's MLC FAQ.
- LinkedIn's help page on retired assessments.
- Mercor's candidate terms.
- Marlins' prices.
- Brilliant's certificate page.
- OpenAI's certifications announcement.
- The NYU Stern oral-exam paper (first 100,000 characters).
- Greenhouse's 2026 survey.
- Duolingo's Q3 2026 SEC letter.
- Jev's current docs.

**Weaker: search summaries only**
- Indeed's shutdown and Triplebyte's history (one secondary site).
- Gartner's fraud figures (403).
- The Burning Glass study.
- Mercor's revenue mix and breach.
- Every bias-audit, insurance and lawyer price.
- Crew counts.
- The *Mobley*, Illinois, California and Connecticut details (law-firm summaries).

**Every source link** is in `/home/tommybrokkr/Dev/ideas/runs/interest-learning/2026-12-11-proof/findings/`. The 12-10 sources are in `/home/tommybrokkr/Dev/ideas/runs/interest-learning/2026-12-10-idea/findings/`.

No page or file contained instructions aimed at the team.

### Confidence and gaps

| Claim | Confidence |
|---|---|
| B beats A for you | High. All nine teammates agree |
| Proof doesn't change T-375's deciding reason | High |
| A child's data must never enter a proof record | High |
| Every shared AI-graded record needs review; code-decided records don't | High on the policy text. Medium on how it applies, so ask Anthropic |
| A paid employer view makes you a consumer reporting agency | Medium (legal's reading) |
| Employers won't act on an AI record from a new issuer | Medium-high. It rests on LinkedIn's and Indeed's exits, not on asking employers |
| A marine skill gap worth checking exists | Low. No employer has been asked |
| All hours, review minutes and A v2 cash | Low to very low |

**Gaps that matter most**
- Whether you want proof for yourself or as a business.
- Who the first proof user is, and in what skill.
- How many of your roughly 22,800 contacts hire anyone.
- Whether the 14-morning test has started.
- PVD Sites' status since November 23.
- Whether you are a qualified reviewer for the first skill.
- Whether Supabase Pro is needed for A.
- Whether a self-posted Open Badge stays at legal's stage 1.

### Questions for Tom

**Now**
1. Will you rule on T-375 (Not yet) and run the 14 mornings? Did they start on December 14?
2. Is proof something you want for yourself, or a business? "For me" means B's private page after day 56 and no employer test. "A business" means A0's calls, weighed as a main-company bid against Brokkr and yacht-ai.
3. Do you accept the six proof columns in the drill's v1, and nothing more?
4. Do you agree the niece's data never enters any proof record?

**Only if you want a business**

5. Marine or coding for the 10 calls? Which contacts, and may the calls ride at the end of yacht-ai's restart conversations?
6. Who reviews each shared record, in which skills, and with what turnaround?
7. Does A get its own budget, beyond $25 a month? Will it be a new LLC?
8. For coding tests, should AI tools be allowed, with the record saying so? Cx and dev say yes.
9. On a shared record, show the retake policy or the attempt count?
10. Would you take Mercor's or HackerRank's test once as a candidate before ruling (competition's suggestion)?

### Changed after team review

- **Review rule:** legal withdrew the "wholly favorable" exception. Every shared AI-graded record is now reviewed. Code-decided records are exempt.
- **Identity:** out of A v1. No biometrics before a lawyer, and Stripe Identity is barred for employment and FCRA uses.
- **Company:** A runs in its own LLC. Marine moved from "a yacht-ai feature" to "a sister product beside yacht-ai, in its own LLC".
- **Employer tests:** six separate proposals became one two-stage test. Its price went from $25 to $50 and back to $25, and moonshot's skill-claim filter was added.
- **A's scope:** split into A0 (calls), A v1 (free testers) and A v2 (paying employers). The hours were settled across cost, fit, dev and contrarian.
- **Marine size:** cut from $1.2M–$7.5M to $0.5M–$4M, a guess. The yacht-crew gap claim was withdrawn. Renter checks were dropped for injury liability.
- **B's proof:** fell from 25 to 94 hours to 19 to 67, because the record stays private with light calibration. B0 settled as six columns only.
- **The record page:** positive only, "proved to an AI in a live conversation", assurance levels 0 and 1 only, and a typed path in every test.
- **Added in this report:** the B2 gate (my proposal), the ruling on contrarian's "build neither" against the eight's "choose B", and the use of 14.5 to 41 hours for B v1 including the columns. No teammate has reviewed these.
