# Travel Agency — Design Plan

## 🎯 Client Profile
- **Industry**: Travel Agency, Tour Packages & Holiday Planning
- **Target Audience**: Middle-class and upper-middle-class Bangladeshis (25-50) looking for domestic trips (Cox's Bazar, Bandarban, Sundarbans, Sylhet) and international packages (Thailand, Malaysia, Maldives, Turkey, Dubai, Umrah); also NRBs planning Bangladesh trips
- **Business Goal of This Landing Page**: Generate tour package bookings and consultation requests for custom itineraries
- **BD Market Context**: Bangladesh's domestic tourism exploded post-COVID. Cox's Bazar is the #1 destination, Bandarban's eco-tourism is growing, and international packages to SE Asia, Middle East, and Turkey are massively popular. Hajj/Umrah packages are a huge market segment.
- **International Appeal**: The visual warmth of Intrepid Travel or G Adventures — aspirational destination photography that makes you want to pack immediately, combined with the trustworthiness of a licensed travel agent

## 🎨 Visual Identity

### Aesthetic Direction
"Wanderlust awakened — the moment when a sunset photo makes you open a new browser tab and search for flights. Every element should give the viewer travel fever — expansive horizons, warm golden light, and the promise of adventure"

### Color System
- Primary: #06D6A0 — Tropical Green (the color of Bandarban hills, Maldives lagoons, and Thai forests — fresh, adventurous, and universally associated with paradise destinations)
- Secondary: #FFD60A — Sunset Gold (warm, aspirational — the golden hour light that makes every destination look magical)
- Accent: #EF476F — Passion Pink (for urgent deals, limited offers, and emotional CTAs — "Book Before It's Gone!")
- Background: #FFFDF7 — Sand White (the color of a beach at noon — warm, inviting, natural)
- Text: #264653 — Deep Teal (rich, readable, complementary to the tropical green without being harsh black)
- Rationale: Tropical green instantly evokes lush destinations — it's calming yet exciting. Sunset gold adds warmth and aspiration. Together they create a palette that feels like a vacation has already begun.

### Typography
- Display Font: Righteous — A bold, retro-modern display font with swooping curves that feel adventurous and fun. Its personality says "travel is an exciting experience" not "travel is a transaction." The single-stroke forms have a road-trip, vintage-poster vibe.
- Body Font: Cabin — A humanist sans-serif with a slight warmth. It reads well at body sizes and has a friendly, approachable character perfect for trip descriptions, itineraries, and pricing.
- Font Size Scale: Hero headline 56px, destination names 36px, body 15px, price 42px, deal countdown 48px

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"A full-screen destination carousel fills the hero — but instead of a typical slider, each destination is a postcards-style card that slides in from the right and fans out overlapping the previous one (like someone spreading postcards on a table). Each postcard shows: destination photo, name, price, and duration. The active postcard is largest with a subtle white border frame. Auto-rotates with manual swipe."

## 🗂️ Page Sections (in order)
1. **Navbar** — Transparent over hero, becomes white on scroll. Logo: compass icon + "NomadBD" in Righteous, tropical green. Links: Destinations, Packages, Umrah, About, Blog. "Plan My Trip" green button + phone icon "Call: 01700-NOMAD". Sticky.
2. **Hero** — Full-viewport destination postcard carousel. Five postcards fanning from right: Cox's Bazar (beach sunset), Bandarban (hill + cloud), Sundarbans (tiger in mangrove), Maldives (overwater villa), Thailand (temple + beach). Each postcard: photo, destination name in Righteous, "From ৳8,999 | 3N/4D". Below carousel: "Where Will You Go Next?" + search bar: "[Destination] [Month] [Budget] → Search Packages".
3. **Popular Packages** — Grid of 6 package cards (3x2): "Cox's Bazar Premium 3N — ৳12,999/person", "Bandarban Adventure 2N — ৳8,999/person", "Sundarbans Wildlife 2N — ৳15,999/person", "Thailand 5N — ৳45,999/person", "Maldives 4N — ৳89,999/person", "Turkey 7N — ৳1,29,999/person". Each card: destination photo, name, price, duration, brief inclusions (✈️ ✅ 🏨 🍽️ icons), "View Details" button.
4. **Flash Deal** — Full-width golden section with countdown: "⏰ Flash Deal: Cox's Bazar Sea Pearl Resort 3N/4D — ৳9,999 (was ৳14,999) — Ends in 2D 14H 33M". Passion pink "Book Now" button. "Only 12 spots left!" urgency text.
5. **Why NomadBD** — Four trust cards: "TOAB Licensed Agent" (certificate icon), "2,500+ Happy Travelers" (star icon), "Best Price Guarantee" (shield icon), "24/7 Trip Support" (headset icon). Each with brief description.
6. **Umrah Packages** — Separate green-tinted section: "Umrah 2024-2025 Packages — All-Inclusive from ৳1,85,000". Three tiers: "Economy (3-star hotels, Makkah + Madinah)", "Standard (4-star)", "Premium (5-star, Al Haram view)". Includes: visa, flights, hotel, transport, guide. "Book Consultation" button.
7. **Destination Gallery** — Masonry grid of travel photos with overlay captions: Sajek Valley, Saint Martin Island, Rangamati, Kuakata, plus international shots. Tapping/clicking a photo opens a brief destination guide.
8. **Testimonials** — Two traveler cards with photos: "'The Bandarban trip was perfectly organized. The resort in Nilgiri was breathtaking!' — Rafia Sultana, traveled Dec 2023" + star rating. "'Our Turkey group tour was flawless. NomadBD handled everything.' — Shahriar & family."
9. **CTA Section** — Tropical green section: "Can't find the perfect trip? We'll build one for you." "Get Custom Itinerary →" white button. Below: "Or WhatsApp us at 01700-NOMAD with your dream trip."
10. **Footer** — White footer: columns for Domestic Tours, International Tours, Umrah, Company. "NomadBD — Licensed by TOAB (Tour Operators Association of Bangladesh). Trade License #DSCC-2017-44521." Social icons. Office address: "House 42, Road 3, Dhanmondi, Dhaka 1205."

## ✨ Animations & Interactions
- Page Load: First postcard slides in and fills screen. Others fan in behind it with 200ms stagger. Search bar fades up. Nav appears transparent.
- Scroll Behavior: Package cards pop up with stagger. Flash deal countdown ticks live. Trust cards slide in from bottom. Umrah section reveals with a subtle left-slide. Gallery images load with masonry cascade.
- Hover States: Package cards lift and show shadow, price highlights in green. Postcards in carousel scale slightly on hover. Gallery images zoom slightly with overlay text appearing. Trust icons rotate subtly.
- Micro-interactions: Countdown timer ticks every second with digit flip animation. "Only X spots left" number decrements periodically. Search bar destination input shows autocomplete dropdown. Postcard transitions have a slight rotation (2-3°) for natural postcard feel.

## 🧩 Key Components
1. **Postcard-style destination carousel** — Fanning postcard cards with destination photos, prices, and durations
2. **Trip search bar** — Destination + month + budget search interface
3. **Flash deal countdown** — Live countdown timer with urgency indicators
4. **Package comparison cards** — Tiered package cards with inclusion icons
5. **Destination gallery masonry** — Photo grid with overlay info and click-to-expand

## 📱 Responsive Strategy
- Mobile (768px): Postcard carousel becomes single-card swipeable slider. Search bar stacks fields vertically. Package grid goes 2-column then 1. Flash deal becomes sticky banner. Umrah tiers stack. Gallery becomes 2-column.
- Tablet (1024px): Postcards show 3 fanned. Packages in 3-column. Search bar horizontal.
- "Plan My Trip" becomes bottom sticky bar on mobile. Phone number is click-to-call on mobile. Gallery photos open in full-screen lightbox on tap.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
