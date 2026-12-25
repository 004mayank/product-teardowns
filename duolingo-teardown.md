# Duolingo - Product Teardown

**Version:** v1 - Initial teardown
**Changes from v0:** First version - core thesis, positioning, product model, core loops, activation funnel, user journeys, competitive analysis, key trade-offs, metrics framework, open questions
**Lens:** Product Manager - Scope: publicly observable product behaviour, UX patterns, and inferred business logic

---

## Version history

| Version | Key additions |
|---|---|
| v1 | Core thesis, positioning, product model, core loops, activation funnel, user journeys, competitive analysis, key trade-offs, metrics framework, open questions |

---

## TL;DR

Duolingo's thesis is that the hardest part of learning a language is not the content, it is showing up. Grammar books, flashcards and classroom courses have existed for a century and the main reason people fail with them is that they stop after two weeks. Duolingo treats learning as a habit-formation problem first and a pedagogy problem second: three-minute lessons, a daily streak, weekly leagues, push notifications from an owl with a personality, and a path that always shows exactly one next thing to do. The result is the most-downloaded education app in the world and one of the few consumer subscription businesses that grew daily active users faster than monthly active users for several years in a row - a sign that the habit machine works.

The business model is freemium. The free tier is the full curriculum with ads and a limiting mechanic (hearts, now evolving into an energy-style system in some markets) that slows down mistake-heavy learners. Super (no ads, unlimited mistakes, practice hub) and Max (Super plus AI features such as Explain My Answer, Roleplay and Video Call with an AI character) carry the large majority of revenue, with the Duolingo English Test as a smaller, high-margin certification business. Duolingo has extended the same engine beyond languages into Math, Music and Chess, betting that "daily habit plus game layer" is a horizontal platform, not a language feature.

The risk is that the engine optimises for the thing it can measure (daily return) rather than the thing the learner actually hired it for (being able to hold a conversation). Two quality failures follow: (1) streak anxiety, where long streaks become a source of stress and users do the minimum lesson just to protect the number, and (2) the intermediate plateau, where users with hundreds of days of streak still cannot speak or understand native-speed audio, discover this abroad or in a real conversation, and churn with the belief that "Duolingo does not work". The hedge is AI: generative models make conversation practice, explanations and course creation cheap enough to push learners past the plateau, if the product chooses to measure outcomes and not just streaks.

---

## 1) Positioning

**What it is:** Duolingo is a gamified learning app - languages first, plus Math, Music and Chess - available free with ads or through Super and Max subscriptions on mobile and web, with a separate English proficiency test (Duolingo English Test) accepted by thousands of institutions.

**Core promise:** Learn a language in a few minutes a day, for free, and actually stick with it.

**Design principle:** Make the next lesson the easiest thing to do on your phone. Every surface reduces the cost of starting: a single path with one glowing node, lessons that take three to five minutes, no setup, no choice paralysis, and a notification at the moment the user usually practises.

**PM thesis:** Motivation is abundant on day one and scarce on day fourteen. A learning product that can carry users across the motivation trough with game mechanics (streaks, XP, leagues, quests) will out-retain any product with better content but weaker habit design, and retention compounds into monetisation, word of mouth and data. Duolingo's bet is that the habit layer is the moat and that content can be commoditised and, with AI, generated at scale - so the winning move is to own the daily ritual and then upgrade the quality of what happens inside it.

### Target users

