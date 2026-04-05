# Coworking Space — Design Plan

## 🎯 Client Profile
- **Industry**: Shared Office Space, Coworking & Startup Ecosystem
- **Target Audience**: Freelancers, startups (2-10 person teams), remote workers, and small agencies in Dhaka looking for flexible workspace solutions — primarily age 22-38, tech-savvy
- **Business Goal of This Landing Page**: Get visitors to book a free tour or sign up for a day pass trial
- **BD Market Context**: Dhaka's startup ecosystem is growing — with more IT freelancers, agency teams, and remote workers than ever. Coworking is shifting from novelty to necessity, but most spaces look the same online.
- **International Appeal**: The design energy of WeWork's early branding meets the warmth and community feel of a local creative hub — vibrant, modern, aspirational

## 🎨 Visual Identity

### Aesthetic Direction
"Warm industrial creativity — exposed brick energy meets golden-hour optimism and startup hustle"

### Color System
- Primary: #F4A261 — Warm Amber (friendly, energetic, inviting — like warm lighting in a creative space)
- Secondary: #264653 — Deep Teal (grounding, professional, provides the industrial contrast)
- Accent: #E76F51 — Terracotta Pop (a warm accent for CTAs and highlights, feels handcrafted)
- Background: #FFFDF7 — Warm White (slightly yellow-tinted white that feels warm, not sterile)
- Text: #2D3436 — Soft Black (slightly warm-toned for a friendlier reading experience)
- Rationale: Coworking spaces thrive on warmth and community. Amber feels like golden hour sunlight streaming through industrial windows. Deep teal grounds the warmth and adds sophistication. Together they say "creative but serious."

### Typography
- Display Font: Bebas Neue — A tall, condensed all-caps sans-serif that screams urban energy and startup culture. It looks great oversized on walls and on screen.
- Body Font: Figtree — A modern, open geometric sans-serif with friendly rounded terminals. Highly legible and feels approachable — perfect for community-oriented content.
- Font Size Scale: Hero headline 84px, subheadline 20px, body 16px, CTA 15px bold uppercase

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"A panoramic photo of the coworking space fills the hero, and as you scroll, floating membership cards fan out from the right side like a hand of playing cards — each card shows a plan (Day Pass, Hot Desk, Dedicated, Private Office) with a tilt effect"

## 🗂️ Page Sections (in order)
1. **Navbar** — Solid warm white, amber logo left (bold wordmark), links center (Spaces, Plans, Community, Events). "Book a Tour" terracotta button right with subtle shadow. On scroll, gains a warm tinted drop shadow.
2. **Hero** — Wide panoramic photograph of the coworking interior (natural light, plants, people working). Overlaid: large Bebas Neue headline "Where Dhaka Builds The Future." Below: brief subline and two CTAs side-by-side: "Book Free Tour" (terracotta) and "See Plans" (teal outline). Right side: floating membership cards that parallax on scroll.
3. **Space Gallery** — Horizontal scroll strip of space photos: Hot Desk area, Private Offices, Meeting Rooms, Event Space, Chill Zone, Rooftop. Each photo has a small amber tag label. Smooth scroll with momentum.
4. **Membership Plans** — Four cards in a row with tilt hover: "Day Pass ৳500/day", "Hot Desk ৳6,000/mo", "Dedicated Desk ৳12,000/mo", "Private Office ৳25,000+/mo". Each lists amenities with checkmarks. Feature comparison with amber checkmarks.
5. **Amenities** — Icon grid (3x3): High-Speed WiFi, 24/7 Access, Free Coffee & Tea, Meeting Rooms, Printing, Mail Handling, Nap Pods, Event Space, Bike Parking. Each icon has a subtle background circle that fills with amber on hover.
6. **Community** — Alternating image-text blocks showcasing community: "Meet Our Members" (grid of member photos + one-liners), "Weekly Events" (workshop schedule), "Startup Success" (featured startups that grew here, e.g., "DataSoft started at Desk 14 — now they're a 40-person team").
7. **Location** — Full-width map section showing Banani, Dhaka location with a custom amber pin. Address, transit directions, nearby landmarks. Photo of the building exterior.
8. **Footer** — Warm white background, teal accents. Three columns: Address + hours, Quick links, Social media (Instagram, LinkedIn) + newsletter signup. "See you tomorrow? ☕" tagline.

## ✨ Animations & Interactions
- Page Load: Hero photo scales from 1.05 to 1.0 (settling). Headline letters animate in from bottom one-by-one. Floating membership cards slide in from right with stagger.
- Scroll Behavior: Membership cards fan out as user scrolls. Space gallery has smooth horizontal scroll on vertical scroll in that section. Amenity icons bounce in with spring animation on scroll entry.
- Hover States: Membership cards tilt with 3D perspective (mouse-follow). Amenity circles fill with amber. Gallery photos zoom slightly with title overlay appearing. CTAs darken with slight scale.
- Micro-interactions: Coffee cup icon in footer subtly steams (CSS animation). Membership card selected state has an amber glow ring. Day/month toggle on plans has a smooth slider animation.

## 🧩 Key Components
1. **Floating membership plan cards** — Fanned layout with 3D tilt on hover
2. **Horizontal space gallery strip** — Smooth momentum scroll with amber tag labels
3. **Amenity icon grid with fill animation** — Circle icons that fill with color on hover/scroll
4. **Community member photo mosaic** — Rounded square photos with name tooltips
5. **Interactive day/month pricing toggle** — Animated switch that updates all plan prices simultaneously

## 📱 Responsive Strategy
- Mobile (768px): Hero simplified — photo with overlay text, no floating cards (cards appear in plans section instead). Gallery becomes swipeable carousel. Plans stack vertically with horizontal scroll option. Amenity grid goes 3x3 to 2-column.
- Tablet (1024px): Floating cards show 2 visible with horizontal scroll. Gallery shows 2.5 images. Plans show all 4 in a grid.
- Booking CTA becomes a fixed bottom bar on mobile with "Book Tour" button always visible.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
