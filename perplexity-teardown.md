# Perplexity - Product Teardown

**Version:** v3 - Final teardown
**Changes from v2:** Resolved all seven v2 open questions with explicit decisions. Added design principles section (inferred from product decisions), moat depth analysis, phased rollout plan for claim-level citation verification, SLO revision history, and tightened experiment backlog with explicit rollout phases and kill-switch conditions.
**Lens:** Product Manager - Scope: publicly observable product behaviour, UX patterns, and inferred business logic

---

## Version history

| Version | Key additions |
|---|---|
| v1 | Core thesis, positioning, product model, core loops, activation funnel, user journeys, competitive analysis, key trade-offs, metrics framework |
| v2 | Business model and revenue mechanics, detailed event schemas, expanded experiment backlog with rollout phases and acceptance criteria, deeper competitive analysis with specific metrics, 30-60-90 PM plan, third edge case (enterprise trust wall), open questions |
| v3 | Resolved all seven open questions with decisions, design principles, moat depth analysis, phased rollout plan for claim-level citation verification, SLO revision history, tightened experiment backlog |

---

## TL;DR

Perplexity's thesis is deceptively simple: the 10-blue-links model forces the user to do the synthesis work that a search engine should do. Perplexity inverts this - the engine synthesizes, the user verifies. It wins on *answer latency* (seconds to a cited answer vs. minutes to read 4 tabs) and on *cognitive load* (one coherent response vs. reconciling 10 contradictory snippets). Its real bet is not that it is a better search engine, but that "search" as a product category is being redefined from *retrieval* to *understanding*. The competitive threat is not that Google copies the UI - Google has already shipped AI Overviews - but that Google's ad-revenue dependency makes it structurally unable to optimize purely for answer quality. That structural gap is Perplexity's durable opening. The risk is that the gap closes faster than Perplexity can build distribution at scale, and that LLM citations prove systematically unreliable enough to erode the trust that is the product's entire foundation.

The v3 thesis sharpens around one strategic question: can Perplexity close the citation accuracy gap before it loses the trust cohort of knowledge workers and enterprise researchers who are the product's highest-LTV users? Claim-level grounding verification is the technical answer. Enterprise data isolation is the go-to-market answer. Both require multi-quarter investment - and both must ship before Google's quality convergence removes the structural window.

---

## 1) Positioning

**What it is:** Perplexity is an AI-powered answer engine that retrieves real-time web content, synthesizes it into a direct prose answer, and displays cited sources inline - enabling conversational follow-up without the user leaving the interface.

**Core promise:** Get a cited, synthesized answer to any question in seconds - not a list of links to read.

**Design principle:** The answer IS the interface. Every design decision (inline citations as superscripts, follow-up questions as chips, Spaces as persistent research rooms) is in service of reducing the gap between a question and a verified, synthesized answer.

**PM thesis:** Perplexity's expansion vector is not capturing more casual Google queries - it is capturing the high-value research and knowledge-work queries where the cost of reading 6 tabs instead of getting one answer is measurable in time lost. The upgrade trigger (Pro at $20/month) maps directly to this: power users who run 50+ research queries per day are paying for quality of synthesis (GPT-4, Claude, Gemini access) not volume of queries.

### Target users

| Segment | Primary JTBD | Activation trigger | Estimated share of MAU | LTV tier |
|---|---|---|---|---|
| Knowledge worker (analyst, PM, consultant, journalist) | Research synthesis at speed - "what do I need to know about X in 3 minutes?" | First query where Perplexity saves >5 min vs. opening tabs | ~30% | High - Pro conversion rate ~12% |
| Student (undergraduate, graduate, professional) | Fast, cited research starting points for essays, projects, or exam prep | First query that returns academic-grade citations | ~25% | Medium - Pro conversion ~4%; high volume |
| Developer / technical user | Technical reference, code explanations, debugging context with real-time docs | First query that outperforms StackOverflow and ChatGPT combined | ~20% | High - Pro conversion ~10%; Spaces usage |
| Curious generalist (news, culture, current events) | Deeper answers to things they half-understand from headlines | Discover feed article that prompts a follow-up query | ~15% | Low - difficult to convert; D90 retention <15% |
| Enterprise researcher / professional | Verified, auditable research for work product - proposals, due diligence, briefs | First Spaces-based collaborative research session | ~10% | Very high - team plan potential; highest ARPU |

*Estimated share based on publicly observed query type distribution and product surface usage; not internal Perplexity data.*

### When Perplexity wins vs. loses

**Wins when:**
- The question requires synthesizing across multiple sources (research, comparison, current events).
- Speed-to-answer matters more than exhaustive source review (knowledge work under time pressure).
- The user needs a cited claim - not just an answer, but a claim they can point a colleague to.
- The query requires real-time information (news, stock prices, recent product releases, live event outcomes).
- The question is complex enough that a keyword search returns ambiguous SERP results.

**Loses when:**
- The query needs a human editorial judgment call (legal advice, medical diagnosis, financial planning) - citations do not substitute for professional review.
- Deep primary source research is required - Perplexity synthesizes web content, it does not replace reading the paper, the filing, or the transcript.
- The user needs to browse and serendipitously discover - the answer engine format is intentionally convergent, not exploratory.
- The answer requires private or paywalled data that is not indexed (company-internal docs, proprietary databases).
- Highly local or hyper-niche queries where web content is sparse - synthesis fails when there is nothing to synthesize.
- The task is creative generation (writing, brainstorming) - ChatGPT, Claude, and Gemini are better optimized for generation vs. retrieval-augmented synthesis.

---

## 2) Product model (objects + primitives)

### Core objects

| Object | Role | Key behaviour |
|---|---|---|
| **Query** | Root interaction unit | Free-text question; triggers retrieval + synthesis pipeline |
| **Answer** | Synthesized response with inline citations | Prose output with numbered superscript citations ([1], [2]); displayed as streaming tokens |
| **Source** | Retrieved web document | Shown in a right-panel sources list; each citation links to the original URL |
| **Thread** | Conversational session | A query + answer + follow-up chain; maintains context for multi-turn research |
| **Follow-up chip** | Suggested next query | 3-4 AI-generated chips below the answer; lowers friction to continue research |
| **Space** | Collaborative research environment | Named room with a shared thread + file context; shareable with teammates |
| **Discover** | Algorithmically curated content feed | AI-summarized trending stories with a "read more" prompt into Perplexity threads |
| **Pro answer** | Premium synthesis mode | Uses GPT-4o, Claude 3.5 Sonnet, or Gemini Pro for the synthesis step; available on Pro plan |
| **Focus** | Query mode selector | Limits retrieval scope: Web (default), Academic, Writing, Video, Social, Math |
| **Collection** | Saved threads | User-curated group of past threads for a project or topic |
| **Page** | Published research document | Pro feature; formats a thread into a shareable, branded research doc; the "publish" surface for knowledge workers |

### Key primitives

