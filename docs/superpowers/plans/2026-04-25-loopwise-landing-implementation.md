# Loopwise Landing — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the Loopwise marketing landing page (single-page, 7 sections) per spec [`docs/superpowers/specs/2026-04-25-loopwise-landing-design.md`](../specs/2026-04-25-loopwise-landing-design.md), ready to deploy to Vercel.

**Architecture:** Astro 5 static site with Tailwind CSS 4 (Vite plugin), TypeScript-strict, no backend. One `.astro` component per section. Vanilla JS for two interactive bits (tab stepper, form success state). CSS-only animations for orbital diagram. Section reveal via IntersectionObserver.

**Tech Stack:** Astro 5, Tailwind CSS 4, TypeScript, `@fontsource-variable/inter`, `@fontsource-variable/jetbrains-mono`. Deploy: Vercel.

**Verification approach:** This is a static marketing site — there are no unit tests. Each task ends with two checks: (a) `npm run build` succeeds (type-check + bundle), (b) browser visual review at desktop AND mobile widths via DevTools responsive mode.

---

## File map (locked in advance)

| File | Created in | Responsibility |
|---|---|---|
| `package.json` | Task 1 | deps + scripts |
| `astro.config.mjs` | Task 1 | Astro + Tailwind Vite plugin wiring |
| `tsconfig.json` | Task 1 | strict TypeScript |
| `public/favicon.svg` | Task 1 | tab icon (violet dot) |
| `src/styles/global.css` | Task 2 | Tailwind import, `@theme` tokens, reveal classes, prefers-reduced-motion |
| `src/layouts/Layout.astro` | Task 2 | `<html>`, `<head>`, fonts, meta, reveal observer script |
| `src/pages/index.astro` | Task 2 | composes sections |
| `src/components/Header.astro` | Task 3 | sticky nav, scroll sentinel + IO |
| `src/components/OrbitalDiagram.astro` | Task 4 | SVG + CSS-only animations |
| `src/components/Hero.astro` | Task 4 | headline, CTAs, orbital |
| `src/components/Solution.astro` | Task 5 | 3 value pillars |
| `src/components/Agents.astro` | Task 6 | tab stepper (desktop) + accordion (mobile) + script |
| `src/components/Comparison.astro` | Task 7 | comparison table |
| `src/components/FinalCTA.astro` | Task 8 | form + success state + script |
| `src/components/Footer.astro` | Task 9 | logo, nav, socials, copyright |

---

## Task 1: Bootstrap project — package.json, configs, install deps

**Files:**
- Create: `package.json`
- Create: `astro.config.mjs`
- Create: `tsconfig.json`
- Create: `public/favicon.svg`

- [ ] **Step 1: Create `package.json`**

```json
{
  "name": "loopwise-landing",
  "type": "module",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "astro dev",
    "build": "astro build",
    "preview": "astro preview"
  },
  "dependencies": {
    "@fontsource-variable/inter": "^5.1.0",
    "@fontsource-variable/jetbrains-mono": "^5.1.0",
    "@tailwindcss/vite": "^4.0.0",
    "astro": "^5.0.0",
    "tailwindcss": "^4.0.0"
  }
}
```

- [ ] **Step 2: Create `astro.config.mjs`**

```js
import { defineConfig } from 'astro/config';
import tailwindcss from '@tailwindcss/vite';

export default defineConfig({
  vite: {
    plugins: [tailwindcss()],
  },
});
```

- [ ] **Step 3: Create `tsconfig.json`**

```json
{
  "extends": "astro/tsconfigs/strict",
  "include": [".astro/types.d.ts", "**/*"],
  "exclude": ["dist"]
}
```

- [ ] **Step 4: Create `public/favicon.svg`**

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32"><circle cx="16" cy="16" r="6" fill="#8B5CF6"/><circle cx="16" cy="16" r="12" fill="none" stroke="#8B5CF6" stroke-opacity="0.4" stroke-width="1"/></svg>
```

- [ ] **Step 5: Install dependencies**

Run:
```bash
npm install
```
Expected: `node_modules/` created, no errors. (Some peer-dep warnings on Astro versions are normal — only `npm ERR!` is a real failure.)

- [ ] **Step 6: Verify Astro CLI works**

Run:
```bash
npx astro --version
```
Expected: prints a version starting with `5.`.

- [ ] **Step 7: Commit**

```bash
git add package.json package-lock.json astro.config.mjs tsconfig.json public/
git commit -m "chore: bootstrap astro 5 + tailwind 4 project"
```

---

## Task 2: Global styles, Layout, empty index page

**Files:**
- Create: `src/styles/global.css`
- Create: `src/layouts/Layout.astro`
- Create: `src/pages/index.astro`

- [ ] **Step 1: Create `src/styles/global.css`**

```css
@import "tailwindcss";

@theme {
  --color-bg: #050510;
  --color-surface: #0A0514;
  --color-surface-2: #1A0F2E;
  --color-border: #1F1B2E;
  --color-accent: #8B5CF6;
  --color-accent-bright: #A78BFA;
  --color-accent-soft: #C4B5FD;
  --color-text: #FAFAFA;
  --color-text-muted: #A0A0B8;
  --color-text-dim: #71717A;

  --font-sans: 'Inter Variable', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono Variable', ui-monospace, monospace;
}

html {
  scroll-behavior: smooth;
  font-family: var(--font-sans);
}

/* Section reveal animation — applied via .reveal class + .visible toggle */
.reveal {
  opacity: 0;
  transform: translateY(12px);
  transition: opacity 400ms ease-out, transform 400ms ease-out;
}
.reveal.visible {
  opacity: 1;
  transform: translateY(0);
}

@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
  .reveal { opacity: 1; transform: none; }
}
```

- [ ] **Step 2: Create `src/layouts/Layout.astro`**

```astro
---
import '@fontsource-variable/inter';
import '@fontsource-variable/jetbrains-mono';
import '../styles/global.css';

interface Props {
  title?: string;
  description?: string;
}

