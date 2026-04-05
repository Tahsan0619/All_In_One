# Architecture Studio — Design Plan

## 🎯 Client Profile
- **Industry**: Architecture, Urban Planning & Spatial Design
- **Target Audience**: Real estate developers in Dhaka and Chittagong, affluent homeowners commissioning residential projects, and corporate clients needing commercial/institutional design
- **Business Goal of This Landing Page**: Showcase the portfolio so compellingly that visitors request a project consultation or commission inquiry
- **BD Market Context**: Bangladesh's construction and real estate boom demands world-class architecture. Most Dhaka-based studios lack portfolio-quality websites, losing bids to international firms who simply present better.
- **International Appeal**: Minimal, image-dominant design inspired by the portfolios of Zaha Hadid Architects or Bjarke Ingels Group — let the work speak through dramatic photography and restrained typography

## 🎨 Visual Identity

### Aesthetic Direction
"Brutalist minimalism meets photographic drama — the architecture IS the design, everything else gets out of the way"

### Color System
- Primary: #2C2C2C — Carbon Charcoal (severe, neutral, lets architectural photography dominate)
- Secondary: #F5F5F0 — Raw Concrete (a warm off-white that mimics exposed concrete surfaces)
- Accent: #B8860B — Dark Goldenrod (a touch of material warmth, like brass fixtures in a modern building)
- Background: #111111 — Deep Void (near-black, creates gallery-like framing for project images)
- Text: #F0F0F0 — Blueprint White (clean, architectural, precise)
- Rationale: Architecture portfolios must be visually quiet so the buildings are the star. Charcoal and near-black create a gallery atmosphere. The goldenrod accent is inspired by materiality — brass, copper, warm metals common in high-end architecture. No color competes with the project photos.

### Typography
- Display Font: Archivo Black — A heavy, compressed gothic that reads like the bold stamp on architectural blueprints. Its density commands attention without decorative distraction.
- Body Font: Red Hat Text — A clean, slightly humanist sans-serif with excellent readability at small sizes. Its open forms complement the heaviness of Archivo Black without competing.
- Font Size Scale: Hero headline 96px (oversized for impact), subheadline 18px, body 16px, CTA 13px uppercase tracking 4px

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"A full-bleed project photograph fills the entire hero viewport with no visible UI except a tiny studio name in the corner — scrolling reveals the navigation and content, as if you're pulling open a blueprint to reveal the studio behind the work"

## 🗂️ Page Sections (in order)
1. **Navbar** — Initially hidden behind the full-bleed hero image. Appears on scroll: minimal white text on dark background, studio name left, three links right (Projects, Studio, Contact). No background — just floating text. CTA: "Start a Project" in goldenrod.
2. **Hero** — Full-viewport single project image (e.g., a dramatic shot of a Dhaka high-rise at golden hour). Only element visible: tiny studio name bottom-left in 11px uppercase. Slow parallax movement on the image. Scroll indicator: a thin animated line at the bottom.
3. **Selected Projects** — Masonry grid (2 columns) of 6 flagship projects. Each project takes up a large area — one tall, one wide, alternating. On hover, a dark overlay slides in with project name, location, and year. E.g., "Riverview Towers — Gulshan, Dhaka — 2025", "Sundarbans Eco Resort — Khulna — 2024".
4. **Studio Philosophy** — A single centered paragraph on a dark background with generous whitespace. Large Archivo Black heading: "We Shape Dhaka's Skyline." Below: a measured statement about context-driven design that honors Bengali spatial traditions while pushing boundaries.
5. **Awards & Recognition** — Minimal horizontal layout: logos/badges for awards (Bangladesh Architect Awards 2025, AGA Khan Award nominee, etc.) in a quiet row with year labels.
6. **Project Stats** — Three oversized numbers in a row: "47" (completed projects), "12" (cities), "8" (international collaborations). Numbers are in Archivo Black at 120px, with thin descriptor text below each.
7. **Team** — Horizontal scroll of team members: black-and-white photos in tall rectangular frames. Name and title in small caps below. Lead architect: "Ar. Nusrat Jahan Chowdhury, Principal Architect."
8. **Footer** — Ultra-minimal. Studio name, Dhaka address (Banani DOHS), email, phone, Instagram icon (architecture studios live on Instagram). Single thin goldenrod line separates footer from content.

## ✨ Animations & Interactions
- Page Load: Hero image fades in over 1.5s from black. Studio name in corner fades in 0.5s later. The scroll indicator line pulses gently.
- Scroll Behavior: Navbar fades in after scrolling one viewport. Project grid items reveal with staggered fade-in. Stats numbers count up when visible. Parallax on hero image creates depth.
- Hover States: Project grid items get a dark overlay that slides up from bottom revealing project info. Team photos subtly zoom 1.05x. CTA link underline grows from center outward.
- Micro-interactions: Mouse move on hero image creates a very subtle parallax tilt (2-3px shift). Project category filters (if added) have a smooth underline transition. Scroll indicator line oscillates up and down.

## 🧩 Key Components
1. **Full-bleed hero with hidden navigation** — Nav only appears after first scroll, creating a gallery-first impression
2. **Masonry project grid with slide-up overlay** — Responsive masonry with CSS-only hover info reveal
3. **Oversized stat numbers** — 120px counters with scroll-triggered counting animation
4. **Horizontal team scroller** — Snap-scroll cards with B&W photos and small-cap typography
5. **Scroll-triggered line indicator** — Animated thin line at hero bottom encouraging scroll

## 📱 Responsive Strategy
- Mobile (768px): Hero image crops to fit mobile aspect ratio with studio name repositioned to center-bottom. Project grid becomes single column, each project full-width. Stats stack vertically with 80px numbers. Hidden nav becomes a minimal burger with slide-in from right.
- Tablet (1024px): Project grid stays 2-column but with equal sizing. Team scroll becomes a 2x2 grid.
- Focus on large, high-quality images at all breakpoints — lazy loading critical for performance.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
