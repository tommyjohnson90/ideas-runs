## Development architect

### Bottom line

Buildable for $10 to $32 a month for two adults and one child, held at $25 by per-person caps, if it ships in order: phone test, Tom's voice math drill, then checked practice for the niece or Tom's coding quizzes, and homework photos last. Code rather than a model decides what is correct, and since homework can't be promised error-free, the app marks only what it has checked and says so when it can't.

### Architecture for v1

The brief says v1 is everything. I keep every must-have but release in order (see Version split), because Tom's drill needs no child data and no correctness judgment from a model, while homework needs both.

**Components**

| Part | Choice | Why |
|---|---|---|
| App | Web app opened in a Safari tab, static React, one screen for the drill | A Home Screen app asks for the mic on every launch, and opening one can reset the permission saved in Safari [1]. The drill must also never change URL |
| API | One Cloudflare Worker, paid plan ($5/month) from release 1 | The free plan allows 10 ms CPU per request [2], too tight for algebra checks |
| Database | Cloudflare D1 | Departs from Tom's usual Supabase. Supabase Free pauses after a week idle, has no backups and allows 2 active projects; Pro starts at $25, the whole budget [3]. D1 restores to any minute in the last 30 days on the paid plan [4] |
| Math checker (release 3b) | SymPy in a Python Worker | SymPy 1.14.0 ships with Pyodide [5], and Cloudflare supports Pyodide packages, though it calls the WebAssembly package work early-stage [6]. Prove it before starting 3b; fallback is SymPy in the browser |
| Speech to text (adults only in v1) | Workers AI: Whisper turbo or Deepgram Nova-3, picked by test | Cloudflare deletes inputs after the response and doesn't train on them [7] |
| Speech out | The phone's built-in voice | Free. Upgrade only if Tom dislikes it |
| Language models, niece (3b only) | Claude 5.5, called directly from Anthropic | Legal's ruling: OpenRouter's terms say 18+. This is not zero retention: Anthropic deletes within 30 days and can keep flagged content up to 2 years (legal) |
| Language models, adults | Claude 5.5 through OpenRouter, zero retention on, Amazon Bedrock as the only allowed provider | With zero retention on, OpenRouter offers Claude 5.5 only through Google Vertex or Bedrock [8]. Leaving Google in would risk the age rule we are avoiding |
| Coding bank checks and background grading (adults only) | Jev 1.14, pinned as `jev-1.14.0` | See "Where Jev fits" |
| Saved data | On the server, not only on the phone | Safari can clear a site's saved data after about a week without a visit (from memory, not checked) |
| Sign-in | One-time enrolment code per device, issued by Tom, typed in the app | No email or password for a child |

**Data model sketch**

- `profile` (nickname, is_child, guardian_profile_id, consent (who, when, form version), interests[], format_prefs[]). Store format preferences (more pictures, more talking), not a "learning style" label, so the app doesn't depend on that theory.
- `skill`, `problem_template` (generator, solver, strategies, version), `item` (question, answer key, source quote, status: draft / approved / pulled).
- `attempt` (item, what was heard, parsed answer, verdict, **verdict_source**: code / key / self / unsure, checker_version, hints used, response time, plain or interest version).
- `session` (start, active minutes, prompted or not, reason if a morning was lost to a bug or cap), `incident` (disputed or wrong verdicts), `model_call` (user, purpose, cost).
- Photos and audio are never written to storage. The photo is cropped and stripped of location data on the phone, then dropped once the typed problem is confirmed or she leaves the page. The screen says "We don't keep your photo", not "Photo deleted", because Anthropic may hold it for up to 30 days (legal). Request bodies stay out of the logs.
- End dates for the niece's data (legal's): tutoring text and saved problems, 30 days. Scores and attempts, when the test ends unless her parent renews, or after 90 days unused. Her parent can delete everything sooner. Database restore can bring deleted records back for up to 30 days, so the consent form says so. Wrong-verdict records are kept without a link to her profile.

**How answers and methods get validated**

One rule for math: a verdict is *correct*, *incorrect* or *can't check*. Only code can issue the first two, and the tutor model is given the verdict and can't change it. Spoken coding answers are the exception: Tom marks himself against an approved answer.