const {
  title = 'Loopwise — Your entire SMM team, replaced by 6 AI agents',
  description = 'AI-powered SMM autopilot — from trend research to published post to revenue attribution. Zero manual work.',
} = Astro.props;
---

<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="description" content={description} />
    <meta property="og:title" content={title} />
    <meta property="og:description" content={description} />
    <meta property="og:type" content="website" />
    <meta name="generator" content={Astro.generator} />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <title>{title}</title>
  </head>
  <body class="bg-bg text-text antialiased">
    <slot />

    <script>
      // Section reveal observer — triggers once per element
      const observer = new IntersectionObserver(
        (entries) => {
          entries.forEach((entry) => {
            if (entry.isIntersecting) {
              entry.target.classList.add('visible');
              observer.unobserve(entry.target);
            }
          });
        },
        { threshold: 0.1, rootMargin: '0px 0px -50px 0px' }
      );

      document.querySelectorAll('.reveal').forEach((el) => observer.observe(el));
    </script>
  </body>
</html>
```

- [ ] **Step 3: Create `src/pages/index.astro` (skeleton — sections added in later tasks)**

```astro
---
import Layout from '../layouts/Layout.astro';
---

<Layout>
  <main>
    <p class="p-8 text-text-muted">Loopwise landing — under construction.</p>
  </main>
</Layout>
```

- [ ] **Step 4: Run dev server**

Run (in a second terminal so it stays up while you verify):
```bash
npm run dev
```
Open `http://localhost:4321`.
Expected: dark page (`#050510`) with the placeholder text in muted gray. Browser tab shows the violet favicon and the Loopwise title.
Stop the dev server (Ctrl-C) before continuing.

- [ ] **Step 5: Run build to verify type-check + bundle**

Run:
```bash
npm run build
```
Expected: build completes, `dist/` is created. No TypeScript errors.

- [ ] **Step 6: Commit**

```bash
git add src/
git commit -m "feat: add layout, global styles, page skeleton"
```

---

## Task 3: Header (sticky nav, scroll-on-scroll background)

**Files:**
- Create: `src/components/Header.astro`
- Modify: `src/pages/index.astro`

- [ ] **Step 1: Create `src/components/Header.astro`**

```astro
---
const navLinks = [
  { href: '#how-it-works', label: 'How It Works' },
  { href: '#agents', label: 'Agents' },
  { href: '#comparison', label: 'Comparison' },
];
---

<div id="scroll-sentinel" aria-hidden="true" class="absolute top-0 left-0 h-px w-full"></div>

<header
  id="site-header"
  data-scrolled="false"
  class="fixed top-0 inset-x-0 z-50 transition-colors duration-200"
>
  <div class="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between">
    <a href="#" class="flex items-center gap-2 text-text font-bold text-lg">
      <span class="size-2 rounded-full bg-accent shadow-[0_0_8px_var(--color-accent)]"></span>
      Loopwise
    </a>

    <nav class="hidden md:flex items-center gap-8">
      {navLinks.map(({ href, label }) => (
        <a href={href} class="text-text-muted hover:text-text transition-colors text-sm">
          {label}
        </a>
      ))}
    </nav>

    <a
      href="#early-access"
      class="bg-accent hover:bg-accent-bright text-bg font-semibold text-sm px-4 py-2 rounded-md transition-colors"
    >
      Request Early Access
    </a>
  </div>
</header>

<style>
  #site-header[data-scrolled="true"] {
    background: color-mix(in srgb, var(--color-bg) 80%, transparent);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--color-border);
  }
</style>

<script>
  const sentinel = document.getElementById('scroll-sentinel');
  const header = document.getElementById('site-header');

  if (sentinel && header) {
    const observer = new IntersectionObserver(
      ([entry]) => {
        header.dataset.scrolled = entry.isIntersecting ? 'false' : 'true';
      },
      { threshold: 0 }
    );
    observer.observe(sentinel);
  }
</script>
```

- [ ] **Step 2: Wire Header into `src/pages/index.astro`**

Replace the file with:

```astro
---
import Layout from '../layouts/Layout.astro';
import Header from '../components/Header.astro';
---

<Layout>
  <Header />
  <main>
    <div style="height: 200vh;" class="p-8 text-text-muted">
      Tall placeholder so you can scroll and verify the header transition.
    </div>
  </main>
</Layout>
```

- [ ] **Step 3: Verify in dev server**

Run `npm run dev`, open `http://localhost:4321`.
Expected:
- Header is fixed at top, transparent over the dark page.
- Logo «Loopwise» on left with violet glowing dot.
- Center nav (How It Works · Agents · Comparison) visible at ≥768px wide; hidden at narrower widths.
- «Request Early Access» button on right (violet fill).
- Scroll down → header gets a translucent dark background with blur and a thin bottom border.
- Resize to ~375px (DevTools mobile): center nav hidden, only logo + CTA visible.
- Stop dev server.

- [ ] **Step 4: Run build**

```bash
npm run build
```
Expected: success.

- [ ] **Step 5: Commit**

```bash
git add src/components/Header.astro src/pages/index.astro
git commit -m "feat: sticky header with scroll-aware background"
```

---

## Task 4: Hero + OrbitalDiagram

**Files:**
- Create: `src/components/OrbitalDiagram.astro`
- Create: `src/components/Hero.astro`
- Modify: `src/pages/index.astro`

- [ ] **Step 1: Create `src/components/OrbitalDiagram.astro`**