| Segment | Primary JTBD | Activation trigger | Estimated share of MAU | LTV tier |
|---|---|---|---|---|
| Casual self-improver | Feel productive with a few minutes a day; "keep my brain sharp" | First 7-day streak | ~40% | Low to medium - ad revenue; some Super conversion |
| Goal-driven learner (travel, relocation, partner's family, heritage) | Reach conversational ability by a date | First unit completed plus first speaking exercise that works | ~25% | High - most likely to pay for Max; highest outcome expectations |
| Student supplementing school | Pass a class or exam; practise vocabulary | First lesson aligned with their school level | ~15% | Low - price-sensitive; seasonal |
| Streak and league competitor | Win leagues, keep the streak, beat friends | First promotion out of Bronze league | ~10% | Medium - very high engagement; moderate payer |
| Multi-subject learner (Math, Music, Chess) | Daily brain game with progress | First subject added beyond a language | ~10% | Medium - raises session count and subscription value |

*Estimated share based on publicly reported DAU, MAU and subscriber figures, community data and product positioning - not internal Duolingo data.*

### When Duolingo wins vs. loses

**Wins when:**
- The learner's main problem is consistency, not access to material - the habit layer is the differentiator.
- The learner is a beginner (A1 to early A2) who needs structure and small wins more than nuance.
- The learner wants to try a language without committing money - the free tier is the full path.
- The learner responds to social and competitive mechanics (friends, leagues, streak society).
- The learner's language is well served (Spanish, French, German, Japanese, Korean from English) with deep, polished courses.

**Loses when:**
- The learner needs to speak and understand at native speed for a job, exam or move - tutors (italki, Preply), immersion and structured courses win.
- The learner is past the beginner stage and finds lessons repetitive or too easy - the intermediate plateau.
- The learner's language pair is thin (smaller source languages, newer AI-generated courses) and quality is uneven.
- The learner is motivated by depth and grammar explanation - Babbel, textbooks and classroom courses explain more.
- The learner experiences the game layer as manipulative (guilt notifications, streak loss shame) and quits to escape it.

---

## 2) Product model (objects + primitives)

### Core objects

| Object | Role | Key behaviour |
|---|---|---|
| **Course** | A subject and source-target pair (Spanish from English, Math, Music, Chess) | Divided into sections and units roughly aligned with CEFR levels for languages |
| **Path / Unit / Level** | The learning sequence | A single linear path of nodes; each unit has lessons, stories, practice and a unit review; replaced the old skill tree in 2022 |
| **Lesson / Session** | The atomic unit of practice | 10 to 15 exercises in three to five minutes: translate, tap pairs, listen, speak, fill in the blank |
| **Exercise** | A single challenge | Graded instantly; mistakes cost hearts or energy on the free tier and are re-queued later in the lesson |
| **Streak** | Consecutive days with at least one completed lesson | The primary habit object; protected by streak freezes, repair, and earn-back flows |
| **XP / League** | Weekly competition | XP earned per lesson; users ranked in a 30-person cohort; top promote, bottom demote across ten tiers (Bronze to Diamond) |
| **Hearts / Energy** | Free-tier pacing mechanic | Mistakes deplete; refill over time, by practice, by watching ads or by subscribing |
| **Gems** | Soft currency | Earned through lessons and quests; spent on streak freezes, outfits, heart refills, timers |
| **Quests** | Daily, friends and monthly goals | Daily quests and Friends Quests add a co-op layer on top of the solo streak |
| **Learner model (Birdbrain)** | Inferred per-user knowledge state | Predicts the probability a learner answers each exercise correctly; drives difficulty and review scheduling |
| **Duolingo Score** | Proficiency estimate | A single number roughly mapped to CEFR, intended to show learning progress beyond streak length |
| **Max features** | AI layer | Explain My Answer, Roleplay (scripted chat scenarios), Video Call (spoken conversation with an AI character) |

### Key event schemas (inferred from product behaviour)

```json
{
  "event": "lesson_completed",
  "properties": {
    "user_id": "u_7dQ2mK",
    "course_id": "es_from_en",
    "unit_id": "unit_14",
    "lesson_type": "core",
    "exercises_total": 13,
    "exercises_correct_first_try": 10,
    "duration_ms": 214000,
    "xp_earned": 15,
    "hearts_lost": 2,
    "subscription_tier": "free"
  }
}

{
  "event": "streak_extended",
  "properties": {
    "user_id": "u_7dQ2mK",
    "streak_length": 87,
    "local_time": "23:41",
    "minutes_before_midnight": 19,
    "lesson_type": "practice_easy",
    "triggered_by_notification": true
  }
}

{
  "event": "streak_lost",
  "properties": {
    "user_id": "u_7dQ2mK",
    "streak_length_before": 212,
    "freeze_available": false,
    "repair_offered": true,
    "repair_accepted": false
  }
}

{
  "event": "speaking_exercise_result",
  "properties": {
    "user_id": "u_7dQ2mK",
    "course_id": "es_from_en",
    "exercise_id": "ex_speak_5521",
    "asr_confidence": 0.71,
    "graded_correct": true,
    "skipped_mic": false
  }
}

{
  "event": "subscription_started",
  "properties": {
    "user_id": "u_7dQ2mK",
    "plan": "max_family",
    "trial": true,
    "trial_length_days": 14,
    "trigger_surface": "out_of_hearts_paywall",
    "market": "IN"
  }
}
```

### Key primitives

- **One next thing:** The path shows a single glowing node. There is no catalogue to browse and no decision about what to study. This removes the most common reason people do not start - not knowing where to begin - at the cost of learner agency.
- **Streak as identity:** A streak is not a metric shown to the user, it is an object the user owns and protects. Its value grows with length, which is why streak freezes, repairs and "streak society" milestones exist. Loss aversion on a 300-day streak is far stronger than the motivation to learn on day 300.
- **Graded micro-feedback:** Every exercise gives instant right or wrong feedback with sound and animation. This creates many small wins per minute, but grading is mostly about recognising and assembling given words, not producing language from scratch.
- **Spaced review via a learner model:** Birdbrain and earlier half-life regression work predict when a word or pattern is likely to be forgotten and schedule practice accordingly. This is the main pedagogical engine and is largely invisible.
- **Social pressure, low stakes:** Leagues, friends' streaks and Friends Quests add accountability without real-world consequences. Leagues reset weekly, so a bad week is forgiven quickly.
- **Brand as notification channel:** The owl's personality (passive-aggressive reminders, memes, the "Duo is sad" pushes) turns a commodity channel into a brand asset. Notification copy and timing are among the most experimented-on surfaces in the product.
- **AI content factory:** Courses, stories and exercises are increasingly generated with large language models and reviewed by humans, which let Duolingo launch well over a hundred new courses in 2025. This lowers marginal content cost but creates quality variance between flagship and long-tail courses.

---

## 3) Core loops

### Loop A - Reminder -> Lesson -> Streak -> Identity (habit loop)

```
Notification or widget prompts at the user's usual time ->
User opens the app; the path shows one next lesson ->
Completes a 3-5 minute lesson; streak extends with animation ->
Streak count grows; loss aversion increases ->
Next day the reminder lands on a user with more to lose
```

**Reinforcement:** The loop gets stronger the longer it runs. A day-3 streak is fragile; a day-100 streak is a reason in itself to open the app. Duolingo has publicly attributed large DAU gains to streak-related experiments (freezes, repairs, widget, iOS live activity).

**Failure mode:** The loop rewards opening the app, not learning. Users protect long streaks with the shortest possible review lesson late at night, and the streak becomes decoupled from progress. When the streak eventually breaks (travel, illness), many users churn entirely because the identity object is gone.

**Loop metric:** DAU/MAU; share of DAU with a 7+ day streak; streak loss rate per 1,000 active streaks; reactivation rate within 7 days of a lost streak.

**Key events:** `notification_opened`, `lesson_completed`, `streak_extended`, `streak_freeze_used`, `streak_lost`

---

### Loop B - Earn XP -> League rank -> Promote -> Compete again (competition loop)

```
Each lesson earns XP (more with combos, timers, double-XP boosts) ->
XP ranks the user in a weekly 30-person league ->
Top finishers promote, bottom finishers demote ->
New week, new cohort, new chance ->
Competitive users do more lessons late in the week
```

**Reinforcement:** Leagues raise session count for a minority of highly competitive users and create weekly drama that drives social chatter. Cohorts are matched by activity level, so most users have a realistic chance to promote.

**Failure mode:** XP farming. Users repeat the easiest lessons for XP rather than progressing, and Diamond league becomes a grind disconnected from learning. For non-competitive users, demotion is mildly discouraging.

**Loop metric:** Lessons per weekly active league participant; share of XP from new material vs. repeated easy practice; promotion and demotion rates per tier.

**Key events:** `league_rank_changed`, `league_promoted`, `league_demoted`, `xp_boost_activated`

---

### Loop C - Mistakes -> Hearts run out -> Paywall -> Super or Max (monetisation loop)

```
Free learner makes mistakes; hearts or energy deplete ->
At zero, the learner must wait, practise, watch an ad, or subscribe ->
Paywall shows a free trial of Super or Max ->
Trial converts to paid; ads and limits disappear ->
Max adds AI features that justify a higher price
```

**Reinforcement:** The friction lands at a moment of high engagement (mid-session), which is when willingness to pay is highest. Family plans spread the cost and reduce churn.

**Trust dimension:** Penalising mistakes in a learning product is pedagogically odd - mistakes are how learning happens. Beginners and struggling learners feel punished for exactly the behaviour the product should encourage, which pushes some to quit rather than pay, and pushes others to guess less and take easier lessons.

**Loop metric:** Free-to-paid conversion rate; trial start rate from out-of-hearts paywall; trial-to-paid conversion; Max share of new subscriptions; paid churn months 2-3.

**Key events:** `hearts_depleted`, `paywall_shown`, `subscription_started`, `subscription_cancelled`

---

### Loop D - Share streak or meme -> Friend joins -> Friends Quest -> Retention (social and brand loop)

```
User shares a streak milestone or Year in Review card ->
Friend sees the owl brand (often via memes and TikTok) and installs ->
Users follow each other; Friends Quests and friend streaks start ->
Social accountability raises both users' retention ->
More shares at the next milestone
```

**Reinforcement:** Duolingo's brand marketing (social media persona, the owl's "death" campaign in 2025) keeps acquisition largely organic. Friend streaks convert a solo habit into a shared obligation.

