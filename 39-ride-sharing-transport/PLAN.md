# Ride-Sharing & Transport — Design Plan

## 🎯 Client Profile
- **Industry**: Ride-Sharing & Transportation Platform
- **Target Audience**: Urban commuters (18-45) in Dhaka, Chittagong, and Sylhet who need affordable, reliable daily transport — plus drivers/riders (20-40) looking to earn with their vehicles
- **Business Goal of This Landing Page**: Drive app downloads (both rider and driver apps) and sign up new drivers with incentive campaigns
- **BD Market Context**: Dhaka's traffic is legendary — 21 million people in a city designed for 6 million. Ride-sharing (Pathao, Uber, Obhai) has transformed mobility. New platforms must compete on price, coverage, and driver incentives.
- **International Appeal**: Clean, utility-focused design like Grab or Gojek — the app itself should feel like a natural extension of the city. Warm, accessible, and community-driven.

## 🎨 Visual Identity

### Aesthetic Direction
"Street-level energy — the warm buzz of a Dhaka evening when the city lights come on and everyone's in motion. Yellow taxis, headlights, and the organized chaos of a city that never stops moving"

### Color System
- Primary: #FFBE0B — Taxi Yellow (the universal color of transportation — warm, visible, attention-grabbing. It says 'ride' before you read a word)
- Secondary: #2D2D2D — Asphalt Dark (road-colored sections that ground the bright yellow)
- Accent: #14B8A6 — Go Teal (the traffic signal for 'go' — used for driver-focused CTAs and success states)
- Background: #FFFDF5 — Warm White (slightly warm to complement the yellow without feeling sterile)
- Text: #1A1A1A — Road Black (maximum readability for a utility-focused app)
- Rationale: Taxi yellow is the most recognizable transportation color globally. It demands attention, feels energetic and accessible, and works equally well for rider and driver audiences. Teal accent separates the two user journeys.

### Typography
- Display Font: Exo 2 — A contemporary geometric sans-serif with a technological feel and rounded friendliness. It balances "modern tech platform" with "approachable for everyone" — perfect for a ride-sharing brand that serves rickshaw drivers and corporate executives alike.
- Body Font: Nunito Sans — Rounded terminals make it friendly and approachable, while its proportions maintain professionalism. Great for instructions, pricing, and driver FAQs.
- Font Size Scale: Hero headline 48px, subheadline 16px, body 15px, price/fare 36px, app store badges 14px

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"An illustrated bird's-eye-view map of Dhaka (simplified, stylized) fills the hero background. An animated route line draws itself from Mirpur to Motijheel, showing a car icon moving along the path. As the car moves, fare calculation animates: '12.3 km — ৳145 — 28 min'. A pin drops at the destination with a satisfying bounce. Two app download buttons sit below the map."

## 🗂️ Page Sections (in order)
1. **Navbar** — White bar with yellow bottom accent line (2px). Logo: car icon + "GoRide" in Exo 2 bold yellow. Links: Ride, Drive, Business, Safety, Help. Two buttons: "Download App" (yellow) and "Become a Driver" (teal outline). Sticky with shadow on scroll.
2. **Hero** — Full-width illustrated Dhaka map (simplified SVG — major roads, river, landmarks as icons). Animated route line draws from Mirpur → Farmgate → Motijheel. Car icon travels the route. Fare ticker shows: "12.3 km — ৳145 — ETA 28 min". Below map: "Get There Faster. Pay Less." in Exo 2 + two CTA buttons: "Ride Now" (yellow) + "Drive & Earn" (teal). App Store + Play Store badges.
3. **How It Works (Rider)** — Three-step horizontal: "1. Set Your Pickup — Drop a pin or type an address" → "2. Choose Your Ride — Bike ৳5/km, Car ৳12/km, CNG ৳8/km" → "3. Arrive Safe — Tracked ride with SOS button". Each step has a cheerful illustration.
4. **Fare Comparison** — Interactive fare calculator: "From [Dhanmondi] to [Gulshan]" dropdowns. Shows: "GoRide: ৳120" vs "Traditional CNG: ৳200" vs "Bus: ৳30 (but 90 min)". Yellow highlight on GoRide's row. "Save up to 40% on CNGs."
5. **For Drivers** — Teal-accented section: "Earn ৳25,000-40,000/month driving with GoRide." Three benefit cards: "Flexible Hours" (clock icon), "Weekly Payments via bKash" (phone icon), "Insurance Coverage" (shield icon). "Start Driving Today" teal button. Below: "10,000+ active drivers in Dhaka."
6. **Safety Features** — Dark (asphalt) section: "Your Safety, Our Priority." Four features in a grid: "Real-Time GPS Tracking", "SOS Emergency Button", "Ride Sharing with Family", "Verified Drivers (NID + Background Check)". Each with a line-art icon.
7. **City Coverage** — Map showing coverage zones: "Currently Live in Dhaka (full), Chittagong (expanding), Sylhet (coming soon)". Color-coded zones. "New areas launching monthly."
8. **Testimonials** — Two cards on warm white: "'GoRide is how I get to my garment factory job every morning. ৳60 instead of ৳150 by CNG.' — Fatema Begum, Saver" and "'I earn ৳35,000/month driving part-time after my day job.' — Robiul Islam, GoRide Driver, Uttara."
9. **App Download CTA** — Yellow section: large phone mockup showing the app interface + "Download GoRide and start saving on every ride." App Store + Play Store buttons large. QR code for direct download.
10. **Footer** — Dark asphalt footer. Columns: Ride, Drive, Company, Legal. "GoRide — Moving Bangladesh Forward 🚗" + social icons. Emergency helpline number: "Hotline: 09666-GORIDE."

## ✨ Animations & Interactions
- Page Load: Map draws itself (SVG path animation). Route line animates. Car icon moves along path. Fare ticker counts up to final value. CTAs bounce in.
- Scroll Behavior: How-it-works steps reveal left to right. Fare calculator animates comparison bars. Driver benefits cards rise. Safety features fade in. Coverage map zones fill with color.
- Hover States: Ride type options (Bike/Car/CNG) show fare preview on hover. Driver benefit cards lift. Safety features brighten. Fare calculator inputs highlight yellow.
- Micro-interactions: Car icon on map has subtle bounce at destination. Fare numbers have odometer-style counting. QR code has subtle pulse. Coverage zone "coming soon" areas have gentle pulse animation.

## 🧩 Key Components
1. **Animated SVG route map** — Illustrated Dhaka map with animated route line and moving car icon
2. **Interactive fare calculator** — Origin/destination selector with live fare comparison
3. **Ride type selector** — Bike/Car/CNG option cards with fare per km display
4. **Driver earnings display** — Income range with benefit cards
5. **Coverage zone map** — Color-coded city coverage with expansion status

## 📱 Responsive Strategy
- Mobile (768px): Hero map becomes smaller with route animation simplified. How-it-works becomes vertical steps. Fare calculator stacks origin/destination. Driver section stacks. App download section: phone mockup hides, QR hides, buttons go full-width.
- Tablet (1024px): Map stays full-width but smaller. How-it-works horizontal. Fare calculator side by side.
- App download buttons become sticky bottom bar on mobile (the most critical CTA). Map interaction uses touch gestures.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
