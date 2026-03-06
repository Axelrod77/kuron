# Kuron — Product Requirements Document

**Version:** 1.0
**Date:** 7 March 2026
**Author:** Kuron Founding Team

---

## 1. Executive Summary

Kuron is an AI-powered sales development platform that gives SDRs (Sales Development Representatives) a swarm of specialized agents to prospect, engage, and book meetings on LinkedIn — all orchestrated by **COUNSELL**, a multi-LLM reasoning engine that combines GPT, Gemini, Claude, and Grok to produce best-in-class output at every step.

**One-line pitch:** _"Your AI sales team, powered by a council of the world's best AI minds."_

The platform is fully LinkedIn API-compliant, outcome-priced (per meeting booked), and designed to be the single workspace an SDR opens every morning.

---

## 2. Problem Statement

SDRs today juggle 6-10 tools (Sales Navigator, email sequencers, CRM, content schedulers, copywriting tools) and spend ~65% of their time on non-selling activities: researching prospects, writing messages, crafting posts, and managing follow-ups.

Existing AI sales tools use a single LLM, which means output quality is capped by that one model's strengths and blind spots. No platform today combines multiple frontier LLMs in a structured reasoning pipeline for sales.

---

## 3. COUNSELL — The Core Differentiator

### 3.1 What is COUNSELL?

COUNSELL (Council of Unified Neural Systems for Enhanced LinkedIn Leverage) is Kuron's proprietary multi-LLM orchestration engine, inspired by Andrej Karpathy's LLM Council architecture.

### 3.2 How It Works

Every agent action that produces user-facing output (a message draft, a post, a search strategy, a comment) can be routed through COUNSELL's three-stage pipeline:

**Stage 1 — Independent Generation**
The task is dispatched in parallel to up to 4 frontier LLMs (GPT, Gemini, Claude, Grok). Each produces its output independently with no knowledge of the others.

**Stage 2 — Anonymous Peer Review**
All Stage 1 outputs are collected, anonymized, and sent back to every council member for critique. Each model ranks the outputs on relevance, persuasiveness, tone accuracy, and task-specific criteria. Models are empirically better at evaluating than generating — this stage catches hallucinations, weak phrasing, and off-tone content.

**Stage 3 — Chairman Synthesis**
A designated Chairman model (configurable, defaults to highest-performing model for that task type) receives all outputs plus peer rankings and produces the final deliverable.

### 3.3 User Configuration

COUNSELL is a dial, not a switch:

| Mode | LLMs Used | Cost | Use Case |
|------|-----------|------|----------|
| Solo | 1 (user picks) | $ | High-volume, low-stakes tasks (bulk comments, simple research) |
| Duo | 2 (generate + review) | $$ | Daily outreach messages, post drafts |
| Quorum | 3 | $$$ | Important prospect outreach, strategic content |
| Full Council | 4 (full pipeline) | $$$$ | Key account first-touch, high-value meeting pursuit |

Users set a default mode per agent and can override per-task. This is a core pricing lever.

---

## 4. Agent Swarm — Complete Inventory

### 4.1 Prospecting Agents

#### Agent 01: Navigator Search Agent
**Purpose:** Translate natural-language sales briefs into optimized Sales Navigator searches and return qualified lead lists.

**Capabilities:**
- Accepts plain English input: _"Find VP-level marketing leaders at B2B SaaS companies with 200-1000 employees in the US who recently changed jobs"_
- Maps input to Sales Navigator's 34 lead filters and 16 account filters (via LinkedIn API)
- Applies Spotlight filters automatically (job changes, recent posts, company followers)
- Runs Boolean search optimization (AND/OR/NOT logic)
- Deduplicates against existing lead lists and CRM contacts
- Returns ranked lead lists with match-score explanations
- Supports saved search templates and recurring scheduled searches

**COUNSELL Value:** Multiple LLMs independently interpret the sales brief and propose different filter combinations. The Chairman synthesizes the most comprehensive search strategy, catching filters a single model might miss.

#### Agent 02: ICP Builder Agent
**Purpose:** Help SDRs define and refine their Ideal Customer Profile through structured questioning and data analysis.

**Capabilities:**
- Interactive questionnaire to build ICP from scratch
- Analyzes past closed-won deals (from CRM data) to reverse-engineer ICP patterns
- Suggests look-alike companies and roles based on best customers
- Outputs a structured ICP document that feeds all other agents
- Periodically recommends ICP refinements based on meeting-booking success rates

