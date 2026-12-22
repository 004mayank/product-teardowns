# Spotify - Product Teardown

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

Spotify's thesis is that the catalog is a commodity and personalisation is the product. Apple Music, YouTube Music and Amazon Music license roughly the same 100M+ tracks from the same labels at roughly the same price. Spotify does not win on what you can play - it wins on what it decides to play for you next. Discover Weekly, Release Radar, Daylist, DJ, Smart Shuffle and the Home feed are all expressions of one asset: a taste graph built from billions of listening events per day, refined for more than a decade. The downstream effect is that switching away from Spotify does not just mean moving playlists (tools exist for that) - it means abandoning a model of yourself that took years to train and that no competitor can import.

The business model is a freemium funnel: an ad-supported Free tier that acts as the largest top-of-funnel in audio (roughly 60% of MAU), and Premium (Individual, Duo, Family, Student) that carries the large majority of revenue. Spotify's strategic shift since 2019 has been from "music app" to "audio platform" - podcasts, then audiobooks bundled into Premium, then video podcasts - because music gross margins are capped by label royalties (roughly two thirds of music revenue is paid back to rights holders), while podcasts and audiobooks offer either owned content or better unit economics. Every new format is also a new reason to open the app in a context where music was not the job.

The risk is two-fold: (1) the personalisation engine that is Spotify's moat also creates its biggest quality failure - taste lock-in, where the algorithm narrows a listener into a comfortable loop and discovery quietly dies, and the shared-device and shared-account reality of households pollutes the very profile the product depends on; and (2) platform owners (Apple, Google, Amazon) control the operating systems, smart speakers and default assistants that sit between Spotify and the listener. The hedge is ubiquity (Spotify Connect on thousands of device models), cultural moments that only Spotify can produce (Wrapped), and personalisation surfaces that get better the longer you stay.

---

## 1) Positioning

**What it is:** Spotify is an audio streaming platform - music, podcasts and audiobooks in one app - available free with ads or as a paid subscription, on mobile, desktop, web, cars, consoles, TVs and smart speakers.

**Core promise:** The right audio for this moment, without you having to work out what that is.

**Design principle:** Reduce the cost of choosing. A 100M-track catalog is paralysing; the product's job is to collapse it into a handful of high-confidence options (a Home shelf, a daily mix, a DJ voice saying "here is something new") so that pressing play is always a one-tap decision.

**PM thesis:** Music listening is the highest-frequency media habit most people have - multiple hours a day, across commute, work, exercise and sleep. Whoever owns the default "press play" moment owns a daily relationship that can be extended into adjacent formats (podcasts, audiobooks, live events, merch) and monetised through both subscriptions and ads. Spotify's bet is that personalisation quality, not catalog exclusivity, is what makes that default sticky, and that the data flywheel (more listening, better recommendations, more listening) compounds faster than any competitor can catch up.

### Target users

| Segment | Primary JTBD | Activation trigger | Estimated share of MAU | LTV tier |
|---|---|---|---|---|
| Daily music habitual (commute, work, gym) | Get the right background soundtrack with zero effort | First personalised mix (Daily Mix or Discover Weekly) that "just gets" their taste | ~40% | High - core Premium base; multiple hours per day |
| Discovery-seeking enthusiast | Find new artists and tracks before friends do | First Discover Weekly or Release Radar with 3+ tracks they save | ~15% | High - heavy saver and sharer; Wrapped amplifier |
| Free-tier casual / price-sensitive | Listen to popular music without paying | First search-and-play of a favourite artist on mobile | ~25% | Low to medium - ad revenue; future Premium conversion pool |
| Podcast-first listener | Follow shows on a schedule; catch up on new episodes | First followed show with automatic new-episode delivery | ~10% | Medium - high session length; ad inventory; Premium via bundle |
| Household / Family plan member (including kids) | Shared access at the lowest per-person cost | Joining a Family or Duo plan and seeing their own profile | ~10% | Medium per seat, high per household - very low churn |

