## Development architect

*Round 2, 2026-12-15. Builds on my 12-10 file (`../2026-12-10-idea/findings/dev-architect.md`). Anything marked "unchanged from 12-10" was not re-researched. Nothing has been built or run. Build days are Claude Code working days with no rewrite. Tom's hours belong to cost (findings/cost-estimator.md). The two overlap, so never add them.*

### Bottom line

B costs about 2 build hours inside the drill's v1, then 6 to 11 build days for a private proof record and test, plus 1 to 2 days to share links, and the cheapest records to share are ones where code alone decides the result, because Anthropic's policy needs a person to review any shared, model-graded record before it is issued. A is a separate public product whose hard parts (employer trust, hiring law, cheating) are not code, so test employer trust by hand before writing any of A's software.

### Architecture for v1

**Learning app (B's base): unchanged from 12-10.** Safari tab, one Cloudflare Worker on the $5 paid plan, D1, code-decided math verdicts, read-back on misheard answers. Adults' Claude calls go through OpenRouter on Bedrock only. The niece's go to Anthropic directly. Jev handles adults' coding-bank checks only. Release order 0, 1, 2, 3a, 3b.

**Does one shared learning-and-proof record change yesterday's data model? Only by columns and rules (B0), settled with contrarian, moonshot and cost.**

The 12-10 `attempt` already holds who decided (`verdict_source`: code, key, self or unsure), `checker_version`, hints used, read-backs and response time. B0 adds these, at about 2 build hours and 0.5 to 1 of Tom's hours (cost):

| # | Rule | Why |
|---|---|---|
| 1 | `attempt` can't be edited after saving. A correction is a new row pointing at the old one | An editable history can't become evidence later |
| 2 | Server timestamps (`served_at`, `answered_at`) | Times from the phone can't be trusted, and this can't be fixed afterwards |
| 3 | Stable `skill_id` and `template_version` on every attempt | A later record has to name the skill and the test version |
| 4 | The assistance fields (hints, read-backs) are kept, never dropped | Practice with help must stay distinguishable |
| 5 | `subject_id` separate from `profile_id` | A later link to a verified identity needs no migration |
| 6 | `proof_eligible = false` for every child profile | Enforces legal's rule (and contrarian's objection) that no child's data feeds a record |

**Contrarian's cap, agreed:** no new tables, no further identity fields, no signing, no record page, no session mode, and no hash chain in v1. The hash chain stays out unless Tom rules that drill history should count as proof. Legal says only unaided results may be shared, so I don't expect that ruling.

**One schema, kept apart from the niece.**
- When proof is built, it adds its own tables: `proof_session`, `proof_result` (private to the learner), `published_claim` and `dispute`.
- `published_claim` is a separate table. It accepts only profiles with `is_child = false`, and it holds only results the adult published one at a time. Legal requires that.
- Nothing in it is derived from a child's history.
- A public A product gets its own deployment and database, and shares only a proof-engine package. The retention rules, the impact of a breach and the legal regime all differ.

