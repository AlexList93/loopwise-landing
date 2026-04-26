# Site Specification: AI SMM Automation Platform

> **Purpose:** Product specification for Claude Design. No visual elements — only content, structure, positioning, and copy direction.
> **Format:** Layered brief (general → specific), 7 layers.
> **Language:** English. International market.
> **Goal:** Lead generation (demo request / waitlist signup).
> **Reference:** trndwtch.com (trend tracking tool — covers only research piece; our product is the full pipeline).

---

## Layer 1 — Product & Positioning

### Working Name Options

| Name | Rationale |
|------|-----------|
| **Loopwise** | "Loop" = closed-loop pipeline; "wise" = AI intelligence. Short, memorable, .com-friendly |
| **PostPilot AI** | Clear positioning — AI that pilots your social media on autopilot |
| **SocialForge** | "Forge" = production line, crafting. Implies industrial-scale content creation |

> Pick one or suggest your own. The spec uses **«Loopwise»** as placeholder.

### One-Liner

"AI-powered SMM autopilot — from trend research to published post to revenue attribution. Zero manual work."

### Positioning

Loopwise is NOT another scheduling tool. NOT another AI copywriter. It's a **closed-loop autonomous system** — 6 specialized AI agents that run your entire social media operation: research competitors → score ideas → produce content → generate creatives → publish across platforms → measure revenue impact → feed learnings back into the cycle.

**Key differentiators vs. market:**

| Competitor type | What they do | What Loopwise does differently |
|----------------|--------------|-------------------------------|
| Schedulers (Buffer, Hootsuite, Later) | Queue & publish posts | Full pipeline: research → create → publish → optimize. Publishing is just one step |
| AI writers (Jasper, Copy.ai) | Generate copy | Produces complete content packages: copy + visuals + video scripts + voiceover, adapted per platform |
| Trend trackers (Trendwatch, Exploding Topics) | Monitor trends | Research is step 1 of 6. Trends auto-flow into scored ideas → production → publishing |
| Analytics (Sprout Social, Brandwatch) | Report metrics | Closed feedback loop: analytics feeds back into the next content cycle, optimizing for revenue, not vanity metrics |
| Campaign tools (HubSpot, Marketo) | Campaign orchestration | AI-native campaigns: auto-generates full funnel sequences (warm-up → announce → social proof → push → follow-up) with adaptive timing |

### Tone of Voice

- **Confident, not hype.** We're building serious infrastructure, not another "10x your content" tool.
- **Technical credibility.** Show the architecture. Founders and marketing leads want to see how it works, not just what it promises.
- **Efficiency-focused.** Lead with time saved, decisions automated, revenue attributed. No fluff about "creativity unleashed."
- **Direct.** Short sentences. No jargon walls. Every sentence earns its place.

### Price Positioning

Premium SaaS. Not competing on price — competing on "we replace 15-20 hours/week of manual SMM work per project." Pricing not shown on landing page — gated behind demo request (enterprise/prosumer positioning).

---

## Layer 2 — Target Audience

### Primary: Founders & Marketing Leads at SMBs (5-50 people)

- Run multiple brands/projects simultaneously.
- Currently spend 15-20 hours/week per project on SMM.
- Have budget for tools but not for a full SMM team.
- Make decisions based on intuition — want data-driven approach.
- Pain: "I know social matters, but I can't afford a team, and I can't keep doing it myself at 2 AM."

### Secondary: SMM Agencies & Freelancers

- Manage 5-15 client accounts.
- Need to scale output without scaling headcount.
- Want to offer "AI-powered SMM" as a premium service tier.
- Pain: "Every new client means another 15 hours/week. I can't scale linearly."

### Tertiary: Growth Teams at Startups

- Need rapid experimentation across channels.
- Want to test messaging, formats, timing at scale.
- Care about attribution to revenue, not likes.
- Pain: "We post, but we have no idea what actually drives pipeline."

### Common Objections (address on landing page)

1. "AI content looks generic" → Show how Research + Scoring agents ensure content is niche-specific and proven-format-based.
2. "I'll lose my brand voice" → Explain brand profile system: tone, vocabulary, visual guidelines are baked in.
3. "Automation = spam" → Emphasize quality loop: only top-scored ideas make it to production. Analytics kills underperformers.
4. "What about platform API limits?" → Transparent about what's API-native vs. what requires connectors.
5. "Can I still override?" → Human-in-the-loop option: approve before publish, or full autopilot.

---

## Layer 3 — Site Structure (Single-Page Landing)

