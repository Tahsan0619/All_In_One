# Fitness & Gym — Design Plan

## 🎯 Client Profile
- **Industry**: Fitness Center, Gymnasium & Personal Training
- **Target Audience**: Health-conscious young adults (20-35) in Dhaka and Chittagong — both men and women — seeking structured fitness programs, body transformation, and a motivating gym community
- **Business Goal of This Landing Page**: Convert visitors into trial membership signups (7-day free pass) or personal training package purchases
- **BD Market Context**: The fitness industry in Bangladesh is booming with youth culture embracing gym life, CrossFit, and structured training. Most gym websites are basic and don't showcase the experience. A high-energy website captures the premium gym-goer.
- **International Appeal**: The visual intensity of Equinox or Barry's Bootcamp — cinematic athlete photography, aggressive typography, and a design that makes you want to work out immediately

## 🎨 Visual Identity

### Aesthetic Direction
"Raw athletic intensity on dark steel — every pixel should pump iron and the design should feel like walking into the gym at 5 AM with heavy bass playing"

### Color System
- Primary: #FF4500 — Flame Orange-Red (adrenaline, power, intensity — the color of fire and personal records being shattered)
- Secondary: #1A1A1A — Matte Black (the dark gym floor, heavy weights, serious atmosphere)
- Accent: #FFFFFF — Pure White (high-contrast text that cuts through the dark like gym spotlights)
- Background: #0D0D0D — Gym Dark (near-black that makes flame accents pop aggressively)
- Text: #F0F0F0 — Bright White (maximum contrast, maximum impact on dark)
- Rationale: Flame orange on black is the most aggressive, high-energy color combination for fitness. It triggers adrenaline and urgency. The monochrome dark palette with single color accent is a design choice borrowed from performance athletic brands. No soft colors — this page should make your heart rate spike.

### Typography
- Display Font: Teko — A condensed, angular display font with sharp edges and vertical energy. It looks like it belongs on gym walls and motivational posters. Every headline feels like a battle cry.
- Body Font: Fira Sans — A Mozilla-designed humanist sans-serif with excellent readability and a slightly technical personality. Balances Teko's aggression with clean information delivery for class schedules and pricing.
- Font Size Scale: Hero headline 96px (oversized, compressed), subheadline 20px, body 16px, CTA 16px uppercase bold tracking 3px

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"A full-bleed black-and-white hero photo of an athlete mid-lift, with kinetic text that responds to scroll — as you scroll down, the headline 'NO LIMITS' splits apart character by character, revealing a flame-orange subheadline underneath. The image has a subtle CSS grain texture for cinematic feel."

## 🗂️ Page Sections (in order)
1. **Navbar** — Transparent, minimal. Logo left (flame icon + wordmark in orange), only 3 links (Programs, Pricing, Trainers). "START FREE TRIAL" flame orange button right with thick border, uppercase. On scroll: solid black bar. Aggressive, no-nonsense.
2. **Hero** — Full-viewport B&W photo of athlete mid-deadlift with film grain overlay. Centered headline "NO LIMITS" in Teko 96px. On scroll, letters split apart revealing orange text "YOUR TRANSFORMATION STARTS TODAY." Below: "Get 7 Days Free" orange CTA. Scroll indicator: pulsing down arrow.
3. **Programs** — Four large cards in a row on dark background: "Strength Training", "HIIT & CrossFit", "Yoga & Flexibility", "Personal Training". Each card has a dramatic photo background with dark overlay, program name in Teko, and class count ("24 classes/week"). Cards lift and brighten on hover.
4. **Transformation Gallery** — Before/after photo pairs in a horizontal scroll. Each pair shows member name, duration, and result (e.g., "Tanvir Hassan — 12 Weeks — Lost 18kg"). Photos have a dramatic split-screen effect with a flame orange divider line.
5. **Trainers** — Grid of 4 trainers on dark background: high-contrast photos with overlay info. Name (e.g., "Shakib Rahman, CSCS"), specialty, certifications. Photos are B&W, gain flame orange duotone on hover.
6. **Pricing** — Three dark cards with orange top border: "Day Pass ৳500", "Monthly ৳4,000", "Annual ৳36,000 (৳3,000/mo)". Feature list for each. Annual card highlighted (BEST VALUE badge in orange). "Join Now" button on each.
7. **Gym Tour** — Full-width photo strip of gym facilities: weight room, cardio zone, boxing area, changing rooms, supplement bar. Photos auto-scroll with pause on hover.
8. **Footer** — Pure black. Logo centered on top. Location: Gulshan-2, Dhaka. Hours: 5 AM - 11 PM. Phone. Instagram prominently featured. "EXCUSES DON'T BURN CALORIES." flame text above footer links.

## ✨ Animations & Interactions
- Page Load: Hero image fades in from black. "NO LIMITS" letters slam down from above (each letter drops individually). Film grain overlay activates. CTA pulses with orange glow.
- Scroll Behavior: Headline text splits apart letter by letter based on scroll position. Program cards alternate sliding in from left and right. Before/after slider triggers on scroll entry. Pricing cards flip in from bottom.
- Hover States: Program cards brighten (overlay lightens) and scale 1.03x. Trainer photos go from B&W to orange duotone. Price cards glow with orange border. CTA buttons pulse.
- Micro-interactions: Film grain on hero is continuous CSS animation. Before/after divider line pulses. Gym tour photos have a subtle slow zoom on auto-scroll. "BEST VALUE" badge rotates slightly on hover.

## 🧩 Key Components
1. **Scroll-splitting kinetic headline** — Text that splits apart on scroll to reveal secondary content
2. **Before/after transformation slider** — Split-screen photo comparison with draggable divider
3. **Film grain hero overlay** — CSS noise texture animation for cinematic B&W photography
4. **Trainer cards with duotone hover** — Grayscale to orange duotone CSS filter transition
5. **Pricing cards with value badge** — Dark cards with highlighted "best value" treatment and feature comparison

## 📱 Responsive Strategy
- Mobile (768px): Hero headline drops to 64px. Text-splitting animation simplified to a fade transition. Program cards stack full-width. Before/after becomes single column (before on top, after below). Pricing stacks vertically with Annual first.
- Tablet (1024px): Program cards go 2x2. Trainer grid 2x2. Pricing stays 3-in-row but tighter.
- Orange CTA becomes a fixed bottom bar on mobile. All dark backgrounds maintained for immersion.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