*Estimated share based on publicly reported MAU and subscriber splits, community data and product positioning - not internal Spotify data.*

### When Spotify wins vs. loses

**Wins when:**
- The listener wants lean-back listening and values a good next track more than control over every track - personalisation is the differentiator.
- The listener uses many devices (phone, laptop, car, speaker, console) - Spotify Connect hands playback between them with one tap, regardless of ecosystem.
- Social and cultural identity matter - Wrapped, Blend and shareable playlists turn listening into self-expression.
- The listener wants music, podcasts and audiobooks in one place without separate subscriptions.
- The listener is on Android or mixed ecosystems where Apple Music is not the default.

**Loses when:**
- The listener is deep in the Apple ecosystem and values bundle pricing (Apple One) and Siri defaults over recommendation quality.
- The listener cares primarily about video and the long tail of covers, remixes and live versions - YouTube Music wins on catalog breadth via user uploads.
- The listener is an audiophile who prioritises hi-res formats and artist-friendly payouts - Tidal and Qobuz own that identity even after Spotify added lossless.
- The listener's profile has been polluted (kids' songs, sleep sounds, a partner's music) and recommendations feel wrong - the moat becomes a liability.
- Free-tier users hit friction (ads, shuffle constraints on some surfaces, limited skips) at a moment when a free YouTube video is one tap away.

---

## 2) Product model (objects + primitives)

### Core objects

| Object | Role | Key behaviour |
|---|---|---|
| **Track / Episode / Chapter** | The playable unit | Tracks (music), episodes (podcasts), chapters (audiobooks) share one player but have different progress, resume and monetisation rules |
| **Playlist** | User or editorial collection | User-made, editorial (RapCaviar, Today's Top Hits) or algorithmic (Discover Weekly, Daily Mix); the primary unit of curation and sharing |
| **Library** | The user's saved state | Liked Songs, saved albums, followed artists, followed shows, saved audiobooks; the explicit taste signal |
| **Taste profile** | The user's inferred preference model | Built from plays, skips, saves, playlist adds, time-of-day context and session sequences; mostly invisible to the user |
| **Home feed** | Personalised entry surface | Shelves ranked per user: recently played, made-for-you mixes, new releases, podcasts, audiobooks; the default landing state |
| **Made For You mixes** | Algorithmic playlists | Discover Weekly (Monday), Release Radar (Friday), Daily Mix 1-6, Daylist (changes through the day), On Repeat, Repeat Rewind |
| **DJ** | AI-voiced radio host | Streams a personalised sequence with spoken commentary; "tap to switch it up" changes direction |
| **Jam / Blend** | Social listening primitives | Jam: shared real-time queue for a group in the same room or remotely; Blend: merged playlist of two or more users' tastes |
| **Spotify Connect** | Device handoff | Playback state lives server-side; any logged-in device can become the output; phone becomes a remote |
| **Wrapped** | Annual identity artifact | Year-end personalised story of the user's listening; the single largest organic acquisition moment |

### Key event schemas (inferred from product behaviour)

```json
{
  "event": "track_play_ended",
  "properties": {
    "user_id": "u_8fK2pQ",
    "session_id": "sess_3mN7xR",
    "track_id": "trk_4uY1aB",
    "context_type": "algorithmic_playlist",
    "context_id": "discover_weekly",
    "ms_played": 187000,
    "track_duration_ms": 214000,
    "end_reason": "trackdone",
    "shuffle": false,
    "device_type": "smartphone",
    "offline": false
  }
}

{
  "event": "track_skipped",
  "properties": {
    "user_id": "u_8fK2pQ",
    "session_id": "sess_3mN7xR",
    "track_id": "trk_9pL3cD",
    "context_type": "daily_mix",
    "ms_played": 6200,
    "skip_source": "next_button",
    "position_in_context": 4
  }
}

{
  "event": "track_saved",
  "properties": {
    "user_id": "u_8fK2pQ",
    "track_id": "trk_4uY1aB",
    "save_surface": "now_playing",
    "source_context": "discover_weekly",
    "first_play_for_user": true
  }
}

{
  "event": "connect_transfer",
  "properties": {
    "user_id": "u_8fK2pQ",
    "from_device_type": "smartphone",
    "to_device_type": "smart_speaker",
    "playback_position_ms": 92000,
    "transfer_latency_ms": 1400
  }
}

{
  "event": "premium_trial_started",
  "properties": {
    "user_id": "u_8fK2pQ",
    "plan": "individual",
    "trial_length_days": 30,
    "trigger_surface": "skip_limit_upsell",
    "market": "IN"
  }
}
```

### Key primitives

- **Context-aware playback:** Every play carries a context (playlist, album, artist radio, DJ, search). The same track played from Discover Weekly and from the user's own playlist means different things to the model - the first is a discovery test, the second is a confirmed preference. Context is what turns raw plays into training signal.
- **Skip as the strongest negative signal:** A skip in the first 30 seconds is the cleanest "no" the system gets. Spotify uses the 30-second mark as the royalty-counting threshold and, inferably, as a quality boundary for recommendations. The product exposes almost no other lightweight negative feedback for music (a "hide" on some surfaces, "exclude from taste profile" per playlist), which makes skips do most of the work.
- **Cadenced algorithmic drops:** Discover Weekly every Monday and Release Radar every Friday create appointment listening. A fixed cadence turns recommendations into a ritual and gives the system a clean weekly experiment: 30 tracks in, measure saves and completion, update.
- **Server-side playback state:** Connect works because the queue, position and context live on Spotify's servers, not on the device. This is also what makes Jam, cross-device resume and car integrations feel seamless.
- **Exclude from taste profile:** A per-playlist toggle that stops a playlist's plays from shaping recommendations. It exists because the product team knows profiles get polluted (sleep sounds, kids' music, white noise), but it is buried in a playlist menu and is reactive rather than preventive.
- **Unified player across formats:** Music, podcasts and audiobooks share one player and one Home, which lowers the cost of cross-format discovery but complicates ranking - the Home feed has to decide whether this moment is for a song, an episode or a chapter.

