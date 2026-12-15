## Customer experience lead

### Bottom line

Choose B: keep a private "what I can do" page for Tom's own learning, and run one shared 10-person reader test (agreed with pricing and contrarian below) before building any conversation test. In either direction proof is lost with the person reading the record, not the person proving: LinkedIn retired its skill badges because hirers wanted examples of applied skill [P1], and under A that cold start is the whole product on day one.

### Customer journey (numbered moments with drop-off risks)

**What A and B change.** Tom's mornings and the niece's journey are **unchanged from 12-10** under B, because the learning app comes first exactly as planned. Under A they are not in v1 at all: learning only supports proof, so the first user is a stranger proving a skill. Two new journeys are added for both directions: the person proving a skill and the person reading the record. Risk ratings are my judgment.

**Who I assumed the first users are** (the brief leaves this open):
- **A:** an adult job seeker proving a coding skill, the "proficient in Python" case from T-376. Tom isn't job hunting, so he can test the flow but can't be its customer.
- **B:** Tom, then other adults. The proof side stays adults-only in both directions. The niece's progress goes to her parent and nowhere else (unchanged from 12-10: "Your parent can see your work here").

**Tom, mornings, and the niece:** unchanged from 12-10 under B and absent under A. The 12-10 file has the full steps: `/home/tommybrokkr/Dev/ideas/runs/interest-learning/2026-12-10-idea/findings/customer-experience.md`. In short, Tom's hardest moment is the second morning, when his thumb heads for the feed. The niece's is being stuck and getting another question.

**One change under B:** in 12-10, coding answers are self-marked, with Jev grading in the background. Under B, those self-marks can't count as "mastery shown while learning". Only items that code checked (the math drill) or that a conversation test graded can go on a record. Otherwise the record says "Loops: 10 of 10" because Tom said so.

---