```astro
<div class="relative w-[320px] h-[320px] md:w-[400px] md:h-[400px]">
  <svg viewBox="0 0 400 400" class="w-full h-full" aria-hidden="true">
    <defs>
      <radialGradient id="core-glow">
        <stop offset="0%" stop-color="#A78BFA" stop-opacity="1" />
        <stop offset="40%" stop-color="#8B5CF6" stop-opacity="0.4" />
        <stop offset="100%" stop-color="#8B5CF6" stop-opacity="0" />
      </radialGradient>
    </defs>

    <g class="ring ring-outer">
      <circle cx="200" cy="200" r="170" fill="none" stroke="#8B5CF6" stroke-width="0.5" stroke-opacity="0.2" />
      <circle cx="200" cy="20" r="6" fill="#A78BFA" />
      <path d="M 130 28 Q 165 18 195 22" fill="none" stroke="#A78BFA" stroke-width="1" stroke-opacity="0.5" />
    </g>

    <g class="ring ring-middle">
      <circle cx="200" cy="200" r="120" fill="none" stroke="#8B5CF6" stroke-width="0.5" stroke-opacity="0.35" />
      <circle cx="320" cy="135" r="4" fill="#A78BFA" fill-opacity="0.7" />
      <circle cx="320" cy="265" r="4" fill="#A78BFA" fill-opacity="0.6" />
    </g>

    <g class="ring ring-inner">
      <circle cx="200" cy="200" r="75" fill="none" stroke="#8B5CF6" stroke-width="0.5" stroke-opacity="0.5" />
      <circle cx="80" cy="265" r="4" fill="#A78BFA" fill-opacity="0.6" />
      <circle cx="80" cy="135" r="4" fill="#A78BFA" fill-opacity="0.7" />
      <circle cx="200" cy="365" r="4" fill="#A78BFA" fill-opacity="0.5" />
    </g>

    <circle cx="200" cy="200" r="90" fill="url(#core-glow)" class="core" />
    <circle cx="200" cy="200" r="14" fill="#FAFAFA" />
    <circle cx="200" cy="200" r="22" fill="none" stroke="#FAFAFA" stroke-width="1" stroke-opacity="0.4" />
  </svg>

  <div class="absolute top-3 left-3 font-mono text-xs text-text-dim tracking-[0.15em]">// 6 AGENTS</div>
  <div class="absolute bottom-3 right-3 font-mono text-xs text-text-dim tracking-[0.15em]">// CORE LOOP</div>
</div>

<style>
  @media (prefers-reduced-motion: no-preference) {
    .ring { transform-origin: 200px 200px; transform-box: fill-box; }
    .ring-outer { animation: spin 60s linear infinite; }
    .ring-middle { animation: spin 90s linear infinite reverse; }
    .ring-inner { animation: spin 75s linear infinite; }
    .core { animation: pulse 4s ease-in-out infinite; }
  }

  @keyframes spin { to { transform: rotate(360deg); } }
  @keyframes pulse { 0%, 100% { opacity: 0.6; } 50% { opacity: 1; } }
</style>
```

- [ ] **Step 2: Create `src/components/Hero.astro`**

```astro
---
import OrbitalDiagram from './OrbitalDiagram.astro';
---

<section class="relative pt-32 pb-20 md:pt-40 md:pb-32 min-h-[85vh] flex items-center">
  <div class="max-w-6xl mx-auto px-6 grid grid-cols-1 md:grid-cols-2 gap-12 items-center w-full">
    <div class="reveal">
      <span class="inline-block font-mono text-xs uppercase tracking-[0.2em] text-accent-soft border border-accent/30 px-3 py-1 rounded-full bg-accent/5 mb-6">
        // Closed-Loop AI
      </span>

      <h1 class="text-5xl md:text-7xl font-extrabold tracking-tight leading-[1.05]">
        Your entire SMM team —
        <span class="bg-gradient-to-r from-accent to-accent-bright bg-clip-text text-transparent">replaced by 6 AI agents</span>
        working 24/7
      </h1>

      <p class="text-lg md:text-xl text-text-muted mt-6 leading-relaxed max-w-xl">
        From competitor research to published post to revenue report. One closed loop. Zero manual hours.
      </p>

      <div class="flex flex-wrap items-center gap-4 mt-8">
        <a
          href="#early-access"
          class="bg-accent hover:bg-accent-bright text-bg font-semibold px-6 py-3 rounded-md transition-colors"
        >
          Request Early Access →
        </a>
        <a
          href="#agents"
          class="border border-border hover:border-accent text-text px-6 py-3 rounded-md transition-colors"
        >
          See How It Works ↓
        </a>
      </div>

      <p class="text-sm text-text-dim mt-6">
        Free for first 3 projects · No credit card required
      </p>
    </div>

    <div class="flex justify-center md:justify-end">
      <OrbitalDiagram />
    </div>
  </div>
</section>
```

- [ ] **Step 3: Wire Hero into `src/pages/index.astro`**

Replace contents with:

```astro
---
import Layout from '../layouts/Layout.astro';
import Header from '../components/Header.astro';
import Hero from '../components/Hero.astro';
---

<Layout>
  <Header />
  <main>
    <Hero />
  </main>
</Layout>
```

- [ ] **Step 4: Verify in dev server**

`npm run dev`, open `http://localhost:4321`.
Expected:
- Hero takes ~85% of viewport height.
- Left side: violet pill `// CLOSED-LOOP AI`, big bold headline (with «replaced by 6 AI agents» as a violet→light gradient), grey lede, two buttons (violet primary + outline secondary), small grey trust line.
- Right side: orbital — rings rotating slowly (different speeds, middle ring reverse), bright core pulsing, mono labels in corners.
- Mobile (375px DevTools): orbital moves below text, headline scales down to `text-5xl`, buttons wrap.
- Stop dev server.

- [ ] **Step 5: Run build**

```bash
npm run build
```
Expected: success.

- [ ] **Step 6: Commit**

```bash
git add src/components/Hero.astro src/components/OrbitalDiagram.astro src/pages/index.astro
git commit -m "feat: hero with animated orbital diagram"
```

---

## Task 5: Solution Overview (3 value pillars)

**Files:**
- Create: `src/components/Solution.astro`
- Modify: `src/pages/index.astro`

- [ ] **Step 1: Create `src/components/Solution.astro`**

