# Fashion & Clothing — Design Plan

## 🎯 Client Profile
- **Industry**: Premium Fashion, Clothing Brand & Lifestyle
- **Target Audience**: Style-conscious women and men aged 22-40 in Dhaka's upper-middle class — seeking modern Bangladeshi fashion (fusion of western and traditional), curated collections, and premium quality fabrics
- **Business Goal of This Landing Page**: Drive shoppers to browse the latest collection and make their first purchase, or sign up for the VIP early-access list
- **BD Market Context**: Bangladeshi fashion brands (Aarong, Cats Eye, Yellow) have loyal followings, but the online experience rarely matches the boutique quality. A fashion website with editorial-level design captures the premium segment that shops at Bashundhara City and Jamuna Future Park.
- **International Appeal**: The editorial sophistication of Net-a-Porter or COS — where the website is a lookbook, not a product catalog. Fashion photography and whitespace do all the talking.

## 🎨 Visual Identity

### Aesthetic Direction
"Dark editorial luxury — a digital fashion magazine where every scroll reveals a new editorial spread and the clothes are the absolute heroes"

### Color System
- Primary: #C9A96E — Champagne Gold (luxury without pretension, textile warmth, the color of raw silk and premium thread)
- Secondary: #1A1A1A — Noir (the ultimate fashion backdrop — every designer uses black for a reason)
- Accent: #F5F5F5 — Bright Ivory (clean high-contrast for buttons and text on dark backgrounds)
- Background: #0F0F0F — Deep Black (editorial dark that makes gold and product colors pop)
- Text: #E5E5E5 — Soft White (legible without the harshness of pure white on dark)
- Rationale: Gold on black is the language of luxury fashion — it says exclusivity, premium quality, and editorial taste. The dark background makes product photography the star. No competing colors — let the clothes provide the color.

### Typography
- Display Font: Italiana — A super-elegant, thin serif with art deco proportions and extreme vertical contrast. It looks like Vogue's editorial type — refined, aspirational, and unmistakably high-fashion.
- Body Font: Cormorant — A beautiful Garamond-inspired serif with high contrast and elegant curves. Using a serif for body text is a deliberate fashion editorial choice — magazines use serifs, not sans-serifs.
- Font Size Scale: Hero headline 72px, subheadline 18px (wide tracking), body 16px, CTA 12px uppercase tracking 5px

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"A full-screen editorial fashion photograph fills the viewport with a single model in a stunning outfit against a minimalist backdrop. Absolutely no UI visible on first load except a tiny brand name in the corner and a slow-appearing, whisper-thin 'Scroll to explore' line at the bottom — the fashion image IS the entire experience. Hovering triggers a subtle gold shimmer that traces the outline of the garment."

## 🗂️ Page Sections (in order)
1. **Navbar** — Initially hidden (only brand name corner visible). On scroll: ultra-minimal — brand name left in thin gold, three links right ("Collection", "Lookbook", "Stores") in small caps, shopping bag icon far right. No background, floating text. Gold underline on hover.
2. **Hero** — Full-viewport single fashion editorial photograph. Model wearing hero piece. Brand name bottom-left in 11px gold uppercase. "Scroll to explore" text at bottom with animated thin line. Zero distraction. On hover over the garment: thin gold outline shimmer traces the clothing. Slow Ken Burns zoom.
3. **New Collection** — Four large product images arranged in an editorial asymmetric grid (one tall, two medium, one wide). Each image on hover reveals: product name (e.g., "Silk Fusion Saree — Monsoon Edit"), price (৳12,500), and "Shop" link. Images are full-bleed with no padding.
4. **Lookbook** — Horizontal scroll of editorial spreads — each "page" is a full-width fashion photograph with the look name and a "Shop This Look" gold link. Designed like flipping through a fashion magazine. 6-8 looks.
5. **The Craft** — Centered text block on black: "Every thread tells a story." Below: three side-by-side behind-the-scenes photos (fabric weaving, block printing, hand embroidery) shot in warm tones. One-line captions about craft heritage in Bangladesh.
6. **Featured In** — A quiet row of press logos (Daily Star, Fashion Fusion BD, Dhaka Tribune Style) in gold monochrome. Simple, understated validation.
7. **VIP Access** — Dark section with gold border. "Be First to See New Collections." Email input with gold border and "Join VIP" gold button. "Already 12,000+ style insiders."
8. **Footer** — Black background. Left: brand name + Dhaka boutique address (Gulshan-2, Road 103). Center: store hours + phone. Right: Instagram icon (prominently, with "Follow the collection" text) + Facebook. Thin gold separator. "Crafted in Bangladesh with love."

## ✨ Animations & Interactions
- Page Load: Fashion photo fades in from black over 2 seconds. Brand name subtly appears 1s later. "Scroll to explore" text fades in at 3s with the line beginning its slow pulse. Pure cinema.
- Scroll Behavior: Navbar appears after first viewport scroll. Collection grid items reveal with stagger from different directions. Lookbook has horizontal scroll momentum. Craft photos fade in sequentially giving them a documentary feel.
- Hover States: Collection items: dark overlay dissolves to reveal product info with gold text. Lookbook pages brighten slightly with "Shop Look" sliding in from bottom. VIP email input glows gold. Everything subtle and luxurious.
- Micro-interactions: Hero garment outline shimmer on hover (thin gold line animation tracing shape). Lookbook has page-turn momentum on swipe/scroll. Shopping bag icon has a subtle bounce when items are implied. Press logos subtly increase opacity on hover.

## 🧩 Key Components
1. **Full-screen editorial hero with garment shimmer** — Zero-UI hero photo with gold outline trace on hover
2. **Asymmetric product editorial grid** — Non-uniform fashion photography grid with hover-reveal details
3. **Horizontal lookbook scroller** — Magazine-style spread viewer with momentum scroll
4. **Craft heritage photo triptych** — Three behind-the-scenes production photos with stories
5. **VIP email capture with gold styling** — Premium-feeling newsletter signup with styled input

## 📱 Responsive Strategy
- Mobile (768px): Hero photo crops to vertical portrait orientation. Collection grid goes single column (full-width images). Lookbook becomes a swipeable card stack. Craft section stacks vertically. Navbar burger icon in gold, full-screen black overlay menu.
- Tablet (1024px): Collection grid maintains asymmetry but with 2 columns. Lookbook shows 1 spread at a time with peek.
- All fashion photography is high-quality and responsive — different crops for different viewports. Gold CTA visible at all sizes.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
