# Corporate Consulting — Design Plan

## 🎯 Client Profile
- **Industry**: Management Consulting & Business Strategy
- **Target Audience**: C-suite executives, board directors, and senior management of mid-to-large Bangladeshi conglomerates seeking strategic transformation, market entry, and operational efficiency
- **Business Goal of This Landing Page**: Drive high-value leads to schedule a strategic discovery session with a senior partner
- **BD Market Context**: Bangladesh's economy is rapidly diversifying — garment groups are entering tech, real estate companies are going public. There's massive demand for strategic consulting but very few local firms project global credibility.
- **International Appeal**: A design that rivals McKinsey or BCG in polish, with a distinct editorial voice that shows strategic depth without corporate stuffiness

## 🎨 Visual Identity

### Aesthetic Direction
"Dark editorial authority with cinematic depth — like opening a strategy white paper in a penthouse office"

### Color System
- Primary: #1A1A2E — Midnight Indigo (deep, intellectual, and commanding — darker than navy, more mysterious)
- Secondary: #E8E8E8 — Silver Mist (provides clean contrast and communicates modernity)
- Accent: #FF6B2B — Strategic Orange (a deliberate pop of energy against the dark palette, signals forward-thinking action)
- Background: #0F0F1A — Obsidian (nearly black with a blue undertone — cinematic and premium)
- Text: #D4D4D4 — Soft Silver (gentle on the eyes, avoids stark white-on-black fatigue)
- Rationale: The midnight indigo + obsidian creates depth without feeling generic. The strategic orange accent is unexpected for consulting — it says "we're not another boring firm." Silver tones keep it modern and editorial.

### Typography
- Display Font: Cormorant Garamond — An elegant, high-contrast serif with old-style proportions that reads as intellectual and refined. Its thin strokes feel like strategic precision.
- Body Font: Karla — A grotesque sans-serif with character; clean enough for body copy but not boring. Its slight humanist warmth balances the formal serif display.
- Font Size Scale: Hero headline 80px, subheadline 20px, body 17px, CTA 14px uppercase tracking 3px

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"A full-screen cinematic video hero (dark corporate b-roll: glass towers, boardroom silhouettes, city skylines at dusk) with a bold headline that types itself character by character, accompanied by a thin orange cursor — like watching a strategy being written in real time"

## 🗂️ Page Sections (in order)
1. **Navbar** — Fully transparent, blends with video hero. White logo left, minimal nav links (About, Services, Insights, Contact) center-right, "Schedule Discovery Call" orange accent button far right. On scroll, navbar gets frosted glass effect with dark blur.
2. **Hero** — Full-viewport video background (dark mood corporate b-roll: skyline transitions, boardroom focus pulls). Centered typewriter headline: "Strategy That Moves Markets." Subline fades in after typing completes. Orange CTA button scales in.
3. **Expertise Pillars** — Three tall vertical columns side by side: "Growth Strategy", "Digital Transformation", "Operational Excellence". Each has a thin orange top border, a two-line description, and a minimal arrow icon. Columns have subtle depth on hover.
4. **Impact Numbers** — Full-width dark section with four large statistics: "৳2,400 Cr+" (revenue generated for clients), "47" (Fortune-level projects), "12" (industries served), "98%" (client retention). Numbers animate with a rolling counter effect. Orange accent underlines.
5. **Case Studies** — Horizontal scroll of 3 case study cards. Each card has a dark gradient background, industry tag, headline, brief result, and "Read More →" link. Cards have a video-thumbnail hover effect with a play button overlay.
6. **Leadership Team** — Grid of 4 senior partners with black-and-white photos that subtly gain an orange duotone on hover. Name, title, and one-line bio beneath each. e.g., "Farhan Karim, Managing Partner — 20 years at Boston Consulting Group before founding the firm."
7. **Insights & Publications** — Two featured articles in a magazine-style layout (large image + title left, two smaller stacked right). Topics like "Bangladesh's Path to $500B GDP: What Boards Must Know" and "Digital Transformation in RMG: A Strategic Framework."
8. **Footer** — Obsidian background. Left: company name + Dhaka address (Banani, Road 11). Center: newsletter signup ("Get Strategic Insights Monthly") with orange button. Right: LinkedIn icon prominently featured. Thin silver separator line above.

## ✨ Animations & Interactions
- Page Load: Video starts immediately. Headline types itself over 3 seconds with a blinking orange cursor. After typing, subheadline fades in (0.5s delay), then CTA button scales up from center.
- Scroll Behavior: Expertise columns slide up sequentially with 200ms stagger. Impact numbers roll up from 0 when section enters viewport. Case study section has horizontal scroll momentum on mouse wheel.
- Hover States: Expertise columns get a deeper shadow and slight Y-axis lift. Case study cards darken and reveal a play icon. Leadership photos shift from B&W to orange duotone. CTA buttons pulse with subtle orange glow.
- Micro-interactions: Orange cursor in hero blinks even after typing completes. Stats numbers have comma-separating animation. Nav links have an underline that slides from left to right.

## 🧩 Key Components
1. **Typewriter headline animation** — Character-by-character text reveal with blinking cursor
2. **Rolling statistics counter** — Smooth number counting with comma formatting for large numbers
3. **Horizontal case study carousel** — Smooth snap-scroll with video thumbnail hover effect
4. **Duotone photo hover effect** — CSS filter transition from grayscale to orange-tinted duotone
5. **Frosted glass navbar** — Backdrop-filter blur that activates on scroll past hero

## 📱 Responsive Strategy
- Mobile (768px): Video hero replaced with a dark gradient + still image for performance. Expertise pillars stack vertically. Case studies become a swipeable carousel. Leadership grid goes to 2x2.
- Tablet (1024px): Expertise stays 3-column but with reduced padding. Case studies show 2 at a time with peek of third.
- Video autoplay disabled on mobile connections. All text remains legible without relying on video contrast.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
