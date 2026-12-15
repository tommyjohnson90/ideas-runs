## Cost estimator

Prices read 2026-12-10. "Guess" marks a number with no source. Hours are my estimates. Figures written "a / b" are low / high.

**Status:** final for round 2. Dev confirmed the joint numbers (days, hours, monthly run, caps), fit confirmed the hours, and legal found the child gate hours reasonable.

### Bottom line

Start with the phone test and morning drill: 14 to 40 of Tom's hours, no build cash, and $5 to $7 a month. All of v1 is 50 to 161 hours, $28 to $685 in cash, and $10 to $32 a month for two adults and one child, so the $25 limit needs a cap per person.

### Estimate table (low / high: build, monthly run, Tom's hours, for v1 and each later version)

Low: things go right and Tom reuses what he has. High: normal friction, one rewrite, and a paid math tutor checking the homework test set.

**v1, by dev's releases**

| Release | Build days (dev) | Tom's hours (cost) | Build cash | Monthly run once live | Who is using it |
|---|---|---|---|---|---|
| 0. Phone test | 0.5 / 1 | 2 / 5 | $0 | $0 | Tom |
| 1. Voice math drill | 2 / 3 | 12 / 35 | $0 | $5 / $7 | Tom |
| 2. Coding and adults | 4 / 6 | 7 / 20 | $1 / $5 (guess) | $6 / $16 | 2 adults |
| 3a. Cat practice | 3 / 4 | 10 / 34 | $0 | Not priced alone | Adds the niece |
| 3b. Homework photos | 7 / 11 | 19 / 67 | $27 / $680 | $10 / $32 uncapped, $25 capped | 2 adults, 1 child |
| **All of v1** | **16.5 / 25** | **50 / 161** | **$28 / $685** | **$10 / $32 uncapped, $25 capped** | |

- **Build days** are how long the agents take. **Tom's hours** are only what he spends himself: rulings, testing and review. They overlap, so never add them.
- My high hours include one rewrite. Dev's days don't; dev guesses a rewrite could roughly double the release it hits.
- Monthly run is the running total at that point, not added release by release.
- The 3a / 3b split of my 29 / 101 hours for release 3 is my estimate, and dev's file now uses it.

**Calendar, set by Tom's hours**

| Hours per week | Phone test and drill | All of v1 |
|---|---|---|
| 5 | 3 / 8 weeks | 10 / 32 weeks |
| 10 | 2 / 4 weeks | 5 / 16 weeks |

**Tom's time, priced separately.** No hourly rate is recorded, so $100 is a placeholder. Phone test and drill: $1,400 / $4,000. All of v1: $5,000 / $16,100.

**Tom's hours after launch, per month:** 1 / 4 after release 1, 2 / 6 after release 2, and 5 / 18 after release 3, because an adult has to review what the tutor tells a child.

**Later versions, added to v1**

| Version | Build cash | Monthly run | Tom's build hours |
|---|---|---|---|
| Native app | $0 / $125 | +$0 / +$8 | +15 / +60 |
| Schools, tutoring or any public child version | $1,500 / $8,000 (guess) | +$75 / +$300 fixed (guess), plus about $4 / $15 per child | +40 / +150 |

**Where the hours go**

| Release | Breakdown |
|---|---|
| 0. Phone test | 2/5 |
| 1. Drill | Setup 2/5, enrolment code and profile 1/3, voice loop and problem templates 6/18, streak and cost log 1/3, 100-answer speech check and fixes 2/6 |
| 2. Coding and adults | Quiz drafting and tuning 3/10, approving 100 questions 2/4, adult profiles with light versions of comparison, achievements and the 20-hour goal 2/6 |
| 3a. Cat practice | Child gate 6/18, interest templates and hint ladder 3/11, testing with the niece 1/5 |
| 3b. Homework photos | Photo, solve, rework and tutor 9/34, 300-problem check 8/24, family testing 2/9 |

**The child gate, 6 / 18 hours and $0 in legal fees while it stays in the family**

| Item | Hours | In my round 1? |
|---|---|---|
| Parent's written consent, one page | 1 / 3 | Yes |
| Delete by default, deletion dates, a "delete everything" button, nickname profile | 1 / 4 | Yes |
| AI notice, comparison off for the child | 1 / 3 | Yes |
| Claude's safeguards for minors: filtering, a fixed response to worrying messages, the parent's view, a written privacy statement | 3 / 8 | No, new |

It moves forward with cat practice, because the niece is already using the app by then.

**Monthly run, all of v1**

