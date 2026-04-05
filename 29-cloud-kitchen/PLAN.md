# Cloud Kitchen — Design Plan

## 🎯 Client Profile
- **Industry**: Cloud Kitchen / Dark Kitchen — Delivery-Only Restaurant Brand
- **Target Audience**: Office workers ordering lunch (22-40) in Dhaka commercial areas, late-night food cravers, busy families who want restaurant-quality meals without restaurant prices or slowness
- **Business Goal of This Landing Page**: Drive direct orders (bypassing aggregator commissions) via WhatsApp or the website ordering system
- **BD Market Context**: Cloud kitchens are the fastest-growing food model in Dhaka — lower overhead, delivery-only. But most lack branding. A strong website reduces dependency on Foodpanda/Pathao commissions (25-30%) and builds a direct customer base.
- **International Appeal**: The sleek, brand-forward design of ghost kitchen brands like MrBeast Burger or Wow Bao — strong brand identity that makes delivery food feel premium, not commodity

## 🎨 Visual Identity

### Aesthetic Direction
"Dark, sleek, and brand-obsessed — a cloud kitchen that looks like a premium streetwear brand. No tablecloths, no waiters, just fire food and killer branding."

### Color System
- Primary: #2B2D42 — Dark Gunmetal (sleek, urban, nocturnal — the color of midnight food runs and dimly-lit commercial kitchens)
- Secondary: #8D99AE — Cool Steel (industrial, kitchen-grade — like stainless steel surfaces)
- Accent: #EF233C — Flame Red (hot, urgent, appetizing — the color of a kitchen burner on full blast)
- Background: #0D1117 — Midnight Black (dark, moody, food photography glows)
- Text: #EDF2F4 — Ice White (sharp contrast for menus and ordering info)
- Rationale: Gunmetal + midnight creates the aesthetic of a professional kitchen — all business, no frills. Flame red accents inject appetite and urgency. This isn't a cozy café — it's a lean, mean food machine.

### Typography
- Display Font: Saira — A wide, technical sans-serif with motorsport DNA. Its geometric precision feels industrial and efficient — perfect for a kitchen that's built for speed and volume. Bold weights are commanding.
- Body Font: Barlow — Clean, slightly condensed grotesque that handles menu content and pricing beautifully. Its efficiency matches the cloud kitchen ethos — no wasted space.
- Font Size Scale: Hero headline 68px, subheadline 18px, body 15px, CTA 16px uppercase bold

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"A minimal, dark hero with a horizontal scrolling menu category strip — hovering on each category (Burgers, Biryanis, Bowls, Wraps, Desserts) instantly swaps the background food photo with a cinematic shot of that category's hero dish. The photo transitions are smooth crossfades. Below the strip: 'Order Now' CTA and delivery time estimate."

## 🗂️ Page Sections (in order)
1. **Navbar** — Transparent on dark hero. Logo left (flame icon + "FUEGO Kitchen" in Saira bold caps). Links: Menu, Track Order, About. "Order on WhatsApp" flame-red button right. "⚡ Delivery in 25-40 min" steel badge. Sticky.
2. **Hero** — Dark background with a category strip across the center: [Burgers] [Biryanis] [Bowls] [Wraps] [Desserts]. Hovering each category swaps the full-screen background food photo (crossfade). Default: best-selling biryani shot, dramatically lit. Below strip: "Restaurant-Quality. Delivery Speed." headline. "Order Now" flame-red CTA + estimated delivery time.
3. **Best Sellers** — Grid of 6 product cards on dark background: food photo (top-down shot), dish name ("Smash Burger Combo"), brief description, price (৳350), and "Add to Order" flame-red button. Cards have a subtle red glow on hover. Each card shows a "🔥 Popular" badge where applicable.
4. **Full Menu** — Accordion-style categories: expand Burgers, Biryanis, Bowls, Wraps, Sides, Desserts, Drinks. Each item: name, description, price. Compact, scannable, no-frills — designed for speed. Flame red expand/collapse icons.
5. **The Kitchen** — Behind-the-scenes section: three cinematic photos of the kitchen (flames on grill, chef plating, fresh ingredients). Brief text: "No dining hall. No overhead. Just obsessive focus on flavor. Our kitchen runs 14 hours a day to deliver your next favorite meal." Dark background, steel text.
6. **Combo Deals** — Three horizontal deal cards: "Burger + Fries + Drink ৳450 (Save ৳100)", "Biryani for 4 ৳1,200 (Save ৳300)", "Date Night Combo ৳900". Each with photo, savings badge in red, and "Order This Deal" button. Cards pulse on scroll entry.
7. **Reviews** — Minimal review strip: three short reviews with star rating, delivery time noted: "'Best biryani in Dhaka, no cap.' — 4.8★ — Delivered in 28 min — Rafiq, Uttara." Dark cards, red star accents.
8. **Footer** — Midnight black. Centered: brand name + flame icon. Delivery areas listed (Dhanmondi, Gulshan, Banani, Uttara, Mirpur, Mohammadpur). Hours: 11 AM - 2 AM. WhatsApp order link. "Built for delivery. Obsessed with flavor."

## ✨ Animations & Interactions
- Page Load: Category strip items slam in from top (one by one, fast). Default food photo fades up from black. Headline appears with a horizontal wipe. CTA pulses with flame-red glow.
- Scroll Behavior: Bestseller cards slide in from alternating sides. Kitchen photos reveal with a cinematic slow-brightness increase. Deal cards pulse on entry. Reviews slide up.
- Hover States: Category strip items activate background photo swap (smooth 0.5s crossfade). Bestseller cards glow red and elevate. Deal cards brighten with savings badge pulsing. Accordion menu items highlight with red left border.
- Micro-interactions: Delivery time estimate updates dynamically ("Now: ~32 min"). Flame icon in logo has a subtle flicker animation. "Add to Order" buttons have a cart-update animation. "🔥 Popular" badge flickers.

## 🧩 Key Components
1. **Category-driven hero photo switcher** — Interactive category strip that swaps background food photography
2. **Dark-mode food product cards** — Moody product cards with top-down photography on dark backgrounds
3. **Accordion menu browser** — Expandable category groups with compact item listings
4. **Combo deal cards with savings badges** — Promotional combos with visual savings indicators
5. **WhatsApp order integration button** — Prominent direct-order CTA linking to WhatsApp with pre-filled message

## 📱 Responsive Strategy
- Mobile (768px): Category hero strip becomes a horizontally scrollable carousel. Food photo stays full-width behind. Bestsellers go 2-column. Menu accordion works naturally on mobile. Deals stack full-width.
- Tablet (1024px): Category strip stays full-width. Bestsellers in 3-column. Kitchen photos in row.
- WhatsApp order button becomes a floating action button on mobile (always visible). Delivery time estimate stays in sticky header.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