#### Agent 03: Lead Scoring Agent
**Purpose:** Score and prioritize leads from Navigator searches based on likelihood to book a meeting.

**Capabilities:**
- Multi-signal scoring: recency of job change, posting activity, company growth signals, tech stack fit, buyer intent indicators
- Combines LinkedIn data with publicly available signals (funding rounds, hiring patterns, news mentions)
- Learns from historical outcomes (which lead profiles actually book meetings)
- Outputs tiered priority lists: Hot / Warm / Nurture
- Daily re-scoring as new signals emerge

#### Agent 04: Account Research Agent
**Purpose:** Produce deep-dive research briefs on target accounts and individual prospects.

**Capabilities:**
- Pulls and synthesizes: LinkedIn profile, company page, recent posts/articles, news mentions, job postings, tech stack (from public sources)
- Identifies trigger events: funding, leadership changes, expansion, product launches
- Finds mutual connections, shared experiences, common groups
- Generates a 1-page prospect brief with conversation starters
- Updates briefs automatically when new information surfaces

**COUNSELL Value:** Each LLM researches and interprets differently — one may catch a recent podcast appearance, another a regulatory change affecting the prospect's industry. The council produces the most comprehensive brief possible.

---

### 4.2 Content & Personal Branding Agents

#### Agent 05: LinkedIn Post Writer Agent
**Purpose:** Draft LinkedIn posts that build the SDR's personal brand and attract inbound interest.

**Capabilities:**
- Generates posts from prompts, topics, or article URLs
- Supports multiple formats: storytelling, listicles, hot takes, case studies, carousel scripts
- Matches the SDR's existing voice and tone (learns from past posts)
- Optimizes for LinkedIn algorithm: hook strength, line breaks, CTA placement, hashtag strategy
- Suggests posting schedule based on audience engagement patterns
- A/B variant generation for testing

#### Agent 06: LinkedIn Header/Bio Writer Agent
**Purpose:** Craft optimized LinkedIn headlines, About sections, and profile copy.

**Capabilities:**
- Analyzes top-performing profiles in the SDR's industry for patterns
- Generates headline variants optimized for search visibility and credibility
- Writes compelling About sections that position the SDR as a trusted advisor
- Suggests banner image concepts and Featured section strategy
- Periodic refresh recommendations as the SDR's role or focus evolves

#### Agent 07: LinkedIn Commentator Agent
**Purpose:** Draft thoughtful comments on prospects' and influencers' posts to build visibility and warm relationships.

**Capabilities:**
- Monitors target prospects' posting activity (via LinkedIn API within rate limits)
- Generates comments that add value (insight, experience, question) — never generic ("Great post!")
- Matches the SDR's voice and avoids sounding AI-generated
- Prioritizes commenting on prospects in active outreach sequences
- Tracks comment engagement (likes, replies) to refine approach
- Respects daily rate limits to stay compliant

**COUNSELL Value:** Comments are high-visibility, low-margin-for-error. The council catches tone-deaf or generic responses and produces comments that genuinely add to the conversation.

#### Agent 08: Content Curation Agent
**Purpose:** Surface relevant industry content for the SDR to share or reference in conversations.

**Capabilities:**
- Monitors industry news, competitor announcements, and trending topics
- Recommends articles to share with commentary
- Suggests content themes aligned with the SDR's target accounts' priorities
- Provides talking points tied to current events for outreach personalization

---

### 4.3 Outreach & Engagement Agents

#### Agent 09: Connection Request Agent
**Purpose:** Craft personalized connection request messages that maximize acceptance rates.

**Capabilities:**
- Generates personalized connection notes (300 char limit) based on prospect research
- Personalizes based on: mutual connections, shared groups, recent activity, trigger events
- A/B tests message variants across segments
- Tracks acceptance rates by message type, persona, and industry
- Learns and adapts from acceptance/rejection patterns
- Queues requests within LinkedIn's daily connection limits

#### Agent 10: Outreach Message Agent
**Purpose:** Craft initial outreach messages (post-connection) that elicit responses.

**Capabilities:**
- Generates personalized first messages based on prospect brief + ICP context
- Multi-variant generation: direct pitch, value-first, question-led, referral-based
- Incorporates trigger events and recent prospect activity
- Adapts tone to industry norms (formal for enterprise, casual for startups)
- Provides send-time recommendations based on prospect's activity patterns

