# Pharmacy Delivery — Design Plan

## 🎯 Client Profile
- **Industry**: Online Pharmacy & Medicine Delivery
- **Target Audience**: Urban families in Dhaka, Chittagong, and Sylhet who need convenient medicine delivery; elderly patients managing chronic conditions with recurring prescriptions; busy professionals who can't visit pharmacies during work hours
- **Business Goal of This Landing Page**: Get users to upload a prescription or search for medicine to place their first order
- **BD Market Context**: Bangladesh's pharmacy market is massive but fragmented. Most people still walk to local pharmacies. Online delivery is nascent but growing — COVID accelerated it. Counterfeit medicine is a real concern, so trust signals are critical.
- **International Appeal**: The clean efficiency of Capsule (US) or PharmEasy (India) — fast, trustworthy, health-tech credibility with human warmth

## 🎨 Visual Identity

### Aesthetic Direction
"Fresh, trustworthy, and fast — a clean green pharmacy counter turned into a digital experience with delivery speed as the hero"

### Color System
- Primary: #38B000 — Vivid Green (universal pharmacy green — health, freshness, natural healing. Brighter than typical pharmacy green to feel modern and digital)
- Secondary: #F0FFF0 — Honeydew (the lightest green tint, creates sections that feel clean and healthy)
- Accent: #FF6700 — Delivery Orange (urgency and speed, used for delivery-related CTAs and timers)
- Background: #FFFFFF — Clean White (pharmaceutical purity, clinical cleanliness)
- Text: #1C2833 — Dark Charcoal (professional, serious — important for medicine information)
- Rationale: Green is the universal pharmacy color — it communicates health, natural wellness, and safety. The vivid shade keeps it from looking dated. Orange accent for delivery CTAs creates urgency without anxiety, perfect for "Order Now" and delivery timers.

### Typography
- Display Font: Quicksand — Rounded geometric sans-serif with a soft, friendly personality. Its gentle curves feel safe and approachable — important for healthcare. Nothing intimidating about ordering medicine.
- Body Font: Mulish — A clean sans-serif with slightly rounded terminals that complements Quicksand's softness while maintaining excellent readability for medicine names and dosage information.
- Font Size Scale: Hero headline 54px, subheadline 20px, body 16px, CTA 15px bold

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"An illustrated hero scene showing a delivery rider on a bike zooming past Dhaka landmarks (Hatirjheel bridge, National Parliament) with medicine packages floating above — the entire illustration is line-art on white and the rider has a continuous CSS path animation moving from left to right on scroll"

## 🗂️ Page Sections (in order)
1. **Navbar** — White with green bottom accent line. Logo left (pill capsule icon + wordmark in green). Links: Medicines, Upload Prescription, Track Order, Help. "Order Now" orange button right. Green search bar underneath full-width: "Search medicines, health products..." Sticky (both bars).
2. **Hero** — Custom illustrated scene: Dhaka city landmarks in line-art (light gray), delivery rider animated moving left-to-right, floating medicine packages with plus signs. Overlaid text left-aligned: "Your Medicines, Delivered in 30 Minutes." Below: two action blocks side-by-side: "Upload Prescription" (green, with camera icon) and "Search Medicine" (orange outline, with search icon).
3. **How It Works** — Four steps inline: "Upload Prescription or Search" → "Pharmacist Verifies" → "Rider Dispatched" → "Delivered to Your Door". Each step has a circular icon with green dotted line connecting them. Step 2 emphasizes safety: "Licensed pharmacist reviews every order."
4. **Popular Categories** — Scrollable row of circular category buttons: Fever & Pain, Diabetes, Heart & BP, Vitamins, Baby Care, Skin Care, Personal Hygiene, First Aid. Each has a small icon and item count.
5. **Featured Medicines** — Grid of 6 product cards: Medicine name (e.g., "Napa Extra 500mg"), manufacturer, pack size, price (৳12/strip), "Add to Cart" green button, and delivery estimate ("Delivery in ~30 min"). Cards have a clean, minimal design.
6. **Trust & Safety** — Full-width green-tinted section with four trust points: "100% Genuine Medicines" (DGDA verified), "Licensed Pharmacists", "Cold Chain Delivery" (for sensitive meds), "Easy Returns within 7 Days". Each with a shield/check icon.
7. **Customer Reviews** — Three side-by-side review cards with star ratings, review text, and customer name with verified badge. e.g., "'My mother's diabetes medication arrives every month without fail. Lifesaver.' — Farida Begum, Mirpur-10 ⭐⭐⭐⭐⭐"
8. **Footer** — White background, green top border. Columns: Company + DGDA license info, Categories, Support (track order, refund, FAQs), Download app (badges + QR). Bottom: "Licensed by Directorate General of Drug Administration, Govt. of Bangladesh"

## ✨ Animations & Interactions
- Page Load: Delivery rider illustration begins animating from left side. Medicine packages float up with slight bounce. Headline fades in with the search bar sliding down into position. Hero CTAs pop in with stagger.
- Scroll Behavior: How-It-Works dots connect with drawing animation as user scrolls (green line traces path). Category circles bounce in. Product cards slide up in staggered grid animation.
- Hover States: Product cards gain green left border + shadow lift. Category circles scale with background fill. Trust icons pulse gently. "Add to Cart" buttons shift to darker green.
- Micro-interactions: Search bar has a typing cursor animation and placeholder text cycles between "Search Napa...", "Search Metformin...", "Search Vitamin C...". Upload prescription area has a drag-drop hover effect. Cart count badge bounces when updated.

## 🧩 Key Components
1. **Animated delivery illustration** — SVG line-art city scene with CSS path-animated delivery rider
2. **Prescription upload area** — Drag-and-drop zone with camera integration for mobile phone photos
3. **Medicine product cards** — Clean cards with pricing, dosage, and instant add-to-cart
4. **Cycling search placeholder** — Auto-rotating placeholder text showing popular medicine searches
5. **Step connector animation** — Green dotted line traces between How-It-Works steps on scroll

## 📱 Responsive Strategy
- Mobile (768px): Illustration simplified to rider only (no city landmarks). Search bar becomes TOP priority — full-width and sticky. Hero CTAs stack vertically (Upload on top). Categories become horizontally scrollable strip. Product grid goes 2-column.
- Tablet (1024px): Full illustration visible. Product grid stays 3-column. Categories show 5.5 items before scroll.
- Upload prescription is always one-tap accessible on mobile (floating action button option). Delivery estimate badge visible on all product cards.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