```astro
---
const pillars = [
  {
    glyph: '⟳',
    title: 'Closed Loop',
    body: 'Not a tool — a system. Research → Score → Produce → Publish → Analyze → Research. Every cycle makes the next one better.',
  },
  {
    glyph: '◆',
    title: '6 Specialized Agents',
    body: 'Each agent is an expert at one job. Together they replace an entire SMM team: researcher, analyst, strategist, designer, publisher, data scientist.',
  },
  {
    glyph: '$',
    title: 'Revenue Attribution',
    body: 'Stop measuring likes. Loopwise tracks which posts drive actual conversions and revenue — and feeds winners into paid ads automatically.',
  },
];
---

<section id="how-it-works" class="py-20 md:py-32">
  <div class="max-w-6xl mx-auto px-6">
    <div class="max-w-3xl mb-16 reveal">
      <h2 class="text-3xl md:text-5xl font-bold tracking-tight">
        Meet Loopwise — the autonomous SMM pipeline
      </h2>
      <p class="text-lg md:text-xl text-text-muted mt-4 leading-relaxed">
        6 specialized AI agents. One closed loop. Every post is researched, scored, produced, published, and measured — automatically.
      </p>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-6 md:gap-8">
      {pillars.map(({ glyph, title, body }) => (
        <div class="reveal bg-surface border border-border rounded-lg p-6 hover:border-accent/40 hover:shadow-[0_0_24px_rgb(139_92_246/0.15)] transition-all">
          <div class="text-3xl font-mono text-accent-bright mb-4">{glyph}</div>
          <h3 class="text-xl font-bold text-text">{title}</h3>
          <p class="text-text-muted mt-3 leading-relaxed">{body}</p>
        </div>
      ))}
    </div>
  </div>
</section>
```

- [ ] **Step 2: Wire Solution into `src/pages/index.astro`**

Add the import and the `<Solution />` element after `<Hero />`:

```astro
---
import Layout from '../layouts/Layout.astro';
import Header from '../components/Header.astro';
import Hero from '../components/Hero.astro';
import Solution from '../components/Solution.astro';
---

<Layout>
  <Header />
  <main>
    <Hero />
    <Solution />
  </main>
</Layout>
```

- [ ] **Step 3: Verify in dev server**

`npm run dev`, scroll to Solution.
Expected:
- Section heading + lede on the left/top (`max-w-3xl`).
- Below: 3 cards in a row at `≥md`, stacked at narrower widths.
- Each card has violet glyph (⟳ ◆ $), bold title, muted body text.
- Hover on a card: border becomes brighter violet, soft glow appears.
- Cards fade in + slide up slightly when scrolled into view.
- Stop dev server.

- [ ] **Step 4: Run build**

```bash
npm run build
```
Expected: success.

- [ ] **Step 5: Commit**

```bash
git add src/components/Solution.astro src/pages/index.astro
git commit -m "feat: solution overview with 3 value pillars"
```

---

## Task 6: Agents — Tab Stepper (desktop) + Accordion (mobile)

**Files:**
- Create: `src/components/Agents.astro`
- Modify: `src/pages/index.astro`

- [ ] **Step 1: Create `src/components/Agents.astro`**