**COUNSELL Value:** First impressions are everything. The full council pipeline ensures the opening message is compelling, personalized, and tonally perfect.

#### Agent 11: Conversation Agent
**Purpose:** Manage multi-turn DM conversations with the goal of booking a meeting.

**Capabilities:**
- Maintains conversation context across all message exchanges
- Handles common objections with configurable playbooks
- Recognizes buying signals and adjusts approach accordingly
- Knows when to push for a meeting vs. when to nurture
- Detects sentiment shifts (interest, hesitation, annoyance) and adapts
- Escalates to human SDR when conversation reaches a complexity threshold or when the prospect requests it
- Suggests meeting times based on SDR's calendar availability
- Generates meeting confirmation messages

**Guardrails:**
- Never pretends to be human — transparency configurable by customer
- Always offers human handoff
- Stops messaging if prospect signals disinterest (configurable sensitivity)
- Complies with LinkedIn messaging rate limits

#### Agent 12: Follow-Up Agent
**Purpose:** Manage follow-up sequences for non-responsive prospects.

**Capabilities:**
- Generates follow-up messages with varied angles (each follow-up adds new value, never just "bumping")
- Configurable cadence: 3-day, 5-day, 7-day intervals
- Multi-channel awareness: if prospect engaged with a post, reference it in follow-up
- Knows when to stop (configurable max follow-ups, typically 3-5)
- Re-engagement campaigns for cold leads after cooling-off period

#### Agent 13: Referral Agent
**Purpose:** Identify and leverage warm introduction paths.

**Capabilities:**
- Maps 2nd-degree connections between SDR and target prospects
- Drafts referral request messages to mutual connections
- Tracks referral outcomes and success rates
- Suggests TeamLink-style warm paths when mutual connections exist

---

### 4.4 Intelligence & Strategy Agents

#### Agent 14: Competitive Intelligence Agent
**Purpose:** Monitor competitors and arm SDRs with battlecard-ready talking points.

**Capabilities:**
- Tracks competitor LinkedIn activity: posts, hiring, leadership changes
- Monitors prospect engagement with competitor content
- Generates competitive positioning snippets for outreach messages
- Alerts when a prospect follows or engages with a competitor

#### Agent 15: Timing Agent
**Purpose:** Identify the optimal moment to reach out to a prospect.

**Capabilities:**
- Monitors trigger events: job changes, funding, hiring surges, product launches, earnings
- Analyzes prospect's LinkedIn activity patterns (when they post, when they're active)
- Correlates timing signals with historical meeting-booking success
- Generates "strike now" alerts for high-priority prospects

#### Agent 16: Objection Handling Agent
**Purpose:** Prepare SDRs for common objections and generate real-time response suggestions.

**Capabilities:**
- Maintains an objection library specific to the SDR's product/industry
- Generates contextual responses to objections encountered in DM conversations
- Learns from successful objection-handling patterns across all users (anonymized)
- Provides pre-call objection prep for booked meetings

#### Agent 17: Campaign Strategist Agent
**Purpose:** Design end-to-end outreach campaigns with targeting, messaging, and sequencing.

**Capabilities:**
- Takes a campaign brief (target persona, value prop, goal) and outputs a complete campaign plan
- Defines audience segments, message sequences, content calendar, and KPI targets
- Recommends COUNSELL mode per campaign step (Solo for bulk, Full Council for key accounts)
- Monitors campaign performance and suggests real-time adjustments

#### Agent 18: Analytics & Reporting Agent
**Purpose:** Track, analyze, and report on all agent activity and outcomes.

**Capabilities:**
- Dashboard metrics: connection acceptance rate, message response rate, meetings booked, conversion funnel
- Per-agent performance tracking (which agents contribute most to meetings booked)
- COUNSELL mode ROI analysis (does Full Council mode justify 4x cost?)
- Weekly/monthly automated reports
- Benchmarking against anonymized platform averages
- Recommendations for improving underperforming metrics

#### Agent 19: CRM Sync Agent
**Purpose:** Keep the SDR's CRM updated with all LinkedIn activity and prospect data.

**Capabilities:**
- Bi-directional sync with Salesforce, HubSpot, Pipedrive
- Auto-logs: connection requests, messages sent/received, meetings booked
- Updates contact records with enriched LinkedIn data
- Creates new CRM records for net-new prospects
- Maps LinkedIn conversation stage to CRM pipeline stage