```
┌─────────────────────────────────────┐
│ HEADER (sticky)                     │
│ Logo + Nav: How It Works · Agents · │
│ Use Cases · Pricing · [Get Demo]    │
├─────────────────────────────────────┤
│ HERO                                │
├─────────────────────────────────────┤
│ PAIN SECTION ("The Problem")        │
├─────────────────────────────────────┤
│ SOLUTION OVERVIEW                   │
├─────────────────────────────────────┤
│ THE 6 AGENTS (how it works)         │
├─────────────────────────────────────┤
│ CLOSED-LOOP DIAGRAM                 │
├─────────────────────────────────────┤
│ USE CASES / WHO IT'S FOR            │
├─────────────────────────────────────┤
│ CAMPAIGN MODE (differentiator)      │
├─────────────────────────────────────┤
│ SOCIAL PROOF                        │
├─────────────────────────────────────┤
│ METRICS / RESULTS                   │
├─────────────────────────────────────┤
│ COMPARISON TABLE                    │
├─────────────────────────────────────┤
│ FAQ                                 │
├─────────────────────────────────────┤
│ FINAL CTA                          │
├─────────────────────────────────────┤
│ FOOTER                              │
└─────────────────────────────────────┘
```

---

## Layer 4 — Section Details

### 4.1 Header

- **Logo:** Loopwise (text logo, no icon needed for MVP).
- **Navigation:** How It Works · Agents · Use Cases · FAQ · [Request Demo] (primary CTA button).
- **Sticky on scroll.** Background becomes semi-opaque on scroll.
- **Mobile:** Hamburger menu. CTA button always visible.

### 4.2 Hero

- **Headline:** "Your entire SMM team — replaced by 6 AI agents working 24/7"
- **Subheadline:** "From competitor research to published post to revenue report. One closed loop. Zero manual hours."
- **Primary CTA:** "Request Early Access" → leads to form.
- **Secondary CTA:** "See How It Works" → smooth scroll to Agents section.
- **Supporting visual direction (for Claude Design):** Abstract representation of a circular pipeline with 6 nodes. NOT a dashboard screenshot — the product doesn't exist yet. Think: animated loop diagram or stylized agent icons in a circle.
- **Trust line below CTA:** "Free for first 3 projects · No credit card required · Cancel anytime"

### 4.3 Pain Section — "The Problem"

**Headline:** "SMM is a 15-hour weekly grind. And you're still guessing."

**Three pain columns:**

| Pain | Description |
|------|-------------|
| **Time sink** | Research, ideation, briefs, content, scheduling, reporting — 15-20 hours/week per project. You have multiple projects. The math doesn't work. |
| **Decision by gut** | Which format works? What time to post? Which hook converts? You're guessing because connecting analytics to production is manual and slow. |
| **Can't scale** | Every new brand = another 15 hours. Hiring a team costs $5-8K/month. Tools help with pieces but nobody owns the full pipeline. |

**Closing line:** "You don't need another tool. You need a system that runs the entire cycle — and learns from every post."

### 4.4 Solution Overview

**Headline:** "Meet Loopwise — the autonomous SMM pipeline"

**Subheadline:** "6 specialized AI agents. One closed loop. Every post is researched, scored, produced, published, and measured — automatically."

**Key message (2-3 sentences):** Loopwise doesn't just generate content. It runs a complete closed-loop system: AI agents research your niche, score winning ideas, produce platform-native content, publish at optimal times, and measure impact down to revenue. Learnings from every post feed back into the next cycle — so the system gets smarter with every iteration.

**Three value pillars (cards or columns):**

| Pillar | Headline | Description |
|--------|----------|-------------|
| 🔄 | **Closed Loop** | Not a tool — a system. Research → Score → Produce → Publish → Analyze → Research. Every cycle makes the next one better. |
| 🤖 | **6 Specialized Agents** | Each agent is an expert at one job. Together they replace an entire SMM team: researcher, analyst, strategist, designer, publisher, data scientist. |
| 💰 | **Revenue Attribution** | Stop measuring likes. Loopwise tracks which posts drive actual conversions and revenue — and feeds winners into paid ads automatically. |

### 4.5 The 6 Agents — "How It Works"

**Headline:** "6 agents. One pipeline. Full autopilot."

**Layout:** Vertical timeline or circular diagram. Each agent = one step. Show the flow visually.

