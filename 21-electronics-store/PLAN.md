# Electronics Store — Design Plan

## 🎯 Client Profile
- **Industry**: Consumer Electronics, Gadgets & Tech Retail
- **Target Audience**: Tech enthusiasts (18-35) in Dhaka, Chittagong, and Sylhet who research gadgets online before buying; working professionals upgrading laptops/phones; gamers seeking peripherals; and small businesses procuring IT equipment
- **Business Goal of This Landing Page**: Drive product browsing and add-to-cart conversions, or EMI inquiry submissions for high-value items
- **BD Market Context**: Electronics retail in Bangladesh is huge but fragmented between physical stores (Multiplan Center, IDB Bhaban) and online platforms. A sleek, trustworthy e-commerce presence with EMI options captures a massive market.
- **International Appeal**: The product-obsessed design of Apple.com meets the functionality of Best Buy — hero products are showcased like art, with seamless product discovery

## 🎨 Visual Identity

### Aesthetic Direction
"Dark tech showcase with electric accents — every product sits on a pedestal of dark glass, lit with precision like a museum exhibit"

### Color System
- Primary: #00A8E8 — Electric Sky Blue (technology, innovation, screens — the glow of a new device powering on)
- Secondary: #16213E — Dark Tech Navy (deep, premium backdrop for product photography)
- Accent: #FFD60A — Signal Yellow (attention-grabbing for deals, discounts, and CTAs — urgent without being aggressive)
- Background: #0B0E14 — OLED Black (the darkest possible background — makes product screens glow)
- Text: #ECF0F1 — Clean Silver (tech-neutral, easy on the eyes for product specs and descriptions)
- Rationale: Sky blue is the universal tech color — it glows on dark backgrounds like a screen in a dark room. OLED black mimics the display devices being sold. Yellow accent creates urgency for deals and "Buy Now" actions, proven to increase click-through in e-commerce.

### Typography
- Display Font: Rajdhani — An angular, semi-condensed display font with sharp terminals that feel like circuit board traces. Technical, future-facing, and distinctly digital — perfect for electronics branding.
- Body Font: Fira Sans — Mozilla's humanist sans-serif that was literally made for the tech world. Excellent for spec sheets, descriptions, and pricing.
- Font Size Scale: Hero headline 64px, subheadline 20px, body 15px, CTA 14px bold uppercase

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"The hero features a single flagship product (e.g., the latest smartphone) floating at a dramatic 15-degree angle on the dark background, with a subtle blue glow emanating from behind it. Spec highlights orbit around the product like a tech HUD display — screen size, camera MP, battery life — each appearing with a typing animation."

## 🗂️ Page Sections (in order)
1. **Navbar** — Solid dark navy. Logo left (lightning bolt icon + "ByteZone" in Rajdhani). Links: Smartphones, Laptops, Accessories, Deals. Search bar center (glass morphism style). Cart icon with count badge (yellow). "Today's Deals" yellow button. Sticky.
2. **Hero** — Single floating product at 15-degree angle with blue backlight glow. Spec HUD labels orbit: "108MP Camera", "6.7" AMOLED", "5000mAh". Headline left: "The Future in Your Hands." Price in bold: "৳89,990" with "12 Month EMI: ৳7,500/mo" below. Two CTAs: "Buy Now" (yellow) and "Compare Models" (blue outline).
3. **Flash Deals** — Timer-based deals section with horizontal scroll. Each deal card: product image on dark background, product name, original price (strikethrough), deal price, discount % badge (yellow), countdown timer. "⚡ Flash Deals — Ends in 4:32:17." Cards have blue glow on hover.
4. **Popular Categories** — Six large category tiles in 2x3 grid: Smartphones, Laptops & Desktops, Audio & Earbuds, Gaming, Smart Home, Accessories. Each tile has a product photo, category name, product count, and subtle hover zoom.
5. **Featured Products** — 4-column product grid (8 products): each card has product image, name (e.g., "Samsung Galaxy S25 Ultra"), key spec highlight, price, rating (4.5★), "Add to Cart" blue button. Cards have dark background with subtle border glow on hover.
6. **Why Buy from ByteZone** — Four trust pillars horizontal: "Genuine Products Only", "0% EMI Available", "7-Day Easy Return", "Free Delivery in Dhaka". Each with tech-styled icon and brief text. Dark background with blue accent lines.
7. **Top Brands** — Logo strip of brands: Samsung, Apple, Xiaomi, Realme, HP, Lenovo, Dell, Sony, JBL. Logos in silver monochrome, brightening to color on hover. Auto-scrolling marquee.
8. **Footer** — Dark navy background. Four columns: About (Elephant Road showroom + Dhanmondi outlet), Categories, Customer Service (warranty, return, track order), Payment partners (bKash, Nagad, Visa, EMI partners). "Authorized dealer: Samsung, Apple, Xiaomi." Yellow newsletter signup.

## ✨ Animations & Interactions
- Page Load: Product floats up from bottom center with rotation settling at 15 degrees. Blue backglow pulses once then stabilizes. HUD spec labels type themselves one by one with 0.5s stagger. Price appears with a slight scale-up.
- Scroll Behavior: Deal cards slide in from right with stagger. Category tiles scale up from 0.9. Products fade up in grid pattern. Trust pillars slide in from bottom.
- Hover States: Product cards glow with sky-blue border and elevate. Deal cards brighten timer and show "Quick Add" button. Category tiles zoom product image. Brand logos colorize. "Add to Cart" buttons shift to yellow.
- Micro-interactions: Flash deal timer ticks every second with digit flip animation. Cart badge bounces when "Add to Cart" is clicked. Product images have subtle float animation (gentle up-down). Search bar has auto-suggest dropdown animation.

## 🧩 Key Components
1. **3D-angled product hero with HUD specs** — Floating product with orbiting specification labels
2. **Flash deals countdown carousel** — Timer-based deal cards with live countdown per product
3. **Product card with quick-add** — E-commerce cards with rating, price, EMI, and instant cart button
4. **Glass morphism search bar** — Frosted glass styled search with auto-suggest dropdown
5. **Brand logo marquee with colorize** — Auto-scrolling brand strip with monochrome-to-color hover

## 📱 Responsive Strategy
- Mobile (768px): Hero product goes straight-on (no angle) with stacked specs below. Flash deals become a full-width swipeable carousel. Category grid goes 2-column. Product grid goes 2-column. Search bar moves to full-width below navbar.
- Tablet (1024px): Hero keeps angle but at reduced size. Products go 3-column. Categories stay 2x3.
- Cart icon and search always accessible. Flash deal timer is sticky as a notification bar on mobile.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