**Loop metric:** Share rate at streak milestones; installs attributed to shares; D30 retention for users with at least one friend vs. without.

**Key events:** `milestone_shared`, `friend_followed`, `friends_quest_started`, `friend_streak_started`

---

## 4) Activation funnel

| Stage | Observable signal | Drop-off risk | PM lever | Target metric |
|---|---|---|---|---|
| Discovery | Installs from store search, social media, friend invite | Low - arrives with intent | Store pages per language; meme-driven brand | >80% open the app after install |
| Course choice | Picks a language and a reason (travel, school, career) | Low | Few taps; sign-up deferred until after the first lesson | >90% pick a course |
| Placement | Starts from scratch or takes a placement test | Medium - wrong placement bores or overwhelms | Short adaptive placement; option to jump ahead later | >30% of non-beginners take placement |
| First lesson | Completes first lesson before signing up | Low | Lesson before account creation; celebratory finish | >85% complete lesson 1 |
| Sign-up | Creates account to save progress | Medium | Prompt after the first win, framed as "save your progress" | >65% sign up after lesson 1 |
| Daily goal and reminder | Sets a daily goal and allows notifications | **Critical** - no reminder, no habit | Ask for notifications with a concrete time and reason | >60% opt in to reminders |
| Day 2 return | Completes a lesson on day 2 | **Critical** - the steepest drop | Day-2 reminder at the same local time; streak framing from day 1 | >55% D1 retention |
| First week | Reaches a 7-day streak | High | Streak freeze gift, widget prompt, early friend invites | >25% of new users reach 7 days |
| First real-world use | Completes a speaking exercise or Video Call; feels able to say something | High - hidden in the funnel | Early speaking wins; conversation features shown in the first units | >40% complete a speaking exercise in week 1 |
| Habit | Practises 5+ days per week at day 30 | Medium | Leagues unlocked; Friends Quests; monthly challenges | >20% D30 retention |