**The person proving a skill (direction A, and B's later version)**

1. **Hears about it.** Under A it reaches a job seeker who is anxious, busy and already put off by AI screening. In Greenhouse's 2026 survey, 38% had pulled out of a hiring process that included an AI interview [P3]. Under B, Tom sees a line in his own app after a few weeks of mornings. *Risk: A high, B low.*
2. **Picks the claim.** "I can read and fix Python", not "Python". *Risk: medium.* A blank skill box leads to claims too broad to test in 20 minutes. Offer a short fixed list of claims, each with "what this checks" and "what this doesn't check".
3. **Setup.** Mic check, then camera, then ID. *Risk: A high, B medium.*
   - Mercor's AI interview asks for a mic check and sometimes the whole screen, recommends a quiet room and headphones, and some of its interviews need a computer rather than a phone [P4].
   - Each extra check costs people. Identity matters more under A, because A sells trust to a stranger. Under B the record can honestly say "taken at home, recorded, no ID check".
   - From 12-10: the iPhone home-screen app asks for the mic at every launch. The proof test should run in a desktop or Safari tab, not the home-screen app (inferred from the 12-10 bug).
   - **Typing is offered on the first screen, next to speaking, as an equal choice.** Legal: a voice-only test can screen out people with speech impairments under the ADA (`findings/legal-regulatory.md`). It also gets around misheard answers.
   - **One notice screen before the test:** "An AI asks the questions and grades your answers, and it can be wrong. A person checks before anything goes on your record. You can dispute any result." It also says what is kept and who can see it (legal's items 3 and 6). Greenhouse found that 70% of candidates were not clearly told about AI before their last AI interview [P3], so saying it up front is a chance to stand out, not friction.
4. **The conversation test.** About 20 to 30 minutes of talk, the AI asking follow-up questions. *Risk: highest for the prover.* NYU Stern ran voice-AI oral exams for 73 students over two terms [P5]:
   - 83% in the first term and 63% in the second found it more stressful than a written exam.
   - The top complaint was the AI asking three or four questions at once. One student said it "kept asking 3 to 4 questions at the same time, despite me asking it to slow down."
   - A 5-second silence check ("Are you there?") broke people's thinking. A cloned professor's voice felt "mean".
   - Still, 66% to 70% agreed it "tested my actual understanding", and after the fixes the share calling the AI a fair evaluator rose from 33% to 56%.
   - **For coding claims, I'd allow AI tools** (dev's option; Tom's ruling). The prover stops worrying about being suspected, and the reader's question "could they have used AI?" is answered on the page. HackerRank's Chakra interviewer allows an assistant and reports 70% to 80% fewer suspicious-activity flags (`findings/competitive-analyst.md` P5). The claim then reads "can deliver tested code with AI tools and explain it". For knowledge claims, such as marine systems or seamanship, tools stay out, and the assurance level on the record says what was controlled.
5. **"Submitted for review", then the result.** *Risk: high.*
   - **The wait.** Legal reads Anthropic's usage policy (effective 2026-12-08) as requiring a qualified person to review every AI-graded record before it is shared, and says the "wholly favorable" exception doesn't cover credentials. So there is no instant verdict. A wait with no end in sight is where an anxious job seeker gives up (inferred).
     - The last screen says "Done. A person checks every result before it goes on your record. You'll hear by [date]". The date is a promise Tom can keep, for example 2 working days (my guess).
     - The person gets their own transcript straight away, unlike Mercor [P4].
     - They get an email when the result is ready.
     - Code-checked drill items stay instant, because no AI grades them.
   - **The result itself.** If a stranger gets "failed" from an AI, they leave and say so.
     - Tom's word is a *positive* record, so an attempt that falls short is private. It reads "Not yet. Here's what tripped you up", with a retake date and a "Dispute this" button that goes to a person. It never appears on the record.
     - **The method does appear**, in legal's line: "Retakes allowed after a cooldown; attempts aren't shown." That answers the reader's "retook it until lucky?" doubt honestly without listing failures. Legal says it also settles contrarian's objection.
6. **Sees their own record.** *Risk: medium.* Mercor doesn't give candidates their own recordings or transcripts [P4]. Here the person sees everything the reader will see, before anyone else does, and approves it. If the page has a single wrong line about them, they won't share it.
7. **Shares it.** Pasted into a resume, a LinkedIn post or an application form. *Risk: high under A.* Forms don't have a field for it, and the person has to believe the link helps more than it looks odd (inferred).
8. **Waits for a reader to act.** *Risk: highest in direction A, and outside the product's control.* Without a hiring manager on the other end, steps 1 to 7 were for nothing.
9. **Third use.** A second skill, or a refresh before it expires. *Risk: A high, B low.* Job seekers prove a skill when they're looking and stop once they're hired, so use under A is episodic (inferred). Under B, the record grows every morning without an extra step, which makes it a reason to come back, much like the 12-10 "drill mornings this week" line.

**The person reading the record (direction A on day one; B only once Tom shares)**

1. **Sees a link** in a resume, application or message. *Risk: high.* Ladders' 2018 eye-tracking study puts the first look at a resume at 7.4 seconds [P2]. The study's rigor is questioned, but the order of magnitude is the point.
2. **Clicks it, or doesn't.** *Risk: highest for the reader.* An unknown link from an unknown site looks like risk, not proof (inferred). LinkedIn, which owned both the profile and the badge, still retired Skill Assessments [P1]. Its 2026 replacement verifies AI skills from real tool use and shows them on the profile (`findings/competitive-analyst.md` P9). So when a record leaves the app, it should go where readers already look: an Open Badge the person posts to their own profile (dev's format). A link that sends people to Tom's site would be a backup, not the main route.
3. **Reads the page in seconds.** *Risk: high.* "Verified by AI" alone doesn't earn trust, and legal says not to use "verified" or "certified" at all (FTC Workado order, `findings/legal-regulatory.md`). In Gartner's 2025 survey only 26% of applicants trusted AI to evaluate them fairly [P6]. The hirers' side of that trust isn't measured here (a gap; competition found no survey of it either). The page must answer "checked how?" above the fold:
   - the claim in one line, with "AI tools allowed" if they were
   - "Proved to an AI in a live conversation on [date]"
   - dev's assurance level in plain words (see Refinements)
   - the attempt count
   - two or three short quotes of the person's own answers
   - what wasn't checked
   - a link to check the badge's signature
4. **Asks "could they have cheated?"** *Risk: high.* In a Blind survey reported by Built In, 20% of US workers said they had secretly used AI during job interviews in 2025 [P7]. Google added at least one in-person round [P7]. NYU's paper says follow-up questions make rehearsed answers hard to keep up, but live AI coaching and a helper off-camera can't be fully stopped [P5]. The honest page says exactly that, rather than "cheat-proof".
5. **Acts on it:** calls the person, skips a screen, or asks for a working interview. *Risk: medium.* Without this step, nobody in the market has bought anything. CodeSignal lets candidates reuse a score, but some employers refuse shared or unproctored results [P8].
6. **Next time, looks for it or asks for it.** Only at this point does the reader become a customer. *Risk: high, and unproven for any AI-verified record.*

**Marine readers in Tom's network.** Yards and dealers already have proof they trust: ABYC certification, which needs an exam plus two years' experience and is renewed every five years for $275 to $595 [P9], and paid working interviews. One MRAA case study describes a week-long "wrenching interview" [P10]. A conversation can check what a tech knows, such as corrosion or fuel systems, but not their hands. A yard manager's question is "can they wrench?" Those are my words for the trade, inferred and not quoted from a yard. For physical trades, an AI record would sit in front of the working interview, not replace it.

### Refinements by version

**One shared reader test, for either direction** (agreed with pricing and contrarian in round 2; it merges their tests, mine, dev's A0, cost's and fit's)

| Part | Detail |
|---|---|
| When | After Jan 1. If the readers are marine contacts, it also waits until yacht-ai has had its ask (12-10 rulings). Fit adds a third condition: only if Tom says he wants a business, or wants to know whether proof is worth more than a private page |
| Step 1: the record | Tom takes one 20-minute test himself, typed or spoken, with Claude and a written rubric, on a claim his readers hire for. He makes one record page by hand in the format below. No code. About 4 to 10 of Tom's hours (cost's range) |
| Step 1: 10 readers | 10 people who hired in the past 12 months, in a mix Tom chooses. Ten, so that three polite friends can't pass it (contrarian). For each one: (a) ask about their last hire and how they checked that person's skills (contrarian, moonshot). (b) Show the page for 10 seconds and ask "What does this tell you?" before explaining anything. This is the real reading condition [P2], and my addition. (c) "Which step of your process would you skip or speed up for this?" (contrarian). (d) "Would you pay $25 for one on your next candidate?" (pricing's final price). Asked, not charged, because employers paying is legal's stage 2 |
| Pass | 3 of 10 name a specific step, AND 2 say yes to $25, both confirmed by follow-up email. **The marine version adds moonshot's filter:** 6 of 10 name a costly bad hire caused by a false skill claim |
| Stop | Most say "we'd still test them", or "send me people, not records" (pricing's stop). Then drop A and keep B's page private |
| Side check | A second person tries to pass the same test with AI help off-screen (contrarian). The result goes on the page as a stated limit. It is also a gate before any proof code is built: if they pass easily, nothing is built until there is a defence |
| Step 2 | Only after a pass: pricing's pilot. Within 8 weeks, 5 employers send a candidate, 2 commit in writing to $25, and 7 of 10 candidates finish and share. **No employer pays until a lawyer has answered legal's FCRA question.** Confirmed by pricing in its final message |

**Direction A: proof first.** Shown so Tom can compare the two. I don't recommend it.

| Version | What | Why |
|---|---|---|
| A0 | The reader test above | The reader is the drop-off no build fixes |
| A1 | One claim, one conversation test (typed or spoken), one record page, a dispute button, and a person reviewing every record before it is issued. No ID check, and the page says so (level 1) | Smallest thing a stranger can finish. Dev: 9 to 15 build days |
| A2 | ID check through a vendor, with no face matching of our own (legal: BIPA), recording, and levels 2 and 3 | Only once readers in A0 ask for them |

**Direction B: proof later.** Recommended.

| Version | What | Drop-off it fixes |
|---|---|---|
| v1 (drill) | Unchanged from 12-10, plus dev's six data-model rules (B0, about 2 to 3 build hours). No record page yet | Nothing visible. It avoids losing history |
| v3 (coding and adults) | **A private "What I can do" page.** It shows code-checked drill results as level 0, "practised in the app", such as "Two-digit times one-digit: 40 in a row, typical answer 3 s, across 23 mornings". Self-marked coding answers appear only as "practised with help". Nothing on this page can be shared. **Gate (moonshot's stage 1b):** if Tom opens it fewer than twice in a month, drop it | Third-morning drop-off: a reason to come back that isn't a streak. Untested (low confidence). Only Tom sees it, so no reader and no hiring law is involved |
| Reader test | The shared test above, using a test Tom takes himself | Tests the reader before building the test |
| Later: proof version | Conversation test for skills learned elsewhere (dev's B3). Records leave the app only as an Open Badge the person posts themselves. Only level 1 and above can be shared | Only if the reader test passes |

**The conversation test, whichever direction builds it** (NYU's fixes [P5], plus legal's and dev's must-haves)
- **Typed or spoken, chosen on the first screen** (legal: ADA).
- **A notice before it starts:** an AI asks and grades, it can be wrong, a person checks, you can dispute, and here is what's kept (legal).
- One question per turn. Code checks each AI turn and splits stacked questions.
- At least 15 seconds of silence before any check-in, and 30 is better. The check-in says "Take your time", not "Are you there?"
- A calm stock voice and a live transcript on screen.
- Code picks the questions at random from an approved bank, not the model. The NYU agent picked the same case in 6 of 7 exams in one week.
- Separate graders, with code deciding where it can (dev). **A qualified person reviews every AI-graded record before it is shared.** Legal confirmed this in round 2: the "wholly favorable" exception doesn't cover credentials. The prover sees "submitted for review" and a promised date, not an instant verdict.
- No video is recorded, so Illinois's AI Video Interview Act doesn't apply (legal).
- AI tools allowed for coding claims, if Tom agrees (see journey step 4).
- Under 20 minutes. Saying "Next question" moves on, with no penalty. Cost prices a test at about 20 minutes and 15 exchanges, so this matches.

**The record page** (both directions)
- The claim, with "AI tools allowed" if they were.
- "Proved to an AI in a live conversation on [date]". Never "verified" or "certified" (legal).
- **The assurance level in plain words** (dev's 0 to 3):
  - 0, "practised in the app" (private page only)
  - 1, "tested, identity not checked"
  - 2, "tested, ID checked"
  - 3, "tested, ID checked, recorded, reviewed by a person"
  - **In the first version, only levels 0 (private) and 1 can appear.** Levels 2 and 3 wait until a lawyer clears an ID vendor, because legal rules out selfie ID matching until then (dev, round 2).
- "Retakes allowed after a cooldown; attempts aren't shown." (legal's wording)
- Two or three quotes of the person's own words, which they approved.
- "Not checked:" one line, including the side-check result if there is one.
- Valid for 12 months (my guess).
- No failures, scores or percentiles.

**What to leave out of v1, in both directions.** Each of these adds steps without adding value now:
- badges with artwork, blockchain, or exporting to badge wallets (export waits for the proof version)
- scores and rankings against other people
- an employer dashboard, search, or links into hiring software (legal: this is what turns it into a consumer reporting agency)
- a large catalogue of skills
- ID scans under B, and face or voice matching of our own in either direction (legal: BIPA)
- proctoring software that locks the screen or watches the webcam
- anything a child appears on

The 12-10 cut list still stands for the learning side (unchanged from 12-10).

### The moment worth telling a friend about

**For the prover. This only exists once there is a conversation test: A1, or B3 under B.** The record page reads back what they know better than they could have written it, in their own words. For example: "Explained why the dictionary lookup was faster than the list scan, and fixed the off-by-one when asked." The line people repeat is "It wrote down what I actually know, not 'proficient in Python'." The first version of the test delivers it with two or three approved quotes and one "not checked" line on a single page. It doesn't need anyone else to read it.

**Before that, under B, there is no such moment.** Contrarian is right that the v3 private page is a stat ("40 in a row, 3 s"), and nobody tells a friend about a stat. Its job is only to bring Tom back, and moonshot's gate tests that.

**For the reader (A only, unproven):** "I heard them explain it before I called them." Nobody has tested this. The reader test is how to find out.

**Learning side under B:** unchanged from 12-10. "It did her math with her cat" for the niece, held at lower confidence, and for Tom, "I did forty problems before coffee and never looked at my phone." Under B, Tom's version gains a second line after a few weeks: "and now I have a page that shows it."

### Evidence

Learning-side sources [1] to [10] are unchanged from 12-10. See that file.

- P1. LinkedIn retired Skill Assessments, and badges were removed from profiles in 2024. Its help page says hirers find examples of applied skills increasingly valuable. Read through a search summary. [LinkedIn Help](https://www.linkedin.com/help/learning/answer/a1690529)
- P2. 7.4 seconds for a first resume screen. Ladders, 2018, self-interested and its method is questioned. [HR Dive](https://www.hrdive.com/news/eye-tracking-study-shows-recruiters-look-at-resumes-for-7-seconds/541582/), [ERE critique](https://www.ere.net/articles/is-the-6-second-resume-scan-a-myth)
- P3. Greenhouse 2026 Candidate AI Interview Report, 2,950 job seekers in five countries. Opened.
  - 63% have had an AI interview.
  - 38% have withdrawn from a process that included one.
  - 46% want the option of a human interview, and 38% want a person to review the AI's output.
  - 51% never got an outcome.

  Greenhouse sells hiring software. [Greenhouse](https://www.greenhouse.com/blog/2026-candidate-ai-interview-report)
- P4. Mercor's own help page, opened:
  - about 20 minutes, with a mic check
  - some interviews need a computer
  - three retakes in total, and hiring managers see the count
  - one result reused across applications
  - candidates don't get their recordings or transcripts

  [Mercor docs](https://talent.docs.mercor.com/support/ai-interview.md)
- P5. NYU Stern voice-AI oral exams, 73 students over two terms. Opened, first 100k characters only. It covers the stress figures, question stacking, silence timeouts, the voice, three graders (agreement α 0.86 to 0.90) and about $0.42 a student in the first term. [arXiv 2603.18221](https://arxiv.org/html/2603.18221)
- P6. Gartner, 26% of 3,290 applicants trust AI to evaluate them fairly. The press page refused me (403), so this comes from the search excerpt. [Gartner](https://www.gartner.com/en/newsroom/press-releases/2025-07-31-gartner-survey-shows-just-26-percent-of-job-applicants-trust-ai-will-fairly-evaluate-them)
- P7. Cheating tools and the return of in-person rounds, from search summaries. The 20% figure is a Blind survey. [Built In](https://builtin.com/articles/ai-job-interview-cheating-debate), [TechSpot](https://www.techspot.com/news/109060-face-face-interviews-making-comeback-age-ai-hiring.html)
- P8. CodeSignal score sharing: the support page confirms sharing exists. That some employers refuse shared or unproctored results comes from third-party and Blind posts. [CodeSignal support](https://support.codesignal.com/hc/en-us/articles/360040380533), [PracHub](https://prachub.com/resources/can-companies-reuse-your-codesignal-score-sharing-retakes-expiration-and-company-rules)
- P9. ABYC: exam plus two years' experience, valid five years, recertification $275 for members and $595 otherwise. From a search summary of ABYC pages. [ABYC](https://abycinc.org/events/certification-courses/re-certification/)
- P10. MRAA case study, week-long paid working interviews at Colorado Boat Center. From a search summary. [MRAA PDF](https://mraa.com/wp-content/uploads/2022/08/combatingalocaletechshortage.pdf)

Also relevant: Accredible (a vendor) reports that 75% of 502 HR leaders find skills easier to verify with a digital credential. The independent Northeastern survey of 1,250 hiring managers (2024) found that unfamiliarity and distrust hold micro-credentials back. Both come from search summaries. [Accredible](https://www.accredible.com/reports/2025-state-of-credentialing-report), [Northeastern](https://cps.northeastern.edu/wp-content/uploads/2024/08/NU_MicrocredentialsSummaryReport_08-21-2024.pdf)

**Whose words I used**
- "Proficient in Python" and "positive record" are Tom's (T-376).
- "Tested my actual understanding" and "Make it less mean" are NYU students [P5].
- "OA" and "AI interview" are what tech candidates call these steps on Blind and LeetCode (seen in search results).
- "Wrenching interview" is the MRAA case study's phrase [P10].
- "Can they wrench?" and "tickets" are my paraphrase of the trades, not quotes.

### Confidence and gaps

- **High:** AI conversation tests are stressful and fixable in known ways (NYU). Candidates are wary of AI screening (Greenhouse, Gartner).
- **Medium:** the reader is the bigger drop-off. LinkedIn's retirement is strong evidence, but I have no direct survey of how hirers treat an AI-verified record.
- **Low:** that a private record brings Tom back on the third morning. It is inferred and untested.
- **Not done:**
  - No hiring manager or yard was asked.
  - I didn't try Mercor, micro1 or CodeSignal hands-on.
  - I didn't read the last third of the NYU paper.
  - No Reddit or Hull Truth threads on AI-verified skills turned up in my searches.
- **Direction A has no children in it,** as context.md expected. B keeps the niece entirely off the proof side.

### Questions for Tom

1. Who would you most want to read your record: a tech hiring manager, a yard or dealer, or just you? That decides who gets the reader test.
2. After Jan 1, would you take one 20-minute test yourself and show the page to 10 people who hire, before any proof code is written?
3. "Positive record": failed attempts stay private, and the page says "Retakes allowed after a cooldown; attempts aren't shown" (legal's line). Is that what you meant by positive?
3a. A person must review every AI-graded record before it is shared. Who reviews, and what turnaround can you promise (I guessed 2 working days)?
4. Under B, may self-marked coding answers appear only as "practised with help", and never on anything shared?
5. For coding tests, should AI tools be allowed, with the record saying so? I say yes. Dev asks the same question.
6. For marine trades, should a record ever claim a hands-on skill, or only knowledge, with the working interview left to the yard?

### Changed after team review

1. **Legal's must-haves are in the journey and the test design:**
   - typed or spoken, chosen on the first screen (ADA)
   - a notice that an AI grades and can be wrong
   - a "Dispute this" button that goes to a person
   - passes only on the record
   - "proved to an AI in a live conversation on [date]" in place of "verified"
   - "practised with help" kept apart from tested items

   My "Verified by AI" wording and "verify link" are gone.
2. **Dev's 0 to 3 assurance level is on every record,** in plain words. It replaces my free-text "how it was checked". Level 0, practice, stays on the private page. Dev added a limit: the first version shows only levels 0 and 1, because levels 2 and 3 need an ID vendor cleared by a lawyer. Dev has also adopted the four NYU examiner rules and the "AI tools allowed" label for coding claims, and recommends it to Tom.
3. **Practice is never shown as proof,** from contrarian and legal. In round 1 my B page called code-checked drill items "shown". They are now "practised in the app" (level 0) and stay private. Only level 1 and above can be shared.
4. **Attempts: the method is shown, not the count.** In round 1 I kept attempts off the record. Mid-review I moved to showing the count, as contrarian proposed. Legal then found no rule requiring failed attempts on a self-shared record. What must not mislead is the method, so the page says "Retakes allowed after a cooldown; attempts aren't shown." Legal says this settles contrarian's objection. In a later answer, legal also allowed an exact count on three conditions. The person must see it before sharing, and retakes caused by technical faults or accommodations must be left out, so the count doesn't penalise disability under the ADA. I keep the method line as the default because it is simpler and fits "positive record". The count is Tom's option (question 3).
5. **A person reviews every AI-graded record before it is shared,** confirmed by legal: Anthropic's usage policy (effective 2026-12-08) has a "wholly favorable" exception that doesn't cover credentials. In round 1 I had review only for split verdicts. This changes the journey: step 5 is now "submitted for review" with a promised date, the person's own transcript at once, and an email when done. Code-checked drill items stay instant. This rules out the dispute-only review pricing cited for $25; I've told pricing.
5a. **NYC and Illinois, from legal:** a self-started record sits outside NYC Local Law 144 unless an employer uses a pass, score or label to substantially assist screening. The page's no-score design lowers that risk further. Recording no video keeps the test outside Illinois's AI Video Interview Act.
6. **AI tools allowed for coding claims,** my answer to dev's option, backed by HackerRank's Chakra (competition's P5). Tom's ruling.
7. **Records leave as a self-posted Open Badge,** not a link to Tom's site. Legal confirmed this is stage 1, and cleaner than a link on Tom's site. With no fee from anyone, Tom isn't a consumer reporting agency, and the AI-hiring rules put their duties on employers. Each AI-graded record still needs a qualified person's review before it is issued as a badge; code-checked items are exempt. This follows competition's finding that LinkedIn now verifies AI skills from real tool use and shows them on the profile, where readers already look. Legal is asked whether this keeps it at stage 1.
8. **One reader test, not five, agreed with pricing and contrarian.**
   - From 5 readers to 10 who hired in the past year (both).
   - Ask about their last hire first (contrarian).
   - Pass: 3 of 10 name a step AND 2 would pay $25, both confirmed by follow-up email. The price went from $25 to $50 and back to $25 during the review; pricing confirmed $25 as final.
   - Sample: 10 who hired in the past 12 months, mix chosen by Tom. The marine version adds moonshot's filter: 6 of 10 name a costly bad hire caused by a false skill claim.
   - Pricing's stop rule, moonshot's question and dev's no-code record.
   - My addition is the 10-second first look.
   - Step 2 is pricing's candidate pilot, confirmed by pricing, with no employer paying until a lawyer answers the FCRA question. Contrarian once told me it was dropped. Pricing's final text keeps it.
   - The cheating side check is both a limit stated on the page and a gate before any build (contrarian).
9. **The "moment" is scoped to the conversation test (A1 or B3),** from contrarian. Before it exists, B's private page is a stat with no moment, and it has moonshot's gate: dropped if Tom opens it fewer than twice in a month.
10. **Primary pages confirmed by competition:** Mercor's interview terms and LinkedIn's retirement, both opened. That some employers refuse shared CodeSignal scores still rests on third-party posts.
11. **Leave-outs extended:** no face or voice matching and no webcam proctoring (legal: BIPA and Anthropic's ban on facial recognition), and no employer search (legal: consumer reporting agency risk).
12. **Confirmed, not changed:** pricing, fit, moonshot, competition and contrarian all choose B, or "don't build" with B parked. Dev's six data-model rules fit B's v1 at about 2 to 3 build hours, which matches my "log it now, show it later".