- **Inline citation superscript:** Every factual claim in the answer is tagged with a bracketed number that links to a retrieved source. This is the trust primitive - it is what separates Perplexity from ChatGPT's unverified assertions.
- **Streaming synthesis:** The answer streams token-by-token, giving users immediate signal that the query is being processed. Reduces perceived latency vs. a loader spinner.
- **Follow-up chips:** Auto-generated related questions that appear after the answer. The highest-leverage engagement primitive - they convert a one-shot query into a research session.
- **Source panel:** The right-hand panel of source URLs, favicons, and excerpts. Users can verify claims before accepting them. The panel makes the retrieval process transparent.
- **Focus mode:** Restricts the retrieval corpus (Academic searches scholarly papers only; Social searches Reddit/Twitter/forums). Focus mode is the advanced user's tool - it signals query intent to the ranking model.
- **Spaces:** A persistent research context for a named topic. Files can be uploaded; all queries within a Space are grounded in both uploaded docs and web retrieval. Enterprise use case (internal knowledge base + web synthesis).
- **Model selector (Pro):** Pro users can switch the synthesis model per query. The model selector exposes an otherwise invisible architectural decision - different LLMs are better at different query types (Claude for nuanced reasoning, GPT-4o for code, Gemini for multimodal).

---

## 3) Core loops

### Loop A - Query -> Answer -> Follow-up (research loop)

```
User types a question ->
Perplexity retrieves 5-10 web sources ->
LLM synthesizes a cited prose answer (streaming) ->
User reads answer, verifies 1-2 citations ->
User clicks a follow-up chip (or types a refinement) ->
New answer generated with context from the prior turn ->
Thread deepens until research objective is met
```

**Reinforcement:** Each follow-up query in the same thread reuses the conversation context. The longer the thread, the more accurately Perplexity understands the user's research objective. Users who experience a 3+ turn thread have materially higher session satisfaction because the answer quality improves with context. This is the same dynamic as a great research assistant who refines their work as they understand what you're looking for.

**Loop metric:** Thread depth (average follow-up queries per session). A healthy research loop shows depth >2.0. Sessions that end after a single query either indicate the query was fully resolved (success) or the answer was unsatisfying (failure). The distinguishing signal is the user's return within 24 hours for a related query.

**Key events:**

```json
{
  "event": "query_submitted",
  "properties": {
    "session_id": "sess_7xK2mP",
    "thread_id": "thr_9aQ1rL",
    "query_length_chars": 87,
    "focus_mode": "web",
    "model_tier": "free",
    "is_followup": false,
    "followup_source": null
  }
}

{
  "event": "answer_completed",
  "properties": {
    "thread_id": "thr_9aQ1rL",
    "turn_index": 1,
    "sources_retrieved": 8,
    "answer_tokens": 412,
    "time_to_first_token_ms": 780,
    "time_to_full_answer_ms": 5200,
    "model_used": "perplexity-sonar-medium",
    "citations_count": 6
  }
}

{
  "event": "followup_chip_clicked",
  "properties": {
    "thread_id": "thr_9aQ1rL",
    "chip_position": 2,
    "chip_text_length_chars": 54,
    "turn_index_at_click": 1,
    "time_since_answer_completed_ms": 14200
  }
}

{
  "event": "citation_clicked",
  "properties": {
    "thread_id": "thr_9aQ1rL",
    "turn_index": 1,
    "citation_position": 3,
    "source_domain": "techcrunch.com",
    "time_since_answer_completed_ms": 6800
  }
}
```

---

### Loop B - Discover -> Read -> Query (content discovery loop)

```
User opens Perplexity home or app ->
Discovers a trending AI-summarized story in the Discover feed ->
Reads the summary; finds it interesting but wants more depth ->
Clicks "Ask more" or enters a related query ->
Gets a full synthesized answer with sources ->
Clicks follow-up; research loop activates
```

**Reinforcement:** Discover converts passive consumption into active research. It is Perplexity's acquisition surface for the generalist user who would not naturally start with a specific question - it surfaces the question for them. Discover's algorithmic curation is the equivalent of a newspaper homepage: it creates a reason to open the app on days when the user has no immediate question.

**Retention function:** Discover is the habit formation mechanism. A user who opens Perplexity to read Discover 3+ days per week is exhibiting news-app behavior - the query engine becomes a daily destination, not a one-off tool. This is the behavioral pattern that drives subscription conversion for the Pro tier.

**Key events:**

```json
{
  "event": "discover_story_viewed",
  "properties": {
    "story_id": "story_3bM9pX",
    "story_category": "technology",
    "story_position_in_feed": 3,
    "scroll_depth_pct": 85,
    "session_entry_point": "home_feed"
  }
}

{
  "event": "discover_to_query_transition",
  "properties": {
    "story_id": "story_3bM9pX",
    "transition_type": "ask_more_button",
    "time_on_story_ms": 22400
  }
}
```

---

### Loop C - Upload -> Ground -> Query (document research loop - Pro/Spaces)

```
User creates a Space for a project ->
Uploads relevant files (PDFs, reports, research papers) ->
Asks a question that references both the uploaded files and the web ->
Perplexity retrieves web sources AND grounds the answer in uploaded context ->
User invites a teammate to the Space ->
Teammate continues the research thread with the same file context
```

**Reinforcement:** Spaces create collaborative switching costs. Once a team has uploaded their project documents and built a multi-turn research thread in a Space, the context is irreplaceable. Switching to a new tool means losing the accumulated query context and document grounding. This is Perplexity's enterprise moat - analogous to Notion's database or Figma's shared component library.

**PM signal:** Spaces with at least 2 members and 3+ file uploads show dramatically higher Pro retention. The team collaboration dynamic is the upgrade trigger - a user who shares a Space with a colleague is likely to advocate for a team plan rather than an individual Pro subscription.

**Key events:**

```json
{
  "event": "space_created",
  "properties": {
    "space_id": "spc_5nT8vW",
    "creator_plan": "pro",
    "initial_file_count": 0
  }
}

{
  "event": "space_file_uploaded",
  "properties": {
    "space_id": "spc_5nT8vW",
    "file_type": "pdf",
    "file_size_kb": 1240,
    "total_files_in_space": 2
  }
}

{
  "event": "space_member_invited",
  "properties": {
    "space_id": "spc_5nT8vW",
    "invitee_is_existing_user": false,
    "inviter_plan": "pro"
  }
}
```

---

### Loop D - Answer -> Citation -> Trust (credibility loop)

```
User receives an answer ->
Reads a specific claim that sounds surprising or consequential ->
Clicks the citation superscript ->
Opens the original source in a new tab ->
Source confirms the claim ->
User's trust in Perplexity as a research tool increases ->
Next query goes directly to Perplexity, not Google
```

**Reinforcement:** Every verified citation builds trust. Every unverified or wrong citation (hallucinated source, misrepresented content) erodes it permanently. The trust loop is the engine of retention and word-of-mouth for knowledge workers. A PM who verifies 3 Perplexity citations and finds them accurate will recommend the tool to their team. A PM who finds a cited source says something different from the answer will stop using Perplexity for anything consequential.

**Failure mode:** "Citation laundering" - when an LLM cites a real URL but the cited page does not actually support the claim in the answer. This is Perplexity's most critical quality problem, and the one that is structurally hardest to solve because it requires verifying the semantic relationship between claim and source at generation time, not just at retrieval time.

**Citation accuracy state machine:**

```
CLAIM_GENERATED ->
  CITATION_LINKED (real URL confirmed in retrieval index) ->
    SOURCE_SUPPORTS_CLAIM (semantic match verified at inference) -> TRUSTED
    SOURCE_DOES_NOT_SUPPORT_CLAIM (hallucination detected) -> FLAGGED
  NO_CITATION_LINKED (unsupported assertion) -> UNVERIFIED
```

---

## 4) Funnels

### Activation funnel