*1. Mental math (no model decides anything)*
1. Code generates the problem from a template and computes the answer in exact fractions.
2. Each template carries one to three strategies written as code ("48 x 5: half of 48 x 10"). Every step is evaluated, and tests run each template over thousands of random inputs to confirm every strategy lands on the answer.
3. Speech is the real risk. Code turns the transcript into a number. If it parses to nothing, or to a sound-alike of the right answer (15/50, 13/30), the app reads it back ("did you say fifty?") instead of marking it. "No, I said..." always reopens it.
4. Never pass the expected answer to the speech model as a hint; it would hear what we want.

*2. Coding concepts (a fixed, approved bank; no live question writing)*
1. Claude drafts questions offline from official docs. Each key point stores the passage it came from.
2. "What does this print?" answers come from running the code, not from a model.
3. Jev checks each key point against its passage (supports / contradicts / says nothing). Anything but a clear "supports" is dropped.
4. Tom approves in batches, about 100 questions to start.
5. At run time the app shows the model answer and Tom marks himself.
6. In the background Jev answers one yes/no question per key point ("Does the learner's answer state that X?"), starting from TypeSafe's suggested thresholds: above 0.7 counts, below 0.3 doesn't [9]. Its grades are used only once they match Tom's.

*3. Homework (math that can be checked; anything else is declined)*

Release 3a avoids this. Cat practice uses code templates like the drill's, with hints written ahead and reviewed by an adult. She types numbers and taps, and no model runs at all. The steps below are for 3b, homework photos.

1. **Read:** Claude turns the photo into typed text. The learner or an adult confirms "is this your problem?" before anything else runs.
2. **Solve:** two separate model runs each write the problem as a structured expression, and SymPy computes both. They must match each other and the models' own worked answers. A mismatch escalates once to Opus, then becomes "can't check" (wording below).
3. **Rework around interests:** a fresh model call sees only the cat version and writes its expression. It must use the same numbers and method as the original and give the same answer. The original stays pinned on screen, and if the check fails she sees only that.
4. **Method:** the solution is a list of steps, and SymPy checks that each follows from the last. The method must also be on a short approved list for that skill, and the child can photograph the class example so the app follows the school's method.
5. **Child's step:** parsed and checked the same way. A right answer with an unreadable or invalid step gets "show me how you got there", not praise.
6. **When she is stuck:** her try first, then one question, then a direct hint, then a worked *similar* problem. A "Just show me one" button skips to the last step. The similar problem comes from a code template, so it is already checked.
7. **Speed:** the solves start on the first reading while she confirms it, and restart if she edits it. Nothing is shown until the checks finish. Whether that stays under 5 seconds is unmeasured.
8. **If she types something worrying** (legal): the lesson stops, a fixed message suggests a trusted adult, and her parent's screen shows a flag.
9. **Before any tutor message is shown:** code checks every equation in it and blocks the final answer. On failure it retries once, then uses a pre-written hint.

**When the app can't check** (customer experience's screen): "I can't check this one, so I won't guess. That's not you, it's me. Your problem is still here, just as your teacher wrote it." The buttons are "Check what I read", "Try a similar one I can check" (only when a checked template exists for that skill) and "Save it for a grown-up". It gives no hints and no cat version for that problem, because either could teach a wrong method.

**What we can and can't promise.** For the drill, zero wrong answer keys is a fair standard, because code makes the problem and the answer. For homework, zero wrong answers can't be promised. The honest promise is "we only mark what we have checked".

**What this does not catch:** SymPy proves the algebra, not that the problem was understood. Two runs of the same model family can misread a word problem the same way. Diagrams are the weakest case, so v1 takes geometry only when the measurements are written as text. Published results show why a model shouldn't diagnose alone: one GPT-4 study on middle-school algebra misconceptions reported precision and recall of about 0.53 across all topics and about 0.75 within a topic, with ratios far lower [10].