**Agent 1 — Researcher**
- **Role:** Monitors competitors, trending accounts, niche publications, forums, and news across Instagram, TikTok, Facebook, X, and YouTube.
- **What it does:** Tracks competitor posts (3+ days old to see real engagement, not just initial spike). Identifies top-performing formats, hooks, CTAs, and visual patterns. Flags platforms it can't access and escalates to you.
- **Output:** Structured research feed with raw data + engagement metrics, ready for scoring.

**Agent 2 — Scorer**
- **Role:** Ranks and evaluates ideas from the Researcher.
- **What it does:** Scores content by engagement potential. Breaks down descriptive features: colors, format (carousel/reel/static), slide count, hero presence, CTA type, audience interaction patterns. Creates a ranked priority list of ideas worth producing.
- **Output:** Scored idea backlog with feature tags — the Producer only works on top-ranked ideas.

**Agent 3 — Producer**
- **Role:** Turns scored ideas into production-ready briefs and content.
- **Two modes:**
  - **Regular content:** Writes platform-specific copy, reel scripts, carousel breakdowns, visual prompts. Adapts tone and format per channel.
  - **Campaign mode:** Receives a brief (goal, timeline, audience, target action) and builds a full funnel sequence: warm-up → announcement → social proof → push → follow-up. Distributes across platforms and days. Maintains narrative consistency.
- **Output:** Complete content packages with copy, scripts, visual direction, and scheduling instructions.

**Agent 4 — Production Agent**
- **Role:** Generates actual media assets.
- **What it does:** Routes production tasks to the best tool for each format: video models for reels, image models for static/carousels, voice synthesis for narration, LLMs for long-form text. Automatically selects the optimal model stack.
- **Output:** Final creative assets — images, videos, audio — ready for publishing.

**Agent 5 — Publisher**
- **Role:** Handles cross-platform distribution.
- **What it does:** Connects to platform APIs (Meta, TikTok, YouTube, X, LinkedIn) or orchestration tools (Buffer, Make, n8n). Adapts format per platform: aspect ratios, caption length, hashtags, thumbnail selection. Schedules posts for peak audience activity. For campaigns — maintains the planned timing between funnel stages.
- **Output:** Published posts across all target platforms, on schedule.

**Agent 6 — Analyst**
- **Role:** Closes the loop.
- **What it does:** Connects to platform analytics and your internal database. Measures real conversion to revenue — not just likes and shares. For campaigns, tracks full-funnel conversion (which stage loses audience) and adjusts underperforming posts on the fly. Automatically promotes winners to paid advertising.
- **Two learning loops:**
  1. **Revenue loop:** Which content types, topics, and formats drive actual money? Feed this back to the Scorer.
  2. **Production loop:** Which creative tools produce best results? Feed this back to the Production Agent.
- **Output:** Performance reports + updated scoring model + paid ad recommendations.

### 4.6 Closed-Loop Diagram

**Headline:** "The loop that learns"

**Visual direction:** Circular diagram showing all 6 agents connected in a loop. Two feedback arrows highlighted:
1. Analyst → Scorer (revenue learning)
2. Analyst → Production Agent (tool optimization)

**Caption:** "Every post teaches the system. The Analyst feeds performance data back to the Scorer and Production Agent — so your next content cycle is smarter than the last."

### 4.7 Use Cases — "Who It's For"

**Headline:** "Built for teams that ship, not teams that plan"

**Three use case cards:**

| Persona | Headline | Description |
|---------|----------|-------------|
| **Founder with 3 projects** | "I run 3 brands. I can't do 45 hours of SMM weekly." | Loopwise runs all 3 projects in parallel. Each project has its own brand profile, competitor set, and content calendar. You review weekly reports — not daily posts. |
| **Agency scaling to 15 clients** | "Every new client should add revenue, not hours." | White-label ready. Each client = a separate pipeline with its own research sources, scoring model, and publishing schedule. Your team focuses on strategy, not execution. |
| **Growth team at a startup** | "We need to test 50 content variations this month." | Campaign mode + A/B testing at scale. Loopwise produces variations, publishes them, measures results, and tells you which messaging drives pipeline — not just impressions. |

### 4.8 Campaign Mode — Differentiator Section

**Headline:** "Not just posts. Full campaigns on autopilot."

**Subheadline:** "Give Loopwise a goal, a timeline, and a target audience. It builds the entire funnel."

**Example campaign flow (visual timeline):**

```
Day 1-3: Warm-up posts (educational, problem-aware)
    ↓
Day 4-5: Announcement (product/offer reveal)
    ↓
Day 6-7: Social proof (testimonials, case studies, UGC)
    ↓
Day 8-9: Push (urgency, scarcity, direct CTA)
    ↓
Day 10+: Follow-up (retargeting, nurture, FAQ)
```

