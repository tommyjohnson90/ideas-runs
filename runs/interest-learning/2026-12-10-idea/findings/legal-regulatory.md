## Legal and regulatory reviewer

*Updated in round 2, 2026-12-10. This is not legal advice. The niece's age and state are unknown, so the plan assumes she could be under 13.*

### Bottom line

Tom's own drill can start now. Before the niece uses the app, get her parent's written yes, keep Google's models out, call Claude directly from Anthropic for her, and have her type instead of speak; a public version for children is a separate project that needs a lawyer first.

**Three cases, three answers**

| Case | COPPA (the US children's privacy law, under 13) | Provider terms | What to do |
|---|---|---|---|
| Tom and other adults only | Not triggered | Normal terms | Go |
| Family, including the niece, free and private | Probably not triggered, because the law covers services "operated for commercial purposes" (my reading; I found no FTC statement on family apps) | **Apply in full.** I found no family exception | Go, after the gate below |
| Public, schools or tutoring | Applies if aimed at under-13s, or if Tom actually knows an under-13 is using it | Apply in full, with possible audits | Stop and see a lawyer first |

**Gate before the niece's first session**

1. **Written consent from her parent or guardian.** Tom and Lauren can't give it unless one of them is her legal guardian. One page: what is collected, which AI company receives it, how long it is kept, how to have it deleted.
2. **No Google models** in any build she can open.
3. **Claude called directly from Anthropic** for her profile, not through OpenRouter.
4. **Typing and tapping only in v1.** No child audio is collected. If she speaks later, use Whisper on Cloudflare, not Nova-3.
5. **Nothing she writes, says or photographs goes to Jev.**
6. **Delete by default.** Drop the photo once the problem is confirmed. Remove location data. Ask for the problem only: no face, name or school.
7. **A nickname profile**, with nothing identifying in prompts.
8. **No streak comparison with other users** unless her parent turns it on.
9. **A clear "this is an AI and it can be wrong" notice,** and a line telling her that her parent can see her work.
10. **End dates on what is saved.** Tutoring text and saved problems: 30 days. Scores and attempts: when the test ends unless her parent renews, or after 90 days without use, whichever comes first. (The periods are my judgment.) Her parent can delete everything sooner; only the signed consent and the deletion date are kept.
11. **A fixed response if she types something worrying:** stop the lesson, suggest a trusted adult, flag it to her parent.

**Which items apply when.** Dev splits her part in two.

| Release | What it does | Gate items that apply |
|---|---|---|
| 3a, cat practice | Pre-written, adult-reviewed problems and hints. No AI model runs, no photo, no free typing | 1, 2, 4, 5, 7, 8 and 10, plus the parent-can-see line. No AI notice is needed, because she isn't dealing with an AI. Say "a problem here can be wrong, tell us" instead |
| 3b, homework photos | Live tutoring, photos and free typing | All of them, with a **new signature** from her parent, because photos and an AI company are new |

**What changes with her age**

Build for under 13. If she turns out to be 13 or over, the gate barely moves.

| Item | Under 13 | 13 to 17 |
|---|---|---|
| Parent's consent | Required | **Softer:** no longer a COPPA matter, still strongly advised |
| COPPA if the app ever goes public | Applies to her | **Drops away** for her; other privacy laws may still apply |
| OpenAI as a provider | Only with zero data retention in place first, which needs OpenAI's approval | **Opens up,** with safeguards |
| ChatGPT as a ready-made alternative | Not available | **Opens up,** with parental consent (competition's finding, not rechecked) |
| Khan Academy account | Parent must approve it (search excerpts only) | **May not need approval** for the basic account (inferred); Khanmigo still needs the parent |
| Gemini, ElevenLabs and Deepgram limits | Apply | Same. Their cut-off is 18 (Deepgram: or the local age of consent, if higher) |
| Anthropic's safeguards | Apply | Same. It defines a minor as anyone under 18 |
| OpenRouter's 18+ question | Open | Same |
| Jev hold, delete by default, nickname, no comparison, AI notice | Apply | Same |

**A cleaner first step:** her parent could try Khanmigo first. The parent must be 18 or older, live in the US and have a US billing address. The parent signs up, then switches it on for the child. It may not work if her Khan Academy account belongs to a school district or an active classroom [38]. Tom would hold no child data at all.

### Issues table (issue, trigger, regulator, consequence, usual handling, blocks v1?)

| Issue | Trigger | Regulator | Consequence | Usual handling | Blocks v1? |
|---|---|---|---|---|---|
| **Gemini and minors** | Google's API terms bar use in a service "directed towards or is likely to be accessed by" under-18s [1]. Google Cloud says the same of its Generative AI Services [2]. OpenRouter holds the customer to each model's terms [3] | Google and OpenRouter, by contract | Loss of access; breach of terms | Use Claude, as dev and cost now plan | **Yes, for any build the niece can open** |
| **Claude through OpenRouter for a child** | OpenRouter's terms say "You must be at least 18 years of age to use the Service", and Tom must hold his customers to the whole agreement [3] | OpenRouter, by contract | Loss of access | Call Anthropic directly for her. OpenRouter is fine for adults | **Yes, for the niece,** but easy to avoid |
| **Claude served by Google** | OpenRouter's docs say zero retention removes Anthropic's own endpoints, leaving Amazon Bedrock and Google Vertex [4]. Google puts Claude under its "Separate Offerings" terms [39], so its under-18 ban may not reach it, but nothing I found says so outright | Google, by contract | Possible breach without noticing | If OpenRouter is used, allow Bedrock only, as dev plans for adults, and set the account to "ZDR only" | Avoided by calling Anthropic directly |
| **Consent for the niece** | Collecting a child's photos, interests and learning record | FTC if COPPA applies; otherwise family trust | Family fallout now; civil penalties if the service is commercial | Signed one-page consent, kept on file with its date and version | **Yes, for the niece.** Not for Tom |
| **COPPA** | A commercial service aimed at under-13s, or actual knowledge of an under-13 user [5][6] | FTC | Up to $53,088 per violation, per the FTC's FAQ [6] | Notice to parents, verifiable consent, written security program, written retention policy, vendor assurances [7][8][9][10] | Family: probably no. **Public: yes** |
| **Drifting from family to commercial** | Running it under Brokkr, taking money, adding ads, or piloting it for schools or tutoring | FTC | The "not commercial" argument weakens or disappears | Keep it personal, unlisted and invite-only until a deliberate decision to go public | No |
| **Voice** | A recording of a child's voice is personal information, and so is a voiceprint that can identify someone [5]. Nova-3 on Cloudflare links to Deepgram's terms: 18 or the local age of consent, whichever is higher, and Tom answers for his end users [11][12] | FTC; Deepgram, by contract | COPPA exposure if commercial; loss of access | No child voice in v1. COPPA's audio exception needs no other personal information collected with it [7], so a saved profile probably rules it out (inferred). Never identify people by voice | Adults: no. **The niece: yes, unless she types** |
| **Browser speech recognition** | Some browsers send audio to a web service by default [13] | None directly | Audio goes to a company Tom has no agreement with | Dev already plans to transcribe through Cloudflare instead | No |
| **Homework photos** | Photos can catch a face, name, school or classmate. An image of a child is personal information [5] | FTC; school rules | Privacy exposure, including for children whose parents never agreed | Problem-only capture, crop, strip location data, delete after confirmation | Family: no, with those steps |
| **Backups and logs** | Dev's database can be restored to any point in the last 30 days on Cloudflare's paid plan, which dev and cost now plan from release 1 (dev's finding). Cloudflare's AI Gateway can store content if logging or caching is on [14] | FTC if COPPA applies | "Deleted" data that still exists | Say "up to 30 days" in the consent form; leave logging and caching off for her | No |
| **Streaks and comparison** | v1 compares streaks between users. From 2027-01-01 Colorado bars giving known minors points or rewards for engagement, for AI services open to the public [15]. TypeSafe also restricts services designed to encourage "compulsive or excessive use by minors" [16] | Colorado AG; TypeSafe | State enforcement; loss of Jev | Reward mastery, not time spent; no leaderboard for minors | Family: no, but off for the niece. **Public: redesign** |
| **State chatbot laws** | Rhode Island's AI companion law starts 2027-01-01, with penalties up to $15,000 a day [17]. It targets systems that simulate a sustained relationship, remember the user and ask unprompted emotional questions. California's newer child rules mostly start 2027-07-01 [18] | State AGs; private lawsuits in some states | Fines, required safety protocols and reports | Keep the tutor on the subject: no friend persona, no unprompted emotional questions | Family: no. Public: state-by-state check |
| **Schools** | Selling to or piloting with a school | FTC, US Department of Education, states | Contract loss; privacy violations | A school can consent for parents only for educational use, not other commercial use [6]. Expect student-data contracts | No, later |
| **Marketing claims** | Saying it raises grades, or works because it matches a "learning style" | FTC | Lumosity paid $2 million in 2016 over unsupported claims, including school performance [19]. Three teammates found weak evidence for learning styles | Describe what it does; claim results only with evidence | No |
| **Wrong answers** | The tutor teaches a wrong method | Consumer protection if public | Low legal risk while free and in the family; it is Tom's own kill criterion | Dev's code-checked answers and "not sure" verdict are the right control. Never advertise "always correct" | Not legally |
| **Worksheets and characters** | Storing or sharing publishers' worksheets, or producing images of famous characters | Copyright and trademark owners | Takedowns or claims | Private, noncommercial use is lower risk, though not automatically fair use [20]. Don't build a shared worksheet library | No |
| **Hosting on Vercel's free plan** | Personal or non-commercial use only, and content can be used to train AI unless you opt out [21] | Vercel | A child's data used for training | Use Cloudflare, as dev and cost now plan | No |
| **Payments, marine rules, insurance licensing, marketplace rules, physical products** | Not part of this idea | None | None | None | No |

**Claude for the niece: direct or through OpenRouter?**

| | Anthropic directly | Through OpenRouter |
|---|---|---|
| Anthropic's rules for minors | Apply | Apply too. The usage policy names customers who come through cloud providers and authorized resellers, and end users of products built on Claude [22]. OpenRouter passes model terms through as well [3] |
| Another company's age rule | None | OpenRouter's 18+ rule. It is written for the person agreeing to the terms, but I found nothing saying a child using Tom's app is fine |
| Retention | Deleted within 30 days; flagged content up to 2 years [23]. Zero retention only by arrangement with sales [24] | Zero retention available, but through Bedrock or Vertex |
| Verdict | **Use this.** Put the 30 days in the consent form | Fine for adults |

Anthropic's one "must" for products serving minors is telling users they are dealing with an AI. Age checks, filtering, monitoring and a public statement of COPPA compliance are worded as "should" or "may" [25]. One loose end: its commercial terms are written for organizations and say the services are "not for consumer use" [26]. Tom should ask Anthropic support whether a private family app fits.

**Provider terms on minors**

| Provider | What the terms say | Verdict for a build the niece uses |
|---|---|---|
| **Google Gemini** | Not in services likely to be accessed by under-18s [1][2]. Unpaid use can improve Google's products and be seen by human reviewers [1] | **No** |
| **Anthropic, direct** | Allowed with safeguards [25]. I found no zero-retention condition for under-13s | **Yes** |
| **OpenRouter** | 18+ to use the service; Tom is responsible for following model terms [3] | **Adults only** until OpenRouter confirms otherwise |
| **OpenAI** | Allowed with safeguards. For under-13s, no personal data unless zero data retention is in place first [27], which needs approval [28] | **Not needed.** Open at 13 and over |
| **Cloudflare Workers AI, Whisper** | The Cloudflare terms I read don't mention minors. Inputs aren't kept after processing or used for training [14][29] | **Yes, with consent,** if she ever speaks |
| **Cloudflare Workers AI, Nova-3** | Cloudflare links the model to Deepgram's terms [11], which are 18+ or the local age of consent [12] | **No.** Fine for adults |
| **Deepgram, direct** | Same age rule. May train on content unless each request opts out [12] | **No.** Fine for adults with the opt-out |
| **Cloudflare, hosting her profile and attempts** | The terms I read don't mention age or minors [29] | **Yes, with consent.** A public version needs its data-protection commitments checked |
| **Amazon Bedrock** | In the parts of AWS's service terms I could read, no age or COPPA rule for Bedrock [40]. The end of the page was cut off | Acceptable as a host, but reaching it through OpenRouter leaves the 18+ question open |
| **TypeSafe (Jev)** | Privacy policy says no part of the services is directed to children [30]. Customer agreement: no training on customer data without consent, but broad rights over telemetry [31]. No fixed retention period [32]; zero retention is for enterprise customers [33] | **No.** Fine for adults |
| **AssemblyAI (speech)** | Bars collecting children's personal information without proper disclosures and consent [34] | Possible with consent; not in anyone's plan |
| **ElevenLabs (voice)** | Under-18s may not use the services [35]. I didn't check its business terms | **No** |

### Name and trademark check

There is no product name yet. "Interest-learning" is a description, and I didn't search it. I checked "Mnemo" because the brief calls this "a new Mnemo".

- **Avoid "Mnemo" for anything public.** Several learning apps already use it, including Mnemo: Flashcards & Vocabulary (App Store, September 2026), Mnemo Major System Trainer, and a free desktop study app called mnemo [36].
- **Trademark:** a third-party tracker lists a pending US application for MNEMO, serial 99547128, owned by Mnemo, Inc. It was filed 2025-12-14 in classes 9 and 42 and appears to cover photo and image software [37]. That status dates from May 2026. The USPTO's own page loaded without the record, so I couldn't confirm it.
- **Domains:** mnemo.com belongs to a Spanish cybersecurity company. mnemo.app didn't respond, so its status is unknown.
- It is also easily confused with Tom's own "Mneme".
- For family use, any private working name is fine.

### Questions for a lawyer

None of these need paying for while it stays in the family. Ask them before any public, school or paid version.

1. Is a free, invite-only family app outside COPPA's "operated for commercial purposes" test, and does that change if the same code later becomes a product?
2. Is sending a child's data to AI providers a "disclosure" that needs its own separate consent, or is it covered as service-provider use? This also decides whether the simpler email or text consent methods are available, since those are only for operators that don't disclose children's data.
3. Which state AI chatbot, children's privacy and student-data laws would cover a subject tutor, and do any exempt education?
4. Which company should own a public version, and what insurance should it carry?
5. What do the consent form, privacy notice and school contract need to say?

### Evidence

I read these pages on 2026-12-10 through a tool that returns short quotes and summaries, not full text, unless marked "search result". Check the exact wording before relying on it.

1. Gemini API terms, effective 2026-03-23: https://aistudio.google.com/docs/terms
2. Google Cloud service terms, section 20(d): https://cloud.google.com/terms/service-terms
3. OpenRouter terms, updated 2026-08-31, sections 2, 5.1 and 5.2: https://openrouter.ai/terms
4. OpenRouter zero data retention: https://openrouter.ai/docs/guides/privacy/zero-data-retention, and provider selection (`only`, `ignore`, `zdr`): https://openrouter.ai/docs/guides/routing/provider-selection
5. COPPA definitions: https://www.law.cornell.edu/cfr/text/16/312.2 and https://www.law.cornell.edu/uscode/text/15/6501
6. FTC COPPA FAQ (A.2, A.12, B.2, F.1, N.1): https://www.ftc.gov/business-guidance/resources/complying-coppa-frequently-asked-questions
7. Parental consent and the audio exception: https://www.law.cornell.edu/cfr/text/16/312.5
8. Notices to parents: https://www.law.cornell.edu/cfr/text/16/312.4
9. Security program and vendor assurances: https://www.law.cornell.edu/cfr/text/16/312.8
10. Retention and deletion: https://www.law.cornell.edu/cfr/text/16/312.10. Most of the 2025 rule changes had to be met by 2026-04-22: https://www.govinfo.gov/content/pkg/FR-2025-04-22/html/2025-05904.htm
11. Nova-3 on Cloudflare: https://developers.cloudflare.com/workers-ai/models/nova-3/. Cloudflare's terms require following third-party model terms: https://www.cloudflare.com/service-specific-terms-developer-platform/
12. Deepgram terms, updated 2026-08-06: https://deepgram.com/terms
13. Browser speech recognition: https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition
14. Workers AI data usage: https://developers.cloudflare.com/workers-ai/platform/data-usage/
15. Colorado HB26-1263, official summary: https://leg.colorado.gov/bills/hb26-1263
16. TypeSafe acceptable use policy, section 2.4: https://typesafe.ai/acceptable-use
17. Rhode Island S 2195 Substitute A: https://webserver.rilegislature.gov/BillText26/SenateText26/S2195A.htm. Signed 2026-06-22 (search result, Transparency Coalition)
18. California SB 1119, law firm summary: https://www.zwillgen.com/artificial-intelligence/adams-law-california-raises-the-bar-for-child-chatbot-protections/
19. FTC and Lumosity, 2016 (search result): https://www.ftc.gov/news-events/news/press-releases/2016/01/lumosity-pay-2-million-settle-ftc-deceptive-advertising-charges-its-brain-training-program
20. Fair use: https://www.copyright.gov/fair-use/
21. Vercel terms, sections 3 and 4: https://vercel.com/legal/terms
22. Anthropic usage policy, effective 2026-12-08: https://www.anthropic.com/legal/aup
23. Anthropic retention: https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data
24. Anthropic zero retention: https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
25. Anthropic guidelines for organizations serving minors, 2026-03-16: https://support.claude.com/en/articles/9307344-responsible-use-of-anthropic-s-models-guidelines-for-organizations-serving-minors
26. Anthropic commercial terms, effective 2025-06-17: https://www.anthropic.com/legal/commercial-terms
27. OpenAI under-18 API guidance: https://developers.openai.com/api/docs/guides/safety-checks/under-18-api-guidance
28. OpenAI data controls: https://developers.openai.com/api/docs/guides/your-data
29. Whisper on Cloudflare, tagged "Zero data retention": https://developers.cloudflare.com/workers-ai/models/whisper-large-v3-turbo/. Cloudflare's general terms, updated 2025-09-12, don't mention age or children: https://www.cloudflare.com/terms/
30. TypeSafe privacy policy, updated 2025-11-19: https://typesafe.ai/privacy
31. TypeSafe customer agreement, updated 2026-09-23, sections 4.1, 4.3 and 10.3: https://typesafe.ai/legal/mca
32. TypeSafe data processing agreement: https://typesafe.ai/legal/data-processing
33. TypeSafe legal page: https://docs.typesafe.ai/legal.md
34. AssemblyAI acceptable use policy, section 2.2: https://assemblyai.com/legal/acceptable-use-policy
35. ElevenLabs terms, updated 2026-10-09: https://elevenlabs.io/terms-of-use
36. Existing Mnemo apps (search result): https://mwm.ai/apps/mnemo-flashcards-vocabulary/6811566830, https://apps.apple.com/us/app/id649905769, https://alternativeto.net/software/mnemo/about/
37. MNEMO application (search result only; the page didn't load): https://markinton.com/trademark/mnemo-99547128
38. Khanmigo sign-up rules: https://www.khanmigo.ai/parents. District limits and under-13 approval come from search results only, because Khan Academy's help pages and terms wouldn't load: https://support.khanacademy.org/hc/en-us/articles/13965308352781 and https://www.khanacademy.org/kids/terms-of-service (the second covers the separate Khan Academy Kids app)
39. Claude on Google Cloud: https://docs.cloud.google.com/vertex-ai/generative-ai/docs/partner-models/claude
40. AWS service terms, read in part, including section 50.12 on Bedrock: https://aws.amazon.com/service-terms/
41. Anthropic credit terms, effective 2024-03-04: https://www.anthropic.com/legal/credit-terms. Credits are for the account holder only; nothing found on end users or children

From this run: `context.md` (D-1269, the Argus Gemini choice), and `findings/dev-architect.md`, `cost-estimator.md`, `customer-experience.md` and `competitive-analyst.md`.

### Confidence and gaps

- **High:** Google's under-18 restriction on Gemini; Anthropic's minors rules applying through OpenRouter; OpenAI's under-13 condition; a child's voice and image counting as personal information.
- **Medium:** the family version falling outside COPPA. The wording is in the statute, but applying it to a family app is my inference.
- **Medium:** the Rhode Island companion law not reaching a subject tutor. I read a summary of the bill text, not the signed version line by line.
- **Unsettled:** whether OpenRouter's 18+ rule reaches a child using Tom's app; whether Google's ban covers Claude on Vertex; whether Deepgram's age rule fully carries over to Nova-3 on Cloudflare. The gate avoids all three.
- **Not checked:** Azure and Groq terms, the last part of the AWS service terms, Khan Academy's own terms and privacy policy (they wouldn't load), ElevenLabs' business terms, app store rules for children's apps, state biometric and student-privacy laws, and school rules on AI homework help.
- The mariner exam drill that moonshot and pricing suggest would be adults-only and skip this gate. I haven't reviewed it, including reuse of Coast Guard questions or emailing Tom's contacts.

### Questions for Tom

1. Is the niece under 13, and which state does she live in?
2. Who is her legal guardian, and will they sign a one-page consent?
3. Would that parent try Khanmigo first, before you build the homework part?
4. Will other children in the family use it? Each needs their own parent's consent.
5. Is this personal, or do you already see it as a future product? The answer affects the COPPA position.

### Changed after team review

- **Claude route (from dev's file):** round 1 approved OpenRouter for the niece. I now recommend calling Anthropic directly for her, because of OpenRouter's 18+ wording and because its zero-retention setting routes Claude through Bedrock or Google Vertex.
- **Speech (dev, cost, customer experience):** added Cloudflare's Whisper and Nova-3. Customer experience's typing-first plan means no child audio in v1, so that is now part of the gate.
- **Jev (dev):** round 1 said I couldn't find TypeSafe's API agreement. Dev linked its legal page, and I read the customer and data agreements. The hold is now a "no" for the niece's content.
- **Hosting (cost):** confirmed that Vercel's free plan can train on content unless you opt out. Cloudflare is the better fit. Dropped the Supabase note, since dev no longer plans to use it.
- **Backups (dev):** added the 30-day database restore window to the consent form.
- **Khanmigo (competition):** added who has to sign up, and suggested it as the cleaner first step.
- **Age (lead):** added the table showing what changes at 13.
- **Wrong answers (dev):** noted that code-checked verdicts are the right control.
- **Retention (dev, customer experience):** added end dates for what is saved, and what is kept after her parent deletes everything. "Until the parent asks" had no end date.
- **First session (customer experience):** the app should say "We don't keep your photo", not "Photo deleted", because Anthropic can hold inputs for up to 30 days. Added the parent-can-see line and the worrying-message response.
- **Bedrock and Vertex (dev):** added what AWS's and Google's terms say. The route is settled: dev's file now calls Anthropic directly for the niece and keeps OpenRouter on Bedrock for adults.
- **Two releases for the niece (dev):** added the table showing which gate items apply to cat practice (3a) and homework photos (3b).
- **Cost of the gate (cost):** cost prices it at 6 to 18 of Tom's hours and $0 in legal fees for the family version. Claude plan credits appear usable for the niece on the direct route [41].
