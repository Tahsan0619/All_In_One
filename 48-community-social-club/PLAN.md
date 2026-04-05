# Community / Social Club — Design Plan

## 🎯 Client Profile
- **Industry**: Community Organization, Social Club & Cultural Hub
- **Target Audience**: Young professionals, creatives, and community-minded individuals (22-40) in Dhaka looking for networking events, workshops, cultural programs, and a sense of belonging; also corporates and brands looking to sponsor community events
- **Business Goal of This Landing Page**: Drive event RSVPs, membership signups, and community engagement; attract sponsors for events
- **BD Market Context**: Dhaka's young creative class is booming but fragmented — coders at meetups, artists at galleries, musicians at jam sessions, entrepreneurs at pitch events. There's a growing need for a unified community hub that brings diverse creatives together. Spaces like EMK Center, Bengal Foundation, and Dhaka Comedy Cellar show the appetite.
- **International Appeal**: The community energy of WeWork events or Soho House — inclusive, curated, aspirational. A space where interesting people meet, share ideas, and build things together. The visual language should feel warm, diverse, and alive with human connection.

## 🎨 Visual Identity

### Aesthetic Direction
"Living community — the warm buzz of a rooftop event in Dhanmondi where strangers become collaborators over chai and conversation. Every visual element captures human connection, shared experiences, and the electric feeling of a room full of passionate people"

### Color System
- Primary: #FF8C42 — Community Orange (the color of warmth, gathering, and the golden hour light of Dhaka's rooftop events — approachable, inclusive, and energizing without being aggressive)
- Secondary: #264653 — Deep Teal (grounding, sophisticated contrast — for headers, dark sections, and text-heavy areas. Prevents the orange from feeling too casual)
- Accent: #E9C46A — Warm Gold (the color of community awards, spotlights, and celebration — used for highlights, featured events, and membership benefits)
- Background: #FFF8F0 — Warm Cream (the color of a cafe wall — welcoming, organic, and warm enough to feel like a gathering space)
- Text: #2D3436 — Charcoal (warm dark — approachable and readable without the coldness of pure black)
- Rationale: Orange is the universal color of community and warmth — it's the fire people gather around. Deep teal provides sophistication, signaling this isn't just a casual meetup group but a curated community. Gold adds celebration. The palette says "come as you are, leave inspired."

### Typography
- Display Font: Overpass — An open-source, highway-signage-inspired sans-serif with incredible clarity and a democratic, accessible feel. Its public infrastructure origins make it perfect for a community organization — it literally reads as "for everyone." Clean, neutral, and supremely legible.
- Body Font: Mulish — A minimalist sans-serif with a friendly, rounded character. It handles event descriptions, member bios, and practical information (times, locations) with warmth and clarity.
- Font Size Scale: Hero headline 48px, event titles 28px, section headers 32px, body 16px, date/time 14px uppercase, member count 56px

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"The hero features a large event calendar masonry — not a traditional calendar grid, but a mosaic of upcoming event cards in different sizes (big featured event, smaller regular events) arranged like a Pinterest board. Each card shows: event photo, name, date, and 'X spots left' badge. The cards are tinted with community orange and member profile photo circles cluster along the bottom of the hero. A large headline reads: 'Where Dhaka Comes Together — 48 Events This Month'. Members-only events have a gold border badge."