| Line | Low | High |
|---|---|---|
| Cloudflare Workers Paid | $5.00 | $5.00 |
| Two adults, 15 minutes of speech a day | $0.46 (Whisper) | $4.68 (Nova-3) |
| Two adults, 10 coding answers a day | $0.34 (Haiku) | $6.04 (Sonnet) |
| OpenRouter 5.5% fee, adults only | $0.02 | $0.33 |
| One child | 40 problems x $0.09 = $3.60 | 100 problems x $0.15 = $15.12 |
| **Total** | **$9.42** | **$31.17** |

- The agreed figure stays $10 / $32. It was set before legal moved the child's calls to Anthropic directly, which takes under $1 off.
- **Caps that hold $25:** $5 for Cloudflare leaves $20, agreed as $5 for each adult and $10 for the child.
- **What the child's $10 buys:** about 66 problems a month at $0.15.

### Assumptions behind the numbers

- **Stack:** dev's. Cloudflare Workers Paid with a D1 database, Workers AI for adult speech, and the phone's own voice for output.
- **Claude route:** OpenRouter for adults, Anthropic directly for the child, as legal advises.
- **$0.15 a homework problem (dev)** covers reading the photo, two Sonnet 5.5 solves, Opus 5.5 on the 20% that disagree, the interest rewrite and its check, six Sonnet tutor turns, and a Haiku 5.5 check on each turn. $0.09 is the same with Haiku as the tutor. Token counts are dev's guesses.
- **No credit for free speech.** Cloudflare gives 10,000 free units a day, enough for about 21 minutes of Nova-3, so real speech cost may be lower.
- **No child voice in v1,** per legal and customer experience.
- **Homework testing:** low is 300 problems x $0.09 x 1 round = $27. High is 300 x $0.15 x 4 rounds = $180, plus a math tutor for 10 hours x $50 = $500.
- **Native app:** $99 a year to Apple and $25 once to Google, both from memory. The $8 a month is the Apple fee spread out, so don't count it twice.
- **Not counted:** Tom's existing Claude subscription, and a custom domain.

**Reuse.** About 8-14 hours of fit's original 12-20 applies to this design. Fit agrees on the total. It is already inside my low case, so don't subtract it.

| Asset | Fit's round 1 guess | What I count | Why |
|---|---|---|---|
| Voice recorder hook | 1-2 | 1-2 | Hold-to-talk today; hands-free is new work |
| Camera hook | 2-3 | 2-3 | Good match for homework photos |
| Transcription with fallback | 1-2 | 0 | Dev uses Cloudflare's speech models |
| Cost tracking | 1 | 1 | Copy the pattern, not the file |
| Jev pattern and test method | 5-8 | 2-4 | No router in v1, and nothing from the niece goes to Jev |
| Argus and Recall decisions | 2-4 | 2-4 | Settled choices |
| **Total** | **12-20** | **8-14** | |

### Biggest cost risks

1. **The niece's release is more than half of v1.** It takes 29 of 50 hours low, 101 of 161 high, and nearly all the cash. Khanmigo costs a parent $4 a month, so trying it first is the cheapest way to learn whether she will use a tutor like this.
2. **The price per homework problem is the shakiest input.** My own high count, without voice, is about $0.32 against dev's $0.15. At $0.32, v1 costs about $48 a month uncapped, and the child's $10 cap covers about 31 problems. Log the real cost of the first 20 problems and reset the cap from that.
3. **No cap, no $25.** The per-person cap and a hard monthly limit belong in release 1.
4. **Tom's hours clash with paid work.** PVD Sites has about 20 hours a week through January 1, and the low case for the drill is 14 hours.
5. **The hour ranges are wide** because no past build record stands behind them. Log Tom's hours during the phone test, then re-estimate release 1. This is contrarian's suggestion.
6. **iPhone microphone.** The phone test exists to settle this for 2 to 5 hours. If it fails, the drill estimate no longer holds.
7. **Going public resets the budget.** Legal says a public or school version needs a lawyer, parental-consent handling, and written security and retention policies, and has no sourced price for them.

**Costs that grow with each user, per month**

| Unit | Low | High |
|---|---|---|
| Adult | $0.41 | $5.53 |
| Child | $3.60 | $15.12 |
| Two adults and one child, before the fixed $5 | $4.42 | $26.17 |

Support time also grows with users, and so would payment fees if he ever charges.

**The cheapest step is before any of this.** The fit, pricing and contrarian files each propose testing Tom's mornings without code first. It costs $0 and could save all 50 to 161 hours.

### Evidence

Vendor pages read 2026-12-10.

