# SaaS Product — Design Plan

## 🎯 Client Profile
- **Industry**: Software-as-a-Service, Business Productivity Tool
- **Target Audience**: Small-to-medium business owners, startup founders, and operations managers in Bangladesh (and globally) looking for an all-in-one workspace tool for project management, team communication, and task tracking
- **Business Goal of This Landing Page**: Convert visitors into free trial signups (14-day trial, no credit card required)
- **BD Market Context**: Bangladesh's tech startup ecosystem is growing rapidly. Local businesses are adopting SaaS tools (Slack, Notion, Trello) but there's appetite for regionally-priced alternatives with Bangla support.
- **International Appeal**: The sleek, confident product design of Linear, Notion, or Vercel — dark, developer-friendly, with animated product showcases that make the software look revolutionary

## 🎨 Visual Identity

### Aesthetic Direction
"Dark, confident software product showcase — where the UI IS the star, surrounded by subtle cosmic energy that makes the product feel like the future of work"

### Color System
- Primary: #635BFF — Stripe Indigo (innovation, creativity, and premium SaaS — the exact energy of Stripe, Linear, and top-tier software brands)
- Secondary: #1A1B2E — Deep Space (the darkest purple-tinted black — creates depth and cosmic energy)
- Accent: #00D4AA — Success Mint (growth, completion, positive actions — used for CTAs, success states, and progress indicators)
- Background: #0D0E1A — Void Black (near-black with purple undertone — the canvas for product screenshots to glow)
- Text: #E4E5F1 — Soft Lavender (warm-cool white that reads beautifully on dark purple-tinted backgrounds)
- Rationale: Stripe indigo is THE color of premium SaaS — it signals innovation without being flashy. The cosmic dark backgrounds make product screenshots and UI elements glow like screens floating in space. Mint accent says "success" and "start" — perfect for CTAs.

### Typography
- Display Font: Manrope — A geometric, modern sans-serif with a sleek SaaS personality. Its clean, slightly wide forms feel like the perfect UI font — technical enough for developers, friendly enough for business users.
- Body Font: Figtree — Open, modern, and screen-optimized. Its clean forms handle feature descriptions, pricing tables, and technical content beautifully.
- Font Size Scale: Hero headline 64px, subheadline 22px, body 16px, CTA 15px semi-bold

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"A hero featuring a glowing product dashboard screenshot floating in 3D perspective (CSS transforms) with decorative gradient orbs (soft purple, mint, blue) blurring behind it like a cosmic nebula. The screenshot is live-styled HTML/CSS, not an image — elements within it subtly animate (task cards move, progress bars fill, notifications pop). The software sells itself."

## 🗂️ Page Sections (in order)
1. **Navbar** — Transparent on dark hero. Logo left (abstract geometric icon + "Taskflow" in Manrope). Links: Features, Pricing, Docs, Blog. "Sign In" text link + "Start Free Trial" mint button right. Stars-like particle dots float faintly in the dark background.
2. **Hero** — Centered floating dashboard screenshot in 3D perspective tilt. Behind it: gradient orbs (indigo, mint, soft purple) with gaussian blur creating nebula effect. Above screenshot: headline "Work flows better with Taskflow." Below: "Project management, team chat, and docs — one beautiful tool." Two CTAs: "Start Free Trial" (mint) and "Watch Demo" (indigo outline with play icon). "No credit card required. Free for teams up to 5."
3. **Feature Showcase** — Three alternating left-right blocks with animated product screenshots: "Task Boards" (Kanban view with cards that animate), "Team Chat" (real-time messaging thread mockup), "Smart Docs" (collaborative document with cursor indicators). Each block has a headline, description, and feature bullets with mint checkmarks.
4. **Integrations** — Dark section with grid of integration logos: Slack, GitHub, Google Drive, Figma, Zoom, Notion, bKash (for billing). "Connects with the tools you already use." Logos in monochrome, colorize on hover.
5. **Pricing** — Three dark cards with subtle purple gradient border: "Free (Up to 5 users)", "Pro ৳999/user/month ($12 intl)", "Enterprise (Custom)". Feature comparison list. Pro card highlighted (POPULAR badge in mint). Toggle: Monthly/Annual (save 20%). CTA: "Start Free Trial" on each.
6. **Social Proof** — Company logos using the product: fictional but realistic (TechPulse BD, DataSoft, CleanTech BD, Bangla e-Commerce Co.). Below: three short testimonials from CTOs/founders. Mint accent quotes.
7. **Developer Experience** — Code snippet section: "Simple API. Build integrations in minutes." Dark code block with syntax-highlighted REST API example. "Read the Docs →" indigo link.
8. **Footer** — Deep space background. Four columns: Product (features, pricing, changelog, roadmap), Resources (docs, API, blog, community), Company (about, careers, press, contact), Legal (privacy, terms). "Built in Bangladesh. Used worldwide. 🚀" + social icons.

## ✨ Animations & Interactions
- Page Load: Gradient orbs slowly pulse and drift. Dashboard screenshot floats up from below with 3D rotation settling. Headline fades in. Particle dots begin floating. Elements within the screenshot mockup start their micro-animations.
- Scroll Behavior: Feature blocks slide in from alternating sides with screenshot entering from the opposite. Integration logos pop in with stagger. Pricing cards rise from bottom. Code snippet fades in with a terminal-style cursor.
- Hover States: Dashboard screenshot increases in 3D with deeper perspective. Feature screenshots zoom slightly. Integration logos colorize. Pricing cards glow with border gradient animation. CTA buttons pulse with mint glow.
- Micro-interactions: Within hero screenshot: task cards shuffle, progress bar fills, notification badge appears. Annual/monthly toggle has smooth slider with price morphing animation. Code block shows a copy button on hover. Gradient orbs react subtly to mouse position.

## 🧩 Key Components
1. **3D floating dashboard with animated UI elements** — CSS perspective screenshot with live micro-animations
2. **Gradient nebula orbs** — Blurred decorative circles creating cosmic depth behind product
3. **Feature blocks with animated screenshots** — Alternating layout with product UI mockups that animate
4. **Pricing cards with toggle** — Dark cards with gradient borders and monthly/annual switcher
5. **Syntax-highlighted code snippet** — Developer API showcase with copy button

## 📱 Responsive Strategy
- Mobile (768px): Dashboard screenshot loses 3D perspective (goes flat). Gradient orbs reduce and simplify. Feature blocks stack (screenshot above text). Pricing cards stack vertically with Pro on top. Code snippet scrollable.
- Tablet (1024px): Dashboard keeps mild perspective. Features keep alternating. Pricing in row.
- "Start Free Trial" becomes a sticky bottom bar on mobile. Dark theme optimized for OLED screens.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