**Activation cliff:** The day-1 to day-2 drop is the classic one, and Duolingo has optimised it heavily. The less visible cliff is between "habit formed" and "learning felt". A user can be fully activated by every engagement metric (7-day streak, league participation) while never having produced an unprompted sentence. That user retains for months on streak momentum, then churns when they test themselves against a real conversation. The funnel measures habit, not outcome, so this cliff never shows up in the activation dashboard.

---

## 5) User journeys

### Happy path - Commuter building a Spanish habit

1. Day 1: installs before a trip to Mexico in six months; picks Spanish, reason "travel", daily goal 10 minutes.
2. Completes the first lesson before signing up; creates an account to save progress; allows an 8:15 am reminder.
3. Day 2 to day 14: one or two lessons on the morning train; streak reaches 14; receives a streak freeze as a reward.
4. Week 3: unlocks leagues; promotes from Bronze to Silver by doing extra lessons on Sunday.
5. Month 2: hits zero hearts during a hard unit; starts a Super trial; keeps it.

**Value delivered:** A consistent daily practice the user never managed with a textbook; several hundred words of vocabulary.

**Key events fired:** `course_selected`, `lesson_completed` x60+, `streak_extended` x45, `league_promoted`, `subscription_started`

---

### Happy path - Max subscriber using Video Call before a trip