---

## 3) Core loops

### Loop A - Press play -> Listen -> Signal -> Better next track (personalisation loop)

```
User opens the app (or a device auto-resumes) ->
Home or a mix offers a high-confidence starting point ->
User presses play; tracks stream in sequence ->
Each play, skip, save and queue-add is logged with context ->
Taste profile updates; next recommendations shift ->
Next session starts from a slightly better model
```

**Reinforcement:** This loop runs dozens of times per session and hundreds of times per week. Each iteration is cheap for the user (no explicit rating required) and valuable for the model. The listener rarely notices the loop - they only notice that Spotify "knows them" better over time. That invisible compounding is the moat.

**Quality dependency:** The loop is only as good as its signals. Background listening (a sleeping child, a dinner party, a shared car) produces plays that look like preference but are not. Because the product leans on implicit signals, contaminated sessions degrade the model silently.

**Loop metric:** Skip rate in algorithmic contexts (target: falling over a user's tenure); save rate per 100 recommended tracks; share of listening time from Made For You surfaces.

**Key events:** `track_play_ended`, `track_skipped`, `track_saved`, `added_to_playlist`

---

### Loop B - Weekly drop -> Discover -> Save -> Return (appointment discovery loop)

```
Monday: Discover Weekly refreshes with ~30 new-to-you tracks ->
User listens (often during commute or work start) ->
Saves 2-5 tracks to Liked Songs or a playlist ->
Saved tracks enter Daily Mixes and On Repeat ->
Next Monday the user returns to see what is new
```

**Reinforcement:** Appointment content creates a weekly habit and a clear "aha" for new users - the first Discover Weekly that lands is the moment many users decide Spotify understands them. Saved tracks feed every other surface, so one good week improves the next month.

**Failure mode:** Discovery fatigue. After a few years, Discover Weekly increasingly serves "more of the same" - adjacent artists in a well-explored niche - and save rates fall. Enthusiasts complain the playlist "got worse"; in reality the model has converged on their known taste and has little room left to explore safely.

**Loop metric:** Discover Weekly weekly reach (% of WAU who play at least 1 track); saves per Discover Weekly listener; week-over-week return rate.

**Key events:** `algorithmic_playlist_opened`, `track_saved` (source_context = discover_weekly), `algorithmic_playlist_completed`

---

### Loop C - Listen all year -> Wrapped -> Share -> Acquire (identity and virality loop)

```
User listens throughout the year ->
Early December: Wrapped story reveals top artists, genres, minutes ->
User shares cards to Instagram, X, WhatsApp ->
Friends see the cards; non-users want their own ->
New sign-ups and reactivations spike; existing users listen more to "improve" next year's Wrapped
```

**Reinforcement:** Wrapped turns private data into public identity. It is marketing that the users produce and distribute for free, and it doubles as a retention tool - users who know their listening will be summarised have a reason to keep listening on Spotify rather than splitting time with competitors.

**Loop metric:** Wrapped share rate; sign-ups and reactivations in the two weeks after launch; December MAU uplift vs. November.

**Key events:** `wrapped_opened`, `wrapped_card_shared`, `signup_completed` (attribution = wrapped_share)

---

### Loop D - Free listening -> Friction -> Upsell -> Premium (monetisation loop)

```
Free user listens with ads and limited control on mobile ->
Hits friction: skip limit, ad break, no offline, shuffle constraints ->
Sees contextual upsell ("Get Premium to skip as much as you want") ->
Starts a free or discounted trial ->
Trial converts to paid (or churns back to Free)
```

**Reinforcement:** Free is not a separate product, it is a long trial. The friction points are deliberate and tuned per market. The better the personalisation on Free, the more the user values what they would unlock.

**Trust dimension:** Friction that feels punitive (too many ads, forced shuffle on a playlist the user built) drives users to YouTube or piracy rather than Premium, especially in price-sensitive markets like India and Indonesia.

**Loop metric:** Free-to-Premium trial start rate; trial-to-paid conversion; Premium churn in months 2-3.

**Key events:** `upsell_shown`, `premium_trial_started`, `subscription_converted`, `subscription_cancelled`

---

## 4) Activation funnel

| Stage | Observable signal | Drop-off risk | PM lever | Target metric |
|---|---|---|---|---|
| Discovery | Downloads app (often after a shared link, Wrapped card or friend's playlist) | Low - arrives with intent | Deep links that open the shared content directly, even before sign-up | >75% complete install after store page |
| Sign-up | Creates account (email, Google, Apple, Facebook, phone) | Low | One-tap social sign-in; no payment required | >80% of installs sign up |
| Taste onboarding | Picks 3+ artists in the onboarding picker | **Critical** - cold start | Artist picker with market-specific, visual choices; skippable but strongly defaulted | >70% pick 3+ artists |
| First meaningful session | Listens 10+ minutes in first session | Medium | Home seeded from picks; first mix ready immediately | >60% reach 10 minutes |
| First save | Likes a track or saves an album | Medium | Heart in Now Playing; nudges after repeated plays | >50% save a track in first 3 days |
| First Made For You hit | Plays a Discover Weekly or Daily Mix and saves from it | High - requires enough signal | Accelerated first mixes for new users; Daylist from day one | >35% save from a Made For You playlist in first 14 days |
| Premium trial | Starts a trial | High - paywall | Contextual upsell at skip limit, offline attempt or ad break | >10% of Free MAU start a trial within 60 days |
| Habit | Listens on 4+ days per week | Medium | Push for new releases from followed artists; Release Radar Friday | >45% D30 retention |

**Activation cliff:** The gap between "picked artists in onboarding" and "first Made For You playlist that feels right." Onboarding picks are a coarse signal (three famous artists); the system needs one to two weeks of real listening before Discover Weekly is good. Users who churn in the first fortnight often never experienced the personalisation that is the product's core value. The lever is getting a convincing personalised moment earlier - for example, a first-session mix built from onboarding picks plus local trending data, or an early DJ session that explains why each track was chosen.

---

## 5) User journeys

### Happy path - Commuter starting the week

1. Monday 8:10 am. User opens Spotify on the train; Home shows Discover Weekly refreshed at the top.
2. Presses play. First track is a new artist adjacent to one they saved last month.
3. Saves 3 tracks over the 35-minute ride; skips 6 in the first 20 seconds.
4. Arrives at the office; taps Connect to move playback to their laptop without losing position.
5. Afternoon: Daylist has shifted to "focus instrumental Monday afternoon"; they leave it running for two hours.

**Value delivered:** Hours of fitting audio with three taps and zero searching; three new favourite tracks.

**Key events fired:** `algorithmic_playlist_opened`, `track_saved` x3, `track_skipped` x6, `connect_transfer`, `track_play_ended` x40+

---

### Happy path - Friends hosting a party with Jam

1. Host starts a Jam from their phone connected to a living-room speaker.
2. Four friends join by scanning a QR code or tapping a nearby-device prompt.
3. Everyone adds tracks to the shared queue; Spotify mixes in suggestions that bridge the group's tastes.
4. Host keeps control of volume and can remove tracks.

**Value delivered:** Group music without passing a phone around; non-users see Spotify's social features and some sign up.

**Key events fired:** `jam_started`, `jam_participant_joined` x4, `queue_item_added` x25

---

### Edge case 1 - Taste profile pollution in a shared household

**Scenario:** A parent plays nursery rhymes and white noise for a toddler on their own Premium account every night, plus their partner uses the account in the car. Within a month, Discover Weekly is half children's songs, Daily Mix 3 is "Sleep", and Wrapped reports "Baby Shark" as a top track.

**Failure pattern:**
1. Implicit signals (long, unskipped plays) are logged as strong preference.
2. The user does not know "exclude from taste profile" exists, or the listening comes from albums and artist radio rather than a single playlist they could exclude.
3. Recommendations degrade across every surface; the user experiences Spotify as "broken".
4. The user tries to fix it by skipping aggressively, which only partly works and takes weeks.

**PM implication:** The moat depends on clean signal, but households are messy. Spotify needs preventive and recoverable taste controls: session-level "this is not for me" modes (kids, sleep, guest), a visible taste profile the user can inspect and prune, and a one-tap "reset the last 30 days" recovery. The current per-playlist toggle is reactive, hidden and too coarse. This is the single largest gap between Spotify's personalisation promise and the lived experience of a big segment of listeners (parents, couples, anyone who lends their phone).

---

### Edge case 2 - Discovery fatigue for a long-tenured enthusiast

**Scenario:** A user with eight years of history notices Discover Weekly now mostly contains artists they already know or near-clones of them. Save rate drops from ~5 per week to ~1.

**Failure pattern:**
1. The model optimises for low skip rate, which rewards safe, familiar picks.
2. The user has no control over how adventurous recommendations should be.
3. The user starts using external sources (blogs, TikTok, friends) for discovery and Spotify only for playback.

**PM implication:** Retention can stay high while the product's differentiated value erodes. Spotify needs an explicit exploration dial (familiar to adventurous) and metrics that reward novelty saves, not just low skips.

---

### Edge case 3 - Audiobook hours confusion on Premium

**Scenario:** A Premium user starts a 20-hour audiobook, assuming it is included. After roughly 15 hours of listening that month, playback stops with a prompt to buy a top-up.

**Failure pattern:**
1. The monthly hour allowance is mentioned at plan level but not shown persistently while listening.
2. The user hits the cap mid-chapter, feels misled, and posts about it.

**PM implication:** Metered inclusions inside a flat subscription need a visible meter at the point of consumption, with a warning well before the cap.

---

### Edge case 4 - Offline downloads fail on a flight

**Scenario:** A user downloads playlists for a long flight, but the app has not connected to the internet within the required window, or the device was signed in on too many devices. Downloads become unavailable mid-flight.

**PM implication:** Rights-driven rules (offline check-in every 30 days, device limits) are invisible until they fail. A pre-travel "ready for offline" check would convert a silent failure into a predictable one.

---

## 6) Competitive analysis

| Competitor | Core strength | Where they win | Spotify's counter | Win/loss verdict |
|---|---|---|---|---|
| **Apple Music** | iOS default; Siri integration; Apple One bundle; lossless and spatial audio at no extra cost | iPhone users who value ecosystem integration and bundle pricing | Better personalisation, cross-platform Connect, social features, Wrapped | **Apple wins on ecosystem lock-in; Spotify wins on personalisation and cross-platform reach** |
| **YouTube Music** | Bundled with YouTube Premium; huge long-tail catalog via user uploads; video | Users who already pay for YouTube Premium; fans of covers, remixes, live versions | Cleaner music-first UX, stronger playlists and Made For You, podcasts and audiobooks in one app | **Strong threat via bundling; Spotify wins on music-first experience** |
| **Amazon Music** | Bundled with Prime; Alexa default on Echo devices | Prime households and Echo-heavy homes | Connect on Echo devices; better discovery | **Amazon wins casual Prime users; Spotify wins engaged listeners** |
| **JioSaavn / Gaana (India)** | Local catalog depth, regional languages, telco bundles, lower prices | Indian regional-language listeners and price-sensitive users | Global catalog, strong Free tier in India, aggressive Premium pricing | **Competitive; Spotify has grown fast in India but monetisation is thin** |
| **Tidal / Qobuz** | Hi-res audio, artist-friendly positioning | Audiophiles | Lossless rollout on Premium, ecosystem breadth | **Niche; Spotify neutralised the main feature gap** |
| **Audible** | Largest audiobook catalog, credit model | Heavy audiobook listeners | 15 hours per month inside Premium; one app for all audio | **Audible wins heavy readers; Spotify wins casual audiobook listeners** |

### Competitive benchmarks - specific observable dimensions

| Dimension | Spotify | Apple Music | YouTube Music |
|---|---|---|---|
| Free tier | Yes, ad-supported (on-demand limits on mobile in some markets) | No (trial only) | Yes, ad-supported, no background play |
| Algorithmic weekly playlists | Discover Weekly, Release Radar, Daylist, Daily Mix | New Music Mix, Favourites Mix | Discover Mix, Supermix |
| AI host / generated playlists | DJ, AI Playlist (prompt-based) | Limited | Ask Music / prompt radio (limited) |
| Cross-device handoff | Connect on thousands of devices | AirPlay (Apple-centric) | Cast (Google-centric) |
| Social listening | Jam, Blend, collaborative playlists | SharePlay (Apple devices) | Limited |
| Podcasts and audiobooks | Both in one app; audiobooks in Premium with hour cap | Podcasts in separate app; no audiobooks | Podcasts included; no audiobooks |
| Annual recap | Wrapped (cultural event) | Replay | Recap |
| Taste profile controls | Per-playlist exclude; hide on some surfaces | Love / suggest less | Like / dislike, taste preferences |

**Spotify's structural advantage:** The combination of a large Free funnel, a decade of listening data across every device type, and personalisation surfaces with cultural reach (Wrapped, Discover Weekly) is not matched by any competitor. The decisive question is whether Spotify can keep personalisation quality improving for long-tenured and shared-account users before bundles (Apple One, YouTube Premium, Prime) make "good enough" free at the margin.

---

## 7) Trade-offs

| Trade-off | Current bias | Cost | Alternative |
|---|---|---|---|
| Implicit vs. explicit feedback | Implicit (plays, skips, saves) | Polluted profiles from shared and background listening; user cannot see or fix the model | Visible, editable taste profile plus session modes (kids, sleep, guest) |
| Familiarity vs. exploration | Familiarity (optimise for low skip rate) | Discovery fatigue for long-tenured users | User-controlled exploration dial; novelty-weighted save metrics |
| Free tier generosity vs. conversion | Generous in growth markets, more friction in mature ones | Low ARPU; Free users drift to YouTube when friction rises | Market-specific friction tuning; cheaper mini plans (daily or weekly passes in India) |
| Music focus vs. audio platform | Audio platform (podcasts, audiobooks, video) | Home feed clutter; music-first users feel crowded out | Format-aware Home with user control over what appears |
| Label economics vs. product freedom | Label-friendly (rights-driven rules on offline, previews, lyrics) | Constraints users feel but do not understand | Make constraints legible in-product; negotiate feature-specific rights |
| Algorithmic vs. editorial curation | Increasingly algorithmic ("algotorial") | Loss of cultural curation voice; artist concerns about playlist power | Keep editorial flagships; show why a track was recommended |

---

## 8) Metrics framework

### North Star

**Weekly listening hours from users who saved at least one new-to-them item in the week**

Rationale: Raw listening hours can grow from background noise and stale loops. Hours from users who also discovered something they valued captures both habit (time) and the personalisation promise (the product found something for them). It moves with retention and resists being gamed by autoplay.

### Input metrics (leading indicators)

| Metric | Estimated baseline | Target | Why it matters |
|---|---|---|---|
| Skip rate (first 30s) in Made For You contexts | ~25% | <20% (-5 pp) | Core recommendation quality signal |
| Saves per 100 recommended tracks | ~3 | >4 (+33%) | Measures whether discovery produces value, not just plays |
| D30 retention (new users) | ~45% | >52% (+7 pp) | Cold-start quality and habit formation |
| Free-to-Premium conversion (within 6 months) | ~8% | >10% (+2 pp) | Monetisation of the Free funnel |
| Premium monthly churn | ~3% | <2.5% | Subscription health; Family plans lower it |
| Cross-format users (music plus podcast or audiobook weekly) | ~25% of MAU | >32% (+7 pp) | Audio platform strategy; better unit economics |

### Guardrail metrics

| Metric | Threshold | Why it is a guardrail |
|---|---|---|
| Playback start latency P95 | Must stay <1s | Slow starts break the "press play" promise |
| Taste-pollution complaints / reset requests | Must not rise quarter over quarter | Early signal that the personalisation moat is degrading |
| Free-tier ad load per hour | Must stay within market caps | Excess ads push users to YouTube and piracy |
| Artist and label payout disputes linked to product changes | No material increase | Supply-side trust is existential for a licensed catalog |
| Home feed music share for music-first users | Must not drop below baseline | Platform expansion should not crowd out the core job |

---

## 9) Open questions

1. **Taste transparency:** How much of the taste profile should be visible and editable? Showing it builds trust and enables repair, but it may expose how crude parts of the model are and invite manipulation.

2. **Household identity:** Family plans give each member an account, but the real problem is shared devices and shared sessions (car, living room speaker, toddler's bedtime). What is the right primitive - session modes, guest mode, or automatic detection of non-owner listening?

3. **Exploration vs. retention:** Is there evidence that more adventurous recommendations reduce short-term engagement but improve long-term retention for tenured users? What experiment design measures that without hurting the control group?

4. **AI-generated content:** As AI-generated tracks flood upload pipelines, how should recommendations treat them, and how does that interact with artist trust and royalty pools?

5. **Pricing architecture:** Should Spotify split music-only and audio-everything tiers, or add a super-premium tier (higher quality, more audiobook hours, early access) to raise ARPU without raising base price again?

6. **Platform dependency:** How resilient is Spotify's growth if Apple, Google or Amazon tighten defaults on their operating systems and smart speakers further, versus loosening under regulatory pressure in the EU?

---

*All metrics are directional estimates based on publicly observable product behaviour, community data, and industry benchmarks - not internal Spotify data.*
