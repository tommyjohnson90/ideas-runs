## Contrarian

### Bottom line
Don't build "v1 = everything": the hard part of an AI tutor is getting people to use it, and Khan Academy reportedly tried interest-based tutoring and dropped it. Run a two-week no-code test first; if Tom passes, build only his voice math drill, and get the niece help now with existing tools and paper instead of making her wait for an app.

### The three load-bearing assumptions and the case against each

**1. "If the tutor is good and Socratic, people will use it."** This is the weakest assumption.
- A two-year randomized trial in 18 Tennessee middle schools tested Khanmigo, Khan Academy's AI tutor, with students who were behind in math. 96% tried it. The median student messaged it on only a third of practice days, and in 17% of the sessions where they had made a mistake. Most messages were bare answers or clicks on suggested prompts [1].
- Gains were about 0.06 to 0.08 standard deviations over a school year, similar to Khan Academy practice without AI [1].
- When it answered with questions instead of solutions, students largely stopped using it [2]. That is the brief's homework journey: Socratic, no answers, for a child who is struggling.
- Khan Academy itself says only about 15% of students with access engage with it [3].
- For Tom, the rival is the feed, not Brilliant. He already has Claude and still scrolls (brief, section 3), so a lack of learning tools isn't what is stopping him. Secondary sources put day-30 retention for education apps at about 2 to 3% [4]. That covers strangers' installs, so it is only a rough guide for someone using his own app.
- *The other side:* the trial tested a chat students had to choose to open, in school. A tutor that steps in after a mistake, or an adult sitting alongside, may do better. Khan Academy has since redesigned it that way [2], and I found no trial of the new version.

**2. "Teaching through interests and learning style is what makes it work, and nobody does it."** Half right.
- *Learning style: drop it.* A 2024 meta-analysis of 21 studies found a small average benefit (g = 0.31), but only 26% of outcomes showed the crossover the theory needs, and most studies that did show it missed quality standards. The authors advise against adopting it and suggest using several modes for everyone [5].
- *Interests: an open question, worth a cheap test before any code.*
  - **Against** (wording shared with competition): Khan Academy built an opt-in interests feature into Khanmigo and, EdWeek reported on May 4, 2026, later dropped it, partly because it saw no clear benefit to progress or engagement. EdWeek gives no removal date, and we found no Khan Academy page confirming it; the older launch post is still online. This is a company's account of its own version, not a controlled trial, so it lowers the odds for interests but doesn't rule them out [8].
  - **Why it struggled, per the same article:** the chief learning officer said such scenarios can be "too contrived". Personalized replies were also slower, and students dropped off when the bot took more than 5 seconds.
  - **For:** in a study of 145 ninth graders, interest-based algebra problems helped most for the students who struggled most, and the gain was still there two months later [6]. A 2026 study of 1,361 students found problems co-written with AI "matched or exceeded" standard ones [7].
  - **How I read the two:** the 2012 problems were written by a researcher, not by a model on the spot. The difference may be whether the interest supplies the numbers (how far the cat roams) or only decorates the problem (inferred).
- I don't know whether the trial's students had the feature, so the trial itself doesn't show that interests fail to fix engagement.

**3. "We can make sure it never reinforces a wrong answer or method."** True for arithmetic, not for open homework photos.
- In a study of older ChatGPT models (GPT-3.5 to o1-preview) tutoring algebra, only 56.6% of dialogues were entirely correct, though 90% showed good teaching support [10].
- On real handwritten student work, the best model scored about 70 to 72 at explaining the cause of an error, against 86 to 89 for humans. At classifying the error type, the best scored 44 to 47 against 78 to 82 [11]. Those models are older too, so current ones may do better; I found no newer figure.
- Changing the story around a problem adds its own risk. A 2026 study of 600 AI-personalized problems needed separate checks for solvability, realism, readability and authenticity. Realism and authenticity failed most often, and one revision pass cut those failures substantially [12].
- Jev can't be the checker: math and multi-step reasoning are documented weak spots (context.md, T-290).
- Voice adds a false "wrong": a right answer misheard gets marked incorrect. The brief doesn't cover this case.

