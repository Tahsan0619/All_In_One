# Property Listings — Design Plan

## 🎯 Client Profile
- **Industry**: Property Listing Portal & Marketplace
- **Target Audience**: Renters (22-40) searching for apartments in Dhaka, property owners listing their units, and corporate HR teams finding employee housing — both furnished and unfurnished
- **Business Goal of This Landing Page**: Get users to search and browse listings, or list their own property. Dual marketplace conversion.
- **BD Market Context**: Property hunting in Dhaka is painful — scattered Facebook groups, unreliable brokers, and outdated listing sites. A clean, Zillow-like portal with verified listings and honest photos transforms the experience.
- **International Appeal**: The streamlined efficiency of Zillow, Rightmove, or 99.co — data-rich, search-first, trustworthy property discovery

## 🎨 Visual Identity

### Aesthetic Direction
"Structured urban clarity — a property portal that brings order to Dhaka's chaotic rental market with clean data design and photographic trust"

### Color System
- Primary: #4A6FA5 — Steel Blue (calm authority, structure, and reliability — a trustworthy portal color that's distinctly different from typical real estate green)
- Secondary: #F2F6FA — Cloud White (cool, spacious, architectural light backgrounds)
- Accent: #FF7E33 — Vibrant Coral (warm attention-grabber for listing CTAs and premium badges)
- Background: #FFFFFF — Pure White (marketplace clarity and openness)
- Text: #1E2D3D — Navy Ink (deep, structured, data-friendly readability)
- Rationale: Steel blue conveys structure and trustworthiness — essential for a marketplace handling people's biggest financial decisions. Coral accent adds warmth and urgency for listing actions without the corporate coldness.

### Typography
- Display Font: Vollkorn — A robust, slightly condensed serif with strong presence. Its confident weight says "authoritative platform" while its slight organic edge prevents feeling robotic. Trust and warmth combined.
- Body Font: Noto Sans — Google's universal sans-serif with excellent legibility and comprehensive character support (including Bengali). Perfect for address details, pricing, and property specifications.
- Font Size Scale: Hero headline 52px, subheadline 20px, body 15px, CTA 14px semi-bold

### Theme
- [x] Light  [ ] Dark  [x] Mixed (subtle dark sections for featured listings)

### Unique Visual Hook
"A search-dominant hero — the entire hero is a massive search interface overlaying a softly blurred Dhaka skyline silhouette. The search has: Area selector (multi-select chips: Dhanmondi, Gulshan, Banani, Uttara...), Property Type tabs (Apartment, House, Office, Sublet), Budget Range dual slider, and Bedrooms selector. Below: instant result count updates as you adjust filters ('Showing 247 properties')."

## 🗂️ Page Sections (in order)
1. **Navbar** — White with steel-blue bottom line. Logo left (grid icon + "BasaKhuji" বাসাখুঁজি). Links: Rent, Buy, List Property, Agents. "List Free" coral button right. Login/Register links. Sticky.
2. **Hero** — Blurred Dhaka skyline photo as background. Foreground: massive search widget with area chips (toggleable: Dhanmondi ✓, Gulshan, Banani ✓, etc.), type tabs, dual-handle budget slider (৳8K-৳80K/mo for rent), bedroom selector (Studio, 1BHK, 2BHK, 3BHK+). Live counter: "247 properties match". "Search" steel-blue large button. Below: "Or browse by area →"
3. **Featured Listings** — Horizontal scroll of premium listing cards: property photo carousel (3 dots), price (৳25,000/month), brief details (3 bed, 2 bath, 1,350 sqft), location (Banani Road 12), "Verified ✓" steel-blue badge, "Contact Owner" coral button. 6 listings.
4. **Browse by Area** — Grid of 6 area cards: Dhanmondi (photo + "450+ listings, Avg ৳22K/mo"), Gulshan, Banani, Uttara, Mirpur, Mohammadpur. Each shows area photo, listing count, and average rent. Cards have subtle gradient overlays.
5. **How To List** — Three steps for property owners: "1. Create Account", "2. Upload Photos & Details", "3. Get Tenant Inquiries". Simple icons, brief text. CTA: "List Your Property Free" coral button. Emphasized: "No commission. No hidden fees."
6. **Why Use BasaKhuji** — Four comparison columns: "Verified Listings" (we visit every property), "Real Photos" (no stock photos policy), "Direct Contact" (no middleman), "Neighbourhood Data" (school, hospital, transport info). Steel blue icons.
7. **Recently Added** — 4x2 grid of latest listings: compact cards with photo, price, bedrooms, location, time posted ("Added 2 hours ago"). "View All Listings" link at bottom.
8. **Footer** — White, steel blue top border. Four columns: About + office address, Popular Areas (top locations linked), For Owners (list, promote, pricing), Support (help, report fake listing, contact). "Trusted by 50,000+ Dhaka renters."

## ✨ Animations & Interactions
- Page Load: Skyline photo blurs in. Search widget assembles — chips pop in, slider loads with smooth animation, counter starts at "0" and counts up to actual total over 1 second.
- Scroll Behavior: Featured listings slide in from right. Area cards stagger-reveal. How-To steps animate sequentially. Recent listings cascade in from bottom.
- Hover States: Listing cards show photo slideshow (auto-advance through 3 photos). Area cards darken with "Browse" text appearing. Recent listings elevate with coral border accent.
- Micro-interactions: Budget slider updates counter in real-time. Area chips toggle with bounce animation. Bedroom selector buttons have a satisfying click state. "Verified" badge has a subtle shine animation.

## 🧩 Key Components
1. **Advanced search hero with live counter** — Multi-filter search with real-time matching count
2. **Property listing cards with photo carousel** — Mini slideshows in each card
3. **Area browser with market data** — Neighborhood cards with listing counts and average pricing
4. **Property owner listing flow** — Three-step process for listing with zero-commission messaging
5. **Budget range dual slider** — Visual dual-handle slider with formatted price tooltips

## 📱 Responsive Strategy
- Mobile (768px): Search hero simplifies to sequential filter dropdowns (not all visible at once). Featured listings become full-width swipeable cards. Area grid goes 2-column. Recent listings go 1-column.
- Tablet (1024px): Search stays full. Featured shows 2.5 listings. Area grid stays 3-column.
- Search is always accessible (sticky search bar after hero). "List Property" CTA remains prominent.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