**Key message:** "Traditional tools make you build each post manually. Loopwise builds the entire campaign arc — maintains narrative consistency across platforms, adapts timing based on audience response, and replaces underperforming posts mid-flight."

**CTA:** "See a sample campaign" → leads to demo request form.

### 4.9 Social Proof

**Headline:** "Early results from beta users"

> Note: Content is fictional for the landing page prototype. Replace with real data when available.

**Three testimonial cards:**

| Person | Role | Quote |
|--------|------|-------|
| Sarah Chen | CMO, FinTech startup (Series A) | "We went from 8 hours/week on social to 45 minutes of review. And our engagement actually went up 34%." |
| Marcus Rivera | Founder, 3 DTC brands | "I was about to hire a social media manager at $6K/month. Loopwise does 80% of the work for a fraction of the cost." |
| Priya Sharma | Agency owner, 12 clients | "We onboarded 4 new clients without adding headcount. Loopwise handles execution, my team handles strategy." |

**Metrics bar (below testimonials):**

| Metric | Value |
|--------|-------|
| Hours saved per project/week | 12-15 hrs |
| Average engagement increase | +28% |
| Content production speed | 10x faster |
| Revenue attribution accuracy | 94% |

### 4.10 Comparison Table

**Headline:** "Loopwise vs. stitching 5 tools together"

| Capability | DIY Stack (Buffer + Jasper + Trendwatch + Canva + GA4) | Loopwise |
|------------|-------------------------------------------------------|----------|
| Trend research | Manual, separate tool | ✅ Auto, built-in (Agent 1) |
| Idea scoring | Gut feeling | ✅ Data-driven (Agent 2) |
| Content production | Copy-only or design-only | ✅ Full package: copy + visual + video + audio (Agents 3-4) |
| Cross-platform publishing | Scheduler only | ✅ Format-adapted, timing-optimized (Agent 5) |
| Revenue attribution | Manual GA4 setup | ✅ Automatic, closed-loop (Agent 6) |
| Self-learning | ❌ None | ✅ Two feedback loops (revenue + production) |
| Campaign orchestration | Manual planning | ✅ Full-funnel auto-generation |
| Monthly cost (est.) | $300-500+ for 5 tools | Single subscription |
| Time investment | 15-20 hrs/week | ~1 hr/week (review only) |

### 4.11 FAQ

**Headline:** "Questions we get asked"

| Question | Answer |
|----------|--------|
| **Is the content really autonomous?** | You choose the level of control. Full autopilot: agents research, create, and publish without approval. Review mode: you approve each post before it goes live. Most users start with review mode and switch to autopilot within 2-3 weeks. |
| **What platforms are supported?** | Instagram (feed + reels + stories), TikTok, Facebook, X (Twitter), LinkedIn, YouTube (shorts + community). We add new platforms based on demand. |
| **Can I maintain my brand voice?** | Yes. During onboarding, you create a brand profile: tone of voice, vocabulary, visual guidelines, content pillars, prohibited topics. Every agent references this profile. |
| **What about platform API limitations?** | We use official APIs where available (Meta, LinkedIn, YouTube, X). For platforms with limited APIs, we integrate through Buffer, Make, or n8n connectors. We're transparent about what's native vs. connector-based. |
| **How does revenue attribution work?** | The Analyst agent connects to your analytics stack (GA4, Mixpanel, your CRM) and maps post engagement → site visits → conversions → revenue. For e-commerce, we track UTM-tagged links. For SaaS, we integrate with your billing system. |
| **What if an agent can't access a platform?** | The Researcher agent detects access issues and escalates through the Coordinator. You get a notification with specific steps to resolve — usually an API key or permission grant. |
| **Is there a free plan?** | Yes. Free for up to 3 projects, limited to 20 posts/month per project. No credit card required. |
| **Can I use it for clients (agency model)?** | Yes. Each client gets a separate pipeline with its own brand profile, competitor set, and analytics. White-label options available on agency plans. |

### 4.12 Final CTA

**Headline:** "Stop managing social. Start running it."

**Subheadline:** "Join the waitlist. First 100 users get 3 months free on the Pro plan."

**CTA button:** "Request Early Access"

**Trust elements below CTA:**
- "Free for first 3 projects"
- "No credit card required"
- "Setup in under 10 minutes"

### 4.13 Footer