### Pre-mortem
*December 2027. This is an invented story; the details are illustrative.*

The app took eleven weeks instead of three, because v1 was everything. Profiles, streaks, achievements and the photo flow were all built before Tom had done ten morning drills in a row. The microphone didn't work properly from the home-screen icon on an iPhone, so he opened it in the browser, two taps further away than the feed. He used it nine mornings, then skipped four during a busy PVD Sites week. The streak reset, and he stopped looking at it.

The homework side opened late, because consent and photo storage needed answers nobody had scheduled. The first time it explained a method differently from the teacher, nobody could say whether it was wrong or only different. "Wrong answers" was a kill criterion with no number attached, so the photo feature was switched off that evening and never came back.

Nothing dramatic ended it. Paid work needed the hours, and nobody asked where the app had gone.

### Fatal vs fixable objections

**Fatal to this version (not to the idea)**
- *v1 = everything.* The month-one test asks one thing first: did Tom stop scrolling? Homework photos, leaderboards, achievements and the 20-hour goal don't help answer it, and they carry most of the child-data and accuracy risk.
- *Promising zero wrong answers on open-ended homework photos.* On the evidence above, that promise will be broken. **Dev's new design clears this objection** by changing the promise to "we only mark what we have checked". It also runs a 50-problem test before the build and a 300-problem gate before the niece uses it. Photos still don't belong in the first release. The open risk is how often the app says "I can't check this one", which nobody has measured.

**Fatal if the ambition grows**
- *Selling to schools on "learns your interests".* Khan Academy has the distribution and dropped the feature. I see no recorded edge for Tom here: context.md notes no teaching background, and his marine network isn't an education channel.

**The best case against "drill first"**

The team is converging on the drill, so this is the strongest argument I can make the other way.
1. *The niece has the real need.* She is struggling with math now. Tom has a habit he dislikes, and he already owns a tool that could run the drill.
2. *The drill is the least original part.* Competition found voice math apps at free to $6. If one of those works, there is nothing to build.
3. *The drill proves nothing about her.* Fit says the same. A month of Tom's mornings leaves the question that matters untouched.
4. *"Last" can become "never", or at least "summer".* Homework is about half the hours in cost's estimate and sits behind PVD Sites, yacht-ai and two earlier releases. Pricing works out that her eight-week test would end between late May and mid-July, much of it when there is no homework.
5. *The evidence for interests is strongest for students who struggle* [6], which is her case and not Tom's.

