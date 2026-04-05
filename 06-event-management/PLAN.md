# Event Management — Design Plan

## 🎯 Client Profile
- **Industry**: Event Planning, Conference Management & Celebrations
- **Target Audience**: Corporate event organizers at Bangladeshi companies (product launches, gala dinners, annual conferences), plus families planning weddings, birthdays, and milestones in Dhaka and Chittagong
- **Business Goal of This Landing Page**: Get visitors to submit an event inquiry form with date, event type, and budget range
- **BD Market Context**: The Bangladeshi event industry is exploding — from lavish Dhaka weddings to corporate product launches and tech conferences. Most event companies still rely on Facebook pages. A professional site captures the premium segment.
- **International Appeal**: The visual energy of a world-class event agency like Rafanelli Events or Bureau Betak — cinematic, theatrical, full of movement

## 🎨 Visual Identity

### Aesthetic Direction
"Theatrical glamour with electric energy — every scroll should feel like the lights just went down and the show is about to start"

### Color System
- Primary: #D4376E — Hot Magenta (dramatic, celebratory, impossible to ignore — the color of stage lights and party energy)
- Secondary: #1C1C28 — Backstage Black (dark backdrop that makes the magenta pop like neon)
- Accent: #FFD700 — Spotlight Gold (the shimmer of confetti and champagne — used for highlights and CTAs)
- Background: #FAFAFA — Stage White (main content area background, clean and professional)
- Text: #2A2A2A — Deep Slate (strong readability for event details and pricing)
- Rationale: Hot magenta is theatrical without being childish — it's the color of stage lighting, dance floors, and celebration. Gold adds luxury without pretension. The dark backstage sections create dramatic contrast for portfolio imagery.

### Typography
- Display Font: Sacramento — A flowing connected script that captures the elegance and personal touch of handwritten event invitations. Used sparingly for maximum impact on headlines only.
- Body Font: Public Sans — A sturdy, government-quality sans-serif that provides excellent contrast to the decorative script. Its grounded simplicity handles paragraph text beautifully.
- Font Size Scale: Hero headline 56px (script), subheadline 22px, body 16px, CTA 15px bold

### Theme
- [ ] Light  [ ] Dark  [x] Mixed (dark hero/gallery sections, light info sections)

### Unique Visual Hook
"A diagonal split hero — the left half shows a glittering event photo tilted at 12 degrees, the right half has bold text on dark background, and the split line itself is an animated gold ribbon that flows and wrinkles like real fabric"

## 🗂️ Page Sections (in order)
1. **Navbar** — Glass effect (frosted translucent) floating above the hero with magenta logo glow. Logo left (script wordmark), links center (Services, Portfolio, Packages, Contact). "Plan Your Event" gold button right. Navbar background transitions from transparent to frosted on scroll.
2. **Hero** — Diagonal split composition: left 55% is a tilted (12°) photo of a grand event (chandelier-lit ballroom), right 45% is dark with bold headline "Where Moments Become Legends". The diagonal dividing line is an animated SVG gold ribbon. Small text below: "500+ events. Zero ordinary moments." Gold CTA button.
3. **Event Types** — Four category cards in a row: Corporate Events, Weddings, Social Celebrations, Concerts & Shows. Each card has a portrait-orientation image background with a dark gradient bottom, category name, and event count (e.g., "180+ weddings"). Cards tilt slightly on hover (3D transform).
4. **Portfolio Showcase** — Full-width dark section with a horizontal gallery of event photos. Each photo is large and cinematic. On hover, photos expand slightly and show event name + date (e.g., "Bengal Tech Summit 2025 — Radisson Blu, Dhaka"). Auto-scrolling with manual controls.
5. **Our Process** — Five steps on a curved path: "Dream" → "Design" → "Detail" → "Deliver" → "Dazzle". Each step is a point on a flowing SVG curve with magenta dots and gold connectors. Brief description under each.
6. **Pricing Packages** — Three tiered cards: "Elegant" (৳2,50,000+), "Premium" (৳5,00,000+), "Royal" (৳10,00,000+). Each lists included services. The "Premium" card is highlighted larger with a gold border. All have "Customize This Package" magenta button.
7. **Client Love Wall** — Masonry grid of small testimonial cards with different background colors (variations of soft magenta and gold tints). Each has a quote, name, event type. e.g., "'Our daughter's wedding was beyond anything we imagined.' — Rumana Chowdhury, Gulshan"
8. **Footer** — Dark background with confetti-like scattered gold dots. Three columns: company info (Banani, Dhaka), services list, social media (Instagram featured prominently with recent event grid). "Still dreaming? Let's talk." with gold contact button.

## ✨ Animations & Interactions
- Page Load: The diagonal ribbon SVG animates — it unfurls from top to bottom as if real fabric is being pulled. Hero text slides in from right. Photo on left scales from 1.1 to 1.0 (settling effect).
- Scroll Behavior: Event type cards rotate in from sides (alternating left/right). Portfolio photos slide in with parallax at different speeds. Process steps trace the SVG path progressively on scroll. Testimonial cards pop in randomly.
- Hover States: Event cards tilt with CSS perspective (3D). Portfolio photos zoom 1.08x with brightness boost. Package cards elevate with magenta glow shadow. Nav links get gold underline.
- Micro-interactions: Gold confetti particles drift subtly in the footer background. Package "Customize" buttons have a shimmer animation on hover. The ribbon SVG sways slightly on mouse move.

## 🧩 Key Components
1. **Diagonal split hero with SVG ribbon** — CSS clip-path diagonal with animated SVG gold ribbon divider
2. **3D tilting event category cards** — CSS perspective transforms on hover
3. **Curved process path** — SVG curved line with scroll-traced magenta dots
4. **Pricing cards with highlight tier** — Center card scaled larger with gold border treatment
5. **Confetti particle footer** — CSS animated gold dots drifting in footer background

## 📱 Responsive Strategy
- Mobile (768px): Diagonal hero split becomes stacked (image on top, text below) with the ribbon becoming a horizontal gold line. Event type cards go to 2x2 grid. Portfolio becomes a swipeable carousel. Package cards stack vertically with highlighted one on top.
- Tablet (1024px): Diagonal split reduces angle to 6°. Event cards stay in row but smaller. Portfolio shows 2.5 images at a time.
- Script font size reduces to 40px on mobile for readability. All gold accents maintain visibility on smaller screens.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