| Fact | Source |
|---|---|
| Whisper turbo $0.0005/min, Nova-3 $0.0052/min for recorded clips ($0.0092 streaming); 10,000 free units a day, on the paid plan too | https://developers.cloudflare.com/workers-ai/platform/pricing/ |
| Workers Paid $5 minimum; free plan allows 10 ms CPU per request | https://developers.cloudflare.com/workers/platform/pricing/ |
| D1 restores to any point in the last 30 days on Paid at no extra cost | https://developers.cloudflare.com/d1/reference/time-travel/ |
| Per million tokens in/out: Haiku 5.5 $0.10/$0.50, Sonnet 5.5 $2/$10, Opus 5.5 $4/$20 | https://platform.claude.com/docs/en/about-claude/pricing |
| OpenRouter 5.5% fee on credit purchases | https://openrouter.ai/pricing |
| Supabase Free: no backups, pauses after a week idle; Pro from $25 | https://supabase.com/pricing |
| Claude Max includes $100 a month of API credit, Ultra $200, on Anthropic's own API only | https://platform.claude.com/docs/en/about-claude/api-credits-for-subscribers |

From teammates:
- Build days, stack, unit costs, what $0.15 covers: `findings/dev-architect.md` and dev's round 2 messages
- The child gate, the direct Anthropic route, no child voice, credit terms: `findings/legal-regulatory.md` and legal's round 2 messages
- Reuse hours: `findings/portfolio-fit.md`
- Khanmigo at $4 a month: `findings/competitive-analyst.md` and `findings/pricing-gtm.md`
- Tutor rates of $25-70 an hour (third-party figures), which support my $50: `findings/pricing-gtm.md`

### Confidence and gaps

- **High:** vendor prices.
- **Medium:** monthly run for releases 1 and 2.
- **Low:** homework cost per problem, and all of Tom's hours.
- **Very low:** any public version. No lawyer, insurer or parental-consent service was priced.

**A possible saving.** Claude Max and Ultra include API credit that works on Anthropic's own API, which is the route legal wants for the child. If Tom has that credit unused, it could cover her share and bring v1 to about $6 / $16 a month. Legal found nothing in the credit terms against it, but those terms say nothing about children or end users. Legal also has an open question on whether Anthropic's commercial terms fit a private family app.

### Questions for Tom

1. Is $25 a hard stop, so the app pauses a person at their cap, or a target?
2. How many hours a week can this have, and does it wait until January?
3. Would you accept the morning drill alone as the first release?
4. Which Claude plan are you on, and is its API credit already in use?
5. Do you already pay for Cloudflare Workers? If so, the $5 may already be covered.
6. What hourly rate should I use for your time?

### Changed after team review

| What changed | Round 1 | Now | Why |
|---|---|---|---|
| Two measures | Tom's hours only | Tom's hours beside dev's build days | Dev's days are not Tom's hours |
| Hosting | Supabase and Cloudflare, $0 / $15 | Cloudflare only, $5 | Dev: Supabase Free has no backups and pauses when idle, and checking algebra needs the paid plan |
| v1 monthly run | $9 / $111 | $10 / $32 for two adults and one child | Dev: code checks mental math, a fixed question bank replaces live question writing, and Opus runs only on disagreements. No child voice. The old high case also had five users |
| Cap | $4.80 each for five people | $5 per adult, $10 for the child | Pricing caught that $4.80 assumed free hosting |
| Tom's hours, drill | 16 / 53 | 14 / 40 | The phone test settles the microphone question before the build, and sign-in is simpler |
| Tom's hours, coding | 8 / 26 | 7 / 20 | Fixed question bank |
| Tom's hours, the niece's release | 24 / 87 | 29 / 101 | Claude's safeguards for minors add 3 / 8 to the 3 / 10 privacy hours I already had, and the check grew to 300 problems |
| Tom's hours, all v1 | 48 / 166 | 50 / 161 | Sum of the above |
| Release 3 | One release | Cat practice, then homework photos | Customer experience proposed it and dev agreed. Same total hours and days |
| Build cash, all v1 | $7 / $673 | $28 / $685 | Dev's gate uses 300 problems |
| Monthly hours after launch | 2 / 8 | 5 / 18 once the niece is using it | An adult reviews her sessions |
| Reuse | Not totalled | 8-14 hours, inside the low case | Checked against fit's 12-20 |
| Light versions of four must-haves | Not considered | No extra hours | Customer experience's versions fit inside the profile and comparison lines |

Fit asked whether phone testing was counted twice. It wasn't: round 1's phone testing line became release 0, and the 100-answer speech check is separate work.

Also removed: the note correcting context.md on Jev, since context.md is now fixed, and the Vercel and live-voice-model risks, since neither is in the design.
