# Law Firm — Design Plan

## 🎯 Client Profile
- **Industry**: Legal Services
- **Target Audience**: Dhaka-based corporate executives, business owners seeking commercial litigation support, and affluent families needing estate or property law counsel
- **Business Goal of This Landing Page**: Get qualified leads to book a free 30-minute legal consultation via an online form
- **BD Market Context**: Bangladesh's legal sector is growing rapidly with increasing corporate disputes, land litigation, and IP law needs. A polished digital presence sets a firm apart from the traditional chamber-based practice model.
- **International Appeal**: Clean, authoritative design language that mirrors top UK/US law firm websites — signals competence, trust, and global standards

## 🎨 Visual Identity

### Aesthetic Direction
"Timeless authority with restrained luxury — think mahogany chambers meet modern editorial design"

### Color System
- Primary: #1B2A4A — Midnight Navy (conveys trust, authority, and institutional weight)
- Secondary: #C5A47E — Burnished Gold (adds a layer of prestige and premium feel)
- Accent: #8B6914 — Antique Gold (used sparingly for CTAs and highlights to draw the eye)
- Background: #0D1117 — Deep Onyx (dark mode base — dramatic and sophisticated)
- Text: #E8E6E1 — Ivory Mist (warm off-white, easier on the eyes than pure white on dark)
- Rationale: Navy and gold are the universal language of legal authority. The dark background creates gravitas while the gold accents feel like embossed letterheads. This palette avoids cold corporate blue and instead leans into warm, established tones.

### Typography
- Display Font: Playfair Display — A high-contrast transitional serif that exudes editorial sophistication and old-world authority. Its sharp serifs feel like courtroom precision.
- Body Font: Source Serif 4 — Pairs beautifully with Playfair; its sturdy x-height ensures readability on dark backgrounds while maintaining the serif family cohesion.
- Font Size Scale: Hero headline 72px, subheadline 24px, body 17px, CTA 16px uppercase tracking 2px

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"A cinematic parallax hero where a gavel and legal books slowly shift depth as you scroll, with the firm's tagline revealed through a gold foil shimmer animation on load — feels like opening a leather-bound case file"

## 🗂️ Page Sections (in order)
1. **Navbar** — Transparent on hero, transitions to solid Midnight Navy on scroll. Logo left (gold monogram), nav links center, "Book Consultation" gold CTA button right. Subtle gold underline on hover.
2. **Hero** — Split layout: left side has bold headline "Justice. Precision. Results." with a subline and gold CTA; right side has a tall image of a courthouse pillar with a dark overlay and gold geometric accents. Slow Ken Burns zoom on the image.
3. **Practice Areas** — Grid of 6 cards (Corporate Law, Property Law, Family Law, Criminal Defense, IP Law, Immigration). Each card has an icon, title, and one-line description. Cards have a subtle gold border that glows on hover.
4. **About the Firm** — Two-column: left has a black-and-white photo of the founding partners; right has a brief narrative about 25+ years of practice in Dhaka, with key stats (500+ cases won, 15 senior advocates).
5. **Case Results** — Horizontal scroll of notable case outcomes with anonymized details. Each card shows case type, result, and year. Numbers animate on scroll entry.
6. **Client Testimonials** — Carousel with large quote marks in gold. Each testimonial has a name (e.g., "Rafiq Uddin Ahmed, Managing Director, Greenfield Textiles Ltd."), their photo in a circular frame with a gold ring.
7. **Why Choose Us** — Three tall columns: "Decades of Experience", "Personalized Strategy", "Relentless Advocacy" — each with an icon and accordion-expandable detail.
8. **Footer** — Dark charcoal background, two-column layout. Left: firm name, Dhaka office address (Gulshan-2, Road 45), phone/email. Right: quick links and social icons (LinkedIn, Facebook). Bottom bar: "© 2026 Rahman & Associates. All rights reserved." with a gold separator line.

## ✨ Animations & Interactions
- Page Load: Logo monogram draws itself in gold SVG stroke animation, then the hero text fades in with a slight upward slide
- Scroll Behavior: Parallax depth on hero image, section fade-in reveals with staggered timing. Navbar solidifies on scroll past hero.
- Hover States: Cards lift with a subtle box-shadow expansion and gold border glow. CTA buttons darken and scale 1.02x. Nav links get a gold underline slide-in from left.
- Micro-interactions: Gold shimmer passes across the hero headline on load. Testimonial carousel has smooth crossfade with quote mark rotation. Phone number has a click-to-copy tooltip.

## 🧩 Key Components
1. **SVG monogram logo animation** — Draws the firm's initials in gold strokes on page load
2. **Practice area cards with icon hover glow** — Custom SVG icons with gold glow effect
3. **Case results horizontal scroller** — Snap-scroll carousel with animated statistics
4. **Testimonial carousel with gold avatar rings** — Auto-advancing with pause on hover
5. **Sticky consultation CTA bar** — Appears after scrolling past hero, slides in from bottom

## 📱 Responsive Strategy
- Mobile breakpoint at 768px: Hero becomes stacked (image on top, text below). Practice area grid goes from 3x2 to single column. Navbar collapses to hamburger menu with full-screen gold-accented overlay. Testimonial carousel becomes swipeable.
- Tablet (1024px): Hero stays split but with reduced image width. Cards go to 2-column grid.
- All touch targets minimum 44px. Gold CTA bar becomes fixed bottom button on mobile.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