1. Month 5: user upgrades to Max for the AI features.
2. Uses Roleplay to rehearse ordering food and checking in to a hotel.
3. Uses Video Call twice a week; the AI character adjusts difficulty and corrects mistakes at the end.
4. Arrives in Mexico and orders at a market in Spanish with some confidence.

**Value delivered:** Speaking practice without the anxiety or cost of a human tutor.

**Key events fired:** `roleplay_completed` x8, `video_call_completed` x12, `explain_my_answer_opened` x20

---

### Edge case 1 - The intermediate plateau after a 400-day streak

**Scenario:** A user has a 400-day French streak and is in Section 4 of the course. On a trip to Paris they freeze in a cafe; they understand almost nothing at native speed and cannot form sentences beyond set phrases.

**Failure pattern:**
1. Most exercises are recognition tasks (tap the words, choose the translation), so the user built receptive vocabulary but little production ability.
2. Listening exercises use slow, clean TTS audio unlike real speech.
3. The user protected the streak with easy practice lessons for months, so actual progress through new material slowed.
4. Duolingo Score and section labels suggested they were around B1, which set false expectations.
5. The user concludes the product does not work, and churns - often loudly on social media.

**PM implication:** The product has no feedback loop that tells a learner, before the real-world test, that their speaking and listening lag behind their streak. Duolingo needs an outcome layer: periodic check-ins that measure production (speaking and writing from scratch) and comprehension of natural audio, with a plan that shifts practice towards the weakest skill. The metric that matters for this user is not streak length but time-to-conversational-ability, and today nothing in the product optimises for it.

---

### Edge case 2 - Streak anxiety and the late-night minimum lesson

**Scenario:** A user with a 900-day streak is exhausted at 11:45 pm. They open the app, pick the shortest practice lesson, finish it with low attention, and close the app relieved rather than satisfied.

**Failure pattern:**
1. The streak counts any completed lesson equally, so the cheapest lesson wins.
2. The user's anxiety grows with the streak; they skip trips or plan around time zones.
3. When the streak finally breaks, the user does not want to restart from zero and churns.

**PM implication:** The streak needs a healthier definition at scale - for example, weekly streaks or "learning days" that count meaningful progress, softer loss mechanics for long streaks, and a graceful restart path that keeps some of the identity (lifetime days, milestones). The metric to watch is churn within 14 days of streak loss for users with 100+ day streaks.

---

### Edge case 3 - Out of hearts in the middle of a hard unit

**Scenario:** A free-tier beginner hits a new grammar concept, makes five mistakes in one lesson and runs out of hearts. The options are wait, do practice, watch an ad, or subscribe.