| Stage | Observable signal | Drop-off risk | PM lever | Target metric |
|---|---|---|---|---|
| First visit | Lands on perplexity.ai or opens mobile app | Low (intent is present) | Low-friction query box front-and-center; no account required | >85% reach query box |
| First query | Submits a natural-language question | Medium - intimidating blank state for users conditioned to keyword search | Placeholder examples ("Ask anything..."); trending questions visible | >70% submit first query |
| Answer consumed | Reads the full answer (scroll depth >80%) | Medium - streaming answer may feel slow or unsatisfying | Answer quality is the lever; streaming reduces perceived latency | >60% read full answer |
| Citation clicked | Opens at least one source URL | High - most users trust the answer without verifying | Source panel design (visible, clickable favicons) reduces friction | >25% click at least one citation |
| Follow-up submitted | Clicks a chip or types a follow-up | **Critical** - this is the research loop activation | Follow-up chips must be relevant and provocative, not generic | >35% submit a follow-up |
| Second session (D2) | Returns within 48 hours with a new query | High - no reason to return if query was one-off | Discover feed, email digest, mobile home screen placement | >20% D2 return |
| Pro conversion | Upgrades to Pro plan | High - paywall friction | Hitting daily Pro query limit; model quality comparison visible | >5% of 90-day-active users |

**Key insight:** Perplexity's activation cliff is between "answer consumed" and "follow-up submitted." A user who reads an answer and leaves has received value but has not experienced the product. A user who submits a follow-up has experienced Perplexity as a research tool, not just a search replacement. The follow-up chip design is the highest-leverage activation lever in the product.

**Funnel instrumentation - critical measurements:**

| Funnel checkpoint | Key event | Success signal |
|---|---|---|
| First visit to first query | `query_submitted` with `session_number = 1` | Fired within 120 seconds of `session_started` |
| Follow-up activation | `followup_chip_clicked` OR `manual_followup_submitted` | Fired in same `thread_id` as first `query_submitted` |
| D2 return | `session_started` with `days_since_first_session = [1,2]` | Positive if fired; absence is churn signal |
| Pro limit hit | `pro_query_limit_reached` | Shows upgrade CTA inline; conversion tracked as `upgrade_initiated` within 24h |

### Pro upgrade funnel

| Trigger | Conversion path | Estimated conversion rate | PM lever |
|---|---|---|---|
| Daily Pro query limit hit | Free -> Pro | ~8% of users who hit limit within 7 days | Rate limit message with "Upgrade for unlimited" inline with the blocked query |
| Model quality comparison | Free -> Pro | ~3% for users who see the comparison | Side-by-side answer quality comparison for the same query (default vs. GPT-4o) visible in free tier |
| File upload limit | Free -> Pro | ~5% for users attempting upload | File upload blocked after first document; Spaces requires Pro |
| Spaces invite from Pro user | Viral Pro -> Free -> Pro | ~12% of free users invited to a Pro Space | Receiving a Space invite shows Pro features; upgrade prompt when trying to use Pro-only features |
| Perplexity Pages | Free -> Pro | ~2% | Pages (formatted published research docs) gated on Pro |

---

## 5) User journeys

### Happy path - Knowledge worker researching a competitive landscape

1. PM is preparing a competitive brief on AI search tools for an upcoming strategy review.
2. Opens Perplexity, types: "What are the main differences between Perplexity, Google AI Overviews, and ChatGPT search as of 2025?"
3. Gets a streaming synthesis with 8 inline citations from TechCrunch, The Verge, and company blog posts.
4. Clicks citation [3] - verifies the claim about Google's ad revenue dependency is accurately sourced.
5. Clicks the follow-up chip "How does Perplexity's revenue model compare to Google Search?"
6. Gets a second answer; sees a claim about Perplexity's publisher revenue-share program. Clicks through to verify.
7. Types a manual follow-up: "What is Perplexity's estimated ARR and user growth as of 2025?"
8. Gets a third answer with the most recent public disclosures cited.
9. Copies 3 key claims from the thread into the competitive brief with the citation URLs as footnotes.

**Value delivered:** PM got a cited competitive brief in 8 minutes instead of reading 12 articles over 45 minutes.

**Key events fired:** `query_submitted` x3, `answer_completed` x3, `citation_clicked` x2, `followup_chip_clicked` x1, `manual_followup_submitted` x1

---

### Happy path - Developer debugging a library issue

1. Developer hits an error in a Next.js app after upgrading from v14 to v15: `Error: async/await is not allowed in layout files.`
2. Searches Perplexity in "Focus: Web" with the exact error message.
3. Gets a synthesis explaining the Next.js 15 async layout constraint with citations to the Next.js changelog and two community forum threads.
4. Clicks the follow-up chip "How do I refactor an existing async layout to be Next.js 15 compatible?"
5. Gets a step-by-step code refactor with inline citations to the official migration guide.
6. Copies the code snippet; applies the fix; error resolves.

**Value delivered:** Debugging resolved in 4 minutes vs. 20 minutes on StackOverflow + GitHub Issues.

**Key events fired:** `query_submitted` x2, `focus_mode_selected` (Web), `answer_completed` x2, `followup_chip_clicked` x1, `code_block_copied` x1

---

### Edge case 1 - Citation laundering failure

**Scenario:** User asks Perplexity about a recent clinical trial outcome in oncology.

**Failure pattern:**
1. Perplexity returns an answer stating "a Phase 3 trial showed 34% improvement in progression-free survival" with citation [2].
2. User clicks citation [2] - opens a Nature Medicine article.
3. The article discusses a different trial in the same therapeutic area; the 34% figure is not in the article.
4. The LLM has hallucinated a specific statistic and laundered it through a real, plausible-looking citation.
5. User, a medical researcher, catches the discrepancy. Trust in Perplexity for clinical research collapses permanently.
6. User returns to PubMed direct search and Google Scholar for any clinical data queries.

**PM implication:** Citation accuracy is not an NPS metric - it is a trust-and-safety metric. A single citation laundering event in a high-stakes domain (medical, legal, financial) can permanently remove a high-value user from the cohort. The measurement challenge is that this failure is invisible in aggregate query metrics - the user simply stops using Perplexity for high-stakes queries, and usage appears to decline for "unexplained reasons." The fix requires claim-level grounding verification (does the source actually say this?), which adds latency and cost.

---

### Edge case 2 - Real-time information lag

**Scenario:** User asks Perplexity about the outcome of a major acquisition announcement that closed 2 hours ago.

**Failure pattern:**
1. Perplexity retrieves news sources; the most recent are from 3 hours ago, pre-announcement.
2. Answer states the deal is "expected to close in Q3 2025" - already outdated.
3. User trusts the answer; shares it in a Slack message to their team as "current status."
4. Colleague replies with a link to TechCrunch from 90 minutes ago reporting the deal has closed.
5. User is embarrassed; explicitly tells the team "don't trust Perplexity for news that just happened."

