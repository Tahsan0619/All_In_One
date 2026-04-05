# Real Estate Agency — Design Plan

## 🎯 Client Profile
- **Industry**: Real Estate Brokerage, Property Sales & Investment
- **Target Audience**: First-time homebuyers (28-40) in Dhaka looking for apartments, NRBs (Non-Resident Bangladeshis) investing in Dhaka/Chittagong properties from abroad, and real estate investors seeking commercial plots and premium projects
- **Business Goal of This Landing Page**: Generate property inquiry leads and schedule property viewing appointments
- **BD Market Context**: Dhaka's real estate market is massive but opaque — trust is the biggest issue. Most agencies have poor websites that look scammy. A polished, transparent, data-rich website immediately builds credibility in a trust-scarce industry.
- **International Appeal**: The clean sophistication of Compass or Sotheby's International Realty — where property searching feels premium, trustworthy, and effortless

## 🎨 Visual Identity

### Aesthetic Direction
"Clean premium clarity with urban sophistication — a real estate platform that feels like the penthouse view of Dhaka's skyline, not a classified ad"

### Color System
- Primary: #1A5F7A — Deep Ocean Teal (trustworthy, premium, refreshingly different from the typical real estate blue or green)
- Secondary: #F0F4F8 — Blueprint Frost (a cool, architectural neutral for content areas — clean and spacious)
- Accent: #FF8C00 — Sunset Amber (warm, inviting, action-oriented — the color of golden-hour property photography)
- Background: #FFFFFF — Pure White (openness, space, cleanliness — key values in home-selling)
- Text: #1A2C38 — Deep Charcoal Teal (dark enough for readability, teal-tinted for brand cohesion)
- Rationale: Deep ocean teal is unique in real estate (most competitors use royal blue or green). It conveys depth, trust, and premium quality. Sunset amber for CTAs evokes the aspirational feeling of viewing a property at golden hour.

### Typography
- Display Font: Fraunces — An old-style soft serif with optical sizing and distinctive personality. Its warm, confident letterforms feel like a premium real estate firm that values tradition but embraces modern design. Headline-worthy without being stuffy.
- Body Font: Outfit — A clean, modern variable-font sans-serif. Its geometric simplicity handles property details, addresses, and pricing cleanly. Wide and open for easy scanning.
- Font Size Scale: Hero headline 54px, subheadline 20px, body 16px, CTA 15px semi-bold

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"A hero section built around a map visualization — a stylized Dhaka city map with glowing teal dots marking available properties. The map is interactive: hovering a dot shows a mini property card (photo, price, size). A large search bar overlays the map: 'Find Your Dream Property in Dhaka'. The search includes location, type (apartment/plot/commercial), and budget filters."

## 🗂️ Page Sections (in order)
1. **Navbar** — White with subtle bottom border. Logo left (building icon + "DhakaNest" in Fraunces). Links: Buy, Rent, Projects, NRB Corner, About. "List Your Property" teal outline button + "Contact Agent" sunset amber button right. Sticky.
2. **Hero** — Stylized Dhaka map (Gulshan, Dhanmondi, Uttara, Banani, Mirpur highlighted) with teal glowing dots for properties. Interactive hover reveals mini cards. Overlaying search bar: Location dropdown, Type (Apartment/Plot/Office/Penthouse), Budget range slider (৳20L - ৳5Cr), "Search" amber button. Headline: "Your Next Home Awaits."
3. **Featured Properties** — Grid of 4 large property cards: property photo (wide-angle apartment shot), title ("3BHK Luxury Apartment"), location badge (Gulshan-2), price (৳1.85 Cr), size (1,650 sqft), bedrooms/bathrooms icons, "View Details" teal button. Cards elevate on hover.
4. **NRB Investment Corner** — Dedicated section: "Investing from Abroad? We've Got You Covered." Four services: Legal Documentation, Virtual Property Tours, Bank Loan Assistance, Post-Purchase Management. Each with icon and description. Sunset amber CTA: "Schedule NRB Consultation (Free)."
5. **Neighborhoods** — Horizontal scroll of neighborhood cards: Gulshan (luxury, ৳Cr range), Dhanmondi (family, academic area), Uttara (growing, affordable), Banani (urban professional), Bashundhara (modern developments). Each card: area photo, brief character description, average price range.
6. **Why DhakaNest** — Four trust columns: "RAJUK Verified Listings Only", "Zero Hidden Costs", "360° Virtual Tours", "24/7 Agent Support". Each with icon that draws itself on scroll. Teal accents.
7. **Success Stories** — Two large testimonial blocks: one homebuyer ("We found our dream Gulshan apartment in just 2 weeks" — Kamal & Shanta, Gulshan-2), one NRB investor ("Invested from London with zero hassle" — Rashid Ahmed, UK). Photos + quotes.
8. **Footer** — White, teal top border. Four columns: Company (Uttara office + Gulshan office), Quick Links, NRB Support (UK/US/ME phone numbers), Newsletter ("Get new listings weekly") with amber signup. "REHAB Member | RAJUK Verified Agency"

## ✨ Animations & Interactions
- Page Load: Map dots pulse in sequentially across Dhaka (like a city waking up). Search bar slides down into position. Blue dots glow steadily once loaded.
- Scroll Behavior: Property cards slide up with stagger. NRB services fade in from left. Neighborhood cards scroll with momentum. Trust column icons draw themselves with SVG stroke animation.
- Hover States: Map dots expand, showing mini property cards with smooth popup animation. Property cards elevate with shadow + teal top border appears. Neighborhood cards darken with "Explore" button appearing. Trust icons pulse.
- Micro-interactions: Budget slider has a smooth tooltip showing formatted price (৳1.5 Cr). Property card photos have a subtle Ken Burns zoom. Map has a gentle float animation. Search dropdown has smooth expand/collapse.

## 🧩 Key Components
1. **Interactive Dhaka property map** — Stylized SVG map with hoverable property markers
2. **Multi-filter property search bar** — Location, type, budget search with visual slider
3. **NRB investment consultation section** — Dedicated overseas investor lead generation
4. **Neighborhood guide carousel** — Area profiles with pricing and character descriptions
5. **Property listing cards** — Rich cards with photo, specs, price, and size details

## 📱 Responsive Strategy
- Mobile (768px): Map view replaced by a list view with "Switch to Map" toggle. Search bar filters stack vertically or become a tappable filter bar. Properties go 1-column full-width with swipeable photos. NRB section stacks.
- Tablet (1024px): Map stays but with larger touch targets. Properties go 2-column. Neighborhoods show 2.5 cards before scroll.
- Agent contact and search are always accessible. NRB phone numbers are click-to-call.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
