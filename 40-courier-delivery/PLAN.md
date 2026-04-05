# Courier & Delivery Service — Design Plan

## 🎯 Client Profile
- **Industry**: Courier & Parcel Delivery, E-Commerce Logistics
- **Target Audience**: E-commerce sellers, small business owners (22-45) who need reliable package delivery across Bangladesh, plus individual users sending parcels
- **Business Goal of This Landing Page**: Generate business accounts signups and individual parcel bookings through a tracking/booking interface
- **BD Market Context**: Bangladesh's e-commerce boom (Daraz, Evaly era, F-commerce explosion) created massive demand for reliable last-mile delivery. Pathao Courier, Steadfast, RedX, and Paperfly dominate, but service quality varies wildly. Trust and tracking transparency are key differentiators.
- **International Appeal**: FedEx or DHL level professionalism with the accessibility and simplicity of a modern app. Clean, efficient, trustworthy — the visual language of "your package is in expert hands."

## 🎨 Visual Identity

### Aesthetic Direction
"Precision logistics — the clean efficiency of a well-organized warehouse. Every visual element communicates speed, reliability, and the satisfying certainty that your package will arrive exactly when promised"

### Color System
- Primary: #4361EE — Royal Blue (the color of trust, security, and institutional reliability — exactly what you want in a company handling your valuables. A deeper, more authoritative blue than tech blues.)
- Secondary: #F72585 — Express Pink (a bold, energetic accent for express delivery options and urgent CTAs — impossible to miss)
- Accent: #4CC9F0 — Tracking Cyan (light, informational blue used for tracking states, progress bars, and positive confirmations)
- Background: #F8F9FA — Clean White (the absolute cleanest white — like a fresh delivery box)
- Text: #212529 — Ink Black (heavy, confident, no-ambiguity text)
- Rationale: Royal blue establishes institutional trust — essential for a courier service that handles money-on-delivery and valuable parcels. Express pink creates urgency for premium services. Tracking cyan adds a informational layer for status updates.

### Typography
- Display Font: Titillium Web — An Italian academic typeface with sharp geometry and forward-leaning energy. It feels fast — like a package in transit. Widely used in logistics and automotive for its blend of technical precision and speed.
- Body Font: Barlow — A slightly condensed grotesque with excellent readability. Its slightly industrial character suits logistics content — rate tables, tracking info, and service descriptions.
- Font Size Scale: Hero headline 48px, subheadline 16px, body 15px, tracking number 24px monospace, rate prices 32px

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"The hero IS the booking interface itself — a live-looking parcel tracking/booking widget dominates the top section. Users see a tracking number input ('Enter tracking ID: SWF-2024-DHK-003847') with a 'Track' button, and below it a mini booking form: 'From [Dhaka] To [Chittagong], Weight [2kg], Type [Standard/Express]'. The background is a subtle animated conveyor belt pattern — packages moving left to right."

## 🗂️ Page Sections (in order)
1. **Navbar** — White with royal blue accents. Logo: box icon with speed lines + "SwiftParcel" in Titillium Web. Links: Services, Rates, Track, Business, Support. Two actions: "Track Parcel" (blue outline) + "Book Now" (blue solid). Sticky with shadow.
2. **Hero** — Light background with subtle animated conveyor belt pattern (packages moving right). Center: large booking/tracking widget. Tab toggle: "Track" | "Book". Track tab: tracking number input + Track button. Book tab: From/To city selectors + Weight + Standard/Express toggle + "Get Quote →" button. Below widget: "200,000+ parcels delivered monthly. 64 districts covered."
3. **Why SwiftParcel** — Four stat cards in a row: "64 Districts" (map icon), "99.2% On-Time" (clock icon), "Cash on Delivery Available" (money icon), "Real-Time Tracking" (GPS icon). Each with a bold number and brief description.
4. **Services** — Three service tiers as large cards: "Standard (2-3 days, from ৳60)" with blue header, "Express (Next Day, from ৳120)" with pink header, "Same Day Dhaka (Within 6 hours, from ৳150)" with gradient header. Each lists: weight limits, coverage area, included features.
5. **Rate Calculator** — Interactive: select "From" city, "To" city, enter weight. Results show: Standard price, Express price, Same Day price (if applicable). "Prices include ৳10,000 insurance. COD fee: 1% of collected amount." Clear, tabular display.
6. **For Business** — Royal blue background, white text section: "Send 100+ Parcels/Month? Get Business Rates." Benefits: "Dedicated account manager", "API integration for your website", "Bulk pickup scheduling", "Custom COD settlement (weekly/bi-weekly)". "Open Business Account" button. Below: logos of e-commerce partners.
7. **How It Works** — Four vertical steps: "1. Book Online or Call 09666-SWIFT → 2. We Pickup from Your Location → 3. Track in Real-Time → 4. Delivered with SMS Confirmation." Each step has a simple illustration and timeline indicator.
8. **Coverage Map** — Full-width Bangladesh map SVG showing coverage: all 64 districts marked with dots. Hub cities (Dhaka, Chittagong, Rajshahi, Sylhet, Khulna, Barisal) as larger dots with labels. "Next-day service in all divisional cities."
9. **Testimonials** — Two cards: "'We ship 500+ orders daily through SwiftParcel. Their API integration with our Shopify store was seamless.' — Nadia Chowdhury, Founder, StyleBD" and "'The COD settlement is always on time. That's rare in Bangladesh.' — Tanvir Ahmed, Owner, GadgetHut.com.bd."
10. **CTA Section** — Light blue section: "Start Shipping Today." Two paths: "For Personal → Book a Parcel" (blue button) and "For Business → Open Free Account" (pink button). "Questions? Call 09666-SWIFT or WhatsApp us."
11. **Footer** — White footer with blue text. Columns: Services, Business, Company, Support. "SwiftParcel — Bangladesh's Most Reliable Delivery Partner. 📦" Hotline, email, social icons. "BTRC Licensed | Trade License #DSCC-2019-28374."

## ✨ Animations & Interactions
- Page Load: Conveyor belt animation starts. Booking widget slides down from top. Stat numbers count up. Tracking input cursor blinks.
- Scroll Behavior: Stat cards fly in from bottom with stagger. Service tier cards rise. Rate calculator sliding in. Coverage map dots appear district by district. Steps reveal top to bottom.
- Hover States: Service tier cards lift with shadow deepening. Coverage map districts show name tooltip on hover. Business partner logos colorize. Rate calculator inputs highlight blue.
- Micro-interactions: Track button shows loading spinner then "Package found!" confirmation. Weight input has increment/decrement buttons. Package icons on conveyor belt vary (different sizes/colors). Service tier "Express" badge pulses pink.

## 🧩 Key Components
1. **Dual-mode booking/tracking widget** — Tabbed interface with track + book functionality as the hero centerpiece
2. **Interactive rate calculator** — From/to/weight inputs with live multi-tier pricing
3. **Animated conveyor belt background** — Subtle CSS animation of packages moving horizontally
4. **Bangladesh coverage map** — SVG map with 64 district markers and hub city highlights
5. **Service tier comparison cards** — Three-tier pricing cards with feature lists

## 📱 Responsive Strategy
- Mobile (768px): Booking widget takes full width with tabs stacked. Conveyor animation hides. Stats stack 2x2. Service tiers stack vertically. Rate calculator full-width. Coverage map scrollable/zoomable.
- Tablet (1024px): Widget stays centered with conveyor. Stats in single row. Service tiers side by side.
- "Book Now" becomes sticky bottom bar on mobile. Rate calculator becomes a simplified inline form. Map has pinch-to-zoom on touch devices.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
