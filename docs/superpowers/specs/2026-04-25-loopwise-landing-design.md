# Loopwise Landing — Design Spec

> **Status:** approved through brainstorming on 2026-04-25.
> **Project type:** course final project (Claude Code / vibe-coding).
> **Source content:** [Instructions.md](../../../Instructions.md) — product spec for Loopwise (AI SMM autopilot, 6 agents, single-page landing, English).

---

## Goals & non-goals

**Goals:**
- Single-page marketing landing for «Loopwise» built by vibe-coding with Claude Code.
- Mobile-responsive, deployable to Vercel free plan.
- 7 sections, dark tech aesthetic, violet accent.

**Non-goals:**
- Real lead pipeline (form is static-with-confirmation only).
- Multi-page site, blog, dashboard, auth.
- All 13 sections from the product spec — scope reduced to 7.
- Custom domain (free `*.vercel.app` is enough for course delivery).
- i18n — English only.

---

## Stack

| Layer | Choice | Why |
|---|---|---|
| Framework | **Astro 5** | Static-by-default, minimal JS shipped to client, component model is just enhanced HTML — easy to vibe-code |
| Styling | **Tailwind CSS 4** (via `@tailwindcss/vite` plugin) | Utility-first, no CSS file sprawl, mobile breakpoints built in. Tailwind 4 in Astro uses the Vite plugin approach (not the deprecated `@astrojs/tailwind` integration). Theme tokens defined in CSS via `@theme` directive in `global.css`. |
| Language | **TypeScript** | Free from Astro, no extra config |
| Fonts | `@fontsource-variable/inter`, `@fontsource-variable/jetbrains-mono` | Self-hosted, no CDN, best CLS |
| Hosting | **Vercel** | Native Astro support, preview-on-push, free plan covers this |
| Domain | `*.vercel.app` subdomain | Free, sufficient for course delivery |
| Form backend | none — static `e.preventDefault()` + success state | Simplest, demo-ready |

---

## Project structure

```
loopwise-landing/
├── astro.config.mjs
├── tailwind.config.mjs
├── package.json
├── tsconfig.json
├── public/
│   └── favicon.svg
└── src/
    ├── pages/
    │   └── index.astro              # composes sections
    ├── layouts/
    │   └── Layout.astro              # <html>, <head>, fonts, meta
    ├── components/
    │   ├── Header.astro              # sticky nav
    │   ├── Hero.astro                # headline + CTAs + Orbital
    │   ├── OrbitalDiagram.astro      # SVG + CSS animation
    │   ├── Solution.astro            # 3 value pillars
    │   ├── Agents.astro              # Tab Stepper (interactive)
    │   ├── Comparison.astro          # comparison table
    │   ├── FinalCTA.astro            # form + confirmation
    │   └── Footer.astro
    └── styles/
        └── global.css                # Tailwind directives + design tokens
```

**Convention:** one component per section. No component should exceed ~200 lines — if it grows, split into sub-components.

---

## Design system

### Color tokens (defined in `global.css` as `@theme` CSS variables)

| Token | Hex | Usage |
|---|---|---|
| `--color-bg` | `#050510` | page background |
| `--color-surface` | `#0A0514` | cards, tabs, plates |
| `--color-surface-2` | `#1A0F2E` | hover/active surfaces |
| `--color-border` | `#1F1B2E` | dividers, default borders |
| `--color-accent` | `#8B5CF6` | primary CTA, active states |
| `--color-accent-bright` | `#A78BFA` | hover, links, on-dark text |
| `--color-accent-soft` | `#C4B5FD` | badges, mono labels, soft highlights |
| `--color-text` | `#FAFAFA` | primary text |
| `--color-text-muted` | `#A0A0B8` | descriptions, leades |
| `--color-text-dim` | `#71717A` | small captions, footer |

### Typography

| Use | Font / weight | Tailwind classes |
|---|---|---|
| Hero headline | Inter 800, tight tracking | `text-5xl md:text-7xl font-extrabold tracking-tight` |
| Section heading | Inter 700 | `text-3xl md:text-5xl font-bold tracking-tight` |
| Subhead / lede | Inter 400, muted | `text-lg md:text-xl text-text-muted` |
| Body | Inter 400 | `text-base leading-relaxed` |
| Mono label | JetBrains Mono 500, uppercase | `font-mono text-xs uppercase tracking-[0.2em] text-accent-bright` |

### Spacing & layout

- Container: `max-w-6xl mx-auto px-6`
- Section vertical padding: `py-20 md:py-32`
- Default gap: `gap-6` desktop, `gap-4` mobile
- Radii: cards `rounded-lg` (8px), buttons `rounded-md` (6px), badges/pills `rounded-full`

### Surfaces & effects