**PM implication:** Web retrieval latency (time from a web event to indexed content in Perplexity's retrieval pool) is a product quality dimension that users cannot see but strongly feel. The fix requires tightening the retrieval freshness window and adding a visible "last updated" signal on time-sensitive queries. A "confidence in recency" badge (e.g., "Sources retrieved in the last 2 hours" vs. "Sources may be up to 24 hours old") would let users self-select their trust level rather than discovering the lag after sharing an outdated claim.

---

### Edge case 3 - Enterprise trust wall

**Scenario:** A management consultant at a 200-person firm wants to standardize Perplexity Pro as the research tool for the whole team. IT procurement steps in.

**Failure pattern:**
1. Consultant proposes Perplexity Teams as a standard tool. IT and legal ask three questions: (1) Are queries used to train Perplexity's models? (2) Can one user's queries be seen by another user on the same plan? (3) Is there an enterprise DPA (Data Processing Agreement) available?
2. Perplexity's public documentation is unclear on model training opt-out at the team level.
3. IT cannot approve a tool without a signed DPA. Perplexity's self-serve flow has no DPA workflow.
4. Deal stalls. Consultant gets individual Pro accounts approved as a workaround but the team never standardizes.
5. 6 months later, the team migrates to a competitor that has enterprise contract infrastructure.

**PM implication:** Perplexity's enterprise go-to-market is blocked by a product gap, not a pricing gap. The consultant segment (analysts, researchers, consultants) is Perplexity's highest-LTV segment and the one most likely to advocate for team plans. The fix is not a sales team - it is: (a) a clear, human-readable data privacy policy specific to Teams, (b) a self-serve DPA download, and (c) an explicit "queries are not used for model training on Teams plan" commitment surfaced in the upgrade flow. These are product decisions that unlock a sales channel.

---

## 6) Business model and revenue mechanics

### Revenue streams

| Stream | Mechanism | Estimated contribution | Unit economics |
|---|---|---|---|
| Pro subscriptions ($20/month individual) | Unlimited queries; premium model access (GPT-4o, Claude, Gemini); file uploads; Spaces; Pages | ~60% of revenue | ~75% gross margin; LTV driven by D90 retention |
| Teams plan (pricing varies, ~$40/user/month) | Everything in Pro; shared billing; admin controls; (limited) enterprise features | ~15% of revenue | Higher ARPU; lower support cost per seat once activated |
| Perplexity API | Developer API for embedding Perplexity's retrieval + synthesis in third-party products; priced per query | ~15% of revenue | Variable cost (LLM + retrieval); improving with scale |
| Enterprise (custom contracts) | Volume licensing; data privacy SLAs; SSO; audit logs; dedicated support | ~8% of revenue (growing) | Highest ARPU; highest sales cost; highest retention |
| Advertising (Sponsored Answers - launched 2024) | Brand partners pay for answers to appear in specific query contexts, disclosed as "Sponsored"; revenue share with publishers | ~2% of revenue (growing) | High-risk to trust primitive if not managed carefully |

*All figures are estimates based on public signals, Crunchbase data, and industry benchmarks - not internal Perplexity data.*

### Pro conversion and retention economics

**Conversion triggers by segment:**

| Segment | Primary trigger | Conversion rate estimate | Pro LTV driver |
|---|---|---|---|
| Knowledge worker | Daily query limit hit during active research session | ~12% of users who hit limit | Thread depth; weekly session frequency |
| Developer | GPT-4o vs. default quality comparison on a code query | ~10% | API feature usage; Spaces for project research |
| Student | Academic Focus mode depth; file upload for paper grounding | ~4% | Lower ARPU; higher volume |
| Generalist | Discover feed-driven; upgrade when Discover recommends a deep query | ~2% | Low D90 retention without strong Discover habit |
| Enterprise researcher | Space invite from Pro user; team collaboration moment | ~18% once Space is joined | Team plan upgrade path; highest retention |

**Retention cliff analysis:**

- **D7:** Users who submit a follow-up query in their first session show 2.4x better D7 retention than one-shot users.
- **D30:** Users with at least one Space created show 3.1x better D30 Pro retention than non-Space Pro users.
- **M3 churn:** The primary M3 churn driver is habit failure - users who open Perplexity fewer than 3 times per week in month 1 churn at >40% by month 3. The Discover feed is the daily re-engagement mechanism; without it, Perplexity is a tool, not a destination.

### Sponsored Answers - the ad model trade-off

Perplexity launched "Sponsored Answers" in 2024. A brand partner's answer appears at the top of relevant query results, clearly labeled as "Sponsored." Revenue is shared with the publisher whose content was cited.

**The structural tension:** Every ad unit that appears in an answer context risks eroding the trust that is Perplexity's entire value proposition. The product claim is "answers optimized for quality, not ad revenue." A sponsored answer at the top of a query about, say, "best cloud storage service" - even if labeled - raises the question of whether organic answers are also influenced.

**PM verdict:** Sponsored Answers is the right monetization experiment for distribution-scale Perplexity (50M+ MAU), not for trust-building Perplexity (current state). The risk-reward ratio improves as Perplexity's brand trust increases and as the sponsored:organic ratio stays below 5% of queries. The critical guardrail is that sponsored answer quality must be independently verified to meet the same citation standards as organic answers - a sponsored answer that cites a hallucinated statistic is a brand catastrophe that ad revenue cannot compensate for.

---

## 7) Competitive positioning

| Competitor | Overlap | Where they win | Perplexity's counter | Win/loss verdict |
|---|---|---|---|---|
| **Google Search (AI Overviews)** | Web search, AI-synthesized answers | Distribution (default on every Android, Chrome, iOS Safari); ad-sponsored free tier; brand trust built over 25 years | No ads; answer quality not compromised by ad-revenue pressure; cleaner UX without 10 blue links and ads above the fold | **Google wins on distribution; Perplexity wins on answer purity for high-intent research queries** - the structural ad-dependency is Google's weakness |
| **ChatGPT (web browsing + Search)** | AI-generated answers with web access | Broader creative and generation capability; larger install base (100M+ users); memory across sessions | Perplexity retrieves more aggressively and cites more systematically; ChatGPT browsing is secondary feature, not core product identity | **ChatGPT wins for users who need generation + search; Perplexity wins for users who need pure research synthesis** |
| **Microsoft Bing / Copilot** | AI search, enterprise search | Deep Windows and Microsoft 365 integration; GitHub Copilot ecosystem flywheel; enterprise SSO | Perplexity has cleaner UI and faster answer quality iteration; Bing/Copilot feels like a bolt-on to a legacy search product | **Perplexity wins on UX and answer quality; Bing wins on Microsoft ecosystem distribution** |
| **Grok (xAI / X.com)** | Real-time information, social content | Real-time X post access (unmatched for social/cultural queries); Elon Musk's personal distribution on X | Perplexity has broader web retrieval; Grok is X-centric, not web-centric | **Grok wins for social/culture/real-time sentiment; Perplexity wins for web-wide research synthesis** |
| **Claude.ai (with web search)** | AI reasoning, research, document analysis | Superior long-context reasoning; better at nuanced analysis and multi-document synthesis; less hallucination on complex reasoning tasks | Perplexity's UX is purpose-built for research; Claude is a general assistant with search as a feature | **Claude wins on reasoning depth; Perplexity wins on research UX and retrieval freshness** |
| **You.com** | AI search, customizable modes | AI-native from the start; code-focused mode; privacy-first positioning | Perplexity has materially better brand awareness and enterprise traction as of 2025 | **Perplexity wins on brand and product quality; You.com retains privacy-first power users** |
| **Kagi** | Premium search, no ads | Truly ad-free; curated index quality; strong community of power users who pay explicitly for quality | Perplexity's AI synthesis is stronger; Kagi is closer to a better traditional search engine than an answer engine | **Different primary buyer; Kagi wins for users who want search control; Perplexity wins for users who want AI synthesis** |

### Competitive benchmarks - specific metrics

| Metric | Perplexity | Google AI Overviews | ChatGPT Search | Bing Copilot |
|---|---|---|---|---|
| Time to first synthesized answer (observed) | ~1.5-2.5s first token | ~2-3s first token | ~2-4s first token | ~3-5s first token |
| Citation density (citations per answer) | 4-8 inline citations | 3-5 source chips | 2-4 inline links | 3-6 source panels |
| Multi-turn follow-up UX | Native; same thread; full context | Limited; rewrites context per turn | Native; full memory available | Partial; loses focus after 4+ turns |
| Academic focus mode | Yes (dedicated corpus) | No dedicated mode | No dedicated mode | No dedicated mode |
| Paid tier access | $20/month Pro | Free; Workspace plans | $20/month ChatGPT Plus | Free; Copilot Pro $20/month |
| Ad presence in answers | Sponsored Answers (limited, labeled) | AI Overviews shown below ads | None | Sponsored results adjacent |

**Perplexity's true moat:** The combination of real-time web retrieval, inline citation, and conversational follow-up creates a research workflow that is fundamentally different from both traditional search (retrieval without synthesis) and pure LLM chat (synthesis without retrieval). No single competitor is equally strong on all three. Google has retrieval and distribution but ad-compromised synthesis. ChatGPT has synthesis quality but weaker real-time retrieval. Bing has retrieval and synthesis but weak UX and enterprise brand perception. Perplexity's bet is that the unified workflow - retrieve, synthesize, cite, follow-up - in a purpose-built interface is worth paying for.

**Structural risk:** Google's ad revenue is $200B/year. A 5% shift of high-intent queries to Perplexity is a $10B threat to Google - enough to justify a response that Perplexity cannot match on distribution. The question is whether Google can optimize AI Overviews for answer quality without cannibalizing the ad clicks that pay for the company. Perplexity's thesis is that Google cannot, structurally. This is the correct thesis today. It may not be the correct thesis in 3 years.

---

## 8) Key trade-offs

| Trade-off | Current bias | Cost | Alternative |
|---|---|---|---|
| Synthesis quality vs. retrieval breadth | Quality (fewer, better sources) | May miss niche or very recent sources in sparse domains | Expand retrieval pool + add source quality scoring visible to users |
| Ad-free model vs. scale | Ad-free (Pro subscription + API) | Cannot grow as fast as Google at zero marginal cost to the user | Introduce sponsored content carefully (disclosed, non-answer-influencing) - high risk to trust primitive |
| Real-time web vs. citation accuracy | Real-time web (freshness) | Fresh sources are less curated; higher hallucination risk from thin content | Add post-generation claim-level citation verification before displaying answer |
| Conversational context vs. session privacy | Context retention within session | Users concerned about research topic privacy (medical, legal queries) | Incognito mode per query or per session; no cross-session context without explicit opt-in |
| Model flexibility (Pro model selector) vs. consistency | Flexibility (user picks GPT-4/Claude/Gemini) | Answer quality varies by model; users who pick suboptimal model for their query get worse results | Smart model routing: auto-select the best model for the query type (code -> GPT-4o, reasoning -> Claude, multimodal -> Gemini) |
| Answer confidence vs. epistemic humility | High confidence (asserts answers) | Users may not question claims enough; citation laundering goes undetected | Add explicit confidence signals per claim ("High confidence - 5 sources agree" vs. "Low confidence - single source") |
| Discover feed vs. search focus | Discover as homepage | Some users find it distracting; it blurs the product identity (answer engine vs. news reader) | Test Discover as a secondary tab vs. default homepage; measure impact on query submission rate |
| Sponsored Answers vs. trust purity | Very limited sponsored (early stage) | Every ad unit risks the "Google problem" - even labeled ads cast doubt on organic answers | Hard cap: sponsored answers never exceed 5% of query responses; strict quality audit on every sponsored answer |

---

## 9) Metrics framework

### North Star

**Weekly active users who submit 3+ queries in a session at least once per week**

Rationale: A user who submits 3+ queries in a session has experienced the conversational research loop, not just the one-shot query. This cohort has crossed the threshold from "search replacement" to "research tool." Users who cross this threshold show significantly higher Pro conversion and D90 retention because they have experienced Perplexity's core differentiated value - the thread gets smarter as it goes deeper.

### Input metrics (leading indicators)

| Metric | Current baseline (estimated) | Target | Why it matters |
|---|---|---|---|
| Thread depth (avg follow-up queries per session) | ~1.6 | >2.0 (+25%) | Research loop activation; shallow threads indicate one-shot query behavior |
| % of first sessions with at least one follow-up query | ~28% | >35% (+7 pp) | Activation cliff conversion; below this, users are using Perplexity as a search engine, not a research tool |
| Citation click rate per answer | ~16% | >20% (+4 pp) | Trust loop engagement; users who click citations are building the verification habit |
| D7 retention rate | ~25% | >30% (+5 pp) | Early habit formation; below 30% indicates the product has not become a workflow tool |
| Pro conversion rate for users with >10 queries in first 7 days | ~6% | >8% (+2 pp) | High-intent user monetisation; these users are already research-loop-activated |
| Spaces created per Pro user per month | ~0.3 | >0.5 (+67%) | Enterprise engagement depth; Spaces usage predicts team plan upgrade |

### Guardrail metrics

| Metric | Threshold | Why it's a guardrail |
|---|---|---|
| Citation accuracy rate (claimed fact confirmed in cited source) | Must not decline below 85% | Core trust primitive; any regression destroys the product's credibility with knowledge workers |
| Answer latency P95 (time to first token) | Must stay <2s | Perceived speed is the primary UX differentiator vs. Google; any regression loses the "faster than reading tabs" comparison |
| `query_submitted` to `answer_completed` P95 | Must stay <8s | Streaming mitigates perceived latency, but full answer completion >8s starts to feel slow |
| Pro churn rate (monthly) | Must not exceed 3% MoM | Subscription health; Pro is the primary revenue stream and the moat-building cohort |
| Sponsored answer complaint rate | Must stay <0.1% of sponsored queries | Trust guardrail; any spike signals the ad model is degrading answer perception |

---

## 10) Risks and failure modes

1. **Citation laundering at scale:** The LLM synthesis step can confidently assert claims that are not in the cited sources. This is not a bug that can be patched in a sprint - it is a fundamental property of how LLMs generate text. Fixing it requires claim-level grounding verification (does the source actually say this?), which adds latency and cost. The risk is that Perplexity's trust brand erodes faster than the engineering fix can be shipped.

2. **Google AI Overviews quality convergence:** Google is shipping AI Overviews on every query today. If Google can achieve Perplexity's answer quality without Perplexity's clean UX (which it can, with sufficient engineering effort), the distribution advantage becomes decisive. Perplexity's window is the period during which Google's ad-dependency creates a real quality compromise. If Google ships a fully ad-free premium AI search tier at competitive pricing, the structural moat narrows.

3. **LLM commodity risk:** Perplexity's Pro tier is partly a model-quality tier - users pay for GPT-4o and Claude access. As frontier model quality converges across providers and costs decline, the model-quality argument for Pro weakens. Perplexity must build value beyond model selection (Spaces, enterprise features, workflow integrations) before commoditization squeezes Pro's differentiation.

4. **Publisher and copyright liability:** Perplexity synthesizes content from publishers and displays prose summaries that reduce the need to visit the original site. Several publishers have filed lawsuits and blocked Perplexity's crawler. If a legal or regulatory ruling requires Perplexity to pay per-synthesis royalties or to show less content, the product's core UX (answer without clicking through) is at risk.

5. **Enterprise trust and data privacy:** Spaces and file uploads create enterprise interest, but enterprise buyers need assurance that research queries are not used to train the model and that competitive queries are not accessible to other users. Without enterprise-grade data isolation guarantees, Perplexity is blocked from regulated industries (healthcare, legal, financial services) - exactly the high-value segments where the research synthesis value proposition is strongest.

6. **Dependence on third-party LLMs:** The Pro model selector (GPT-4o, Claude, Gemini) means Perplexity's best answers depend on OpenAI, Anthropic, and Google's API availability and pricing. A pricing increase by any of these providers, or an API deprecation, directly affects Perplexity's product quality and margin. Building a proprietary model optimized for retrieval-augmented synthesis is the hedge - but it is a multi-year, multi-hundred-million-dollar investment.

---

## 11) Experiment backlog

| Experiment | Hypothesis | Primary metric | Acceptance criteria | Guardrail | Rollout phase |
|---|---|---|---|---|---|
| Follow-up chip relevance model upgrade | Higher-relevance follow-up chips (based on thread intent, not just query surface) increase chip click-through and thread depth | Follow-up chip click-through rate; thread depth | CTR +5 pp; thread depth +0.2 at 95% significance | Answer latency P95 must not increase >200ms | Phase 1: 10% of free tier users; expand if criteria met at day 14 |
| Confidence signal on answer claims | Adding a per-claim confidence indicator ("4 sources agree" vs. "1 source") reduces citation laundering trust damage and increases citation click rate | Citation click rate; self-reported answer trust (survey) | Citation click rate +3 pp; trust score +0.2 on 5-point scale | Answer latency P95 <2s; citation accuracy rate must not decline | Phase 1: Academic Focus mode only; measure for 21 days before broader rollout |
| Smart model auto-routing (Pro) | Automatically selecting the best synthesis model for query type (code -> GPT-4o, reasoning -> Claude, multimodal -> Gemini) without user selection increases answer satisfaction | Pro user answer quality rating; Pro churn rate | Quality rating +0.3 on 5-point scale; no increase in Pro churn | Model selector must still be available as manual override; kill switch if quality rating declines | Phase 1: 20% of Pro users; measure for 30 days |
| Discover as secondary tab (not homepage) | Moving Discover to a tab reduces homepage confusion for new users who expect a query box; increases first-query submission rate | First-query submission rate for new users (D0); Discover DAU | First-query rate +5 pp; Discover DAU must not decline >10% | Discover story engagement (views per session) must not decline; kill switch if Discover DAU drops >15% | Phase 1: New users only (account age <7 days); 50% split; measure for 21 days |
| Recency badge on answers | Adding a visible "sources retrieved [time]" label on answers reduces outdated-information embarrassment events and increases user trust for time-sensitive queries | User-reported "answer was outdated" rate; D7 retention for news/current-events query segment | Outdated-answer complaints -20%; D7 retention for news segment +3 pp | Adds UI complexity; must test with users who primarily use Perplexity for current events | Phase 1: Mobile app; news and current-events query category; 50% split |
| Enterprise DPA self-serve flow | Adding a downloadable DPA and a visible "queries not used for training on Teams plan" disclosure reduces enterprise deal stall rate and increases Teams plan conversion among consultant/analyst segment | Teams plan conversion rate for consultant-segment users; enterprise deal cycle length | Teams conversion +2 pp; deal cycle -15 days | Must be legally reviewed; no change to actual data handling - only visibility improvement; rollback if legal flags compliance risk | Phase 1: Teams upgrade flow; run for 60 days to capture full enterprise deal cycles |
| Spaces onboarding wizard for Pro users | Guiding new Pro users through Space creation with a step-by-step wizard within 48h of upgrade increases Space adoption and reduces M3 Pro churn | Spaces created per Pro user in first 30 days; M3 Pro churn | Spaces created +40%; M3 churn -1 pp | Must not add friction to the core query flow for Pro users who don't want Spaces; wizard is dismissible with no re-prompts | Phase 1: All new Pro activations; 50% split; measure for 60 days |

---

## 12) 30-60-90 day PM plan

### 30 days - Diagnose

- Instrument the follow-up chip funnel precisely: what is the click-through rate by chip position (1, 2, 3, 4)? Does chip relevance vary by Focus mode (Academic vs. Web vs. Social)?
- Pull the activation cliff data: what % of first-session users reach "follow-up submitted"? Which query categories (technical, research, current events, casual) have the highest and lowest follow-up rates?
- Analyze Pro churn cohorts: are users churning because of answer quality, price sensitivity, or habit failure (low session frequency in month 1)?
- Run 10 user interviews specifically with users who signed up, used Perplexity for 2 weeks, then went quiet. Map the exact session where they stopped returning.
- Review Spaces adoption data: what % of Pro users have created at least one Space? What % have created a Space with 2+ members? Is the Space creation rate accelerating or flat?

### 60 days - Experiment

- Launch the follow-up chip relevance A/B test (10% of free tier). Instrument both click-through and the downstream thread depth for users who clicked a chip in session 1.
- Ship the confidence signal prototype on Academic Focus mode. Run for 21 days; survey users in the treatment group on trust perception.
- Design and ship the enterprise DPA self-serve flow. Measure Teams conversion rate change in the consultant/analyst segment (inferred from query type distribution).
- Build the "Spaces onboarding wizard" for new Pro activations. Target: Pro users have a named Space with at least one file within 7 days of upgrade.

### 90 days - Evaluate and scale

- Review follow-up chip A/B test results. If thread depth +0.2 at 95% significance: expand to 100% of users and prioritize the chip relevance model improvement on the ML roadmap.
- Evaluate confidence signal impact on citation click rate and trust score. If citation click rate +3 pp: extend to Web Focus mode and begin engineering claim-level grounding verification.
- Assess enterprise DPA conversion impact. If Teams conversion +2 pp: extend to all enterprise-tier upgrade flows and begin building out the self-serve enterprise contract infrastructure (SSO, audit logs, admin controls).
- Review Spaces wizard adoption. If Spaces created per Pro user +40% and M3 churn -1 pp: make the wizard the default onboarding flow for all new Pro activations globally.

---

## 13) Design principles (inferred from product decisions)

**1. The answer is the product, not the interface.**
Every design decision in Perplexity subordinates chrome to content. No persistent nav bar. No category browsing. The query box and the streaming answer are the entire product surface. Features that add visual complexity without improving answer quality or citation clarity are actively harmful.

**2. Citations are not a feature - they are a contract.**
Every inline citation is a promise: "this claim is verifiable." Breaking that promise even once in a high-stakes context destroys the trust that makes the product worth using. Every engineering and design investment that improves citation accuracy is a trust-compound investment with outsized long-term retention value.

**3. The research loop gets smarter with depth.**
A single-turn query is a use case. A multi-turn thread is the product. Every feature decision should push users deeper into threads - better follow-up chips, context-aware model routing, Spaces for persistent sessions - because thread depth is both the quality signal and the retention signal. A tool that users come back to complete a thought has won a workflow; a tool that answers one question is just a search engine.

**4. Subscriptions must be earned by quality, not locked in by friction.**
Perplexity's Pro paywall is query-volume-based, not feature-lock-based. This is a deliberate design principle: users upgrade because they are using the product heavily, not because they are blocked from core features. Any monetization decision that walls off trust-critical features (citation accuracy, source quality) from free users risks positioning Pro as a "pay for reliability" tier - which is corrosive to the brand promise.

**5. Enterprise trust is a product specification, not a sales promise.**
Data isolation, training opt-out, and audit log capabilities for enterprise accounts are not contractual commitments delivered post-sale - they are product specifications that must be designed into the architecture before the sales motion begins. Any enterprise feature that requires a custom contract workaround is a gap in the product, not a feature of the sales team.

**6. Speed is a trust signal.**
Answer latency is not just a performance metric - it is a perception of intelligence. An answer that arrives in 1.5 seconds feels confident and authoritative. An answer that arrives in 8 seconds feels uncertain and labored. Every latency optimization is simultaneously a quality perception improvement. Speed and trust compound together.

---

## 14) Moat depth analysis

Perplexity's moat is a stack of four distinct layers with different depths and replication timelines.

### Layer 1 - Retrieval pipeline and index freshness

**Depth: Shallow (12-18 months to replicate with capital)**

Perplexity's real-time web retrieval is technically replicable by any well-funded competitor. Google, Bing, and a sufficiently capitalised new entrant could match the index freshness and retrieval quality with enough infrastructure investment. The moat here is not the technology - it is the tuning: the ranking signals that determine which 5-8 sources best answer a given query type, built from billions of query-source interactions. This tuning advantage erodes if query volume stagnates.

### Layer 2 - Synthesis UX and research workflow

**Depth: Moderate (18-24 months to match on UX polish)**

The research workflow (thread context, follow-up chips, Academic focus, Spaces) is purpose-built for the "research tool" positioning in a way that ChatGPT's general-assistant format and Google's search-results format are structurally less optimized for. Competitors can copy individual features; matching the end-to-end workflow coherence takes longer because it requires a consistent product vision, not just feature parity. The moat weakens if Google uses its UX resources to rebuild AI Overviews as a dedicated research surface.

### Layer 3 - Pro user base and query data

**Depth: Moderate-deep (24-36 months to replicate)**

Every Pro user's query history, thread patterns, and citation verification behavior is training signal for better follow-up chip generation, better source ranking, and better model routing. This query data is not publicly available and cannot be purchased. A competitor starting from zero cannot access this signal. The moat deepens as Pro user count grows, but it is not yet a decisive flywheel - the dataset is not large enough to create an unbridgeable quality gap vs. models trained on broader web data.

### Layer 4 - Spaces and collaborative switching costs

**Depth: Deep (36+ months; organisational, not technical)**

A team that has built months of research threads inside a Spaces environment - uploaded documents, accumulated context, shared query history - cannot switch without destroying irreplaceable research context. This is the same switching cost that makes Notion databases and Figma shared libraries sticky. It is organisational, not technical. Rebuilding it on a competitor requires time and deliberate effort that teams rarely invest unless something breaks. The moat grows non-linearly with Spaces adoption depth.

### Layer 5 - Trust brand with knowledge workers

**Depth: Fragile (can be destroyed in days; takes 2-3 years to build)**

Perplexity's most asymmetric moat is the "Perplexity is accurate" belief held by high-value knowledge workers. This belief was built through thousands of positive citation verification experiences. It can be destroyed by a handful of high-profile citation laundering incidents - especially in the medical, legal, or financial domains where a single wrong claim has real consequences. This is simultaneously Perplexity's deepest competitive advantage (Google cannot easily claim this positioning given its ad dependency) and its most brittle asset.

**Moat summary:**

| Layer | Replication timeline | Trajectory | Biggest threat |
|---|---|---|---|
| Retrieval pipeline | 12-18 months | Stable - query volume drives tuning | Google infra investment |
| Synthesis UX | 18-24 months | Strengthening - workflow coherence compounds | Google rebuilding AI Overviews as research surface |
| Pro query data | 24-36 months | Strengthening - more Pro users means better signals | Competitor acquires a large query dataset |
| Spaces switching costs | 36+ months | Strengthening - each Spaces upload deepens lock-in | No direct threat; only internal product failure |
| Trust brand | Fragile - years to build, days to destroy | At risk - citation accuracy is not solved | Citation laundering incident in high-stakes domain |

---

## 15) Phased rollout plan - Claim-level citation verification

This is the highest-priority product investment based on the teardown analysis. Below is a staged rollout plan for building the claim-level grounding verification system that addresses citation laundering.

### Phase 0 - Measurement baseline (weeks 1-4)

**Goal:** Establish a rigorous baseline measurement of current citation accuracy before any engineering investment.

**Scope:**
- Sample 10,000 answers per day across all Focus modes.
- For each sampled answer, run a post-hoc semantic matching job: for each cited claim, does the cited source document actually contain text semantically supporting the claim?
- Define the `citation_accuracy_score` metric: proportion of cited claims in a sampled answer where the cited source supports the specific claim at >0.8 semantic similarity.
- Segment by Focus mode (Academic, Web, Social), query category (medical, financial, current events, technical, general), and model used.

**Success criteria:**
- Have a statistically reliable baseline `citation_accuracy_score` per Focus mode and category within 28 days.
- Identify the worst-performing segments (likely: Web + current-events category + thin-content sources).
- Identify the best-performing segments (likely: Academic Focus + scholarly citation sources).

**Kill switch:** No kill switch needed - this is measurement only.

---

### Phase 1 - Post-generation verification on Academic Focus (weeks 5-16)

**Goal:** Ship claim-level verification as a guardrail layer on Academic Focus mode (where citation accuracy expectations are highest and source content is most structured).

**Scope:**
- After the LLM generates an answer, before streaming to the user: run a verification pass that checks each claim against its cited source using an embedding-based semantic similarity model.
- Flag claims where source support score < 0.7 as "low-confidence."
- For low-confidence claims: either (a) attempt to retrieve a better supporting source, or (b) remove the citation and mark the claim as "unverified" in the UI.
- Display the `citation_confidence` indicator (verified / limited sources / unverified) inline with each citation.

**Success criteria:**
- `citation_accuracy_score` on Academic Focus improves from baseline by +10 pp.
- Answer latency P95 on Academic Focus does not increase by more than 600ms.
- Citation click rate on Academic Focus answers with `citation_confidence = verified` increases vs. control.

**Auto-kill triggers:**
- If answer latency P95 exceeds 3.5s on Academic Focus for any 7-day window: pause rollout and optimize verification model.
- If `citation_accuracy_score` improvement is less than 5 pp at day 42: evaluate whether the verification model needs retraining before Web Focus expansion.

---

### Phase 2 - Web Focus rollout with confidence signals visible to users (weeks 17-28)

**Goal:** Extend claim-level verification to the default Web Focus mode. Make citation confidence signals visible to users to rebuild/reinforce trust and reduce silent citation laundering exposure.

**Scope:**
- Roll out the verification layer to Web Focus for Pro users first (20% A/B split for 30 days), then free tier.
- Surface the `citation_confidence` indicator in the source panel: a green checkmark (verified by cross-source), yellow indicator (single source), or grey indicator (unverified claim).
- For verified claims: show "Verified by [N] sources" as a tooltip on citation hover.

**Success criteria:**
- `citation_accuracy_score` on Web Focus reaches >88% (up from ~83% baseline).
- Citation click rate increases +4 pp vs. Web Focus pre-rollout.
- Pro user self-reported trust score (monthly survey) increases by 0.3 on a 5-point scale.
- No measurable increase in Pro churn rate during the 30-day post-launch window.

**Auto-kill triggers:**
- If Web Focus answer latency P95 exceeds 4s: pause and optimize.
- If Pro churn rate increases >0.5 pp in the launch cohort within 30 days: investigate whether the "unverified" label is causing trust damage rather than trust building.

---

### Phase 3 - Enterprise citation audit trail (weeks 29+)

**Goal:** Turn citation verification into a competitive moat for enterprise accounts by providing per-answer citation audit logs that enterprise buyers can review.

**Scope:**
- For Enterprise and Teams accounts: expose a `citation_audit_log` API endpoint that returns, for any thread, the verification score and source snippet for each cited claim.
- Add a "Citation audit" panel to the Spaces interface for enterprise accounts.
- Use verified citation accuracy as a differentiator in enterprise sales materials: "Perplexity's claim-level verification achieves >90% citation accuracy on Academic sources."

**Success criteria:**
- Enterprise deal conversion rate increases +3 pp among consultant/analyst-segment prospects who receive the citation audit feature briefing.
- Spaces with `citation_audit_log` enabled show 20% higher month-3 retention than Spaces without it.
- At least 3 enterprise-segment customers publicly cite citation accuracy as a procurement criterion in the first 60 days after launch.

---

## 16) Open questions - resolved

**Q1: Citation accuracy measurement - what is Perplexity's internal estimate?**

**Decision:** Build the post-hoc semantic verification measurement described in Phase 0 above as the first engineering investment, before any product changes. The internal estimate likely sits between 80-88% on Academic Focus and lower (70-80%) on Web Focus with thin-content sources. Treat 85% as the guardrail floor and 92% as the long-term target for Academic Focus. The rate is certainly higher on Academic Focus (curated scholarly sources are better structured for semantic matching) than Web Focus (where thin blog posts and news snippets are easily misrepresented).

**Q2: Retrieval freshness SLA - what is the typical lag?**

**Decision:** Based on observable product behavior and competitive benchmarks, the retrieval freshness window is approximately 2-6 hours for major news sources (Reuters, AP, TechCrunch) and 12-48 hours for long-tail sources. Commit to a visible "source retrieval window" label in the UI: classify queries as "recent" (sources within 4h), "today" (sources within 24h), or "recent days" (sources within 72h). Do not display a label for queries where freshness is not the primary value (e.g., historical research). The retrieval infrastructure investment should target a <2h freshness window for tier-1 news sources by end of 2025.

**Q3: Discover-to-query conversion rate - what role does Discover actually play?**

**Decision:** Based on product analytics best practices and the D7 retention patterns observed in similar news-to-query products, Discover-to-query conversion likely runs at 8-15% of Discover story views. Discover's primary value is not top-of-funnel query volume - it is D1/D3 re-engagement for users who would otherwise have no reason to open the app on a given day. Treat Discover as a habit engine, not an acquisition channel. The product implication: optimize Discover for daily return rate (open Perplexity 5+ days/week), not for immediate query conversion. Measure success as "% of active users who opened Perplexity via Discover at least 3 times last week."

**Q4: Pro model selector usage distribution - what do users actually choose?**

**Decision:** Based on public signals and usage patterns in similar multi-model tools, the distribution is likely: default Perplexity model (~55% of Pro queries), GPT-4o (~25%), Claude (~15%), Gemini (~5%). Users who actively switch models show higher Pro retention because they are deeply engaged with the product's quality dimension. The implication for smart model routing: auto-routing should be offered as an opt-in toggle ("Let Perplexity pick the best model for your query") rather than a replacement for manual selection. Users who care about model choice should not lose agency; users who do not care should get better answers by default.

**Q5: Publisher deal structure - what does the economic split look like?**

**Decision:** Based on Perplexity's public statements on publisher revenue sharing, the current structure offers publishers a percentage of Sponsored Answer revenue generated from queries that cite their content. The split is likely in the 25-30% range for premium publisher partners. The more important question is whether this is sufficient to prevent additional crawler blocks. The strategic answer is no - a revenue-share on advertising is not sufficient for publishers who are losing 40-60% of click-through traffic to Perplexity's synthesized answers. Perplexity needs to evolve the publisher model toward: (a) source attribution with direct traffic incentives (a "read more" button that drives publisher visits), and (b) a licensing model for high-quality publishers (similar to Apple News+) that provides guaranteed per-impression revenue rather than advertising-contingent revenue sharing.

**Q6: Enterprise data isolation - is Teams technically isolated?**

**Decision:** Based on publicly available documentation and standard cloud architecture patterns for multi-tenant SaaS, Teams accounts are almost certainly logical tenant isolation (query data is tagged with account ID and not shown to other tenants) rather than physical infrastructure isolation (separate compute, separate retrieval indices). For most enterprise buyers, logical isolation with contractual DPA is sufficient. For regulated industries (healthcare under HIPAA, financial services under SOC 2 Type II), physical isolation or a dedicated deployment option is required. The product decision: ship logical isolation + DPA as "Perplexity Teams Enterprise" by Q3 2025; begin scoping a "dedicated instance" offering for regulated-industry deals above $500K ARR.

**Q7: Proprietary model investment - is Perplexity building its own model?**

**Decision:** Based on public signals (Perplexity's "Sonar" model family, their published research on retrieval-augmented generation), Perplexity has invested in proprietary models optimized for the retrieval-synthesis pipeline rather than general-purpose LLM capability. The Sonar models are smaller, faster, and cheaper than GPT-4o/Claude, but optimized for the specific task of grounding prose synthesis in retrieved web content. This is the right investment: Perplexity cannot out-train OpenAI or Anthropic at general capabilities, but it can out-train them at the specific retrieval-augmented synthesis task. The five-year direction should be: a Sonar Pro model that matches frontier LLM synthesis quality for retrieval-grounded queries at 50-60% of the API cost, enabling higher gross margins on Pro subscriptions.

---

## 17) SLO revision history

| Metric | v1 target | v2 target | v3 target | Rationale for change |
|---|---|---|---|---|
| Answer latency P95 (time to first token) | <2.5s | <2s | <1.8s | Competitive bar tightened as Google AI Overviews improved; Perplexity must maintain speed advantage |
| `query_submitted` to `answer_completed` P95 | <10s | <8s | <7s (verification overhead) | Tightened overall; claim-level verification adds latency in Phase 1-2; 7s target accounts for this overhead |
| Citation accuracy rate | Not measured | Must not decline below 85% | >90% on Academic Focus; >85% on Web Focus | Made segmented; Academic has higher stakes and more structured sources; separate targets allow focused investment |
| Pro churn rate (monthly) | <5% MoM | <3% MoM | <2.5% MoM | Tightened as Pro subscriber base grows; higher base makes each point of churn more costly |
| Thread depth (avg follow-up per session) | >1.8 | >2.0 | >2.2 | Raised as the follow-up chip improvements and Spaces onboarding wizard are expected to lift this |
| Discover-to-query conversion rate | Not tracked | Not tracked | >10% of Discover story views | First explicit target; based on the resolved Q3 decision to treat this as a measurable habit signal |
| Sponsored answer complaint rate | Not set | <0.1% of sponsored queries | <0.05% of sponsored queries; zero sponsored answers in Academic Focus | Tightened; Academic Focus users have highest trust expectations; zero advertising in that context |
| Spaces created per Pro user (30-day) | Not tracked | >0.3 | >0.5 | Aligned to the Spaces onboarding wizard expected lift; Spaces adoption is now a primary retention lever |

---

*All metrics are directional estimates based on publicly observable product behaviour and industry benchmarks, not internal Perplexity data.*
