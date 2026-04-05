# Restaurant & Fine Dining — Design Plan

## 🎯 Client Profile
- **Industry**: Fine Dining Restaurant & Premium Culinary Experience
- **Target Audience**: Affluent professionals and couples (30-55) in Dhaka seeking special dining experiences — anniversary dinners, corporate entertaining, and weekend fine dining; food connoisseurs and international expats
- **Business Goal of This Landing Page**: Drive table reservations and private dining event inquiries
- **BD Market Context**: Dhaka's fine dining scene is evolving beyond hotel restaurants to standalone experiences. Competition with places like Izumi, La Terrazza, and Mainland China means digital presence must match the cuisine quality. Instagram drives discovery but a website seals the booking.
- **International Appeal**: The moody elegance of Michelin-star restaurant websites like The French Laundry or Noma — where the website is itself an experience, building anticipation for the meal

## 🎨 Visual Identity

### Aesthetic Direction
"Moody culinary theater on a dark stage — the design should feel like dimmed restaurant lighting where every dish glows as the star performer"

### Color System
- Primary: #8B0A1A — Burgundy Wine (the color of aged wine, velvet curtains, and luxury dining — deep, rich, intoxicating)
- Secondary: #1A1110 — Dark Mahogany (near-black with red warmth — mimics the dark wood of fine dining interiors)
- Accent: #D4AF37 — 24K Gold (the gleam of fine cutlery, champagne, and premium presentation)
- Background: #0E0B0B — Intimate Dark (the very darkest warm background — like a candle-lit room)
- Text: #F0E6D8 — Warm Cream (soft and warm on eyes, like candlelight on linen tablecloth)
- Rationale: Burgundy is universally associated with wine, fine dining, and indulgence. Dark backgrounds mimic the intimate lighting of upscale restaurants — food photography glows on this canvas. Gold elevates everything to a premium tier.

### Typography
- Display Font: Cinzel — A classicist display font inspired by Roman inscriptions. Its tall, thin capitals are the typography of luxury — engraved on silverware, printed on leather menus, etched in stone. Pure elegance.
- Body Font: Cormorant — A refined Garamond-inspired serif with high contrast. Its graceful forms feel like the typeface of a fine dining menu — literary, sophisticated, and worthy of the cuisine.
- Font Size Scale: Hero headline 60px, subheadline 16px (wide letter-spacing 6px), body 17px, CTA 12px uppercase tracking 4px

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"The hero is elegant simplicity — centered text on a dark background that reads like a formal invitation. Below the text, a single stunning dish photograph slowly fades up from darkness, dramatically lit from one side like a Rembrandt painting. No UI clutter — just text, food, beauty. The page below the fold reveals more, but the hero is pure theater."

## 🗂️ Page Sections (in order)
1. **Navbar** — Transparent, ultra-minimal. Restaurant name in Cinzel gold left. Only three links in gold small-caps: "Menu", "Reserve", "Private Dining". No button — the links ARE the navigation. On scroll: semi-transparent dark with blur backdrop.
2. **Hero** — Centered: restaurant name in Cinzel at 60px, gold. Below: tagline in 16px wide-tracked uppercase "AN EXPERIENCE FOR THE SENSES". Then silence (generous whitespace). Then: a single food photograph fades up from pure darkness — a signature dish, dramatically side-lit. Below the photo: "Reserve Your Table" gold CTA. The simplicity IS the luxury.
3. **The Menu (Highlights)** — Three course categories in a vertical layout: "Starters" (3 dishes listed), "Mains" (4 dishes), "Desserts" (3 dishes). Each dish: name in Cinzel, brief poetic description, price in gold (e.g., "Hilsa Carpaccio — thinly sliced, yuzu vinaigrette, shiso — ৳1,800"). Clean, menu-card layout.
4. **About the Chef** — Full-width dark section. Left: dramatic B&W portrait of the head chef. Right: brief bio in Cormorant ("Chef Kawsar Ahmed trained at Le Cordon Bleu, Paris, before returning to Dhaka to redefine Bengali haute cuisine. His philosophy: 'The land feeds the art.'"). Gold separator line.
5. **The Space** — Three square photographs in a row: the main dining room (dark ambiance, candlelight), the private dining room (intimate, 8-seater), the bar (low lighting, cocktails). Each with a one-word gold caption: "Ambiance", "Privacy", "Spirit".
6. **Private Dining** — Centered section: "Host Your Next Occasion" headline. Brief text about private events (corporate dinners, proposals, celebrations). Capacity: "8-24 guests". Starting from ৳50,000. "Inquire" gold button.
7. **Press & Awards** — Quiet horizontal row: "Best Fine Dining — Dhaka Food Awards 2025", "Top 10 Restaurants — Bangladesh Times", "Certificate of Excellence — TripAdvisor." Gold trophy icons. Understated.
8. **Footer** — Pure dark. Centered: restaurant name in gold, address (Gulshan-2, Road 45, Dhaka), reservation phone, hours ("Tuesday–Sunday, 6:30 PM – 11:00 PM. Closed Mondays."). Instagram icon only. "Jacket suggested for gentlemen."

## ✨ Animations & Interactions
- Page Load: Restaurant name appears letter by letter in gold (dignified pace — 4 seconds). Tagline fades in after name completes. Then a 2-second pause. Then the food photograph fades up from total darkness over 3 seconds, like a curtain rising. No rush. Pure theater.
- Scroll Behavior: Menu items fade in sequentially like courses being served. Chef portrait fades from dark. Space photos reveal with a gentle brightness increase (like eyes adjusting to a dark room). Awards slide in from bottom.
- Hover States: Menu dish names gain a subtle gold underline. Space photos brighten 10%. Nav links get a thin gold underline growing from center. "Reserve" and "Inquire" buttons glow with warm gold aura.
- Micro-interactions: Food photograph has a very subtle breathing effect (scale oscillates 1.0-1.01 — like it's alive). Menu prices shimmer once on scroll reveal. Gold separator lines draw themselves. Chef portrait gains a tiny warmth increase on hover.

## 🧩 Key Components
1. **Theatrical fade-from-black food reveal** — Dramatically lit dish photo that appears from darkness
2. **Menu card layout** — Clean, fine-dining menu format with dish descriptions and gold prices
3. **Letter-by-letter name reveal** — Gold text that appears character by character on load
4. **Space photo triptych** — Three equally-sized atmospheric photos with single-word captions
5. **Private dining inquiry** — Elegant lead-gen for event bookings with gold-styled form

## 📱 Responsive Strategy
- Mobile (768px): Hero text shrinks to 44px. Food photo remains full-width. Menu stays vertical (natural for mobile). Chef section stacks (photo on top). Space photos stack vertically. Navbar hidden behind a minimal gold burger icon, full-screen dark overlay.
- Tablet (1024px): Hero keeps proportions. Menu stays centered. Space photos in row.
- Reservation phone number is click-to-call on mobile. All theatrical animations preserved but timing reduced by 30%.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