```astro
---
const agents = [
  {
    num: '01',
    name: 'Researcher',
    tagline: 'Monitors competitors, trends, and niche conversations',
    body: 'Tracks competitor posts (3+ days old to see real engagement). Identifies top-performing formats, hooks, CTAs, and visual patterns across Instagram, TikTok, Facebook, X, and YouTube. Flags platforms it cannot access and escalates.',
    outputs: ['RAW DATA', 'METRICS', 'TRENDS'],
  },
  {
    num: '02',
    name: 'Scorer',
    tagline: 'Ranks ideas by predicted engagement',
    body: 'Scores content by engagement potential. Breaks down descriptive features: colors, format (carousel/reel/static), slide count, hero presence, CTA type, audience interaction patterns. Creates a ranked priority list — the Producer only works on top-ranked ideas.',
    outputs: ['RANKED IDEAS', 'FEATURE TAGS'],
  },
  {
    num: '03',
    name: 'Producer',
    tagline: 'Turns scored ideas into platform-ready content',
    body: 'Writes platform-specific copy, reel scripts, carousel breakdowns, visual prompts. Two modes: regular content (per platform) and full campaign sequences (warm-up → announce → social proof → push → follow-up).',
    outputs: ['COPY', 'SCRIPTS', 'CAMPAIGNS'],
  },
  {
    num: '04',
    name: 'Production Agent',
    tagline: 'Generates the actual media assets',
    body: 'Routes production tasks to the best tool for each format: video models for reels, image models for static and carousels, voice synthesis for narration, LLMs for long-form text. Auto-selects optimal model stack per asset.',
    outputs: ['IMAGES', 'VIDEOS', 'AUDIO'],
  },
  {
    num: '05',
    name: 'Publisher',
    tagline: 'Handles cross-platform distribution',
    body: 'Connects to Meta, TikTok, YouTube, X, LinkedIn APIs (or via Buffer / Make / n8n connectors). Adapts format per platform: aspect ratios, caption length, hashtags, thumbnails. Schedules posts at peak audience activity.',
    outputs: ['CROSS-POSTING', 'SCHEDULING'],
  },
  {
    num: '06',
    name: 'Analyst',
    tagline: 'Closes the loop — measures and learns',
    body: 'Connects to platform analytics and your internal database. Measures real conversion to revenue, not just likes. Two learning loops: revenue feedback to the Scorer, production feedback to the Production Agent. Promotes winners to paid ads.',
    outputs: ['REVENUE TRACKING', 'FEEDBACK LOOP', 'PAID ADS'],
  },
];
---

<section id="agents" class="py-20 md:py-32">
  <div class="max-w-6xl mx-auto px-6">
    <div class="max-w-3xl mb-12 md:mb-16 reveal">
      <span class="font-mono text-xs uppercase tracking-[0.2em] text-accent-bright">// HOW IT WORKS</span>
      <h2 class="text-3xl md:text-5xl font-bold tracking-tight mt-4">
        6 agents. One pipeline. Full autopilot.
      </h2>
    </div>

    <!-- Desktop: Tab Stepper -->
    <div class="hidden md:block reveal" data-tab-stepper data-active="1">
      <div role="tablist" class="grid grid-cols-6 gap-2 mb-8">
        {agents.map((agent, i) => (
          <button
            type="button"
            data-tab={i + 1}
            data-active={i === 0 ? 'true' : 'false'}
            role="tab"
            aria-selected={i === 0 ? 'true' : 'false'}
            class="py-3 border-b-2 border-border text-left font-mono text-sm tracking-wider text-text-dim hover:text-text transition-colors data-[active=true]:border-accent-bright data-[active=true]:text-accent-bright"
          >
            {agent.num}
          </button>
        ))}
      </div>

      <div class="bg-gradient-to-b from-surface-2 to-surface border border-border rounded-lg p-8 min-h-[280px]">
        {agents.map((agent, i) => (
          <div data-panel={i + 1} class="transition-opacity duration-200" hidden={i !== 0}>
            <div class="flex items-baseline gap-3 mb-2 flex-wrap">
              <span class="font-mono text-sm text-accent-bright">AGENT {agent.num}</span>
              <h3 class="text-2xl font-bold">{agent.name}</h3>
            </div>
            <p class="text-accent-soft italic">{agent.tagline}</p>
            <p class="text-text-muted mt-4 leading-relaxed max-w-3xl">{agent.body}</p>
            <div class="flex flex-wrap gap-2 mt-6">
              {agent.outputs.map((output) => (
                <span class="font-mono text-xs px-2 py-1 bg-accent/15 text-accent-soft rounded">+ {output}</span>
              ))}
            </div>
          </div>
        ))}
      </div>
    </div>

    <!-- Mobile: Accordion -->
    <div class="md:hidden flex flex-col gap-3 reveal">
      {agents.map((agent, i) => (
        <details open={i === 0} class="bg-surface border border-border rounded-lg group">
          <summary class="cursor-pointer list-none p-4 flex items-baseline gap-3">
            <span class="font-mono text-sm text-accent-bright">{agent.num}</span>
            <span class="font-bold text-lg">{agent.name}</span>
            <span class="ml-auto text-text-dim group-open:rotate-180 transition-transform">▾</span>
          </summary>
          <div class="px-4 pb-4">
            <p class="text-accent-soft italic text-sm">{agent.tagline}</p>
            <p class="text-text-muted mt-3 text-sm leading-relaxed">{agent.body}</p>
            <div class="flex flex-wrap gap-2 mt-4">
              {agent.outputs.map((output) => (
                <span class="font-mono text-xs px-2 py-1 bg-accent/15 text-accent-soft rounded">+ {output}</span>
              ))}
            </div>
          </div>
        </details>
      ))}
    </div>
  </div>
</section>

<style>
  /* Hide native disclosure marker on the accordion */
  summary::-webkit-details-marker { display: none; }
  summary::marker { content: ''; }
</style>

<script>
  const stepper = document.querySelector<HTMLElement>('[data-tab-stepper]');
  if (stepper) {
    const tabs = stepper.querySelectorAll<HTMLButtonElement>('[data-tab]');
    const panels = stepper.querySelectorAll<HTMLElement>('[data-panel]');

    tabs.forEach((tab) => {
      tab.addEventListener('click', () => {
        const target = tab.dataset.tab!;
        stepper.dataset.active = target;

        tabs.forEach((t) => {
          const isActive = t.dataset.tab === target;
          t.dataset.active = isActive ? 'true' : 'false';
          t.setAttribute('aria-selected', isActive ? 'true' : 'false');
        });

        panels.forEach((p) => {
          p.hidden = p.dataset.panel !== target;
        });
      });
    });
  }
</script>
```

- [ ] **Step 2: Wire Agents into `src/pages/index.astro`**

```astro
---
import Layout from '../layouts/Layout.astro';
import Header from '../components/Header.astro';
import Hero from '../components/Hero.astro';
import Solution from '../components/Solution.astro';
import Agents from '../components/Agents.astro';
---

<Layout>
  <Header />
  <main>
    <Hero />
    <Solution />
    <Agents />
  </main>
</Layout>
```

- [ ] **Step 3: Verify in dev server**