## 🗂️ Page Sections (in order)
1. **Navbar** — Warm cream with orange accents. Logo: two overlapping speech bubble circles + "The Dhaka Collective" in Overpass. Links: Events, Membership, Spaces, About, Blog. "Join the Collective" orange button + "Member Login" text link. Sticky.
2. **Hero** — Large event calendar mosaic: featured event large card (e.g., "Dhaka Design Week — Feb 15-17, Shilpakala Academy — Free for Members"), surrounded by smaller event cards ("Startup Pitch Night — Feb 8", "Photography Walk: Old Dhaka — Feb 10", "Chai & Code — Every Saturday", "Stand-Up Night — Feb 22"). Each card: photo, title, date, spots remaining. Member photo circles clustered at bottom. Headline: "Where Dhaka Comes Together — 48 Events This Month."
3. **Upcoming Events** — Grid of 6 event cards sorted by date: each with event photo, title, date/time, location, "X of 50 spots remaining" progress bar, and "RSVP" orange button. Tags: "Free", "Members Only 🌟", "Workshop", "Social". Filter tabs: "All | This Week | Workshops | Social | Members Only".
4. **Membership** — Two-tier membership cards on dark teal: "Community (Free — Access to public events, newsletter, online forum)" and "Collective Member ৳499/month — Priority event access, members-only events, co-working space access, 1:1 networking matching, member directory." Gold border on Collective. "Join Free" / "Become a Member" buttons respectifully. "2,400+ community members and counting."
5. **Spaces** — We have two community spaces: "The Rooftop — Dhanmondi. Open-air event space for 80 people. Available for events, screenings, and gatherings." (photo of decorated rooftop) and "The Workshop — Banani. Co-working space + workshop room for 30. Whiteboards, projector, high-speed WiFi." (photo of bright workspace). "Book a Space" link.
6. **Community Highlights** — Photo mosaic from recent events with overlaid captions: "Dhaka Comedy Night — 120 attendees 🎤", "Women in Tech Panel — sold out!", "Chai & Code Saturday — 45 regulars ☕". Photos show diverse groups of real people laughing, talking, collaborating.
7. **Member Spotlight** — Three member profile cards: "Ayesha Siddique — UX Designer at Grameenphone. 'The Collective introduced me to my co-founder. We launched our startup last month.'" + circular photo + social links. Brief, genuine, showing community impact.
8. **For Sponsors & Partners** — Brief dark teal section: "Partner With The Dhaka Collective." "Our events reach 5,000+ engaged professionals monthly. Sponsorship packages from ৳15,000/event." "Download Sponsor Deck (PDF)" + "Email partnerships@dhakacollective.com." Existing sponsors: Grameenphone, Uber Eats, Bengal Boi.
9. **Newsletter** — Warm cream section: "Stay in the Loop — Get our weekly email with event roundups, community stories, and exclusive member offers." Email input + "Subscribe" orange button. "Join 8,000+ subscribers."
10. **Footer** — Dark teal footer with cream text. Columns: Events, Membership, Spaces, About. "The Dhaka Collective — Building Community Since 2020. 🧡" Social icons (Facebook Group, Instagram, LinkedIn). Office: "The Rooftop, House 34, Road 4, Dhanmondi, Dhaka 1205."

## ✨ Animations & Interactions
- Page Load: Event cards in hero masonry cascade in with stagger (top-left to bottom-right). Member photo circles pop in at bottom. Headline fades up. Featured event card glows briefly with orange border.
- Scroll Behavior: Upcoming event cards pop up with stagger. Membership cards rise. Space photos zoom slightly on scroll. Community photos cascade in masonry style. Member spotlights slide in.
- Hover States: Event cards lift with shadow and "RSVP" button highlights orange. Membership cards show detailed benefits list (expand). Space photos brighten. Community photos show full caption. Sponsor logos colorize.
- Micro-interactions: "X spots remaining" number decrements on page visit (creating social proof urgency). RSVP button shows "✓ Going!" on click with confetti burst. Filter tabs slide active underline. Email signup shows success check. "Members Only" gold badge has subtle shimmer.

## 🧩 Key Components
1. **Event calendar masonry** — Pinterest-style event card grid with size variation
2. **RSVP-enabled event cards** — Event cards with spots counter and one-click RSVP
3. **Dual-tier membership cards** — Free vs paid comparison with feature lists
4. **Community photo mosaic** — Event photography grid with overlay captions
5. **Member spotlight profiles** — Circular photo + bio cards showing community impact

## 📱 Responsive Strategy
- Mobile (768px): Event masonry becomes single-column feed sorted by date. Featured event stays large. Filter tabs become scrollable chips. Membership stacks. Spaces stack. Community photos 2-column. Member spotlights scroll horizontal.
- Tablet (1024px): Masonry 2-column. Events 2-column. Spaces side by side.
- "Join" becomes sticky bottom bar on mobile. Event RSVP uses native share sheet for calendar add. Filter tabs are swipeable. Email signup full-width at bottom.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
