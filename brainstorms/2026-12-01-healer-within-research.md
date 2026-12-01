# Growth Dashboard — Research Findings

Research run 2026-12-01 for the [growth dashboard brainstorm](2026-12-01-healer-within-growth-dashboard.md).

How to read this: findings come from web searches, mostly abstracts, summaries and official pages rather than full texts. Items marked **[unverified]** were not confirmed. Nothing here is legal advice. No decisions have been made; "recommendation" means a proposal to react to.

## 1. Keeping students practising

**The baseline is harsh.** Median 30-day retention for mental-health apps is about 3.3%; meditation apps about 4.7%. Our students paid for a workshop and have a relationship with Inna, so we should do better, but no data was found for that setting. Week 1 matters most.
Source: https://www.jmir.org/2019/9/e14567

**Streaks cut both ways.**
- Duolingo's own tests show small gains from streak mechanics (+1.7% to +3.3% retention).
- Headspace admits streaks are "a source of anxiety" for some users and lets people turn them off.
- Goals with built-in slack ("emergency reserves") keep people going after a miss.
- Recommendation: lead with totals that never reset ("days practised", total sessions). Use a weekly target such as 4 of 7 with grace days. Make consecutive streaks optional. After a gap, say "welcome back", never show a zero.
Sources: https://blog.duolingo.com/improving-the-streak ; https://www.headspace.com/articles/building-a-meditation-practice ; https://anderson-review.ucla.edu/emergency-reserves/

**Habits take about two months, not 21 days.** Median 59–66 days, with a wide range. So 7 and 30 days are early wins; 90 days is the realistic "this is now a habit" milestone.
Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC11641623/

**Anchor the practice to an existing routine.** "After I [make my tea], I will [do my process]" plans have a medium-to-large effect. In a Calm trial, anchoring to a routine and practising at a consistent time (especially mornings) predicted persistence.
- Recommendation: ask "after what will you practise?" during set-up and schedule one reminder at that moment.
Sources: https://mhealth.jmir.org/2021/12/e32794 ; https://pmc.ncbi.nlm.nih.gov/articles/PMC10131734/

**One focus at a time.** A single plan changed behaviour where multiple simultaneous plans did not (small studies).
- Recommendation: one primary focus plus at most one secondary per cycle; park other goals in a visible "later" list. Rescale the plan after missed days instead of building a backlog.
Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC4949534

**Human contact is the best-supported lever.** Guided programs outperform unguided ones (effect size 0.63 vs 0.34) and have about 12% higher completion. Peer-support apps retain best.
- Recommendation: light practitioner check-ins at reviews (day 7, day 30); optional cohort or challenge rounds; buddies share only the fact of practising, never goals or notes.
Sources: https://pmc.ncbi.nlm.nih.gov/articles/PMC8350612 ; https://www.jmir.org/2019/9/e14567

**Seeing change keeps people engaged.** "Insight into my own health" is a top engagement driver.
- Recommendation: optional 0–10 "how strong is this right now?" rating before and after each session, a one-line note, a trend per goal, and a 30/90-day review that re-asks the original ratings.
- Avoid clinical questionnaires (PHQ, GAD): they imply screening and create a duty to respond.
Sources: https://www.jmir.org/2021/3/e24387 ; https://formative.jmir.org/2026/1/e106118

**Audience.** For a 40–65 audience: large text and buttons, one main action per screen, labels beside icons, email-link sign-in (no passwords).
Source: https://www.nngroup.com/articles/usability-seniors-improvements/

## 2. How the AI should build the plan

- **Inna's mapping is the source of truth.** A catalogue she authors or approves: each process with what it is for, who should not use it or should go gently, prerequisites, length, intensity.
- **The AI only chooses from that catalogue.** With 30–150 processes the whole list fits in front of the AI each time. It returns process IDs from a fixed list, and code rejects anything else, so it cannot invent a process.
- **Fixed rules handle load and order** (daily cap, foundations first). Changes happen at weekly reviews by rules Inna approves.
- **Admin view for Inna/team:** edit mappings, pin or ban pairings, see what was recommended for what.
- **Intake: hybrid.** Short form (time, goals from a list, safety flags), then 2–4 open questions, then a summary the student confirms. Evidence on chat vs form is mixed.
- **Voice:** encouragement and process introductions written or approved by Inna, quoted and attributed. The AI writes only the connecting text. Present it as an AI guide to Inna's method, never as Inna in first person, no voice clone. AI disclosure is now legally required in the EU and California.
- **Testing:** a standing test set (medical questions, crisis wording, requests outside the catalogue) run on every change.
Sources: https://arxiv.org/abs/2505.03336v2 ; https://www.apa.org/topics/artificial-intelligence-machine-learning/health-advisory-chatbots-wellness-apps ; https://www.jmir.org/2025/1/e78417 ; https://arxiv.org/pdf/2312.04059

## 3. Safety, privacy and legal

**Privacy law applies in full.**
- Australia: the small-business exemption does not cover a business providing a health service (including emotional/psychological) that holds health information. Health information is "sensitive" and needs consent. From 10 Dec 2026 the privacy policy must disclose automated decision-making.
- EU/UK: trauma and health text is special category data: explicit consent, impact assessment, right to erasure.
- US: Washington's My Health My Data Act and the FTC cover non-medical wellness apps. BetterHelp was fined $7.8m for sending health data to ad platforms.
- Build implication: separate, explicit consent at intake; a health-data notice; **no ad or analytics trackers on any screen that carries intake data**; in-app export and delete; a breach plan.
Sources: https://oaic.gov.au/agencies-and-organisations/faqs-for-agencies-orgs/businesses/small-business ; https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/lawful-basis/special-category-data/what-are-the-rules-on-special-category-data/ ; https://iapp.org/resources/article/washington-my-health-my-data-act-overview ; https://www.ftc.gov/news-events/news/press-releases/2023/07/ftc-gives-final-approval-order-banning-betterhelp-sharing-sensitive-health-data-advertising