**Failure pattern:**
1. The user is punished at the exact moment they need explanation.
2. The free tier has no explanation surface comparable to Explain My Answer.
3. The user abandons the lesson; some never return to that unit.

**PM implication:** Pacing mechanics should not fire on the learning edge. Options: exempt the first exposure to a new concept from heart loss, offer a free explanation once per lesson, or shift the pacing mechanic from mistakes to session count.

---

### Edge case 4 - Thin quality on an AI-generated course

**Scenario:** A Portuguese speaker learns Japanese through a course generated largely with AI. Some sentences are unnatural, audio has errors, and reports take weeks to be fixed.

**PM implication:** Scaling courses with AI moves quality risk to the long tail of language pairs, where users have fewer alternatives and are less vocal in English-language communities. A visible quality bar per course (for example "beta" labels, error-report response time) and automated naturalness checks are needed so that scale does not erode trust.

---

## 6) Competitive analysis

| Competitor | Core strength | Where they win | Duolingo's counter | Win/loss verdict |
|---|---|---|---|---|
| **Babbel** | Structured, explanation-heavy lessons; live classes; conversation-focused dialogues | Adults who want grammar and practical dialogues and are willing to pay up front | Free tier, stronger habit layer, broader course list, AI conversation in Max | **Babbel wins serious adult learners on depth; Duolingo wins on reach and retention** |
| **italki / Preply** | Human tutors on demand | Learners who need real conversation, accents, exam prep | Video Call and Roleplay at a fraction of tutor cost | **Tutors win for speaking outcomes; Duolingo wins on cost and frequency** |
| **Busuu** | Community feedback from native speakers; CEFR-aligned courses | Learners who want writing corrected by humans | Scale, polish, gamification | **Niche; Duolingo dominates on scale** |
| **Memrise** | Native-speaker video clips, vocabulary focus | Learners who want real-world audio | Gamification, breadth of features | **Memrise has the better listening idea; Duolingo has the habit engine** |
| **ChatGPT and AI tutors (Speak, general assistants)** | Open-ended conversation, explanations on demand | Self-directed intermediate learners | Curriculum structure, progress tracking, game layer | **The biggest long-term threat; conversation is becoming a commodity** |
| **School and classroom courses** | Teacher feedback, accountability, credentials | Learners who need a grade or certificate | Duolingo for Schools; Duolingo English Test | **Complementary for most learners** |

### Competitive benchmarks - specific observable dimensions

| Dimension | Duolingo | Babbel | Speak |
|---|---|---|---|
| Free tier | Full path with ads and pacing | Limited trial lessons | Limited trial |
| Lesson length | 3-5 minutes | 10-15 minutes | 5-15 minutes |
| Gamification | Streaks, XP, leagues, quests, gems | Light (streaks, reviews) | Light |
| Speaking practice | Speak exercises; Video Call and Roleplay in Max | Speech recognition; live classes | Core product - speaking-first with AI |
| Grammar explanations | Tips per unit; Explain My Answer in Max | Detailed in-lesson explanations | Contextual AI feedback |
| Natural audio | Mostly TTS; some recorded audio and stories | Recorded native speakers | AI voices plus recorded |
| Outcome measure | Duolingo Score (CEFR-mapped) | Level completion; CEFR alignment | Speaking fluency metrics |
| Subjects beyond languages | Math, Music, Chess | No | No |

**Duolingo's structural advantage:** No competitor combines a free full curriculum, a habit engine refined by thousands of experiments, a brand that markets itself on social media, and a learner model trained on billions of exercise answers. The decisive question is whether Duolingo can turn its retention lead into a learning-outcome lead before AI-native tutors make high-quality conversation practice cheap and universal.

---

## 7) Trade-offs

