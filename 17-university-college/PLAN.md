# University & College — Design Plan

## 🎯 Client Profile
- **Industry**: Higher Education — Private University
- **Target Audience**: HSC-completing students (17-19) and their parents in Bangladesh deciding on university enrollment; international students considering Bangladesh for affordable degrees; alumni seeking engagement
- **Business Goal of This Landing Page**: Drive undergraduate admission applications and campus visit bookings
- **BD Market Context**: Bangladesh has 160+ private universities competing fiercely for students. Most university websites are cluttered information dumps with outdated designs. A prestigious, well-designed site directly influences enrollment decisions and institutional ranking perception.
- **International Appeal**: The prestige web design of MIT, Stanford, or NUS — where the website is itself a statement of institutional quality, scholarship, and ambition

## 🎨 Visual Identity

### Aesthetic Direction
"Heritage prestige meets modern ambition — the gravitas of an Ivy League institution with the forward energy of a university building tomorrow's Bangladesh"

### Color System
- Primary: #8B0000 — Crimson Maroon (deep academic prestige — the cornerstone color of Harvard, UChicago, and elite institutions worldwide)
- Secondary: #F5F0E8 — Old Parchment (warm, scholarly, aged paper tone — evokes libraries and academic tradition)
- Accent: #C8A951 — Academic Gold (achievement, excellence, graduation — used for honors and key CTAs)
- Background: #FFFDF8 — Ivory (warm, dignified, avoids cold institutional white)
- Text: #1C1C1C — Ink Black (the color of printed academic text — authoritative)
- Rationale: Crimson is the universal color of academic prestige. It's bold enough to be memorable but classic enough to convey centuries of educational tradition. Gold for accent says "excellence" and "achievement." The warm neutrals create a scholarly atmosphere.

### Typography
- Display Font: Crimson Text — An old-style serif designed specifically for academic and editorial use. Its name is serendipitous. Elegant, highcontrast, and scholarly — it commands respect in every headline.
- Body Font: EB Garamond — A beautifully crafted Garamond revival for digital screens. Perfect for academic content — its classical proportions make everything feel peer-reviewed and published.
- Font Size Scale: Hero headline 60px, subheadline 20px, body 17px, CTA 14px uppercase tracking 2px

### Theme
- [ ] Light  [ ] Dark  [x] Mixed (maroon hero sections, ivory content sections)

### Unique Visual Hook
"A stacked hero approach — the top half is a dramatic wide-angle campus photograph (lecture hall, library, or graduation ceremony) with a crimson overlay. The bottom half is an ivory section with bold institutional stats that appear to 'emerge' from beneath the photo, creating a curtain-lift effect as you scroll."

## 🗂️ Page Sections (in order)
1. **Navbar** — Ivory background with university crest (shield/emblem) + full name left. Links: Academics, Admissions, Research, Campus Life, Alumni. "Apply Now" crimson button right. Thin maroon top bar with emergency info + student portal link. Sticky on scroll.
2. **Hero** — Top half: wide-angle campus photo with 40% crimson color overlay. Centered headline in white: "Shaping Leaders Since 2001." University motto in gold italic below. Bottom half: emerging from beneath the photo (scroll-driven reveal), three institutional stats on ivory: "24 Departments", "12,000+ Students", "96.5% Employment Rate" in large crimson numbers with gold underlines.
3. **Academic Programs** — Three faculty cards in crimson-and-ivory design: "Faculty of Engineering & Technology" (8 departments listed), "Faculty of Business" (5 programs), "Faculty of Arts & Social Sciences" (6 programs). Each card has an icon, dean's name, and "Explore Programs" arrow link.
4. **Why Choose Us** — Alternating left-right blocks (3): "World-Class Faculty" (photo of professors + text), "Industry Partnerships" (corporate partner logos in row), "Research Excellence" (publication stats + lab photo). Each block has a crimson vertical accent line.
5. **Campus Life** — Photo grid (2x3) of campus life: library, sports complex, cafeteria, student clubs, dormitory, auditorium. Each photo has a hover overlay with a brief description. Grid has asymmetric sizes (one tall, two wide, three regular).
6. **Notable Alumni** — Horizontal scroll of alumni cards: photo, name, graduation year, current position. E.g., "Mehreen Sultana, BBA '12 — Country Director, Unilever Bangladesh." Cards have a gold bottom border.
7. **Admission Information** — Two-column layout: left has key dates ("Application Deadline: March 31, 2027", "Admission Test: April 15, 2027", "Classes Begin: September 1, 2027"), right has admission requirements + a compact inquiry form (name, program interest, phone). Crimson CTA button.
8. **Footer** — Maroon background with gold and white text. Four columns: University address (Bashundhara R/A, Dhaka), Academics links, Student Resources, Connect (social icons, YouTube for campus tours). University seal centered above. "Accredited by University Grants Commission of Bangladesh."

## ✨ Animations & Interactions
- Page Load: Campus photo fades in with a slight zoom-settle. Headline appears with a dignified fade (no flashy animations — this is a university). Gold motto underlines itself. Stats section is hidden initially, ready for scroll reveal.
- Scroll Behavior: Stats section emerges with a curtain-lift parallax as you scroll past the hero photo. Faculty cards slide up with stagger. Campus life grid photos reveal with a masonry-style cascade. Alumni scroll has smooth momentum.
- Hover States: Faculty cards darken with crimson overlay showing "Explore" button. Campus photos show descriptive overlay. Alumni cards lift with gold border glow. CTA buttons darken with gold text shift.
- Micro-interactions: University crest in navbar has a subtle emboss effect on hover. Key dates have a calendar icon that flips. Required documents list checks itself on scroll. Application form fields have crimson focus border.

## 🧩 Key Components
1. **Curtain-lift parallax hero** — Photo section with stats emerging from beneath on scroll
2. **Faculty program accordion cards** — Expandable cards showing department listings within each faculty
3. **Asymmetric campus photo grid** — Mixed-size photo grid with hover info overlays
4. **Alumni horizontal scroller** — Snap-scroll cards with graduation year and career details
5. **Admission timeline with countdown** — Key dates with visual timeline and days-remaining counter

## 📱 Responsive Strategy
- Mobile (768px): Hero photo goes full-width with no curtain effect (stats appear below, visible immediately). Faculty cards stack vertically with accordion expand. Campus grid goes to 2-column uniform sizes. Alumni become swipeable. Admission info stacks (dates on top, form below).
- Tablet (1024px): Hero maintains curtain effect with reduced parallax. Faculty cards stay 3-in-row. Campus grid stays asymmetric.
- "Apply Now" becomes sticky bottom bar on mobile. Admission deadlines shown as a prominent banner notification.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
