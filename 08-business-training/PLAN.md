# Business Training — Design Plan

## 🎯 Client Profile
- **Industry**: Corporate Training, Leadership Development & Professional Workshops
- **Target Audience**: Corporate HR departments purchasing team training, mid-level managers seeking leadership upskilling, and entrepreneurs wanting business strategy workshops — primarily Dhaka-based companies and ambitious professionals aged 28-50
- **Business Goal of This Landing Page**: Drive registrations for upcoming workshops and corporate training inquiry submissions
- **BD Market Context**: Bangladesh's corporate sector is maturing — companies now need structured leadership development, not just motivational speakers. The market lacks credible training brands with strong web presence.
- **International Appeal**: Bold, high-impact design that communicates authority and transformation — like a Tony Robbins event page crossed with Harvard Business Review's visual sophistication

## 🎨 Visual Identity

### Aesthetic Direction
"Bold power statements on dark canvas — every section hits like a keynote slide that makes executives lean forward"

### Color System
- Primary: #B5171A — Power Red (urgency, action, leadership energy — the color of ambition and bold decisions)
- Secondary: #FFFFFF — Pure White (high contrast text on dark backgrounds — commanding and clean)
- Accent: #F0C808 — Signal Yellow (highlights key numbers and CTAs — impossible to miss, like a yellow highlighter on a contract)
- Background: #0A0A0A — Stage Black (dark backdrop like a keynote stage — all focus on the content)
- Text: #F5F5F5 — Bright White (maximum impact white text on the dark canvas)
- Rationale: Red and black is the most high-energy, high-authority combination possible. It's the palette of TED talks, keynote stages, and leadership summits. Yellow accents create a sense of urgency and highlight what matters most.

### Typography
- Display Font: Oswald — A narrowly-spaced, heavy sans-serif with military-like discipline. It commands attention instantly and looks phenomenal at oversized scales — the font equivalent of a commanding voice.
- Body Font: Barlow — A slightly rounded sans-serif designed for screens. Its wide, open letterforms make it easy to read in paragraphs while maintaining the strong, modern energy of the page.
- Font Size Scale: Hero headline 88px bold, subheadline 24px, body 17px, CTA 16px uppercase bold

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"A hero section designed like a keynote stage — dark background with a single spotlight effect (CSS radial gradient) illuminating a bold centered headline and a countdown timer to the next workshop. Feels like you just walked into a packed auditorium."

## 🗂️ Page Sections (in order)
1. **Navbar** — Transparent on hero, solid black on scroll. Logo left (wordmark in Power Red), minimal links (Programs, Corporate, Trainers, Register). "Register Now" red button right with yellow border glow on hover. Sharp, no-frills.
2. **Hero** — Full dark background with a radial spotlight gradient (bright center, dark edges). Centered headline: "LEAD. TRANSFORM. DOMINATE." in Oswald 88px. Below: countdown timer to next workshop (days : hours : minutes : seconds) with yellow digits. "Register for Next Workshop" red CTA with yellow hover glow.
3. **Upcoming Programs** — Three large horizontal cards stacked vertically. Each card: program name ("Strategic Leadership Masterclass"), date (March 15, 2026), duration (3 days), venue (Radisson Blu Dhaka), price (৳25,000/person), and "Reserve Seat" button. Each card has a red left stripe and subtle dark gradient.
4. **Training Methodology** — Four quadrant grid: "Case-Study Driven", "Action Learning", "Executive Coaching", "Peer Accountability". Each quadrant has a bold number (01-04), a title, and a two-line methodology description. Red borders separate quadrants.
5. **Impact Numbers** — Full-width red background section. Four stats in a row: "15,000+" (professionals trained), "200+" (corporate clients), "97%" (satisfaction rate), "45+" (industry-expert trainers). White text, yellow accent on the numbers. Numbers count up on scroll.
6. **Meet the Trainers** — Horizontal scroll of trainer cards. Each card: professional headshot with red duotone on hover, trainer name (e.g., "Dr. Anwar Hossain — Former Dean, IBA DU"), specialty, and credentials. Cards have a dark background with subtle red glow.
7. **Corporate Clients** — Logo wall of companies that have booked training: fictional but realistic (Bengal Group, Grameenphone, bKash, BRAC, etc. — use style-appropriate names). Logos in grayscale, subtle animations.
8. **Footer** — Pure black background. Left: company info + Dhanmondi office address. Center: upcoming workshop dates in a mini calendar format. Right: "Talk to Us About Corporate Training" with a phone number and email. Red separator line on top.

## ✨ Animations & Interactions
- Page Load: Spotlight effect pulses once, then stabilizes. Headline letters slam in from top (fast, aggressive animation). Countdown timer starts ticking immediately with a subtle pulse on each second.
- Scroll Behavior: Program cards slide in from left with a strong ease-out. Methodology quadrants flip in like cards being dealt. Impact numbers count up aggressively (fast counting speed). Trainer cards parallax scroll.
- Hover States: Program cards get a red glow shadow. Trainer photos shift to red duotone. "Reserve Seat" buttons scale with yellow glow. Nav links underline with red.
- Micro-interactions: Countdown timer digits flip with a clock-like animation. Impact numbers have a brief overshoot-and-settle bounce. Corporate logos briefly colorize on hover. Registration form fields glow red on focus.

## 🧩 Key Components
1. **Spotlight hero with countdown timer** — Radial gradient spotlight + live countdown with flip-digit animation
2. **Program registration cards** — Large horizontal cards with date, pricing, and direct CTA
3. **Impact counter with overshoot bounce** — Statistics that count up with a slight overshoot-settle
4. **Trainer horizontal scroller with duotone** — Scroll cards with grayscale-to-red-duotone hover
5. **Methodology quadrant grid** — 2x2 numbered grid with card-flip reveal animation

## 📱 Responsive Strategy
- Mobile (768px): Spotlight hero simplified to flat dark gradient. Countdown timer stacks (2x2 grid of time units). Program cards go full-width stacked. Methodology goes from 2x2 to single column. Trainer scroll becomes swipeable.
- Tablet (1024px): Program cards stay horizontal but with compressed layout. Methodology stays 2x2. Trainer cards show 2.5 at a time.
- Countdown timer always visible and functional. Red CTA remains prominent with high-contrast at all sizes.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