- Default card: `bg-surface border border-border`
- Hover/active card: `border-accent/40` + `shadow-[0_0_24px_rgb(139_92_246/0.25)]` (soft violet glow)
- Active tab / focused element: `border-accent-bright` + slightly stronger glow
- No section dividers — same background, separation via padding

### Breakpoints

Tailwind defaults only: `md` (768px), `lg` (1024px). Mobile-first.

---

## Section layouts

Copy comes verbatim from [Instructions.md](../../../Instructions.md) sections 4.1–4.13 unless noted.

### 1. Header (`Header.astro`)

- Sticky, transparent on top, becomes `bg-bg/80 backdrop-blur-md` after scroll. Toggle via `IntersectionObserver` watching a 1px sentinel `<div>` placed at the very top of `<main>` — when sentinel leaves viewport, header gets the scrolled class.
- Left: text logo «**Loopwise**» (Inter Bold) with a small violet glow dot.
- Center (desktop only, `hidden md:flex`): How It Works · Agents · Comparison · FAQ — anchor links.
- Right: primary CTA button «Request Early Access» linking to `#early-access`.
- Mobile: logo + CTA only. No hamburger (short page, anchors not critical).

### 2. Hero (`Hero.astro` + `OrbitalDiagram.astro`)

- Layout: `min-h-[85vh]`, two-column on `md+` (text left, orbital right), single-column on mobile (text first, orbital below).
- Mono label top: `// CLOSED-LOOP AI` in soft-violet bordered pill.
- Headline (`text-5xl md:text-7xl`): «Your entire SMM team — *replaced by 6 AI agents* working 24/7». «replaced by 6 AI agents» = inline `<span>` with `bg-gradient-to-r from-accent to-accent-bright bg-clip-text text-transparent`.
- Subhead: «From competitor research to published post to revenue report. One closed loop. Zero manual hours.»
- Two CTAs: primary fill «Request Early Access →», secondary outline «See How It Works ↓» (anchor to `#agents`).
- Trust line: «Free for first 3 projects · No credit card required».
- Orbital diagram (right column / below text on mobile, ~400px square).

### 3. Solution Overview (`Solution.astro`)

- `py-20 md:py-32`, centered heading + lede, then 3-column grid.
- Heading: «Meet Loopwise — the autonomous SMM pipeline».
- Lede: «6 specialized AI agents. One closed loop. Every post is researched, scored, produced, published, and measured — automatically.»
- 3 columns (`grid-cols-1 md:grid-cols-3 gap-8`):
  - **Closed Loop** — glyph `⟳` rendered as text in `text-3xl font-mono text-accent-bright`, heading, 2–3 lines.
  - **6 Specialized Agents** — glyph `◆`, same styling, heading, 2–3 lines.
  - **Revenue Attribution** — glyph `$`, same styling, heading, 2–3 lines.
- Glyphs are text characters, not SVG. Keeps the build simple and lets us swap them by editing one line.
- Copy verbatim from spec 4.4.

### 4. Agents — Tab Stepper (`Agents.astro`)

- Heading: «6 agents. One pipeline. Full autopilot.»
- **Desktop (`md:`):** horizontal tab strip with 01–06, big content panel below.
- **Mobile:** native `<details>`/`<summary>` accordion, one panel per agent.
- Both versions rendered in markup, switched via `hidden md:block` / `md:hidden`.
- Active agent on load: 01.
- Content per agent: agent number, name, role tagline, full description, output tags (mono pills).
- Optional polish (skip if time-constrained): auto-advance every 6s, paused on first user click.
- Copy verbatim from spec 4.5.

### 5. Comparison (`Comparison.astro`)

- Heading: «Loopwise vs. stitching 5 tools together».
- Table from spec 4.10 — `<table>` with `even:bg-surface/50` zebra rows.
- Loopwise column: bold `border-l-2 border-accent`, `✓` checkmarks in accent.
- DIY column: `✕` in `text-text-dim`.
- Mobile: `overflow-x-auto`, table scrolls horizontally (do not convert to cards — comparison only reads side-by-side).

### 6. Final CTA + Form (`FinalCTA.astro`)

- Anchor: `#early-access` — Header and Hero CTAs link here.
- Heading: «Stop managing social. Start running it.»
- Subhead: «Join the waitlist. First 100 users get 3 months free on the Pro plan.»
- Form (`max-w-md mx-auto`):
  - Work email (`type="email"`, required)
  - Full name (text, required, minlength 2)
  - Company / Brand name (text, required)
  - How many brands? (`<select>`: 1-2 / 3-5 / 6-10 / 10+)
  - Which platforms? (checkbox group: IG, TikTok, FB, X, LinkedIn, YouTube)
- Submit: `e.preventDefault()`, validate via `form.checkValidity()`, on success — hide form, show success block.
- Success block: violet `✓` glyph (text, `text-5xl text-accent`), heading «You're on the list!», subtext «We'll reach out within 48 hours.», link «← Submit another» (resets form, swaps back).
- Trust elements below form: 3 bullets — «Free for first 3 projects», «No credit card required», «Setup in under 10 minutes».