#### Agent 20: Meeting Prep Agent
**Purpose:** Prepare the SDR for booked meetings with comprehensive briefing materials.

**Capabilities:**
- Generates a meeting brief combining: prospect research, conversation history, company analysis, mutual connections, recent news
- Suggests agenda and talking points
- Identifies potential objections and prepares responses
- Provides competitive context if relevant
- Delivers brief 30 minutes before the scheduled meeting

---

## 5. Platform Architecture

### 5.1 High-Level Architecture

```
┌──────────────────────────────────────────────────┐
│                   KURON FRONTEND                  │
│          (React + Tailwind + Framer Motion)       │
│    Dark cinematic UI · Agent dashboard · Chat     │
└──────────────────────┬───────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────┐
│               KURON API GATEWAY                   │
│         (Auth · Rate Limiting · Routing)          │
└──────────┬───────────┬───────────┬───────────────┘
           │           │           │
           ▼           ▼           ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────────┐
│   COUNSELL  │ │ AGENT SWARM │ │  INTEGRATION     │
│   ENGINE    │ │  ORCHESTRATOR│ │  LAYER           │
│             │ │             │ │                   │
│ GPT ────┐   │ │ 20 Agents   │ │ LinkedIn API     │
│ Gemini──┤   │ │ Task Queue  │ │ Salesforce       │
│ Claude──┤   │ │ State Mgmt  │ │ HubSpot          │
│ Grok ───┘   │ │ Guardrails  │ │ Pipedrive        │
│             │ │             │ │ Google Calendar   │
│ 3-Stage     │ │             │ │                   │
│ Pipeline    │ │             │ │                   │
└─────────────┘ └─────────────┘ └─────────────────┘
           │           │           │
           └───────────┴───────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────┐
│              DATA LAYER                           │
│   PostgreSQL · Redis · Vector DB (embeddings)     │
│   Conversation history · Lead data · Analytics    │
└──────────────────────────────────────────────────┘
```

### 5.2 LinkedIn API Compliance

- All LinkedIn interactions go through the official LinkedIn Marketing & Sales Navigator APIs
- Strict rate limiting: respect all API quotas and throttling
- No browser automation, scraping, or unofficial API usage
- OAuth 2.0 authentication flow for user LinkedIn account connection
- All actions are auditable and within LinkedIn's Terms of Service
- User must authorize each category of action (posting, messaging, connecting)

### 5.3 COUNSELL Engine

- Routes to LLM providers via their official APIs (OpenAI, Google, Anthropic, xAI)
- Configurable model selection per council seat (swap in new models as they release)
- Response caching for identical queries to reduce cost
- Async parallel execution for Stage 1 (all models generate simultaneously)
- Structured evaluation rubrics per task type for Stage 2
- Latency budget: Solo <3s, Duo <6s, Quorum <9s, Full Council <12s
- Fallback: if one provider is down, degrade gracefully (3-model council, then 2, then solo)

---

## 6. User Experience

### 6.1 Core Screens

**Dashboard (Home)**
- Today's action items: follow-ups due, new leads matched, meetings booked
- Agent activity feed: what each agent has done/is doing
- Key metrics: acceptance rate, response rate, meetings this week, pipeline value
- COUNSELL cost tracker (current spend vs. budget)

**Agent Hub**
- Card grid of all 20 agents with status (active/paused/configuring)
- Click into any agent for configuration, history, and performance
- Quick-launch any agent with a chat-style interface

**Prospect Pipeline**
- Kanban board: New Lead → Researched → Connection Sent → Connected → In Conversation → Meeting Booked
- Each card shows prospect info, conversation summary, next action, assigned agents
- Drag-and-drop manual overrides

**COUNSELL Control Center**
- Set default COUNSELL mode per agent
- View council deliberation logs (see what each LLM suggested and why the Chairman chose what it did)
- Cost projection calculator
- Model performance leaderboard (which LLM "wins" most often for each task type)

**Campaign Builder**
- Step-by-step campaign creation wizard
- Define audience → set messaging strategy → configure agent pipeline → launch
- A/B testing configuration
- Real-time campaign monitoring

**Analytics**
- Funnel visualization: Leads → Connections → Conversations → Meetings
- Per-agent ROI breakdown
- COUNSELL mode comparison (Solo vs. Full Council outcomes)
- Time-series trends