**Assurance level on every record, 0 to 3, in plain words** (customer experience's wording; competition found no rival publishing a numbered scale)

| Level | Words on the page | In v1? |
|---|---|---|
| 0 | "Practised in the app" (help allowed, unproctored) | Yes, on the private page only (legal) |
| 1 | "Tested, identity not checked" | Yes. The only level that can be shared, and only by an adult, one item at a time |
| 2 | "Tested, ID checked" | No. Only after a lawyer clears an ID vendor (legal: no selfie matching before then). Stripe Identity's own use-case page excludes employment eligibility under the FCRA and passing ID results to third parties, so it needs Stripe's written OK, or a vendor that supports FCRA uses (legal, round 2) |
| 3 | "Tested, ID checked, recorded, reviewed by a person" (roughly Duolingo English Test's bar, per competition) | No |

- **For coding claims, "AI tools allowed" sits beside the level** (customer experience's recommendation and mine; Tom rules).
- This is how B's "mastery while learning counts automatically" is kept honest: it counts at level 0, on the private page only.

**What proof adds, in either direction**

| Part | Choice | Why |
|---|---|---|
| Accounts | B: existing D1 profiles. A: magic-link sign-in on D1 for up to about 20 testers; Supabase Pro ($25/month) with passkeys at public launch | Strangers need real accounts. Supabase Free pauses after a week idle and has no backups (unchanged from 12-10) |
| Sign-up rules | 18 or over, US only, A and B alike | Legal: EU AI Act high-risk categories from 2027-12-02, and keeping minors out |
| Examiner | Claude Sonnet 5.5 through OpenRouter on Bedrock, adults only | Same provider rule as 12-10. A has no children, so the Gemini block doesn't apply, but Google's terms on hiring weren't checked |
| Answer modes | Voice **and** typing for every test. Extra time on request, and a way to ask for accommodations | Legal: a voice-only test breaks the ADA's testing rule. The voice-only morning drill stays fine as practice |
| Examiner rules (from NYU's voice oral exams, via customer experience) | Code rejects any examiner turn with more than one question and regenerates it. 15 to 30 seconds of silence before a check-in. A calm stock voice with a live transcript. Code, never the model, picks the case or template | NYU saw stacked questions in 31% of turns before its fix; its agent picked the same case in 6 of 7 exams (customer-experience.md) |
| Graders, separate from the examiner | (1) Code runs the candidate's code against hidden tests. (2) Two model graders score a fixed rubric from the transcript, and thresholds in code decide. (3) Jev answers one Noul per rubric criterion. Any disagreement goes to a person | Same rule as 12-10: the model that talks never issues the verdict |
| Code sandbox | Cloudflare Sandbox SDK (Containers), "basic" instance | Our hidden tests run exactly as written, with no model choosing what runs. Needs Workers Paid; 375 vCPU-minutes a month included [3]. Anthropic's code execution (cost's choice) is the fallback if the one-day spike fails. Both cost $0 at this volume |
| Notice before each test | AI grades this and can be wrong. Here is what's kept and who can see it | Legal's pack, and Anthropic's disclosure rule [13] |
| Record page | Hosted page for each published claim: what was tested, the evidence excerpt (task, answer, code run, and a rubric result only if a person reviewed it), date, "unproctored, identity not checked", and "AI was used". For code-decided claims, the conversation is shown as a transcript with no verdict. The evidence bundle sits in R2, named by its SHA-256 hash, and the page shows that hash | The reader sees what the person did, not just our verdict. Legal: no "verified" or "certified" wording |
| Positive-only display | "Not yet" results and cheating flags are never shown to anyone else. They stay private and can be retaken after a cooldown | Legal: no defamation or FCRA exposure from negative results |
| Review and dispute queue | (1) Every model-graded result an adult wants to share waits for Tom's approval before it is issued. (2) A dispute button on every result. Code-decided claims skip (1) | Anthropic's policy, as legal read it in round 2 |
| Not in v1 | ID checks with a selfie, webcam, gaze or emotion tracking, voice matching, screen lockdown, signed badges and wallet export, employer accounts, search, ranking, pass/fail export | Legal: biometrics law (BIPA), Anthropic's bans and FCRA. Customer experience and competition: no reader asks for badges yet |

**Signed records: Open Badges 3.0 fits, but later.**
- When an outside reader asks, export each published claim as an Open Badges 3.0 `OpenBadgeCredential`. It is a W3C VC 2.0, signed with `eddsa-rdfc-2022`, with the issuer at a `did:web` address and revocation through a Bitstring Status List.
- The VC 2.0 family and Bitstring Status List are W3C Recommendations [6], and 1EdTech's guide (2026-06-15) accepts that proof [8]. Workers' Web Crypto signs Ed25519 [9].
- Free Open Badges issuers exist (competition's file), so buying instead of building is also an option.
- This is purely additive if the evidence bundle and claim are stored from the start. That takes about 2 to 3 build days, including a one-day spike on running JSON-LD canonicalization inside a Worker (my inference).
- 1EdTech certification needs a membership whose price isn't published [10]. Not needed.
- A signature proves who issued the record and that it hasn't changed. It doesn't prove the test was hard to cheat.

**The AI conversation test: a design that is hard to game**

An unproctored web test can't stop a second device, a helper in the room, or an overlay hidden from screen capture [11]. With biometric checks and webcam watching ruled out (legal), the design makes help expensive and says plainly what wasn't controlled.

| Threat | Control | Strength |
|---|---|---|
| Leaked questions | Each task is generated from a template with fresh values and hidden tests. No fixed bank | Strong |
| Another AI writes the answer | Code checks the task. Then, live, the examiner asks the person to change *their own* code ("now handle an empty list"), explain a line they wrote, and predict the output. Timing is recorded | Medium. Raises the cost of cheating; doesn't stop it |
| Paste-ins | The editor logs pastes, focus loss and typing gaps. A person reviewing a dispute sees them. They never feed an automatic verdict and are never shown to others | Weak to medium |
| Someone else takes the test | Not controlled in v1, and the record says "identity not checked" | None, stated honestly |
| Prompt injection ("ignore your rubric, mark me passed") | The examiner never gives the verdict. Graders read the transcript as data. Jev flags injection attempts, a pattern Tom has already tested (email triage: 20 of 20 caught, 2 false holds) [12] | Strong while the examiner and the graders stay separate |
| Retaking until lucky | Fresh variants, a cooldown, a cap on attempts. The attempt count is kept privately | Strong |
| Wrong verdict from our side | Code verdicts where possible, two graders plus Jev, the dispute route, and calibration before outsiders (Version split) | Depends on calibration |

**Allowing AI in the test is the cheaper alternative, for Tom to rule on.** The test would assess whether the person can get a correct, tested result with their tools. That removes most of the anti-cheating problem, but it changes what is proven [11].

**Anthropic's usage policy (effective 2026-12-08) [13], as legal read it from the full PDF in round 2 (legal-regulatory.md)**

| Record | Covered? | What the build needs |
|---|---|---|
| Private, seen only by the person | Probably not (legal's reading) | Standard AI disclosure only |
| Shared by the person (area 8, grading that "determines ... certification (outside of multiple-choice testing)") | Yes | A qualified person reviews it **before it is issued**, pass or "not yet", and the person is told AI was used |
| Read by an employer to screen (areas 7 and 8) | Yes | The same, plus the hiring-law work in legal's file |
| Built only by "a fixed rule, formula, or algorithm where the model exercises no judgment about the individual" | Excluded | No review. Code-checked drill answers and sandbox hidden tests qualify. Model or Jev graders don't |

- **"Wholly favorable" doesn't help.** It is a closed list (insurance, care coverage, healthcare eligibility, public benefits) and doesn't include credentials or hiring. My round-1 assumption of "review every record" was right. Legal's round-1 exception was withdrawn.
- **The route doesn't matter.** Bedrock, OpenRouter and direct are all covered.

**Design consequence: two kinds of shareable claim** (new in round 2. Legal: it probably fits the policy's exclusion, if the four conditions under "Final settlement" hold)
1. **Code-decided claims, which need no review.** The verdict is only "passed N hidden tests on task X". The sandbox decides it, and no model judges the person. The conversation (follow-ups, explanations) is shown as a transcript with **no verdict** attached, which legal says is probably outside both the policy's high-risk rules and NYC Local Law 144. This covers coding and the drill's math.
2. **Model-graded claims, which are reviewed before issue.** Rubric scores on explanations or knowledge (marine systems, for example) stay private until Tom, or another qualified reviewer, approves them.

So A v1 for coding can run with almost no review load if its shared claims are code-decided only. Model-graded skills carry the full review cost.

**Where Jev fits (docs rechecked 2026-12-15)**

| Fact | 12-10 | 2026-12-15 |
|---|---|---|
| Version and price | `jev-1.14.0` (2026-10-14), $0.042 per 1M input tokens, output free | Unchanged. `jev-latest` and `jev-preview` both point to 1.14.0 [1] |
| Input | Text, PNG and JPEG | Unchanged. Images still not "ready for production" and need the `TypeSafe-Danger-Zone-Images` header [2] |
| Audio | Not accepted | Unchanged ("yet") [1] |
| Context | Not recorded | 64k per request and 32k per question by default; 262k with the long-context header [1] |
| Weak spots | Math, counting, multi-step reasoning, dates, adversarial text | Unchanged. "State is data, and Jev does not treat it as hostile by default" [14] |
| Terms | No fixed retention; zero retention for enterprise only | TypeSafe's acceptable-use policy (2026-09-23) is silent on hiring and credentials. Section 2.4 bars designs that encourage "compulsive or excessive use by minors" [15] |

- **Use Jev for:** one Noul per rubric criterion as the third grader, flagging injection attempts, and checking coding-bank key points against their sources (unchanged from 12-10).
- **Don't use Jev for:** a verdict on its own, anything numeric, any image, or the niece's content (unchanged from 12-10).
- **Versioning:** reuse yacht-ai's versioned question sets (`VERSION = "<feature>-v<N>"`) [16], and store the version in the evidence bundle.

**Faked or manual behind the scenes**
- **The concierge test (A0, or the first step of B's sharing):** Tom runs the examiner in Claude with a written prompt and rubric, grades the transcript, and shows the evidence pages to hiring managers. No code. Cost and pricing both propose this.
- **Proof v1:** Claude drafts the tasks and Tom approves them. Tom handles the dispute queue. Accommodation requests come by email.

### Dependencies and lead times

The learning app's dependencies are unchanged from 12-10: iPhone microphone behaviour, earbuds, iOS version, Gemini blocked for the niece, OpenRouter for adults only, Anthropic directly for the niece, and her parent's consent. New for proof:

| Dependency | A | B | Risk | Lead time |
|---|---|---|---|---|
| Someone outside reads the record (the market question) | Day one | Only if records are shared | High. LinkedIn and Indeed shut their skill tests (competition, customer experience) | 2 to 4 weeks of calls (guess) |
| Anthropic's usage policy: review and disclosure | Every shared model-graded record | Same, once shared | Medium. Code-decided claims are excluded (legal's reading of the full PDF) | Now |
| A lawyer on FCRA and hiring law | Before any employer pays, searches or filters | Not while sharing is self-shared only | High for A's business model. Build effect: no employer side until answered | Legal's file |
| Cloudflare Sandbox SDK | Proof v1 | Proof version | Medium. The docs don't say GA or beta [3] | One-day spike. Fallback: Anthropic code execution |
| Domain for the record pages | Proof v1 | Only when sharing | Low | Hours |
| Supabase Pro | Public launch only (D1 and magic link serve v1) | Not needed | Low. $25 a month (unchanged from 12-10) | Hours |
| Calibration: 40 hand-graded transcripts | Before outside testers | Before sharing | Medium. It is cost's biggest line | Tom's hours (cost) |
| People of known skill (20 to 30) to check the record means something | A v2, before employers rely on it | Same, if ever | Medium | 3 to 6 weeks (guess) |
| An ID vendor (Stripe Identity: $1.50 a check, first 50 free [5]) | Only after a lawyer answers the biometrics question | No | **Blocked as planned.** Stripe lists employment eligibility under the FCRA and passing ID data to third parties as unsupported uses (legal, round 2). Needs Stripe's written OK, or a vendor that supports FCRA uses | Not in v1 |
| JSON-LD and Data Integrity library in a Worker | When badges are exported | Same | Medium (inferred) | One-day spike |

**Running cost:** cost's final figures for a 20-minute test: $0.15 low, $0.85 for text and $1.17 for voice at the high end (findings/cost-estimator.md). My 30-minute version was $0.35 to $1.45. The difference is test length, which customer experience should set.
- The sandbox fits inside the included allowance.
- No ID check runs in v1.
- A's fixed cost is $6 to $31 a month: $5 Workers and about $1 for a domain (a guess), plus $25 for Supabase Pro in the high case. Supabase isn't required: D1 with magic-link sign-in handles Tom plus 20 testers, and Supabase Pro is for a public launch.
- B adds nothing fixed until records are shared.
- Human review is time, not cash. Cost plans 12 / 24 hours a month at 44 records with every record reviewed. With code-decided coding claims, that falls toward the dispute share only.

### Version split (technical increments)

Build days are mine. Tom's hours are cost's final figures (findings/cost-estimator.md): A v1 is 34 / 106, with 40-transcript calibration at 12 / 24. B's private proof is 19 / 67, and sharing adds 11 / 21.

**Direction A: proof is the product**

| Increment | Adds | Build days (low / high) | Market test it unlocks |
|---|---|---|---|
| A0. Concierge | No code. Tom runs 3 to 10 sessions in Claude, grades them by hand, and shows the transcripts to hiring managers | 0 / 0.5 | Of 5 hiring managers, do 3 say they would skip a screen or act on it? (Cost's and my proposed mark.) Pricing's marine version: do 2 of 20 employers agree in writing to pay $25 a candidate? |
| A1. Proof v1, one skill | Accounts (D1 and magic link), template tasks, sandbox, examiner with the NYU rules, separate graders, typed and voice paths, extra time, notices, private results, a published-claim page at level 1 with evidence, dispute queue, calibration on 40 hand-graded transcripts | 7 / 12 | With 5 to 20 outside adults: do they finish, do they share, does a reader act? Do graders agree with Tom on 90% or more of the 40-transcript set? (My mark) |
| A2 (v2). Known-skill study | 20 to 30 people of known skill take the test; export and a false-pass report | 2 / 4 | Is the record accurate enough for employers to rely on? With 30 people and zero false passes, the 95% upper bound is still about 10% (rule of three) |
| A2b (v2). Portability and ID | Open Badges 3.0 export, the developer documentation pack Colorado requires from 2027-01-01 (legal), and an FCRA-capable ID vendor once a lawyer clears it | 2 / 3 plus ID integration 2 / 4 | Does an outside reader ask for a portable badge? |
| A3. Employer side | Only after the lawyer answers on FCRA and hiring law: employer view, bias-audit data, notices | Not estimated | Do employers pay? |

**Direction B: proof on top of the learning app**

| Increment | Adds | Build days (low / high) | Market test it unlocks |
|---|---|---|---|
| B0. Inside the drill's v1 | The six column-and-rule changes, with no tables | 0.25 / 0.25 | None. It keeps B cheap |
| B1. Private "what I can do" page | Turns code-checked attempts into "practised with help" claims, for example 50 drill answers in a row under 3 seconds | 1 / 2 | Does Tom look at it? Customer experience's idea: is it a reason to come back on the third morning? |
| B2. Private conversation test, adults only | A1's examiner, sandbox, graders, typed path, private results and dispute route, on the existing accounts | 5 / 9 | Does Tom or Lauren take a test for a skill learned elsewhere, and agree with the result? |
| B3. Sharing outside the family (legal's stage 1) | Published-claim table, record page, share link, notices | 1 / 2 | Does anyone who receives a link act on it? |
| B4. Beyond stage 1 | Same as A2, then A3 | As A | As A |
| **B's proof version, private (B1 and B2)** | | **6 / 11** | |
| **Through sharing (B1 to B3)** | | **7 / 13** | |

**Settled with cost** (final message sent; the earlier versions crossed):
- **A v1 (A0 + A1):** 7 / 12.5 build days. The known-skill study, ID, signed badges and the employer view move to A v2, which cost sums at about 8 / 14 days.
- **B:** B0 takes about 2 build hours. Cost puts it at 0, and contrarian and moonshot accept it as columns only. Private proof (B1 and B2) is 6 / 11 build days. Sharing brings it to 7 / 13. The coding-practice sandbox is optional, at 3 / 5.
- **Review hours:** cost plans for every record being reviewed, at 12 / 24 hours a month for 44 records. That matches legal's round-2 reading for model-graded claims. Code-decided claims are excluded, so a coding-only A v1 needs review for disputes only.

**How A and B compare on the build**
- **The proof engine:** A builds it first, alone. B builds the same engine later.
- **What B gets free:** the shell, accounts, cost caps, voice loop, and Tom as a daily user. A gets only patterns.
- **Children:** A has none. B keeps 12-10's child gate, and the adults-only `published_claim` table keeps the niece out of any record.
- **Money:** A's fixed cost is $6 to $31 a month. At 20 sessions it runs about $13 to $60 (cost), so the high case breaks the $25 limit. B stays inside it.

**Quick choices that would block later versions** (in addition to 12-10's list)
- Letting the examiner model write the verdict. Changing that later means re-judging every old result.
- Dropping `verdict_source`. Self-marked answers can then never be told apart from answers code checked.
- Building published claims as a view over learning data instead of their own table. A child's history could then leak into a shared view.
- Storing only a score without the evidence bundle. Badges can't be exported later, and disputes can't be reviewed.

### Build risks

The learning app's risks are unchanged from 12-10: wrong verdicts reaching the child, too many "can't check" answers, voice lag, limits on hands-free use, waiting, homework swallowing the project, and upkeep. New for proof:

1. **False passes are the expensive failure.** A few dozen calibration people can't show a low false-pass rate (A2). Records say what was and wasn't checked.
2. **Unproctored tests can be beaten.** With biometrics ruled out, "identity not checked" is permanent until a lawyer clears an ID vendor. Readers may discount the record for that reason, and that is a market risk, not a code fix.
3. **Review load.** Every shared model-graded record needs a qualified reviewer before it is issued (legal, round 2), and Tom is qualified only in some skills. Code-decided claims avoid this, which favours coding as the first skill and makes marine-knowledge claims expensive.
4. **Grader drift.** Model updates change verdicts. Pin model versions, version the rubrics, and rerun the calibration set before any change.
5. **Speech errors turn into false fails.** The 12-10 read-back rule applies, and typing is always offered.
6. **Holding transcripts is a liability.** A breach exposes interview recordings (competition cites Mercor's 2026 breach). Keep text, not audio, and set an end date for private "not yet" results.
7. **Scope creep in A:** employer portals, applicant-tracking integrations, more skills. One skill until A0 and A1 pass.

### Evidence

Checked 2026-12-15 unless noted. The 12-10 sources are in `../2026-12-10-idea/findings/dev-architect.md` and were not rechecked.

1. [Jev models](https://docs.typesafe.ai/models.md) and [changelog](https://docs.typesafe.ai/changelog.md)
2. [Jev images](https://docs.typesafe.ai/images.md)
3. [Cloudflare Sandbox SDK](https://developers.cloudflare.com/sandbox/), [Containers pricing](https://developers.cloudflare.com/containers/pricing/)
4. [Deepgram pricing](https://deepgram.com/pricing): Nova-3 streaming at $0.0048/min (promotional), Aura-2 at $0.030 per 1,000 characters
5. [Stripe Identity](https://stripe.com/identity)
6. [W3C: the VC 2.0 family is a Recommendation](https://www.w3.org/news/2025/the-verifiable-credentials-2-0-family-of-specifications-is-now-a-w3c-recommendation), [Bitstring Status List v1.0](https://www.w3.org/TR/vc-status-list/)
7. [Open Badges 3.0 specification](https://www.imsglobal.org/spec/ob/v3p0/): only the first 100,000 characters were read
8. [Open Badges 3.0 certification guide](https://www.imsglobal.org/spec/ob/v3p0/cert/), v1.5, 2026-06-15
9. [Workers Web Crypto](https://developers.cloudflare.com/workers/runtime-apis/web-crypto/)
10. [1EdTech certification test system](https://certification.imsglobal.org/certification/verifiable-credentials/org.1edtech.ob.v3p0.testspec), [supplier membership](https://www.1edtech.org/about/membership/supplier)
11. [TestDome on AI cheating](https://www.testdome.com/guide/ai-cheating-coding-assessment), [Built In on AI in interviews](https://builtin.com/articles/ai-job-interview-cheating-debate): vendor and press sources from search summaries
12. `sources/yacht_ai/docs/testing/jev-eval/email_triage-optimization.md`, line 83 (n = 20 attempts)
13. [Anthropic usage policy](https://www.anthropic.com/legal/aup), effective 2026-12-08, read through a summarizing tool. Legal's reading (findings/legal-regulatory.md, N21) is the one to follow
14. [Jev model jaggedness](https://docs.typesafe.ai/model-jaggedness.md)
15. [TypeSafe legal page](https://docs.typesafe.ai/legal.md), [TypeSafe acceptable-use policy](https://typesafe.ai/legal/acceptable-use)
16. `sources/yacht_ai/backend/src/yacht_ai/jev/CLAUDE.reference.md`
17. Teammates' files this run: legal-regulatory.md (the nine-item pack, the biometrics and ADA rows), cost-estimator.md (per-test cost, calibration, hours), contrarian.md (zero proof work in v1), customer-experience.md and competitive-analyst.md (no badges yet; LinkedIn and Indeed shut their tests), portfolio-fit.md (a middle step), pricing-gtm.md (the marine employer trial), moonshot.md (keep-open fields)

### Confidence and gaps

- **High:**
  - Jev's current facts.
  - No proof work in the drill's v1.
  - Open Badges 3.0 fits as a later export.
  - A browser-only test can't stop a second device.
- **Medium:**
  - Sandbox and signing feasibility in Workers (each needs a one-day spike).
  - How far Anthropic's review rule reaches (waiting on legal).
- **Low:**
  - Every build-day figure (no past build record).
  - Whether any reader acts on a record (A0 tests this, not code).
- **Not checked:**
  - Stripe's terms for hiring use, and whether Anthropic's policy also applies through Bedrock.
  - Google's terms for hiring use.
  - The full Open Badges spec.
- **Assumed:**
  - The first proof skill is coding, which code can check.
  - Users are US adults.
  - Non-code skills, such as marine systems, need an expert rubric and more of the human review route (a guess).

### Questions for Tom

1. Who proves a skill first, and in what skill? Coding lets code decide. Marine skills fit your edge but need expert rubrics.
2. Should the test allow AI tools, proving you can deliver with them, or ban them, which can't be enforced without ID checks and webcams that legal rules out for now?
3. Are you content with records that say "identity not checked, unproctored" for as long as no lawyer has cleared an ID vendor?
4. Will you handle disputes yourself, at 10 to 20 minutes each, and in which skills are you a qualified reviewer?
5. Does a proof product get its own budget? A costs $6 to $31 a month before any test, and up to about $60 at 20 sessions.
6. Will you run the concierge test (A0) before any code, after January 1?

### Changed after team review

Round 2, 2026-12-15.

| Topic | Round 1 | Now | From |
|---|---|---|---|
| Proof work in the drill's v1 | Six data-model rules, 2 to 3 hours, plus an optional hash chain | Six column-and-rule changes, about 2 build hours. No new tables, no session mode, and no hash chain unless Tom rules drill history counts as proof. (I briefly conceded to zero; contrarian then accepted the rules with this cap, and moonshot asked to keep them) | contrarian (message, round 2); moonshot (message); legal-regulatory.md |
| Identity checks | Stripe Identity (document plus selfie) in A2, with optional webcam snapshots | Out of v1. No face or voice matching, no webcam. Records say "identity not checked, unproctored". An ID vendor only after a lawyer answers the biometrics question. Stripe Identity also lists employment and FCRA uses, and passing ID data to third parties, as unsupported, so a later level 2 needs its written OK or an FCRA-capable vendor | legal-regulatory.md (BIPA, Anthropic's ban on facial recognition, EU Article 5) |
| Assurance levels 0 to 3 | Four levels, with 2 and 3 using Stripe ID and a webcam | Four levels kept, in customer experience's plain words. v1 reaches only 0 (private) and 1 (shareable). 2 and 3 wait for a lawyer. "AI tools allowed" beside coding claims | legal-regulatory.md; customer-experience.md and competition (messages; Duolingo, Mercor, HackerRank Chakra in competitive-analyst.md) |
| Examiner | Not specified | Code enforces one question per turn and picks the case; 15 to 30 seconds of silence before a check-in; calm stock voice; live transcript | customer-experience.md (NYU oral exams, arXiv 2603.18221) |
| Answer modes | Text as a fallback for voice | Voice and typing for every test, extra time, and an accommodation route | legal-regulatory.md (ADA row) |
| Human review | Every issued record reviewed | Unchanged for shared model-graded records: reviewed before issue, pass or "not yet" (the "wholly favorable" exception doesn't cover credentials). **New:** code-decided claims are excluded, and a private record probably isn't covered. Shared claims are therefore split into code-decided (no review) and model-graded (reviewed) | legal (message and legal-regulatory.md, round 2, full policy PDF) |
| Shared record | One schema, with the six rules in the learning tables | A separate `published_claim` table, adult profiles only, each item published explicitly. Positive-only display, and no employer accounts, search or export | legal-regulatory.md (wrong-record and minors rows; pack item 8) |
| Signed badges | Open Badges 3.0 in A1 | A later export (A2, or on request). The evidence page and its hash come first | customer-experience.md (no badges or wallets yet); competitive-analyst.md (free issuers exist) |
| Per-session cost | $0.35 to $2.95 for 30 minutes, including ID | Cost's final $0.15 / $0.85 text / $1.17 voice for 20 minutes, no ID. (Mine is $0.35 / $1.45 at 30 minutes; test length is the only difference) | cost-estimator.md; legal-regulatory.md |
| Calibration | 20 to 30 people of known skill before strangers | Cost's 40 hand-graded transcripts before outside testers. Known-skill people move to A2, before employers rely on records | cost-estimator.md |
| A's build days | A1 to A3: 14 / 24 | A v1 (A0 + A1): 7 / 12.5. The known-skill study, badges, ID and employer view move to v2 (about 8 / 14) | cost (final message) |
| B's build days | B1 to B3: 12 / 20 (including a sandbox for coding practice) | Private (B1 and B2): 6 / 11. With sharing: 7 / 13. The coding-practice sandbox is a learning feature, not proof | cost-estimator.md; portfolio-fit.md (a cheaper middle step: self-shared links) |
| A's accounts | Supabase Pro required | D1 with magic-link sign-in for v1. Supabase Pro only at public launch | cost-estimator.md (asked whether it is required) |
| Code runner | Cloudflare Sandbox only | Cloudflare Sandbox first (no model in the loop), with Anthropic code execution as the fallback | cost-estimator.md |

**Final settlement (round 2):**
- **The drill's v1 carries B0: the six column-and-rule changes agreed with moonshot and contrarian** (no new tables, no hash chain, no session mode, about 2 build hours). It is not zero proof work. My brief "zero" message to contrarian and moonshot was superseded the same round, and both accepted B0 with contrarian's cap.
- **Legal's final answer:** every shared AI-graded record is reviewed by a qualified person before it is issued, pass or "not yet". A private record needs only the AI disclosure. Code-checked records (a fixed rule, no model judgment) need no review in any case. **Later answer from legal:** a code-decided claim probably fits the exclusion (legal's reading; worth confirming with Anthropic), but only if all four conditions hold:
  1. Tasks and hidden tests come from pre-approved templates, and the model never writes, edits or picks them.
  2. Nothing the model says can change the verdict, end the session early or change the difficulty.
  3. The shared transcript carries no assessment written by the model (no "explained clearly", no summaries, no labels).
  4. The AI disclosure appears at the start of the session.

  If all four hold, a coding-only A v1 needs review only for disputes. The ADA typed path, honest wording and the stage-2 rules still apply.
- **ID:** Stripe Identity bars employment and FCRA uses, so it is out. Any later 1:1 ID check is done by the vendor, under BIPA and the vendor's terms. ID images and selfies are never sent to Claude (legal).