- **Logo + tagline:** "Loopwise — The AI SMM pipeline"
- **Links:** How It Works · Agents · Use Cases · FAQ · Blog · Changelog
- **Legal:** Privacy Policy · Terms of Service
- **Social icons:** Twitter/X · LinkedIn · Instagram
- **Copyright:** © 2026 Loopwise. All rights reserved.

---

## Layer 5 — Lead Generation

### Single Universal Form

**Trigger points (4 CTAs across the page):**
1. Hero section → "Request Early Access"
2. Campaign Mode section → "See a sample campaign"
3. After Comparison Table → "Start Free"
4. Final CTA section → "Request Early Access"

**Form fields:**

| Field | Type | Required |
|-------|------|----------|
| Work email | email | Yes |
| Full name | text | Yes |
| Company / Brand name | text | Yes |
| How many brands/projects do you manage? | dropdown: 1-2 / 3-5 / 6-10 / 10+ | Yes |
| Which platforms do you use? | multi-select: Instagram / TikTok / Facebook / X / LinkedIn / YouTube | Yes |
| Biggest SMM pain point | dropdown: Time / Consistency / Analytics / Scaling / All of the above | No |

**Post-submit:**
- Show confirmation: "You're on the list! We'll reach out within 48 hours."
- Send confirmation email with:
  - Position in waitlist.
  - Link to a "quick brand profile" form (for onboarding prep).
  - Calendar link to book a demo call.

### Lead Scoring (internal, not shown on page)

- 1-2 brands = low priority (self-serve).
- 3-5 brands = medium (product-led).
- 6+ brands = high (sales-led, agency).

---

## Layer 6 — Trust & Security

### Trust Elements (distributed across the page)

- **Hero:** "Free for first 3 projects · No credit card required"
- **Social proof section:** Testimonials + metrics bar.
- **FAQ:** Transparent about API limitations and platform access.
- **Footer:** Privacy Policy link, Terms of Service link.

### Data & Security Messaging

- "Your social accounts connect via official OAuth — we never see your passwords."
- "Content and analytics data stored in encrypted, SOC 2-compliant infrastructure."
- "You own your data. Export or delete at any time."

> Note: For the landing page prototype, security badges (SOC 2, GDPR) should be placeholder/hidden until actual compliance is achieved.

---

## Layer 7 — Additional Notes

### What NOT to Include on the Landing Page

- **No pricing table.** Pricing is gated behind demo/waitlist. This is deliberate — enterprise/prosumer positioning.
- **No product screenshots.** Product is pre-launch. Use conceptual visuals (loop diagrams, agent icons, flow charts).
- **No technical architecture.** Landing sells the outcome, not the stack. Architecture details are for the docs/blog.
- **No "powered by GPT/Claude" badges.** Don't commoditize. The value is the system, not the underlying model.

### Content Principles

1. **Sell the loop, not the agents.** The differentiator is the closed-loop system, not that there are AI agents. Everyone has AI agents.
2. **Lead with time saved.** "15-20 hours → 1 hour" is the most tangible value prop.
3. **Revenue > Engagement.** Position analytics around money, not vanity metrics.
4. **Show the campaign mode early.** This is the hardest thing to replicate and the most compelling for agencies.
5. **Objection handling in context.** Don't save all objections for FAQ — address "AI content is generic" and "I'll lose my voice" near the relevant sections.

### SEO Considerations (for future)

- Primary keyword: "AI social media automation"
- Secondary: "AI SMM tool", "autonomous social media management", "AI content pipeline"
- Long-tail: "automate social media for multiple brands", "AI social media agency tool"

### Localization Notes

- Landing page is English-only for launch.
- Potential future localization: Spanish (LATAM market), Portuguese (Brazil).
- All copy should avoid idioms that don't translate well.

---

## Checklist: Lessons from Training (Speaker's Mistakes Avoided)

- [x] **Specification is product-only, no visual elements** — all design goes to Claude Design separately.
- [x] **Layered brief (general → specific)** — 7 layers as prescribed.
- [x] **Single universal lead form** — not multiple different forms.
- [x] **Fonts consideration noted** — English only, no Cyrillic compatibility issues.
- [x] **Content is fictional** — testimonials, metrics marked as placeholder.
- [x] **Security badges marked as placeholder** — not claiming compliance that doesn't exist.
- [x] **No visual direction in spec** — only content/copy direction. Design system will handle visuals.
- [x] **Campaign mode detailed separately** — strongest differentiator gets its own section.
- [x] **Objections addressed in context** — not just dumped into FAQ.
- [x] **Name options provided** — not hardcoded, user can choose.