`npm run dev`, scroll to Agents section.
Expected (desktop ≥768px):
- Mono label `// HOW IT WORKS`, bold heading.
- Tab strip 01–06 in a row, agent 01 highlighted (violet underline + violet text).
- Below: large card showing Researcher's content (label + name + tagline + description + 3 mono pills).
- Click 02–06: tab highlight moves, panel content swaps. Click 03: shows Producer's content with COPY/SCRIPTS/CAMPAIGNS pills.
Expected (mobile ≤767px):
- Accordion: 6 collapsible rows. First (01 Researcher) is expanded; others collapsed.
- Click `02`: it expands, chevron rotates 180°, shows tagline + description + pills.
- Multiple panels can be open simultaneously (default `<details>` behavior — that's fine).
- Stop dev server.

- [ ] **Step 4: Run build**

```bash
npm run build
```
Expected: success.

- [ ] **Step 5: Commit**

```bash
git add src/components/Agents.astro src/pages/index.astro
git commit -m "feat: agents section with tab stepper (desktop) and accordion (mobile)"
```

---

## Task 7: Comparison table

**Files:**
- Create: `src/components/Comparison.astro`
- Modify: `src/pages/index.astro`

- [ ] **Step 1: Create `src/components/Comparison.astro`**

```astro
---
const rows: Array<{ capability: string; diy: string; loopwise: string }> = [
  { capability: 'Trend research', diy: 'Manual, separate tool', loopwise: 'Auto, built-in (Agent 1)' },
  { capability: 'Idea scoring', diy: 'Gut feeling', loopwise: 'Data-driven (Agent 2)' },
  { capability: 'Content production', diy: 'Copy or design only', loopwise: 'Full package: copy + visuals + video + audio' },
  { capability: 'Cross-platform publishing', diy: 'Scheduler only', loopwise: 'Format-adapted, timing-optimized' },
  { capability: 'Revenue attribution', diy: 'Manual GA4 setup', loopwise: 'Automatic, closed-loop' },
  { capability: 'Self-learning', diy: 'None', loopwise: 'Two feedback loops (revenue + production)' },
  { capability: 'Campaign orchestration', diy: 'Manual planning', loopwise: 'Full-funnel auto-generation' },
  { capability: 'Time investment', diy: '15-20 hrs/week', loopwise: '~1 hr/week (review only)' },
];
---

<section id="comparison" class="py-20 md:py-32">
  <div class="max-w-6xl mx-auto px-6">
    <div class="max-w-3xl mb-12 reveal">
      <h2 class="text-3xl md:text-5xl font-bold tracking-tight">
        Loopwise vs. stitching 5 tools together
      </h2>
    </div>

    <div class="reveal overflow-x-auto -mx-6 px-6">
      <table class="w-full min-w-[640px] border-collapse">
        <thead>
          <tr>
            <th class="text-left p-4 text-text-dim font-mono text-xs uppercase tracking-wider border-b border-border">
              Capability
            </th>
            <th class="text-left p-4 text-text-dim font-medium border-b border-border">
              DIY Stack
              <span class="block text-xs text-text-dim font-normal mt-1">Buffer + Jasper + Trendwatch + Canva + GA4</span>
            </th>
            <th class="text-left p-4 text-accent-bright font-medium border-b border-l-2 border-accent">
              Loopwise
            </th>
          </tr>
        </thead>
        <tbody>
          {rows.map(({ capability, diy, loopwise }) => (
            <tr class="even:bg-surface/50">
              <td class="p-4 font-medium text-text">{capability}</td>
              <td class="p-4 text-text-muted">
                <span class="text-text-dim mr-2">✕</span>{diy}
              </td>
              <td class="p-4 text-text border-l-2 border-accent">
                <span class="text-accent mr-2">✓</span>{loopwise}
              </td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  </div>
</section>
```

- [ ] **Step 2: Wire Comparison into `src/pages/index.astro`**

Add import and element:

```astro
---
import Layout from '../layouts/Layout.astro';
import Header from '../components/Header.astro';
import Hero from '../components/Hero.astro';
import Solution from '../components/Solution.astro';
import Agents from '../components/Agents.astro';
import Comparison from '../components/Comparison.astro';
---

<Layout>
  <Header />
  <main>
    <Hero />
    <Solution />
    <Agents />
    <Comparison />
  </main>
</Layout>
```

- [ ] **Step 3: Verify in dev server**

Scroll to Comparison.
Expected (desktop):
- Heading.
- 3-column table: Capability | DIY Stack | Loopwise.
- Loopwise column: violet left border, violet checkmarks.
- DIY column: dim X marks.
- Even rows have a slightly lighter background.
Expected (mobile):
- Table scrolls horizontally inside the section (no card-conversion).
- Stop dev server.

- [ ] **Step 4: Run build**

```bash
npm run build
```
Expected: success.

- [ ] **Step 5: Commit**

```bash
git add src/components/Comparison.astro src/pages/index.astro
git commit -m "feat: comparison table — diy stack vs loopwise"
```

---

## Task 8: Final CTA — form + success state

**Files:**
- Create: `src/components/FinalCTA.astro`
- Modify: `src/pages/index.astro`

- [ ] **Step 1: Create `src/components/FinalCTA.astro`**

```astro
---
const platforms = ['Instagram', 'TikTok', 'Facebook', 'X', 'LinkedIn', 'YouTube'];
---

<section id="early-access" class="py-20 md:py-32">
  <div class="max-w-2xl mx-auto px-6">
    <div class="text-center mb-10 reveal">
      <h2 class="text-3xl md:text-5xl font-bold tracking-tight">
        Stop managing social. Start running it.
      </h2>
      <p class="text-lg md:text-xl text-text-muted mt-4 leading-relaxed">
        Join the waitlist. First 100 users get 3 months free on the Pro plan.
      </p>
    </div>

    <form id="early-access-form" class="reveal flex flex-col gap-4 bg-surface border border-border rounded-lg p-6 md:p-8" novalidate>
      <div>
        <label for="email" class="block text-sm text-text-muted mb-1">Work email *</label>
        <input
          id="email"
          name="email"
          type="email"
          required
          autocomplete="email"
          class="w-full bg-bg border border-border rounded-md px-3 py-2 focus:outline-none focus:border-accent transition-colors"
        />
      </div>

      <div>
        <label for="name" class="block text-sm text-text-muted mb-1">Full name *</label>
        <input
          id="name"
          name="name"
          type="text"
          required
          minlength="2"
          autocomplete="name"
          class="w-full bg-bg border border-border rounded-md px-3 py-2 focus:outline-none focus:border-accent transition-colors"
        />
      </div>

      <div>
        <label for="company" class="block text-sm text-text-muted mb-1">Company / Brand name *</label>
        <input
          id="company"
          name="company"
          type="text"
          required
          autocomplete="organization"
          class="w-full bg-bg border border-border rounded-md px-3 py-2 focus:outline-none focus:border-accent transition-colors"
        />
      </div>

      <div>
        <label for="brands" class="block text-sm text-text-muted mb-1">How many brands/projects do you manage? *</label>
        <select
          id="brands"
          name="brands"
          required
          class="w-full bg-bg border border-border rounded-md px-3 py-2 focus:outline-none focus:border-accent transition-colors"
        >
          <option value="">Choose…</option>
          <option value="1-2">1-2</option>
          <option value="3-5">3-5</option>
          <option value="6-10">6-10</option>
          <option value="10+">10+</option>
        </select>
      </div>

      <fieldset>
        <legend class="block text-sm text-text-muted mb-2">Which platforms do you use? *</legend>
        <div class="flex flex-wrap gap-3">
          {platforms.map((p) => (
            <label class="flex items-center gap-2 text-sm cursor-pointer">
              <input type="checkbox" name="platforms" value={p} class="accent-accent" />
              {p}
            </label>
          ))}
        </div>
      </fieldset>

      <button
        type="submit"
        class="bg-accent hover:bg-accent-bright text-bg font-semibold px-6 py-3 rounded-md transition-colors mt-2"
      >
        Request Early Access →
      </button>

      <p class="text-xs text-text-dim text-center mt-2">
        Free for first 3 projects · No credit card required · Setup in under 10 minutes
      </p>
    </form>

    <div
      id="success"
      class="reveal hidden bg-surface border border-accent/40 rounded-lg p-12 text-center shadow-[0_0_32px_rgb(139_92_246/0.2)]"
    >
      <div class="text-5xl text-accent mb-4">✓</div>
      <h3 class="text-2xl font-bold">You're on the list!</h3>
      <p class="text-text-muted mt-2">We'll reach out within 48 hours.</p>
      <button
        id="reset-form"
        type="button"
        class="text-accent-bright hover:text-accent text-sm mt-6 transition-colors"
      >
        ← Submit another
      </button>
    </div>
  </div>
</section>

<script>
  const form = document.getElementById('early-access-form') as HTMLFormElement | null;
  const success = document.getElementById('success');
  const resetBtn = document.getElementById('reset-form');

  if (form && success) {
    form.addEventListener('submit', (e) => {
      e.preventDefault();

      // At least one platform must be checked
      const platformsChecked = form.querySelectorAll<HTMLInputElement>('input[name="platforms"]:checked').length > 0;
      if (!platformsChecked) {
        alert('Please select at least one platform.');
        return;
      }

      if (!form.checkValidity()) {
        form.reportValidity();
        return;
      }

      form.classList.add('hidden');
      success.classList.remove('hidden');
    });
  }

  if (resetBtn && form && success) {
    resetBtn.addEventListener('click', () => {
      form.reset();
      success.classList.add('hidden');
      form.classList.remove('hidden');
    });
  }
</script>
```

- [ ] **Step 2: Wire FinalCTA into `src/pages/index.astro`**

```astro
---
import Layout from '../layouts/Layout.astro';
import Header from '../components/Header.astro';
import Hero from '../components/Hero.astro';
import Solution from '../components/Solution.astro';
import Agents from '../components/Agents.astro';
import Comparison from '../components/Comparison.astro';
import FinalCTA from '../components/FinalCTA.astro';
---

<Layout>
  <Header />
  <main>
    <Hero />
    <Solution />
    <Agents />
    <Comparison />
    <FinalCTA />
  </main>
</Layout>
```

- [ ] **Step 3: Verify in dev server**

Scroll to Early Access.
Expected:
- Centered heading + subhead.
- Card with 5 fields (email, name, company, brands select, platforms checkboxes), violet submit button, trust line.
- Click «Request Early Access» (top-of-page) — page anchors to this section.
- Click submit with empty form: native browser validation shows on first invalid field.
- Click submit without any platform checked: alert «Please select at least one platform.»
- Fill everything correctly (`test@test.com`, name `Tester`, company `Test`, brands `1-2`, check Instagram), submit: form disappears, success card appears with violet ✓, heading «You're on the list!», link «← Submit another».
- Click «← Submit another»: success card disappears, form returns empty.
- Mobile: form is single-column, padding shrinks to `p-6`.
- Stop dev server.

- [ ] **Step 4: Run build**

```bash
npm run build
```
Expected: success.

- [ ] **Step 5: Commit**

```bash
git add src/components/FinalCTA.astro src/pages/index.astro
git commit -m "feat: final cta with waitlist form and success state"
```

---

## Task 9: Footer

**Files:**
- Create: `src/components/Footer.astro`
- Modify: `src/pages/index.astro`

- [ ] **Step 1: Create `src/components/Footer.astro`**

```astro
---
const navLinks = [
  { href: '#how-it-works', label: 'How It Works' },
  { href: '#agents', label: 'Agents' },
  { href: '#comparison', label: 'Comparison' },
];
---

<footer class="py-12 border-t border-border">
  <div class="max-w-6xl mx-auto px-6">
    <div class="grid grid-cols-1 md:grid-cols-3 gap-8 items-start">
      <div>
        <a href="#" class="flex items-center gap-2 text-text font-bold text-lg">
          <span class="size-2 rounded-full bg-accent"></span>
          Loopwise
        </a>
        <p class="text-text-dim text-sm mt-2">The AI SMM pipeline</p>
      </div>

      <nav class="flex flex-wrap gap-x-6 gap-y-2 text-sm">
        {navLinks.map(({ href, label }) => (
          <a href={href} class="text-text-muted hover:text-text transition-colors">{label}</a>
        ))}
        <a href="#" class="text-text-muted hover:text-text transition-colors">Privacy</a>
        <a href="#" class="text-text-muted hover:text-text transition-colors">Terms</a>
      </nav>

      <div class="flex md:justify-end gap-3 font-mono text-sm text-text-dim">
        <a href="#" class="hover:text-text transition-colors" aria-label="Twitter / X">X</a>
        <span>·</span>
        <a href="#" class="hover:text-text transition-colors" aria-label="LinkedIn">in</a>
        <span>·</span>
        <a href="#" class="hover:text-text transition-colors" aria-label="Instagram">IG</a>
      </div>
    </div>

    <p class="text-xs text-text-dim text-center mt-8 pt-8 border-t border-border">
      © 2026 Loopwise. All rights reserved.
    </p>
  </div>
</footer>
```

- [ ] **Step 2: Wire Footer into `src/pages/index.astro`** (sits OUTSIDE `<main>`)

```astro
---
import Layout from '../layouts/Layout.astro';
import Header from '../components/Header.astro';
import Hero from '../components/Hero.astro';
import Solution from '../components/Solution.astro';
import Agents from '../components/Agents.astro';
import Comparison from '../components/Comparison.astro';
import FinalCTA from '../components/FinalCTA.astro';
import Footer from '../components/Footer.astro';
---

<Layout>
  <Header />
  <main>
    <Hero />
    <Solution />
    <Agents />
    <Comparison />
    <FinalCTA />
  </main>
  <Footer />
</Layout>
```

- [ ] **Step 3: Verify in dev server**

Scroll to bottom.
Expected:
- Top border (`border-t`), 3-column layout at `≥md`: logo + tagline | nav links | socials.
- Below: thin divider, copyright centered in dim text.
- Mobile: stacks to one column.
- Stop dev server.

- [ ] **Step 4: Run build**

```bash
npm run build
```
Expected: success.

- [ ] **Step 5: Commit**

```bash
git add src/components/Footer.astro src/pages/index.astro
git commit -m "feat: footer with logo, nav, socials, copyright"
```

---

## Task 10: Final polish — verify reveals, anchors, full mobile pass

The reveal animation infrastructure (CSS in `global.css`, observer in `Layout.astro`) is already in place from Task 2. Sections were marked `.reveal` as we built them. This task is a final pass.

**Files:**
- Modify: any component where reveal/anchor/mobile issues are found.

- [ ] **Step 1: Full-page review — desktop**

Run `npm run dev`. At ≥1024px viewport:
- Refresh page. Observe: hero appears immediately (it's at the top, IO triggers right away). Scroll down — each subsequent section's content fades up smoothly when entering viewport.
- Click each header nav link: `How It Works` → Solution section, `Agents` → Agents, `Comparison` → Comparison. Smooth scroll behavior (from `scroll-behavior: smooth` on `html`).
- Click hero `Request Early Access` → scrolls to form. Click hero `See How It Works ↓` → scrolls to Agents.

- [ ] **Step 2: Full-page review — mobile (375px in DevTools)**

- Header: only logo + CTA visible.
- Hero: text first, orbital below.
- Solution: cards stack vertically.
- Agents: accordion (no tab strip visible).
- Comparison: table scrolls horizontally — try to swipe/scroll the table itself.
- FinalCTA: form is single column, comfortable padding.
- Footer: stacked single column.

If anything looks broken (overflowing text, missing reveal class, broken anchor) — fix it inline and re-verify. Common fixes:
- Missing `.reveal`: add `class="reveal"` to the wrapping element.
- Overflow on mobile: add `break-words` or check parent `max-w-`.

- [ ] **Step 3: Verify `prefers-reduced-motion`**

In Chrome DevTools, `Cmd+Shift+P` → «Emulate CSS prefers-reduced-motion: reduce». Refresh.
Expected: orbital diagram is static (no rotation, no pulse). Section reveals show content immediately (no fade-in delay). All other animations near-instant.
Reset to `no-preference` after.

- [ ] **Step 4: Run build**

```bash
npm run build
```
Expected: success. Optionally inspect `dist/index.html` size — should be well under 100 KB (Astro produces minimal output for static sites).

- [ ] **Step 5: Run preview to verify built bundle**

```bash
npm run preview
```
Open the printed URL. Quick scroll-through to confirm the production build works the same as dev.
Stop preview.

- [ ] **Step 6: Commit any fixes**

If any fixes were made in Step 1–2:
```bash
git add src/
git commit -m "fix: polish reveals, anchors, mobile layout"
```

If no fixes were needed, skip this step.

---

## Task 11: Deployment to Vercel (free `*.vercel.app`)

This task does NOT modify code. It's the deployment runbook.

- [ ] **Step 1: Create a public GitHub repo named `loopwise-landing`**

Via web UI at github.com → New repository → name `loopwise-landing`, public, no README/license/.gitignore (we have these locally already). Copy the `git@github.com:<username>/loopwise-landing.git` SSH URL.

- [ ] **Step 2: Wire local repo to GitHub and push**

Run:
```bash
git remote add origin git@github.com:<YOUR_USERNAME>/loopwise-landing.git
git push -u origin main
```
Expected: all commits pushed.

- [ ] **Step 3: Connect repo to Vercel**

1. Go to vercel.com → Sign in with GitHub.
2. «Add New» → «Project» → import `loopwise-landing`.
3. Framework preset: Vercel auto-detects Astro. Leave defaults (build command `npm run build`, output dir `dist`).
4. Click «Deploy».

Expected: build runs, deploys to `https://loopwise-landing-<hash>.vercel.app` (or similar). Open the URL — site loads identically to local preview.

- [ ] **Step 4: Verify auto-deploy on push**

Make a tiny change locally (e.g. fix a typo), commit, `git push`. Vercel dashboard should show a new deployment within ~30 seconds.

- [ ] **Step 5: Done — share the Vercel URL as the course final-project deliverable.**

No commit needed for this task.

---

## Self-review notes (run before handing this off)

Spec coverage check:
- Stack (Astro 5 + Tailwind 4 + TS) → Task 1 ✓
- Project structure → Tasks 1, 2 ✓
- Color tokens → Task 2 (`global.css` `@theme`) ✓
- Typography → Task 2 (font-sans / font-mono via `@theme`) + applied per-component ✓
- Spacing & layout (max-w-6xl, py-20/32) → applied per-component ✓
- Surfaces & effects (cards, glow, hover) → Solution, Agents, FinalCTA ✓
- Breakpoints (md only) → all components ✓
- Section: Header → Task 3 ✓
- Section: Hero + OrbitalDiagram → Task 4 ✓
- Section: Solution Overview → Task 5 ✓
- Section: Agents (Tab Stepper + Accordion) → Task 6 ✓
- Section: Comparison → Task 7 ✓
- Section: FinalCTA + Form → Task 8 ✓
- Section: Footer → Task 9 ✓
- OrbitalDiagram CSS-only animation → Task 4 ✓
- Tab Stepper JS behavior → Task 6 ✓
- Form validation + success flow → Task 8 ✓
- Reveal animation policy → Task 2 (infrastructure) + applied per section ✓
- prefers-reduced-motion → Task 2 (`global.css`) + Task 4 (orbital) + Task 10 verification ✓
- Accessibility (semantic HTML, labels, aria, contrast) → all components ✓
- Build & deploy → Task 11 ✓

No placeholders. No TBDs. All component code is complete and self-contained per task. Tab data attributes match between markup and script (`data-tab`/`data-panel`/`data-active`). Form IDs match between markup and script (`early-access-form`, `success`, `reset-form`).