### 7. Footer (`Footer.astro`)

- `py-12`, `border-t border-border`.
- Left: logo + tagline «The AI SMM pipeline».
- Right: anchor links (How It Works, Agents, Comparison, FAQ) + Privacy / Terms (placeholder `#` hrefs).
- Bottom: «© 2026 Loopwise. All rights reserved.» + 3 mono icons (X, LinkedIn, IG) as text glyphs styled, hrefs `#`.

---

## Interactive elements

### OrbitalDiagram

**Structure (single SVG, ~80 lines):**
- 3 concentric rings (`<circle>` no fill, opacity 0.2 / 0.35 / 0.5).
- Glowing core: `<radialGradient>` violet → transparent + small `#FAFAFA` inner dot.
- 6 dots on outer orbit (one larger; remaining at opacity 0.7 → 0.5).
- 1 thin trailing arc near the larger dot (motion hint).

**Animation (CSS keyframes only, no JS):**
- Outer ring: `rotate 60s linear infinite`.
- Middle ring: `rotate 90s linear infinite reverse`.
- Core: `pulse 4s ease-in-out infinite` (opacity 0.6 ↔ 1).
- All animations wrapped in `@media (prefers-reduced-motion: no-preference)`.

### Tab Stepper (Agents)

**Markup (desktop version):**
```html
<div class="agents" data-active="1">
  <div class="tabs" role="tablist">
    <button data-tab="1" aria-selected="true">01</button>
    <!-- 02..06 -->
  </div>
  <div class="panels">
    <div data-panel="1">...Researcher...</div>
    <!-- 02..06, hidden by default -->
  </div>
</div>
```

**Behavior (~30 lines vanilla JS, in `<script>` tag at end of `Agents.astro`):**
- On click of `[data-tab]`: set `data-active` on container to that tab's value, update `aria-selected` on buttons, show matching `[data-panel]` (others get `hidden`).
- Transition: `opacity 200ms` fade between panels.
- Optional auto-advance: `setInterval` every 6s, cleared on first user click.

**Mobile version:** `<details>`/`<summary>` accordion, no JS needed. Open by default: agent 01. Custom chevron via `summary::-webkit-details-marker { display: none }` + pseudo-element.

### Form behavior (FinalCTA)

**Validation:** HTML5 attributes (`required`, `type="email"`, `minlength`). Browser handles invalid-state UI on submit attempt.

**Success flow (~20 lines vanilla JS):**
1. On submit, `e.preventDefault()` + `form.checkValidity()` check.
2. If valid: add `hidden` to form, remove `hidden` from `#success`.
3. Success div contains: violet ✓ icon, heading, subtext, «← Submit another» link.
4. Link click: form.reset(), swap visibility back.

---

## Animation policy (overall)

Restraint level: **subtle** (option B from brainstorm).

- Section reveal: `opacity 0 → 1` + `translateY(12px → 0)` on enter viewport, via `IntersectionObserver`. Duration 400ms, `ease-out`. Triggers once.
- Hover transitions: `transition: 150ms ease` on borders, backgrounds, text colors.
- Tab Stepper panels: 200ms fade.
- Orbital: continuous slow rotation + pulse (see above).
- All scroll-triggered and continuous animations gated by `prefers-reduced-motion`.

---

## Accessibility

- Semantic HTML: `<header>`, `<main>`, `<section>`, `<footer>`, `<nav>`.
- Tab Stepper: `role="tablist"`, `role="tab"`, `aria-selected`, `tabindex` management.
- Form: `<label for>` for every input, `aria-describedby` for hint text.
- Color contrast: text on bg meets WCAG AA (`#FAFAFA` on `#050510` = 18.4:1; `#A0A0B8` on `#050510` = 9.2:1).
- All interactive elements keyboard-accessible (no click-only handlers).

---

## Build & deploy

- `npm create astro@latest` → minimal template, TypeScript, Tailwind integration.
- Local dev: `npm run dev` (default port 4321).
- Build: `npm run build` → static output in `dist/`.
- Deploy: push to GitHub, connect repo to Vercel, automatic deploy on push to `main`. Preview deploys on every branch push.
- No env vars needed (static site, no API).

---

## Out-of-scope notes (deferred deliberately)

- 6 sections from product spec dropped: Pain, Closed-Loop Diagram (own section — orbital in hero serves this role), Use Cases, Campaign Mode, Social Proof, FAQ. Can be added later.
- No analytics (GA4, Plausible, etc.). Can be added via single `<script>` in Layout.
- No CMS / dynamic content. All copy hardcoded in `.astro` files.
- No tests. This is a static marketing landing — visual review on each iteration is the test.