**Settings**
- LinkedIn account connection (OAuth)
- CRM integration setup
- ICP configuration
- Brand voice training (paste example posts/messages for tone learning)
- Compliance preferences (rate limits, messaging caps, auto-stop rules)
- Billing and usage

### 6.2 Visual Design

Borrow the cinematic dark aesthetic from the design spec:

- **Background:** Dark (#000000) with subtle video/motion backgrounds on key sections
- **Typography:** Orbitron for display headings, Space Grotesk for body, JetBrains Mono for data/metrics
- **Color palette:** Monochrome base with a single accent color (electric blue or white glow) for CTAs and active states
- **Motion:** Framer Motion entrance animations, smooth page transitions, glass-morphism cards (bg-white/5, backdrop-blur)
- **Feel:** Premium, futuristic, "mission control for sales" — not a typical SaaS dashboard

---

## 7. Website — kuron.ai Landing Page

Adapt the cinematic portfolio aesthetic into a SaaS selling page.

### Page Structure

**Section 1: Hero**
- Full-screen looping video background (dark, abstract/tech — the video.mp4 asset)
- Vignette overlay for text legibility
- Headline (Orbitron, massive): `KURON // AI SALES INTELLIGENCE`
- Subhead (Space Grotesk, light): _"A council of AI minds. One mission: book your next meeting."_
- CTA button: `Request Early Access` (glass-morphism, glow on hover)
- Top nav: Logo · Features · COUNSELL · Pricing · Login (minimal, right-aligned, mono font)

**Section 2: The COUNSELL Hook**
- Section title: `MEET YOUR COUNSELL`
- Animated visualization showing 4 LLM nodes (GPT, Gemini, Claude, Grok) reasoning together
- Three-step visual: Generate → Review → Synthesize
- Copy explaining why multi-LLM output beats single-LLM
- Pull quote from Karpathy's LLM Council concept (with attribution)
- Interactive demo: user types a sample outreach prompt, sees COUNSELL deliberate in real-time (mocked or live)

**Section 3: Agent Swarm**
- Grid of agent cards (glass-morphism, backdrop-blur) showing all 20 agents
- Each card: icon, agent name, one-line description, "Learn more" expand
- Grouped by category: Prospecting · Content · Outreach · Intelligence
- Hover state: card lifts, shows key metric ("Avg 47% connection acceptance rate")

**Section 4: How It Works**
- 4-step flow with animated transitions:
  1. Connect your LinkedIn (OAuth — secure, compliant)
  2. Define your ICP and brand voice
  3. Activate your agent swarm
  4. Watch meetings land on your calendar
- Each step has a mini-illustration or screen capture

**Section 5: Pricing**
- Three tiers (see Section 8 below)
- Pricing cards with glass-morphism styling
- Toggle: Monthly / Annual
- Emphasis on outcome-based component: _"You pay when we deliver."_

**Section 6: Social Proof / Trust**
- "Built on official LinkedIn APIs — 100% compliant"
- Security badges (SOC 2 target, data encryption, no credential storage)
- Early testimonials / beta user logos (when available)

**Section 7: Footer**
- Minimal: Logo · Legal · Contact · Social links
- Bottom-fade gradient into black

---

## 8. Business Model & Pricing

### 8.1 Philosophy

Two-part pricing: a platform fee that covers infrastructure costs, plus outcome-based fees that align Kuron's incentives with the customer's success. The customer should feel that Kuron has skin in the game.

### 8.2 Pricing Tiers

| | Starter | Growth | Enterprise |
|---|---|---|---|
| **Target** | Individual SDRs | Sales teams (5-20 reps) | Sales orgs (50+ reps) |
| **Platform Fee** | $99/user/mo | $79/user/mo | Custom |
| **Included Agents** | 10 core agents | All 20 agents | All 20 agents + custom |
| **Default COUNSELL Mode** | Solo (1 LLM) | Duo (2 LLMs) | Configurable |
| **COUNSELL Upgrades** | Pay-per-use | Included up to Quorum | Full Council included |
| **Meeting Booked Fee** | $25/meeting | $20/meeting | Custom |
| **LinkedIn Accounts** | 1 | Up to 20 | Unlimited |
| **CRM Integration** | HubSpot | HubSpot + Salesforce | All + custom |
| **Support** | Email | Priority email + chat | Dedicated CSM |
| **Analytics** | Basic | Advanced | Custom reporting |
| **Brand Voice Training** | 1 profile | Team profiles | Org-wide + templates |

### 8.3 COUNSELL Cost Pass-Through

| Mode | Approx. cost per task | Included in |
|------|----------------------|-------------|
| Solo | ~$0.02-0.05 | All plans |
| Duo | ~$0.05-0.12 | Growth+ |
| Quorum | ~$0.10-0.25 | Growth (limited) |
| Full Council | ~$0.20-0.50 | Enterprise |

Users on Starter can upgrade any individual task to a higher COUNSELL mode for the listed cost.

### 8.4 Agent-Level Economics

Each agent in the pipeline earns attribution when a meeting is booked. The $20-25 meeting fee is distributed across contributing agents based on their role in the funnel:

| Agent Role | Attribution Share | Example ($25 meeting) |
|---|---|---|
| Navigator Search | 10% | $2.50 |
| Lead Scoring | 5% | $1.25 |
| Account Research | 10% | $2.50 |
| Connection Request | 15% | $3.75 |
| Outreach Message | 20% | $5.00 |
| Conversation Agent | 25% | $6.25 |
| Follow-Up Agent | 10% | $2.50 |
| Meeting Prep | 5% | $1.25 |

This attribution model is internal (for Kuron's own agent performance tracking and optimization) — the customer simply pays a flat per-meeting fee.

---

## 9. Compliance & Ethics

### 9.1 LinkedIn Compliance
- Official API only — no scraping, no browser automation, no headless Chrome
- Respect all rate limits and quotas
- User authenticates via LinkedIn OAuth 2.0
- All automated actions clearly attributable to the user's account
- Users can set daily caps on connections, messages, and comments (below LinkedIn's own limits)
- Audit log of all actions taken on behalf of the user

### 9.2 AI Transparency
- Configurable disclosure: users can choose to disclose AI assistance in messages
- Never impersonates the SDR in ways that cross ethical boundaries
- Human-in-the-loop: all messages can require approval before sending
- Conversation Agent always offers human handoff when asked

### 9.3 Data Privacy
- User LinkedIn credentials are never stored — OAuth tokens only, encrypted at rest
- Prospect data is processed for the user's account only — no cross-customer data sharing
- Conversation history encrypted at rest and in transit
- GDPR and CCPA compliant data handling
- Right to deletion for all stored data
- SOC 2 Type II certification (target: within 12 months of launch)

---

## 10. Success Metrics

### Platform KPIs
| Metric | Target (Month 6) |
|---|---|
| Meetings booked per user per month | 15+ |
| Connection acceptance rate | >40% |
| Message response rate | >25% |
| Full Council vs. Solo meeting conversion lift | >30% improvement |
| User retention (monthly) | >85% |
| NPS | >50 |

### Business KPIs
| Metric | Target (Year 1) |
|---|---|
| Paying users | 500 |
| MRR | $75K |
| Meetings booked (platform total) | 7,500/mo |
| Outcome revenue (per-meeting fees) | $150K+ cumulative |

---

## 11. Technical Requirements

### 11.1 Frontend
- React 18+ with TypeScript
- Tailwind CSS for styling
- Framer Motion (motion/react) for animations
- Fonts: Orbitron, Space Grotesk, JetBrains Mono
- Responsive: desktop-first, mobile-functional
- Real-time updates via WebSocket for agent activity feeds

### 11.2 Backend
- Node.js / Python (FastAPI) — dual-service architecture
- PostgreSQL for relational data (users, accounts, campaigns, meetings)
- Redis for caching, rate limiting, and job queues
- Vector database (Pinecone or pgvector) for conversation embeddings and prospect similarity
- Bull/BullMQ for background job processing (agent tasks)
- WebSocket server for real-time agent status updates

### 11.3 Integrations
- LinkedIn Marketing API + Sales Navigator API (OAuth 2.0)
- OpenAI API (GPT)
- Google AI API (Gemini)
- Anthropic API (Claude)
- xAI API (Grok)
- Salesforce REST API
- HubSpot API
- Google Calendar API
- Stripe for billing

### 11.4 Infrastructure
- Cloud: AWS or GCP
- Containerized: Docker + Kubernetes
- CI/CD: GitHub Actions
- Monitoring: Datadog or similar
- Error tracking: Sentry

---

## 12. Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| LinkedIn API access revoked or restricted | Critical | Maintain strict compliance; build relationship with LinkedIn partner team; diversify to email channel as backup |
| LLM provider outage | High | COUNSELL graceful degradation (4→3→2→1 models); multi-provider redundancy is a built-in advantage |
| High LLM costs erode margins | High | COUNSELL mode tiering passes cost to user; caching; prompt optimization; negotiate volume discounts |
| Users get LinkedIn accounts restricted | Critical | Conservative default rate limits (well below LinkedIn's); compliance monitoring; automatic pause if anomalies detected |
| Low meeting conversion makes outcome pricing unattractive | Medium | Platform fee covers base costs; outcome fee is upside; continuously optimize agents based on meeting-booking data |
| Prospect spam complaints | High | Sentiment detection auto-stops; maximum follow-up caps; quality-over-quantity positioning |

---

## 13. Roadmap

### Phase 1 — Foundation (Months 1-3)
- COUNSELL engine (Solo + Duo modes)
- Core agents: Navigator Search, Account Research, Connection Request, Outreach Message, Conversation Agent
- LinkedIn API integration (OAuth, messaging, connections)
- Basic dashboard and prospect pipeline
- kuron.ai landing page (cinematic design)
- Waitlist and early access program

### Phase 2 — Full Swarm (Months 4-6)
- All 20 agents live
- COUNSELL Quorum + Full Council modes
- HubSpot CRM integration
- Campaign Builder
- Analytics dashboard
- Brand voice training
- Starter + Growth pricing tiers launch

### Phase 3 — Scale (Months 7-12)
- Salesforce + Pipedrive integrations
- Enterprise tier with custom agents
- COUNSELL deliberation logs (transparency UI)
- Team features: shared campaigns, manager dashboards, territory management
- SOC 2 Type II certification
- Mobile companion app (read-only: alerts, meeting briefs, approve messages)

### Phase 4 — Platform (Year 2)
- Agent marketplace: third-party developers build custom agents on Kuron
- Multi-channel expansion: email sequences alongside LinkedIn
- Voice prep agent: pre-call coaching with AI roleplay
- Revenue attribution: track meetings → closed deals (with CRM data)
- International expansion: multi-language agent support

---

## Appendix A: Sales Navigator Feature Reference

Full feature inventory used to inform Agent 01 (Navigator Search Agent) capabilities:

**Lead Search Filters (34):** Keywords, Current Company, Past Company, Company Headcount, Company Type, Company HQ, Job Title, Past Job Title, Function/Department, Seniority Level, Years in Current Company, Years in Current Position, Years of Experience, Geography, Industry, First/Last Name, Profile Language, School, LinkedIn Groups, Spotlights (job changes, recent posts, news mentions, company followers, profile viewers), Connection Degree, Connections of [person], Past Colleague, Shared Experiences, TeamLink Intro, Persona, Lead Lists, People in CRM, People Interacted With, Saved Leads/Accounts.

**Account Search Filters (16):** Keywords, Industry, Company Headcount, Headcount Growth %, Department Headcount, Department Growth, Annual Revenue, HQ Location, Fortune Ranking, Followers, Technologies Used, Company Type, Job Opportunities, Leadership Changes, Buyer Intent, Saved Accounts, Account Lists, Companies in CRM.

**Key Features:** Boolean search, AI-assisted natural language search, 2,500 results per search, InMail (50/mo), Smart Links, Account IQ (AI company briefs), Lead IQ (AI prospect briefs), Relationship Explorer, Relationship Map, TeamLink, Buyer Intent signals (180+ signals), Saved Searches with alerts, Lead Recommendations, Notes & Tags, Personas, CSV upload, CRM integrations (Salesforce, HubSpot, Dynamics 365, Oracle), SSI scoring, mobile app, Chrome extension.

---

## Appendix B: COUNSELL vs. Single-LLM — Why It Matters

Research and empirical evidence supporting the multi-LLM approach:

1. **Ensemble superiority:** Classical ML proves ensembles outperform individual models. The same principle applies to LLMs.
2. **Better evaluation than generation:** LLMs are empirically better at judging quality than producing it (MIT, 2024). Stage 2 peer review exploits this.
3. **Hallucination filtering:** If one model fabricates a fact, the others will likely downrank it.
4. **Diverse reasoning:** Different training data and architectures mean different models catch different nuances — critical for personalized sales messaging.
5. **Empirical finding:** Models are "surprisingly willing to select another LLM's response as superior to their own" (Karpathy, 2025), making peer review genuine rather than self-serving.

---

_This is a living document. Version history will be maintained as the product evolves._