**My verdict:** this changes the plan, but not which code comes first. Her release is the slowest and riskiest thing to build (29 to 101 of Tom's hours in cost's estimate, 10 to 15 build days in dev's before any rewrite), it needs a parent's written consent, and it rests on a feature Khan Academy reportedly dropped. Building it first would leave her waiting longest. So split "first":
- **First in code:** Tom's drill, if he passes the test.
- **First in help:** the niece, now, with her parent and no app from Tom. Her parent tries an existing tutor on the parent's own account, sitting beside her; Khanmigo is $4/month [9].
- **First test of the interest idea, on paper** (with customer experience's changes):
  - Her parent picks one skill and asks about the interest first, such as "What does your cat do all day?" An adult writes and checks 10 problems from her answer, in pairs: one plain, one where the interest supplies the numbers, similar in length and difficulty.
  - Six problems one day and four another, away from homework time, swapping which version comes first. For the last one, she picks.
  - Her parent notes which she finished, which she picked and what she said when stuck, keeps the sheet, and gives Tom only the result.
  - A clear "no" means don't build the interest layer. A "yes" from one child only earns the next step. Do this before the Khanmigo month, so the two don't blur.
- **Second in code, if the paper test works:** interest practice (dev's release 3a: 10 to 34 of Tom's hours, 3 to 4 build days before any rewrite), ahead of coding quizzes and the other adults. This is customer experience's idea. Its problems and hints come from checked templates, with no model, photo or voice, and it still works in summer. Homework photos come later: they take 19 to 67 of Tom's hours and 7 to 11 build days before anyone benefits. Customer experience and dev both agree with this order, if her parent also says yes. If the paper test says no, coding comes second. **The order is a decision for Tom.**

I would change that verdict if her parent says existing tools have already failed and the paper test clearly works. Then her practice release deserves the hours before the drill does.

**Fixable, with the fix**

| Objection | Fix |
|---|---|
| A new app doesn't remove the feed | Pair it with a blocker. In a study of the one sec app, openings of the target apps fell about 57% over six weeks (self-selected users, no control group, one author made the app) [13] |
| Wrong answers in the math drill | Code generates each problem and computes the answer; the model only words it and talks |
| Misheard answers | Read back what was heard; let "no, I said..." correct it; never mark wrong on low confidence |
| Wrong method on homework | Start with problem types code can check, show the original problem beside the reworked one, ask for the teacher's method, and have an adult present |
| "Wrong answers" has no threshold | Use the team's rule, if Tom agrees: zero wrong answer keys in the drill. Anywhere else, one confirmed wrong answer or method pulls that topic the same day, and two separate causes within 28 days stop the project |
| Too many "can't check" answers on homework | Before building the photo flow, run 50 typed problems from openly licensed worksheets through dev's checker, with no child data. Any sure-and-wrong result stops it; more than 10 "can't check" means narrow or stop. Dev has adopted this |
| "Math improves" can't be read in a month | The trial's effect was under a tenth of a standard deviation in a school year [1]. Use pricing's version: two skills, the app on one only, short paper checks, and a verdict at week 8 |
| Streaks compared with other users | With a handful of people this ranks a child against adults, and lab studies find broken streaks demotivate [14]. Show private "days this month" instead |
| 20 hours per interest | At 10 to 15 minutes a day, that is 80 to 120 days for one interest (my arithmetic). Drop it from the month-one test |
| Voice in a home-screen web app on iPhone | Safari's built-in speech recognition was reported unavailable there; the WebKit bug is closed as "later", last comment March 2025 [15]. A second open bug, filed October 2026, says the microphone prompt returns on every launch [16]. Do dev's half-day phone test before anything else; the fallback is recorded audio sent to a speech service |
| Jev routing for a few users | Skip it in v1. One model per task in a settings table is enough; savings at family scale would be tiny (inferred) |
| It competes for Tom's hours | PVD Sites has about 20 hours a week through Jan 1, yacht-ai is on hold, and I see no record that Argus, the closest precedent, was built (context.md). Run the no-code test now and decide on building after the Jan 1 review |
| The drill isn't small | Cost puts it at 14 to 40 of Tom's hours, phone test included. Take fit's limits: 5 hours a week after Jan 1, hours logged from the phone test on, and a stop and rethink at 25 hours if it isn't usable |

**The no-code test (pricing's merged version, confirmed by the lead)**

1. **This week:** screenshot the last 7 days of iPhone Screen Time as the baseline, before any blocker goes on. Apple's guide says it shows the past week and use by time of day [17]. Then set up the blocker, pick the voice tool and save the drill prompt.
2. **14 mornings, for example Dec 14 to 27:** a blocker on Tom's most-used feed, and that one voice tool a tap away. Tom picks the start date, Dec 11 at the earliest. If he expects the holidays to break his mornings, he picks Jan 4 to 17 instead, before starting.
3. **Win morning:** at least 10 minutes of drill and no more than 5 minutes of feed apps, in a window he fixes first, such as the hour after waking. Missed mornings count as misses.

| Result | What to do |
|---|---|
| 10 or more of 14, and Tom can name what the existing tool couldn't do | Build the drill after the Jan 1 review |
| 10 or more, and the tool was fine | Keep using it; build nothing |
| 5 to 9 | Fix what got in the way and run one more week, once only; 5 of 7 is a pass, if an app would remove that obstacle |
| 4 or fewer | Don't build |

If Screen Time was off, turn it on now, use the next week as the baseline, and run the test Jan 4 to 17. The test can't separate the blocker's effect from the drill's, so the same blocker stays on in month one (pricing's rule). It costs about 10 minutes a morning and no build hours.

**Was 16 of 28 mornings the right mark for month one?** As a reading of "most days", yes: that is 15 of 28 or more. As permission to build more, it was too lenient, and its stop line of under 10 was much too lenient, because Tom could fail his own test and carry on. The lead has ruled for the stricter mark, 20 of 28 with a stop under 15. The bands, from pricing's file:
- **20 or more** (71%, the same rate as 10 of 14), with at least 4 in week 4: pass, start the next release.
- **15 to 19:** he met "most days". Keep using it, build nothing new until day 56.
- **Under 15:** stop.

Why not 16: the no-code test uses the same win rule at 71%, so 16 of 28 (57%) would lower the bar just as the next release asks for more hours.

Moonshot's old 20 of 30 (67%) differed because it counted drilling only, and moonshot has withdrawn it. My added condition, which pricing and moonshot have adopted: win mornings must also be a bigger share than low-scroll mornings were in the baseline, or nothing has changed.

### What evidence would change my mind
- **On use:** Tom passes the two-week test, then names something the existing tools couldn't do that made him want to stop.
- **On interests:** the niece, offered the same skill in plain and interest-based form, picks the interest version and finishes more of it over several sessions.
- **On accuracy:** a current model, with checks, gets through about 100 real homework photos at the right grade with no wrong method passed as right. Even a clean 100 only suggests a rate below about 3%.
- **On what to build first:** her parent reports that existing tutors have already failed, and the paper test clearly favours the interest problems.
- **On Socratic tutoring:** a trial of Khan Academy's redesigned tutor showing gains beyond practice alone.

### Evidence
"Read" means I opened the page through a fetch tool that returns extracts. "Search summary" means I saw only the search tool's summary.

1. Oreopoulos and Low, NBER Working Paper 35620, 2026. Abstract read at https://ideas.repec.org/p/nbr/nberwo/35620.html (the NBER site was down).
2. Hechinger Report on the same trial, read: https://hechingerreport.org/proof-points-khanmigo-math-ai-tutor/. Also read: https://www.kqed.org/mindshift/66662/students-didnt-get-answers-from-khanmigo-they-didnt-want-its-questions-either
3. Khan Academy blog, read: https://blog.khanacademy.org/learning-in-the-open-what-ai-is-and-isnt-changing/
4. Business of Apps and others, search summary; the original data was not reached: https://www.businessofapps.com/?p=98187
5. Clinton-Lisell and Litzinger, 2024, partly read: https://www.frontiersin.org/articles/10.3389/fpsyg.2024.1428732/full
6. Walkington's study of 145 ninth graders, as reported by Education Week in 2012 before full publication, read: https://www.edweek.org/teaching-learning/studies-find-payoff-in-personalizing-algebra/2012/09
7. Norberg et al., 2026, works in progress, search summary of the abstract: https://aclanthology.org/2026.aimecon-wip.50/
8. Removal of Khanmigo's interests feature, EdWeek, May 2026, read: https://www.edweek.org/technology/personalized-learning-in-math-has-proved-elusive-and-overhyped-can-ai-offer-a-breakthrough/2026/05. The older launch post is still online with no removal note (dates shown: Sept 6, 2023 and March 21, 2025), read: https://blog.khanacademy.org/new-khanmigo-interests
9. Khanmigo parent page, read; it gives the price and doesn't mention interests: https://www.khanmigo.ai/parents
10. "Only 56.6% entirely correct", abstract read: https://arxiv.org/abs/2503.16460
11. ScratchMath, 2026, read: https://arxiv.org/html/2603.24961
12. Validating AI-personalized problems, 2026, abstract read; no failure rates given there: https://arxiv.org/abs/2604.05160
13. Grüning et al., PNAS 2023, read: https://pmc.ncbi.nlm.nih.gov/articles/PMC9974409
14. Silverman and Barasch on broken streaks, search summary: https://www.psychologytoday.com/us/blog/ulterior-motives/202306/how-broken-streaks-sap-motivation
15. WebKit bug 225298, read: https://bugs.webkit.org/show_bug.cgi?id=225298
16. WebKit bug 327237, read: https://bugs.webkit.org/show_bug.cgi?id=327237
17. Apple's Screen Time guide, iOS 13 version, read; it only counts use after Screen Time is set up, and should be checked on Tom's phone: https://support.apple.com/en-asia/guide/iphone/view-your-screen-time-summary-iph24dcd4fb8/13.0

Teammates' hours, build days and app prices come from their files in `findings/`.

### Confidence and gaps
- **High:** v1 is too big for its own test; learning-style matching isn't worth building; code should own the arithmetic answers.
- **Medium-high:** engagement is the main risk. The trial is strong, but it covers school students and not a motivated adult or a family.
- **Medium:** open homework photos will break a zero-error rule. The measured models are older than today's.
- **Low:** whether Tom will stick with it. Only his own two weeks can answer that.
- **Medium:** the removal of Khanmigo's interests feature. It rests on EdWeek's reporting; Khan Academy's current settings page refused my request (403).
- **Not checked:** the full trial paper, whether its students had the interests feature, how any of this behaves on Tom's actual phone, and whether his current voice tool can run the drill well.
- **Assumed:** some family members use iPhones, and month one has fewer than ten users.

### Questions for Tom
1. When you scroll in the morning with Claude on the same phone, what would have to be different for you to open the drill first?
2. Is Screen Time already on, and will you run the 14-morning test before any code is written? Which start date: Dec 11, Dec 14 or Jan 4?
3. Is the niece's need more urgent than yours, and should she come before the other adults? Would her parent try the 10-problem paper test and then an existing tutor?
4. What counts as a "wrong answer" for the kill criterion: one ever, one that a child sees, or a rate?
5. Which of PVD Sites, yacht-ai or Brokkr gives up hours for this?
6. If an existing $4/month tool did the homework part well enough, would you still want to build it?

### Changed after team review
1. **I was wrong about Khanmigo Interests.** Round 1 called it a live setting, from an old Khan Academy post. Competition found EdWeek's May 2026 report that it was dropped. I opened the article, and we now share one statement. That is a stronger objection than "it already exists".
2. **The no-code test is now pricing's merged version,** with a Screen Time baseline, a stricter win rule and a "nothing to build" result. I dropped my idea of a blocker in week 2 only, because fit pointed out that seven days is too few to decide on.
3. **Month-one mark:** I first judged 16 of 28 about right, then changed my mind after reading pricing's 20 of 28 with a stop under 15. The lead ruled for 20. I added one condition: beat the baseline.
4. **I made the case against "drill first".** The drill stays first in code, but the niece's help no longer waits behind it. Customer experience's split, practice before photos, replaced my "homework second".
5. **Homework accuracy:** dev's new promise and gates clear my "fatal" objection. The open risk is now the "can't check" rate.
6. **Paper test:** customer experience accepted it and fixed its design.
7. **Microphone prompt on every launch:** added from customer experience and dev after I read the bug report.
8. **Drill hours:** now 14 to 40, phone test included (lead's ruling). Fit withdrew its "pause nothing under 10 hours" condition.

**Agreement status**
- **Settled by the lead:** the no-code test, the month-one mark, and Tom's hours (14 to 40 for the phone test and drill, 50 to 161 for all of v1).
- **Settled with teammates:** Khanmigo wording (competition); the paper test (customer experience); the 50-problem checker test and the homework promise (dev).
- **Open, for Tom:** build order. I would build the niece's practice second, not last, if the paper test works and her parent agrees. Customer experience and dev now support that too.