**Release gates (thresholds are my proposal unless someone else is named)**
- Drill: 100 of Tom's spoken answers, at least 98% heard right, none marked wrong without a read-back. Automated tests cover every template's answers and strategies.
- Before building 3b: 50 typed problems from openly licensed worksheets through the checker (contrarian's test). Any sure-and-wrong result stops it; more than 10 "can't check" means narrow the scope or stop.
- Homework: 300 problems, 100 photographed and 200 typed, a third with planted wrong answers or methods. Zero wrong verdicts shown; "can't check" is allowed up to 20%. A clean result still allows up to about 3% wrong on photos and 1% overall (95% confidence). The photos are public worksheets written out by adults, not the niece's.
- Live: a "that's wrong" button on every verdict. One confirmed wrong answer or method pulls that topic the same day. Two separate causes within 28 days stops the project (pricing's rule, for Tom to confirm).

**Where Jev fits (docs checked 2026-12-10)**

| Fact | Now |
|---|---|
| Version, price | `jev-1.14.0` (Oct 14, 2026); $0.042 per 1M input tokens, output free [11] |
| Input | Text **and images**. Images need a special header, and the docs say they are not yet ready for production [11][12] |
| Audio | Not accepted [11] |
| Question types | Choice, Score, Noul, and new Box (locates something in an image) [11] |
| Weak spots | Math, counting, multi-step reasoning, date comparison, adversarial text, a lean toward the first option [13] |
| Retention | No fixed period in the data agreement; zero retention is for enterprise customers [14] |

- **Use it for** checking coding-bank key points against their sources, and grading adults' explanations in the background until it matches Tom's own marks. Tom's own test supports this: on 150 held-out manual-based answers it caught every planted error with 1.3% false alarms, at about 0.19 s and $0.04 per 1,000 [15]. That was Jev 1.13 on boat manuals, so it needs a retest here.
- **Don't use it for** checking math, reading homework photos, or anything from the niece. Legal's answer for her content is no.
- **Routing:** v1 hardly needs it. The button tapped already says which task it is, so a table mapping task to model (as in D-661) does the job. In Tom's own router test Jev was the best option but missed the bar on spotting hard questions (0.917 against 0.95; it passed once ambiguous items were removed) [16]. Add routing when free-form "teach me X" arrives.

**Faked or manual in v1:** Tom approves the coding bank; interest packs (cats, boats) are drafted offline and reviewed; the niece's practice templates and hints are reviewed by an adult; problems it can't check go to an adult; enrolment codes are sent by hand.

**Reuse from yacht-ai:** the recorder hook (`useVoiceRecorder.ts`; hold-to-talk today, so it needs automatic end-of-speech detection), `useCamera.ts`, the Jev client pattern with its `None` means fall back rule, and per-call cost logging. Copy the patterns, not the backend. Its per-request privacy setting is `data_collection: "deny"`; its own comments call `zdr: true` stricter, and this app needs the stricter one [17].

### Dependencies and lead times

| Dependency | Risk | Lead time |
|---|---|---|
| iPhone mic | High. Home Screen apps ask again at every launch (open bug), and one developer found Safari's saved permission held until the Home Screen version was opened [1]. Apple's built-in web speech recognition has long been reported broken in Home Screen apps [18], so we record and transcribe ourselves | Release 0, first |
| Opening the drill from the feed | Unknown. An iPhone Shortcuts automation that opens the tab is customer experience's idea and is untested | Same test |
| Earbuds | Medium. A developer reports that opening the mic with AirPods connected can silence them or freeze the page [19]. Matches D-665 | Same test |
| iOS version | Crackling audio while the mic is open on iOS 27.0; one tester reports it gone in 27.2 [19] | Update the phone |
| **Gemini** | **Blocked for this app.** Google's API terms bar services directed at, or likely to be accessed by, under-18s [20]. The Argus choice of Gemini Flash doesn't carry over. Google also hosts Claude, so it is blocked as a provider too | None; use Claude |
| Claude for minors | Allowed with safeguards: age checks, filtering, monitoring, AI disclosure, COPPA compliance stated publicly [21] | 1-2 days' work, inside 3b's estimate |
| OpenAI | Under-13 data only with zero retention in place [22] | Not needed |
| OpenRouter | Its 18+ wording makes it adults only (legal) [23] | None; the niece's calls go to Anthropic |
| Anthropic account | Its commercial terms are written for organizations. Tom should ask support whether a private family app fits (legal) | Before release 3b |
| Parent's written consent | Blocks all use by the niece. Tom and Lauren can't give it (legal) | Legal sets the one-page form |
| App store review | None for a web app | - |

**Running cost (agreed with the cost estimator)**

| What is live | Who | Per month (low / high) |
|---|---|---|
| Release 0 | Tom | $0 |
| Release 1 | Tom | $5 / $7 |
| Release 2 | 2 adults | $6 / $16 |
| **All of v1** | **2 adults, 1 child** | **$10 / $32 uncapped, $25 capped** |

- Low uses Haiku 5.5, Whisper and 40 homework problems. High uses Sonnet 5.5, Nova-3 and 100 problems.
- **Caps that hold $25:** $5 for Cloudflare, $5 for each adult, $10 for the niece.
- **Cost per homework problem: plan on $0.15, with $0.32 as the warning case.** $0.15 covers reading the photo, two Sonnet solves, Opus on the 20% that disagree, the interest rewrite, six tutor turns and a Haiku check on each. $0.09 is the same with Haiku as the tutor. $0.32 is cost's count with heavier models. At $0.32, v1 costs about $48 uncapped and the niece's $10 covers about 31 problems. All token counts are guesses, so log the first 20 real problems and reset the cap.
- Cat practice (3a) adds no model cost.

### Version split (technical increments)

Two different measures that overlap, so never add them. **Build days** are my estimate of Claude Code working days with no rewrite; a rewrite could roughly double the release it hits (my guess). **Tom's hours** are the cost estimator's: rulings, testing and review, with one rewrite in the high case. His hours set the calendar: at 5 hours a week, releases 0 and 1 take 3 to 8 weeks and all of v1 takes 10 to 32.

| Release | Adds | Build days (low / high) | Tom's hours (low / high) | Market test it unlocks |
|---|---|---|---|---|
| 0. Phone test | One page: hear a problem, say the answer | 0.5 / 1 | 2 / 5 | Does hands-free work on Tom's phone at all? |
| 1. Voice math drill | Templates, read-back, "mornings this week", attempt log, spending caps | 2 / 3 | 12 / 35 | Does Tom replace scrolling most days? Start his clock here |
| 2. Coding and adults | Approved question bank, adult profiles, opt-in side-by-side mornings, light topic achievements and 20-hour line | 4 / 6 | 7 / 20 | Does Tom stay? Does a second adult use it unprompted? |
| 3a. Cat practice | Consent, child profile, interest templates, written hint ladder, parent screen | 3 / 4 | 10 / 34 | Does the niece choose and finish interest problems, and does her math improve on paper checks? Her clock starts here (pricing) |
| 3b. Homework photos | 50-problem checker test, photo, checker, rework, live tutor, safeguards, the 300-problem gate | 7 / 11 | 19 / 67 | Does she use it for real homework? Photos switch on no earlier than day 28 of her clock |
| **Total v1** | | **16.5 / 25** | **50 / 161** | |
| Later | The niece's voice, free-form topics, diagrams, Jev routing, native app | - | - | Wider use |

**Could the niece come second?** Cat practice can; homework photos shouldn't.
- **3a straight after release 1:** yes. It reuses the drill's templates, and with no model, photo or voice it needs only her parent's consent, a child profile and reviewed templates. I'd do this if contrarian's paper test shows she prefers the interest problems. Otherwise coding comes second.
- **3b second:** it would need the checker proven, the 50-problem and 300-problem tests passed, the safeguards built and Anthropic's answer on family use. That is 7 to 11 build days and 19 to 67 of Tom's hours before anyone benefits.

Release 0 can run any time. Portfolio fit and contrarian want build hours held until the PVD Sites trial ends on 2027-01-01, after a two-week test with no code. Neither changes the design. The brief puts photos in v1, so doing practice before photos is Tom's call.

**The release 0 test** (agreed with customer experience)

Agents need about half a day to build the page. Then it takes about an hour on Tom's phone.

| Step | What |
|---|---|
| 1 | Safari tab, mic set to Allow: 5 cold opens, 50 spoken answers (25 on the phone's mic, 25 on his earbuds, including 13/30 and 15/50), 10 minutes without stopping |
| 2 | Open the tab from a Shortcuts automation, 5 times |
| 3 | Home Screen app: same as step 1. It goes last because opening it can reset Safari's permission [1] |

**A route passes if:**
- no mic prompt after the first grant
- one tap to start, then no touch for 10 minutes
- at least 24 of 25 heard right on that mic, and none of the misheard ones called wrong without "I heard..."
- the next problem typically starts within 1.5 seconds, with at most 1 in 25 over 3 seconds
- no freeze or lost sound

If only earbuds fail, use the phone's mic. If only step 2 fails, open the tab by hand. If both routes fail, stop before release 1 and choose between one tap per answer and a native app.

**Release 3 against legal's gate for the niece**

| Legal's condition | How release 3 meets it |
|---|---|
| Parent's written consent | The server refuses a child profile any use until consent is recorded. Her parent signs again before 3b, because the first signature covers only cat practice; the server blocks photos until the newer form version is signed |
| No Google models | Met. Google is also blocked as a host for adults' Claude calls |
| Claude direct from Anthropic | Adds a second model client in 3b, chosen by `is_child` on the server. 3a makes no model calls |
| No child audio; photos deleted | She types and taps only. Photos are never stored, and Cloudflare's AI Gateway logging and caching stay off |
| Nickname profile | No name, school, birthday or contact details, in the profile or in prompts |
| No comparison with others | Off. Only her parent can turn it on |
| "This is an AI and can be wrong" | On her first screen and visible in the tutor |
| Nothing of hers to Jev | Her profile can't call Jev. Code and Claude do her checks |
| End dates on saved data | Set as in the data model above, with a "Delete everything" button for her parent |
| Worrying messages | Fixed response and a flag to her parent, in 3b. 3a has no free typing |

Release 3 meets the gate. The safeguards are inside the 10 to 15 build days. Cost counts all the child-gate hours in 3a; with no model or free typing there, filtering and the worrying-message response can wait for 3b, which moves a few hours between the two but not the total.

**Quick choices that would block later versions**
- Storing only right/wrong. Keep `verdict_source` and `checker_version`, or old results can't be re-checked after a bug.
- Adding `is_child`, guardian and consent later. Put them in the first migration.
- Comparing children with adults on one streak board. Keep the shared view adults only unless a parent opts in.
- Letting a model write expressions as free text for SymPy. Its text parser can execute code, so accept only a fixed JSON structure.

### Build risks

1. **A wrong verdict reaches the child.** Most likely a misread photo or word problem rather than bad arithmetic. Controls: confirm the reading, two solves, "can't check".
2. **Too many "can't check" answers.** The safe design fails by being unhelpful. Measure it; above about 20% (my guess) the child will stop using it.
3. **Lag in the voice loop.** Aim for under 1.5 seconds from end of speech to response. Not measured yet.
4. **"Hands-free" has limits.** It needs a tap to start and the screen on. Web apps lose the mic when the phone locks (from general knowledge; confirm in release 0).
5. **Waiting loses the child.** Khan Academy saw students drop off after about 5 seconds (EdWeek, in contrarian.md). Two solves plus checks may take longer, so they run while she confirms the reading.
6. **Homework swallows the project.** It is more than half the build and nearly all the validation risk, while the first market test doesn't need it.
7. **Upkeep.** Model changes can break checked behaviour. Pin versions and rerun the gate before any change.

### Evidence

Checked 2026-12-10 unless noted.

1. WebKit bugs [215884](https://bugs.webkit.org/show_bug.cgi?id=215884) (the 2025-06-25 comment describes Safari's permission holding, then resetting, on iOS 18.5; one developer's report) and [327237](https://bugs.webkit.org/show_bug.cgi?id=327237) (open, filed 2026-10-12)
2. [Workers limits](https://developers.cloudflare.com/workers/platform/limits/), [Workers pricing](https://developers.cloudflare.com/workers/platform/pricing/)
3. [Supabase pricing](https://supabase.com/pricing)
4. [D1 Time Travel](https://developers.cloudflare.com/d1/reference/time-travel/): 7 days on Free, 30 on Paid
5. [Pyodide packages](https://pyodide.org/en/stable/usage/packages-in-pyodide.html)
6. [Python Workers packages](https://developers.cloudflare.com/workers/languages/python/packages/); SymPy isn't named there
7. [Workers AI data usage](https://developers.cloudflare.com/workers-ai/platform/data-usage/), [Workers AI pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/)
8. [OpenRouter zero-retention endpoint list](https://openrouter.ai/api/v1/endpoints/zdr), [ZDR guide](https://openrouter.ai/docs/guides/features/zdr). The list showed only Google Vertex and Amazon Bedrock for the three Claude 5.5 models; prices from its [models list](https://openrouter.ai/api/v1/models): Haiku 5.5 $0.10/$0.50, Sonnet 5.5 $2/$10, Opus 5.5 $4/$20 per 1M tokens in/out
9. TypeSafe's `typesafe-ai` skill, v0.6.2 (read locally)
10. [Otero et al., arXiv 2412.03765](https://arxiv.org/html/2412.03765v1): 55 misconceptions, 220 examples; an older model, so treat it as a warning, not a current score
11. [Jev models](https://docs.typesafe.ai/models.md), [changelog](https://docs.typesafe.ai/changelog.md)
12. [Jev images](https://docs.typesafe.ai/images.md)
13. [Jev model jaggedness](https://docs.typesafe.ai/model-jaggedness.md)
14. [TypeSafe data processing agreement](https://typesafe.ai/legal/data-processing), [legal page](https://docs.typesafe.ai/legal.md)
15. `sources/yacht_ai/docs/testing/jev-eval/t5-groundedness.md`
16. `sources/yacht_ai/docs/testing/jev-eval/t2-router.md`
17. `sources/yacht_ai/backend/src/yacht_ai/cost_tracking/__init__.py:172-184`
18. WebKit bugs [225298](https://bugs.webkit.org/show_bug.cgi?id=225298) (closed as "later"), [Apple forum thread](https://developer.apple.com/forums/thread/748048)
19. WebKit bug [326286](https://bugs.webkit.org/show_bug.cgi?id=326286) (one developer's report and comments)
20. [Gemini API terms](https://aistudio.google.com/docs/terms), effective 2026-03-23
21. [Anthropic guidelines for organizations serving minors](https://support.claude.com/en/articles/9307344-responsible-use-of-anthropic-s-models-guidelines-for-organizations-serving-minors), 2026-03-16
22. [OpenAI under-18 API guidance](https://developers.openai.com/api/docs/guides/safety-checks/under-18-api-guidance)
23. [OpenRouter terms](https://openrouter.ai/terms), sections 2 and 5

Decision and thought ids (D-, T-) come from context.md.

### Confidence and gaps

- **High:** code-decided mental math, Jev's current facts, hosting limits, the Gemini restriction.
- **Medium:** cost (token counts per task are guesses), homework checking for text-only arithmetic and algebra.
- **Low:** build days and Tom's hours (no past build record was checked), diagrams, word-problem understanding, the voice loop on Tom's actual phone and earbuds.
- Nothing was built or run. No speech model was tested on short spoken numbers, and no Jev call was made.
- I read legal and policy pages through a summarizing tool. Where legal's file differs, follow legal's.
- I assumed iPhones, two adults and one child once all of v1 is live, and homework at elementary to early-algebra level.

### Questions for Tom

1. Which phone and earbuds do you use in the morning, and which iOS version?
2. Will you accept "v1 only teaches what it can check", with free-form topics later?
3. What grade is the niece in, and will her parent sign the consent page and sit with her at first?
4. Do you already pay for Cloudflare Workers? If so, the $5 may already be covered.
5. Which coding topics and language should the first 100 questions cover?
6. Is $25 a hard stop, where the app pauses homework, or a target?

### Changed after team review

Round 2, 2026-12-10.

- **With cost:** agreed. Hours, hosting, monthly run and caps match their final file.
- **With legal:** their final gate is adopted in full, including Claude direct from Anthropic, end dates on saved data and the worrying-message response.
- **With customer experience:** the phone test, coding answers, practice-first split and can't-check screen match. Saved problems sit on the server for 30 days, as legal's gate allows; their file still says her phone.
- **With contrarian:** their file says the "can't check" design answers much of the objection. I adopted their 50-problem test and their idea that the niece can come second, with cat practice only.

| Topic | Before | Now | From |
|---|---|---|---|
| Build estimate | "About 3 days" for the drill, one number per release | Build days beside cost's hours for Tom | cost-estimator.md |
| Monthly run | $14 to $26, one adult and one child | $10 to $32 uncapped, $25 capped, two adults and one child | cost-estimator.md |
| How Tom opens it | Home Screen app | Safari tab unless the test says otherwise | customer-experience.md |
| Mic test | Half a day, no marks | Half a day to build, about an hour of Tom's time, with pass marks | customer-experience.md |
| Coding answers | Graded by Jev | Tom marks himself; Jev runs in the background | customer-experience.md |
| Claude hosting | OpenRouter, any zero-retention provider | Anthropic directly for the niece, with up to 30 days' retention; OpenRouter on Bedrock only for adults | legal-regulatory.md |
| The niece's voice | Allowed after consent | After v1 | customer-experience.md |
| Homework release | One block, last | Cat practice first, with no model, and possibly before coding. Photos last, after a 50-problem checker test | customer-experience.md, contrarian.md |
| Streaks | Shared between users | "Mornings this week"; sharing is opt-in for adults, off for the niece | customer-experience.md, legal-regulatory.md |
| Stuck or unsure | Questions only, then "ask your teacher" | Hint ladder ending in a checked similar problem, and a plain can't-check screen | customer-experience.md |
| Homework accuracy | Zero wrong verdicts in the gate, limit not stated plainly | "Zero wrong answers" not promised; pull-the-topic and stop rules | contrarian.md, pricing-gtm.md |