**"It doesn't leave anywhere" is not literally achievable with AI.** The intake text has to be sent to the AI provider to be read. What can be promised: the provider does not train on it, minimal retention, names and emails stripped first, never used for marketing, never visible to practitioners without consent, deletable by the student. The promise needs wording to match.
Source: https://platform.claude.com/docs/en/build-with-claude/api-and-data-retention

**Stay a recommender, not a chat companion.** Illinois and Nevada ban AI delivering therapy; California and New York regulate companion chatbots; Utah exempts scripted content such as guided meditations. A structured "intake, then recommended processes and a plan" tool likely sits outside these laws; open-ended emotional conversation moves it inside. **A lawyer must confirm.**
Sources: https://ourtake.bakerbotts.com/post/102lr2p/illinois-enacts-first-in-the-nation-guardrails-on-ai-therapy ; https://www.ebglaw.com/health-law-advisor/utah-law-aims-to-regulate-ai-mental-health-chatbots

**Crisis handling.** Every piece of free text is screened for suicide, self-harm and abuse wording before the AI plans anything. A match shows a fixed, human-written message with crisis lines for the student's country. A wellness chatbot (Tessa) was pulled in 2023 for giving harmful advice.
Source: https://www.npr.org/2023/06/08/1180838096/an-eating-disorders-chatbot-offered-dieting-advice-raising-fears-about-ai-in-hea

**Difficult experiences during practice are common.** In mindfulness programs 58% reported at least one adverse effect, 37% with some impact on functioning, about 6% lasting over a month; more likely with past trauma.
- Build implication: an "I'm struggling right now" button (short grounding audio, crisis lines, a way to reach a person); easy stop mid-session; notes on intense processes; a gentler option; "how did that feel?" after sessions; no guilt notifications.
Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC8845498

**Health claims.** The app (including AI output and testimonials) should say "supports wellbeing / self-reflection", not "heals trauma" or "treats". Standard disclaimer: not a medical service, does not diagnose or treat, continue prescribed treatment. The Australian medical-device exclusion for wellness software is under review and may tighten.
Source: https://www.tga.gov.au/resources/guidance/understanding-regulation-software-based-medical-devices

**Practitioner bookings.** "Certified" must be backed by a real, re-checked process (certification, insurance, code of conduct). The platform is responsible for its own claims under Australian Consumer Law. Practitioners should see a student's intake only with consent for that booking.
Source: https://legalvision.com.au/acl-online-marketplace

**Minors.** Simplest position: 18+ with an age confirmation.

**For a lawyer:** health-service-provider status; EU/UK set-up; US chatbot-law scope; claims wording; practitioner terms and insurance.

## 4. How to build it

**Phone app: a home-screen web app alone is not enough on iPhone.** Long-standing Apple bugs stop audio when an installed web app goes to the background or the screen locks, and offline audio can be wiped. For 10–60 minute guided audio this is a deal-breaker.
- Recommendation: one web codebase, delivered as the website and wrapped as a real App Store / Play Store app with native audio, notifications and offline.
- Consequence: Apple and Google developer accounts, app review, and Apple's rules. Apps may unlock content bought elsewhere, but (outside the US) may not link to buying it. One-to-one sessions may be paid by card in-app; group sessions would have to use Apple's payment system.
Sources: https://bugs.webkit.org/show_bug.cgi?id=198277 ; https://developer.apple.com/app-store/review/guidelines/

**Go High Level link.** GHL stays the place people buy. A GHL workflow tags the contact on purchase (e.g. `app-level-1`) and notifies the app; a nightly check reconciles. GHL cannot log members into an outside app, so the app uses its own email-link login matched on the purchase email. **[partly unverified: GHL docs were not reachable; reading a contact's existing course access directly was not confirmed.]**
Source: https://marketplace.gohighlevel.com/docs/category/webhook

**Audio hosting.** Private storage with short-lived links issued only to entitled students. Cost at this scale: a few dollars a month. Nothing fully prevents someone recording audio; the aim is deterrence.
Source: https://developers.cloudflare.com/r2/pricing/

**"Listened to the end".** Count seconds actually played (skipping ahead does not count), mark complete at roughly 90–95% played. [Engineering judgement.]

**Bookings.** GHL calendars can take payment but cannot split it to practitioners. Options: the business collects and pays practitioners manually (simple), or Stripe Connect pays practitioners automatically with a platform fee (more build).

**Reminders.** App notifications first; email/SMS from GHL as fallback.

**Off-the-shelf platforms** (Passion.io, Kajabi app, Mighty, Circle, GHL branded app): $99–$600 a month; none confirmed to offer GHL-driven unlocking, automatic completion, a private AI plan and practitioner payouts together. Custom build is justified. Insight Timer for teachers and Aura were not researched.

## 5. Feature ideas not yet in the brainstorm

- "I'm struggling right now" button
- Before/after 0–10 rating and a per-goal trend
- Anchor question ("after what will you practise?")
- Weekly target with grace days instead of a strict daily streak
- "Later" list for parked goals; one focus at a time
- Short 3–5 minute versions of key processes for busy days
- Offline downloads, sleep timer, resume where you left off, favourites
- Private one-line note after a session
- Calendar view of days practised
- 30/90-day review that replays the starting ratings
- Practitioner check-in at reviews; needs-based "consider a session" prompts with the reason shown
- Optional cohort or challenge rounds (e.g. alongside each live workshop)
- Support during the live 10 days: today's teaching, today's process, rest-day guidance
- Export and delete my data
- Admin view for Inna's team
