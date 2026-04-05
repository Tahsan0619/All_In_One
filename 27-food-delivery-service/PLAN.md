# Food Delivery Service — Design Plan

## 🎯 Client Profile
- **Industry**: Online Food Ordering & Delivery Platform
- **Target Audience**: Hungry office workers (22-40) in Dhaka ordering lunch, university students ordering late-night snacks, families ordering dinner when tired of cooking — urban convenience seekers across economic segments
- **Business Goal of This Landing Page**: Get users to place their first order using a promo code or download the app
- **BD Market Context**: Food delivery is mainstream in Dhaka (Foodpanda, Pathao Food). But the market still has room for local-first platforms with better restaurant curation. A vibrant, quick-loading page that gets you from landing to ordering in <30 seconds wins.
- **International Appeal**: The energetic efficiency of Deliveroo or DoorDash — fast, visual, food-forward, and designed to make you hungry within seconds

## 🎨 Visual Identity

### Aesthetic Direction
"Fast-food energy meets app-store polish — bold, appetizing, and designed for speed. The page should make you hungry and impatient to order simultaneously."

### Color System
- Primary: #E63946 — Cherry Red (appetite, urgency, action — the most appetizing and action-driving color. Used by every major food brand for a reason)
- Secondary: #F1FAEE — Mint Cream (a cool, clean contrast to the hot red — refreshing and modern)
- Accent: #FFB703 — Mustard Gold (warm, food-adjacent, appetizing — used for promotions and badges)
- Background: #FFFFFF — Pure White (clean, fast-loading, food photography pops against white)
- Text: #1D3557 — Deep Navy (strong readability, professional, pairs with red without feeling aggressive)
- Rationale: Red is scientifically proven to stimulate appetite and urgency. It's the #1 food-industry color. Mustard gold for promos adds warmth and food energy. The navy text grounds everything and adds trust.

### Typography
- Display Font: Barlow Condensed — A condensed, energetic grotesque with an industrial edge. It's space-efficient and punchy — perfect for a delivery platform where information density matters and headlines need to work hard.
- Body Font: DM Sans — Clean, geometric sans-serif with a modern personality. Excellent for menu items, prices, and delivery details. Its round forms feel friendly for a consumer platform.
- Font Size Scale: Hero headline 60px, subheadline 20px, body 15px, CTA 16px bold

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"A two-column hero — left side has the headline, location selector, and a 'What are you craving?' search bar; right side shows an overhead flat-lay of diverse Bangladeshi food (biryani, burger, pizza, kacchi, fuchka) arranged in a circle with a spinning lazy-Susan animation — the food slowly rotates as if on a revolving table, creating irresistible visual appetite."

## 🗂️ Page Sections (in order)
1. **Navbar** — White with red accent bottom line. Logo left (fork+knife icon + "KhabarNow" খাবারনাও). Links: Restaurants, Cuisines, Offers, For Restaurants. "Get ৳150 Off" mustard badge. Location: "📍 Delivering to: Dhanmondi". Cart icon. Sticky.
2. **Hero** — Two-column split: Left has headline "Delicious Food, Delivered Fast 🍕", location dropdown ("Where are you?"), search bar ("Search for restaurants, cuisines..."), and CTA "Order Now" red button + app download link. Right has a circular flat-lay of diverse foods doing a slow lazy-Susan rotation (CSS rotate animation). First-order banner: "Use code FIRST150 for ৳150 off!"
3. **Cuisines** — Horizontal scrollable row of cuisine circles: Bengali, Chinese, Italian, Thai, Indian, Mexican, Street Food, Healthy, Desserts. Each circle has a food photo and cuisine name. Red ring on active/hover.
4. **Featured Restaurants** — Grid of 6 restaurant cards: restaurant photo, name ("Star Kabab & Restaurant"), cuisine type, rating (4.5★), delivery time ("25-35 min"), delivery fee ("৳29"), and "Order" red button. Cards lift on hover with shadow.
5. **Today's Offers** — Full-width mustard-gold section. Three promo cards: "Buy 1 Get 1 Free at [Restaurant]", "30% Off on Orders Over ৳500", "Free Delivery This Weekend". Each with a bold graphic, terms, and "Claim" button.
6. **How It Works** — Three steps inline: "1. Choose" (restaurant/cuisine), "2. Order" (customize your meal), "3. Enjoy" (delivered to your door). Simple icons, brief text, red connecting arrows.
7. **App Download** — Split section: left has phone mockup showing the app with order tracking screen. Right: "Your Food, Tracked Live" headline, three app features (Real-time GPS tracking, Scheduled orders, Reorder in 1 tap), and app store badges. Background: mint cream.
8. **Footer** — White, red top border. Four columns: Company, Popular Restaurants (Star Kabab, Takeout, Chillox, Madchef), Support (live chat link, help center, refund policy), Payment Methods (bKash, Nagad, Visa, COD). "Partner with us — Register your restaurant" brick-red link.

## ✨ Animations & Interactions
- Page Load: Food lazy-Susan starts rotating immediately. Headline slides in from left. Search bar drops down with bounce. "FIRST150" promo banner slides in from top. Location auto-detects with a pulse.
- Scroll Behavior: Cuisine circles pop in with stagger. Restaurant cards stagger-rise from bottom. Offer cards flip in like deal tickets. How-It-Works arrows draw themselves.
- Hover States: Restaurant cards lift with red shadow. Cuisine circles scale with red ring. Offer cards pulse with glow. "Order" buttons darken with subtle scale. Food in lazy-Susan pauses rotation on hover.
- Micro-interactions: Search bar has cycling placeholder: "Biryani...", "Pizza...", "Kacchi...". Cart icon bounces on add. Delivery time estimates have a clock tick animation. Star ratings shimmer on hover.

## 🧩 Key Components
1. **Rotating food lazy-Susan** — CSS circular food arrangement with continuous rotation animation
2. **Location-aware search bar** — Address input with auto-detect + restaurant/cuisine search
3. **Restaurant cards with delivery estimates** — Rich cards showing rating, time, fee, and quick-order
4. **Promo offer card carousel** — Deal cards with bold graphics and "Claim" interaction
5. **Live order tracking phone mockup** — App screenshot showing GPS delivery tracking

## 📱 Responsive Strategy
- Mobile (768px): Hero stacks (search + CTA on top, food image below smaller). Lazy-Susan becomes a horizontal food strip. Cuisines as horizontal scroll strip. Restaurants stack full-width (map-like list view option). Offers become swipeable.
- Tablet (1024px): Hero keeps two-column but 55/45 split. Restaurants in 3-column. Offers in row.
- "Order Now" becomes a sticky bottom bar on mobile. Location selector always accessible. Search remains top priority.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