| Trade-off | Current bias | Cost | Alternative |
|---|---|---|---|
| Engagement vs. learning outcomes | Engagement (DAU, streaks) | Users with long streaks who cannot speak; churn after real-world failure | Outcome check-ins; North Star that includes proficiency gain |
| Recognition vs. production exercises | Recognition (tap words, multiple choice) | Fast lessons but weak speaking and writing transfer | More free-production exercises graded by AI; speaking-first modes |
| Streak strictness vs. forgiveness | Strict with paid and earned protection | Streak anxiety; churn on streak loss | Weekly streaks; learning-day definitions; graceful restarts |
| Pacing via mistakes vs. via time | Mistakes (hearts) on free tier | Punishes learners at the learning edge | Session-based pacing; free explanations on first mistakes |
| AI-generated vs. human-crafted content | AI-generated at scale | Quality variance in long-tail courses; public backlash to the "AI-first" message | Tiered quality bar; human review for flagship courses; transparent labels |
| Linear path vs. learner choice | Linear (one next node) | Advanced learners bored; no way to focus on a weak skill | Skill-focused practice tracks alongside the path |
| Brand humour vs. guilt | Playful guilt in notifications | Some users feel manipulated | Opt-in tone settings; reduce guilt framing for long-streak users |

---

## 8) Metrics framework

### North Star

**Weekly active learners who made measurable proficiency progress in the last 30 days**

Rationale: DAU and streaks measure showing up; Duolingo's mission is learning. Counting active learners whose proficiency estimate (from Duolingo Score or outcome check-ins) rose in the last month captures both habit and value delivered. It moves with retention but cannot be maximised by easy practice lessons alone.

### Input metrics (leading indicators)

| Metric | Estimated baseline | Target | Why it matters |
|---|---|---|---|
| D1 retention (new users) | ~55% | >60% (+5 pp) | Day-2 return is the steepest drop in the funnel |
| DAU/MAU | ~35% | >38% (+3 pp) | Habit strength across the base |
| Share of lessons on new material (vs. repeated easy practice) | ~60% | >70% (+10 pp) | Separates progress from streak protection |
| Speaking exercises attempted per active learner per week | ~6 | >10 | Production practice is the weakest skill |
| Free-to-paid conversion | ~8-9% of MAU | >10% | Monetisation of the free funnel |
| Max share of new subscriptions | ~10% | >20% | Higher ARPU; AI features as the outcome lever |

### Guardrail metrics

| Metric | Threshold | Why it is a guardrail |
|---|---|---|
| Churn within 14 days of losing a 100+ day streak | Must not rise | Streak design changes can backfire on the most loyal users |
| Notification opt-out rate | Must stay flat or fall | Over-pushing burns the main habit channel |
| Course error reports per 1,000 lessons (long-tail courses) | Must stay below flagship baseline x2 | AI content scale must not erode quality |
| App store rating mentions of "streak anxiety" or "too many ads" | No material increase | Early signal of engagement tactics hurting trust |
| Paywall impressions per free session | Within set cap | Monetisation pressure must not break the free promise |

---

## 9) Open questions

1. **Outcome measurement:** Can Duolingo measure speaking and listening ability reliably inside a three-minute app session, and would showing users an honest proficiency gap increase or reduce retention?

2. **Streak redesign:** Is there a streak definition (weekly, learning-day based, quality-weighted) that keeps the habit effect while removing the anxiety and the cliff on streak loss?

3. **AI conversation economics:** Video Call and Roleplay are expensive to serve. Can inference costs fall fast enough to bring conversation practice to the free tier, which is where most learners are?

4. **Content quality at scale:** What is the right human-review bar for AI-generated courses, and how should quality differences between flagship and long-tail courses be communicated?

5. **Platform breadth:** Do Math, Music and Chess strengthen the subscription by adding daily reasons to open the app, or dilute the language-learning brand and roadmap?

6. **Competition from general assistants:** If general AI assistants become good enough language partners, does Duolingo's value shift entirely to the habit and progress layer - and is that defensible on its own?

---

*All metrics are directional estimates based on publicly observable product behaviour, community data, and industry benchmarks - not internal Duolingo data.*
