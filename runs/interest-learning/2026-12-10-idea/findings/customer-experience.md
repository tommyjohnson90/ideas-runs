## Customer experience lead

### Bottom line

In code, build Tom's voice drill first, after a one-hour test on his phone; the niece's help starts now, on paper with her parent, and doesn't wait for an app. When her version comes, start with checked practice problems before open homework photos, and make sure hints never dead-end, because middle schoolers in a two-year trial largely quit a tutor that only answered with questions [1].

### Customer journey (numbered moments with drop-off risks)

These are two products sharing a profile: a habit for Tom and a rescue for the niece. They fail in different places. Risk ratings are my judgment. Release numbers follow `findings/dev-architect.md`: 0 phone test, 1 drill, 2 coding and adults, 3a cat practice, 3b homework photos.

**Tom, mornings**

1. **Hears about it.** It is his own idea, so there is no drop-off here.
2. **First setup.** He says what he is into and how he likes things explained, then starts. *Risk: medium* if it grows into a questionnaire.
3. **First drill.** He taps Start once, hears "17 times 6", says "one-oh-two", and hears the next problem. *Risk: high.* Four things can break it:
   - **The mic prompt.** iPhone web apps opened from the home screen ask for the microphone again on every launch. The bug was filed on 2026-10-12, is still marked new, and covers iOS 26 and 27 [2].
   - **Mishearing.** He says the right answer and is told he is wrong.
   - **Dead air.** If each answer waits on a transcription service, the rhythm goes. Nobody has measured this delay.
   - **Earbuds.** A developer reports that opening the mic with AirPods connected can silence them or freeze the page (dev's source 19).
4. **Second morning.** Phone in hand, thumb heading for the feed. *Risk: highest in the whole journey.* He already has Claude and still scrolls (brief, section 3), so a good tool alone has not been enough.
5. **Coding quiz.** He answers an interview-style question aloud. *Risk: medium.* Spoken explanations have no single right answer, so grading can feel unfair.
6. **Third use.** He sees his mornings this week and what got faster. *Risk: medium.* If the problems feel the same as on day one, it becomes a chore.

**The niece: first session and after**

1. **Hears about it, on paper, with no app.** Her parent asks "What does your cat do all day?" and later says "Help me see which of these is better." *Risk: medium.* To a child who struggles with math, this can sound like extra math. See "Now, before any code" below.
2. **Her parent sets up the app, ahead of time.** *Risk: high.* Only her parent or legal guardian can consent, not Tom or Lauren (`findings/legal-regulatory.md`). If this is left until homework time, she never starts.
   - The parent signs the one-page consent and types a one-time code from Tom on the phone she will use.
   - The parent picks a nickname and one to three interests. The screen says "No real names, school or birthday."
3. **Her first screen.** In cat practice (3a): "This is a computer program, and it can be wrong. If something looks off, tap 'That looks wrong'. Your parent can see your work here." No AI runs in 3a, so it doesn't claim to be one. When homework photos arrive (3b), a new first screen starts "I'm an AI". She types and taps; there is no microphone for her in v1. *Risk: low* if it is one screen.
4. **Cat practice.** A few short problems on one skill, built around her interest, from templates that code can check. *Risk: medium.* If the link is fake, she will notice. Khan Academy reportedly dropped its interests feature, and its learning chief said "Kids see through that" [3].
5. **Photographs the homework.** "Just the problem. No name, face or school." Once she confirms the reading: "We don't keep your photo." *Risk: medium.* If the app misreads a number, everything after it is confidently wrong.
6. **Waits.** *Risk: high.* The same Khan executive said students "drop off a cliff" when those replies took more than 5 seconds [3]. Reading, solving twice, rewriting and checking could easily take longer (inferred; not measured).
7. **Gets stuck, and the app asks another question.** *Risk: highest for her.* In the trial, 96% of students tried the tutor, but they messaged it in only 17% of the sessions where they made a mistake (`findings/contrarian.md`), and many stopped once it wouldn't give answers [1]. Those students were behind in math, as she is.
8. **Hears "I can't check this one".** *Risk: medium.* Once is honest. Often is useless: dev guesses she quits above about 20%.
9. **Third use.** She opens it without being told. *Risk: high.* This only happens if the first two times got her finished sooner or feeling less stupid (inferred; no child has been asked).

### Refinements by version

**Now, before any code**

*Tom:* the no-code test in `findings/pricing-gtm.md`. He does spoken drills with a tool he already has and a blocker on his feed. If that is enough, there is nothing to build.

*The niece:* contrarian's paper test, with her parent.
- Her parent picks one skill. An adult writes and checks 10 problems in five pairs: one plain, and one where her interest supplies the numbers.
- Do three pairs the first day and two another day. Swap which version comes first. Let her pick plain or cat for the last one.
- Her parent notes what she finished, what she picked and what she said when stuck. Her parent keeps the sheet, and Tom gets only the result.
- *What would sink the first sitting* (my judgment): it lands on top of homework, it feels like a test, the cat version is longer to read, the interest is fake, or the adult starts teaching.
- Ten problems with one child is a hint. A clear "no" is a good reason not to build the interest layer. A "yes" only earns the next step.
- After the paper test, not alongside it, her parent can try an existing tutor on their own account. Keeping them apart shows which one helped (contrarian). Where she quits is the first real check on the hint ladder below.

**Release 0: one phone test** (agreed with dev; the same test is in `findings/dev-architect.md`)

| Part | Plan |
|---|---|
| Time | Half a day for agents to build one page, then about an hour of Tom's time |
| Step 1 | Safari tab with the mic set to Allow for the site: 5 cold opens, 50 spoken answers (25 on the phone's mic, 25 on his earbuds), 10 minutes without stopping |
| Step 2 | Open the tab from a Shortcuts automation, 5 times |
| Step 3 | Home screen app: the same as step 1. It goes last because opening the home screen version may reset Safari's permission [4] |
| A route passes if | No mic prompt after the first grant; one tap to start, then no touch for 10 minutes; at least 24 of 25 heard right on that mic, with 13/30 and 15/50 included; none of the misheard ones called wrong without "I heard..."; the next problem typically starts within 1.5 seconds, with at most 1 in 25 over 3 seconds; no freeze or lost sound |
| If only earbuds fail | Use the phone's mic |
| If only step 2 fails | Keep the tab and open it by hand |
| If both routes fail | Stop before release 1. Choose between one tap per answer and a native app |

Each mic is scored separately, so bad earbuds can't fail a good route. Dev's stricter 98 of 100 is still the gate for release 1.

**Release 1: Tom's drill**

| Drop-off | Fix |
|---|---|
| Mishearing | Never say "wrong" on the first mismatch. Say "I heard fifteen" and let him repeat it. Code computes and compares the answer. Log every correction, so "misheard" is counted apart from "taught wrong". |
| Dead air | Ask the next problem straight away when he is right. Stop and explain only on a confirmed miss. |
| Mic resets | Keep the whole drill on one screen that never changes address. |
| The feed gets there first | Keep the same feed blocker on from the no-code test through month one, so the app's effect can be told from the blocker's. My Shortcuts redirect is a later extra: Apple supports the trigger [5], but developers report loops and errors in similar setups [6]. |
| Broken streak | Show "drill mornings this week: 5 of 7", counting mornings with at least 10 minutes of drill. It runs at the same rate as pricing's pass mark (20 of 28), but it isn't the pass mark, because the app can't see scrolling. |

**Release 2: coding, people and the four must-haves**

In round 1 I said to leave four must-haves out of v1. The cost estimator puts the light versions of achievements, the 20-hour goal and streak comparison at 2 to 5 of Tom's hours together, and says the learning-style question fits inside profiles at no extra hours. Cutting them saves little, so here is a real choice for each. **I recommend the light version of all four.**

| Tom's must-have | Light version that keeps his intent | Full version | What the full version costs him |
|---|---|---|---|
| **Learning style** | One setup question: "Show me, tell me, or let me try it?" It sets how explanations open. The other two stay as buttons. | A questionnaire that assigns a style and adapts to it | A slower first morning, for a benefit a 2024 review called "too small and too infrequent to warrant widespread adoption" [7] |
| **Streaks compared with other users** | Mornings this week, side by side, for adults who opt in. Off for the niece unless her parent turns it on. | A leaderboard with everyone on it | With a handful of people someone is always last, probably the struggling child. A public version with minors needs a redesign (`findings/legal-regulatory.md`). |
| **20 hours per interest** | One line of text: "Coding: 1 h 40 of 20". Hidden for the niece, so she is rewarded for skill and not time. | A goal screen with progress and reminders | At 12 minutes a day it takes 100 days, so a big progress bar barely moves |
| **Topic achievements** | One line when a mark is met. Math is code-checked: "Your 7s and 8s: 20 right in a row." Coding is self-marked, so it only counts what he did: "Loops: all 10 questions answered." | Badges with artwork | More building, and nothing pricing will count as success |

Coding answers: the app shows the model answer and Tom marks himself. Jev grades in the background, and its grades are used only once they match his (agreed with dev).

**Release 3: the niece**

**3a is cat practice, 3b is homework photos** (agreed with dev and pricing). Practice problems come from checked templates, so there is no photo to misread and no live rewriting to wait for. Practice also works in summer, when there is no homework. The brief puts photos in v1, so the order is still Tom's call.

**Should the niece's release be built second?** Contrarian asked. My answer is yes to 3a, and no to homework photos, if two things are true: the paper test favors the cat problems, and her parent says yes. Then 3a goes ahead of coding and the other adults. She has the more urgent need, dev puts 3a at 3 to 4 build days before any rewrite, and it takes 10 to 34 of Tom's hours (`findings/dev-architect.md`). Built straight after the drill, it would be ready once Tom has put in 24 to 74 hours in all: 14 to 40 for the phone test and drill, plus these. Hints are written ahead and reviewed by an adult, so there should be no wait, and nothing she does in 3a goes to an AI company (dev). Photos (3b) come after she has used practice for four weeks. If the paper test fails, keep the original order and drop the interest layer.

| Drop-off | Fix |
|---|---|
| Fake interests | The interest must supply the quantity: how far the cat roams, how much it eats. Never swap "apples" for "cats". Ask "what do you do with your cat?" Offer the plain version too, and see which she picks and finishes. |
| Misread photo | One problem at a time. "Here's what I read", with the numbers large and editable. Nothing is solved until she taps "That's it". |
| Waiting | Run the checks while she confirms the reading and answers "What is it asking you to find?" No hint or cat version appears until they finish. Whether that fits inside 5 seconds is unmeasured. |
| Two problems instead of one | Keep the original pinned at the top. The cat version uses the same method, then ends with "Now do yours". |
| Endless questions | She tries first, then one question, then a direct hint, then a fully worked *similar* problem with different numbers. A "Just show me one" button jumps to the worked example. Her homework answer stays hers. |

**What she sees when the app can't check a problem** (agreed with dev)

> **I can't check this one, so I won't guess.**
> That's not you, it's me. Your problem is still here, just as your teacher wrote it.
> [Check what I read]  [Try a similar one I can check]  [Save it for a grown-up]

- No hints and no cat version for that problem, because those could teach a wrong method. The similar problem appears only when a checked template exists for that skill.
- After she saves one: "Saved. Your parent can see it here. We don't share it with other people." The typed problem is kept on the app's server for 30 days, because dev says a phone's browser may clear it sooner.

**What her parent sees**
- One screen: what she practiced, what is saved, and a "Delete everything" button. After it: "Deleted from the app now. Backup copies are gone within 30 days." Only the signed consent and the deletion date are kept.
- In 3b, if she types something worrying, the lesson stops, the app suggests a trusted adult, and her parent sees a flag (legal's rule).
- The consent page, not the app, carries the details: the name of the AI company that gets her text and photos, that it may hold them for up to 30 days and flagged content for up to 2 years, and how long scores are kept (legal's items).
- "We don't keep your photo" is legal's wording. "Photo deleted" would claim too much, because the AI company may hold it for up to 30 days.

**v2**
- Voice for the niece. Standard Whisper models got about 13 to 14% of words wrong on one set of children's speech [8]. Typing only is a firm v1 rule, because it means the app collects no child audio (legal).
- Diagrams in homework photos. Dev takes geometry only when the measurements are written as text.

### The moment worth telling a friend about

**The niece's math problem turns into her cat.** The problem says "find the area of a circle with radius 30 ft". The screen says: "Your cat roams up to 30 feet from the back door in every direction. How much ground is hers?" A circle appears around the door. She works it out, taps "Now do yours", and the original is the same thing without the cat. The line people repeat is "it did her math with her cat."

v1 delivers it with one interest, one checked template and one drawing made by code, so the picture never contradicts the math. It works in cat practice, before any photo is involved.

**I am less sure of this than in round 1.**
- *Against:* Khan Academy reportedly dropped its interests feature because it "wasn't seeing clear benefits" in progress or engagement [3]. The evidence below used problems written by researchers, not by a model.
- *For:* in a study of 145 ninth graders, problems personalized to interests were solved faster and more accurately. The students who had struggled most gained most, and the improvement was still there two months later [9].
- *The difference* may be depth. A follow-up study found the benefit depends on matching the problem to how the student already uses numbers in that interest [10].

So treat it as the moment that might get her to start, not as proof she will learn more. The paper test checks it before any code is written. If she shrugs at the cat problems, this moment is gone and the interest layer should go with it.

Tom's own version is quieter: "I did forty problems before coffee and never looked at my phone."

### Evidence

1. Khanmigo trial, 18 Tennessee middle schools, 2024 to 2026. [Hechinger Report](https://hechingerreport.org/proof-points-khanmigo-math-ai-tutor/), [KQED](https://www.kqed.org/mindshift/66662/students-didnt-get-answers-from-khanmigo-they-didnt-want-its-questions-either)
2. Repeated mic and camera prompts in home screen web apps. [WebKit bug 327237](https://bugs.webkit.org/show_bug.cgi?id=327237)
3. Khan Academy dropping interests, and the 5-second drop-off. Found by the competitive analyst; I opened it in round 2. Khan's own launch page doesn't mention a removal, and nobody on the team has checked the product. [Education Week, May 2026](https://www.edweek.org/technology/personalized-learning-in-math-has-proved-elusive-and-overhyped-can-ai-offer-a-breakthrough/2026/05)
4. A WebKit engineer says Safari supports lasting per-site access; a developer on iOS 18.5 says the setting went back to "Ask" after opening the home screen version. [WebKit bug 215884](https://bugs.webkit.org/show_bug.cgi?id=215884)
5. Shortcuts, read through search excerpts. [App trigger](https://support.apple.com/guide/shortcuts/apde31e9638b/ios), [running automatically](https://support.apple.com/guide/shortcuts/apdfbdbd7123/)
6. Redirecting from an opened app; no Apple answer in the thread. [Apple Developer Forums](https://developer.apple.com/forums/thread/850613)
7. Learning styles: 21 studies, 1,712 people, small average effect (g = 0.31), low study quality. [Frontiers in Psychology 2024](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2024.1428732/full)
8. Whisper-Small 13.93% and Whisper-Medium 13.23% word error on children's speech before tuning. Other services may differ. [Kid-Whisper](https://arxiv.org/abs/2309.07927v3)
9. Personalized algebra problems. [Education Week 2012](https://www.edweek.org/teaching-learning/studies-find-payoff-in-personalizing-algebra/2012/09)
10. Walkington and Bernacki on depth of personalization, abstract-level only. [Paper](https://www.doi.org/10.1007/S40593-018-0168-1)

Also relevant:
- **Interrupting the feed works.** People using the one sec app backed out of 36% of attempts to open a chosen app. They were self-selected, there was no control group, and one author made the app. It does not show that people replace the feed with learning. [PNAS 2023](https://pmc.ncbi.nlm.nih.gov/articles/PMC9974409)
- **Broken streaks.** A secondary source reports research that people who break a streak are more likely to quit. I did not read the original. [The Decision Lab](https://thedecisionlab.com/insights/consumer-insights/streak-creep-the-perils-of-too-much-gamification)
- **Voice math drills exist.** Multo ($9.99, times tables and division) takes spoken answers on the device, with no ratings yet. [Multo](https://apps.apple.com/us/app/id6772526778)

Teammates' facts are credited to their files where I use them.

**Whose words I used:** "doom scroll" and "most days" are from the brief. The niece's side is in plain words I chose, because nobody has recorded hers.

### Confidence and gaps

- **High:** the repeated mic prompt, and students abandoning a question-only tutor.
- **Medium:** light versions over cuts. The hours come from the cost estimator, who rates their own hour figures low confidence.
- **Low:** interests as a reason to come back; the Safari tab route; the Shortcuts redirect; voice speed.
- **Assumed:** the family uses iPhones, and the niece is in elementary or middle school.
- **Not done:** I tried none of these apps hands-on and found no useful Reddit threads.

**Does the journey produce the data pricing's pass marks need?** Yes, as long as practice comes before photos.

| Test | Answer | What has to change |
|---|---|---|
| A. Tom's mornings | Yes, with care | The app logs drill minutes; Screen Time gives scroll minutes. Drill time in a Safari tab may be filed under Safari (inferred), so list it separately. Same blocker throughout. |
| B. Other adults, unprompted | Mostly | The app logs sessions, but Tom has to note any time he brings it up. Automatic redirects stay off in their weeks 3 and 4. |
| C. The niece | Yes, with 3a first | The test needs the app to stay on skill A for four weeks. Homework photos can't do that, so they switch on afterwards (pricing agrees). Pick two older gaps that class isn't teaching now, or a rise could be school. |

**Tom's marks:** 10 of 14 win mornings in the no-code test. In month one, 20 of 28 is a pass and under 15 is a stop (lead's ruling).

### Questions for Tom

1. Which app do you open first in the morning, and where are you when you do it? Talking aloud in bed next to someone is a different product from talking in the truck or the kitchen.
2. For learning style, compared streaks, the 20-hour goal and achievements: light or full version of each?
3. If the paper test works, can the niece's cat practice be built second, ahead of your coding quizzes, with homework photos after it?
4. Does "20 hours per interest" mean hours on a topic you want to learn, such as coding, or hours of anything taught through an interest, such as boats?
5. Which phones do you, Lauren and the niece use, and which earbuds do you wear?
6. Would the niece's parent do the paper test with her, and tell you only which problems she finished and picked?

### Changed after team review

1. **Four must-haves: from "leave out" to "light version".** The cost estimator shows cutting them saves at most 5 hours. I also called learning style a "quiz"; the brief never says that.
2. **Interests: less confident.** The competitive analyst found a report that Khan Academy dropped its interests feature. The moment stays, with the evidence against it shown.
3. **The niece starts now, on paper,** from contrarian. She no longer waits behind Tom's drill.
4. **New 5-second limit** for the niece's flow, from the Khan article.
5. **One phone test,** using dev's plan. It puts the Safari tab first and the home screen app last.
6. **Niece's release split in two,** practice before photos, because pricing's two-skill test can't work on assigned homework.
7. **Consent is her parent's alone,** from legal. I had written "an adult".
8. **Feed blocker instead of my Shortcuts redirect** through month one, from pricing and contrarian, so the test measures one thing.
9. **"5 of 7 mornings" stays,** now counted as drill mornings, at the same rate as the lead's ruling of 20 of 28.
10. **The niece's practice moves up to second** if the paper test works and her parent agrees, in answer to contrarian. Homework photos stay later.
11. **Her first session,** from legal: typing only, "We don't keep your photo", "Your parent can see your work", 30-day limits, and a set response to worrying messages.
12. **Saved problems live on the server,** from dev. I had written "nothing is sent to anyone", which would no longer be true.

13. **Cat practice runs no AI,** from dev. Her first screen no longer says "I'm an AI" until homework photos arrive.

**Settled with dev:** if she quits before confirming a photo, the app keeps nothing. The AI company may still hold it for up to 30 days, and a picture picked from her camera roll stays on her phone.

**Not tested:** nothing here has been tried on a phone or with a child.
