# Grocery Delivery — Design Plan

## 🎯 Client Profile
- **Industry**: Online Grocery & Fresh Produce Delivery
- **Target Audience**: Busy working families (28-50) in Dhaka who want fresh groceries delivered to their doorstep; dual-income households with limited time for bazaar shopping; health-conscious buyers wanting chemical-free produce options
- **Business Goal of This Landing Page**: Get users to place their first order or download the app for weekly grocery subscriptions
- **BD Market Context**: Dhaka's grocery market is shifting online fast — Chaldal proved the model. But most platforms feel utilitarian. A design that emphasizes freshness, speed, and trust converts hesitant first-time online grocery buyers.
- **International Appeal**: The fresh, delightful design of Instacart or Ocado — grocery shopping reimagined as a pleasant, premium experience rather than a chore

## 🎨 Visual Identity

### Aesthetic Direction
"Fresh market delight — crisp, colorful, and appetizing. The design should make you smell fresh basil and ripe mangoes."

### Color System
- Primary: #43AA8B — Fresh Teal (the color of fresh herbs, clean water, and market awnings — fresh and trustworthy)
- Secondary: #FFE66D — Lemon Zest (bright, appetizing, cheerful — the color of fresh citrus and ripe bananas)
- Accent: #FF4D6D — Ripe Berry (warm, appetite-stimulating — used for deals and urgent CTAs)
- Background: #FFFFFF — Market White (clean, hygienic, trustworthy for a food platform)
- Text: #1A3129 — Deep Forest (dark green-tinted text that stays in the fresh produce color family)
- Rationale: Teal is the color of freshness and cleanliness — crucial for a grocery brand where trust in food quality is everything. Lemon yellow adds cheerful market energy. Berry accent creates urgency for deals while staying food-adjacent.

### Typography
- Display Font: Rubik — A rounded, slightly geometric sans-serif with a friendly but substantial personality. Its weight range allows bold headlines that feel reliable and approachable — like a trusted neighborhood grocer who also happens to be tech-savvy.
- Body Font: Source Sans 3 — Wide, clean, and beautifully legible at all sizes. Perfect for product names, prices, and delivery details. No-nonsense readability for utilitarian grocery content.
- Font Size Scale: Hero headline 56px, subheadline 20px, body 16px, CTA 16px bold

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"A phone mockup dominates the hero center showing the grocery app interface. Around the phone, real grocery items — mangoes, fish, eggs, rice bags, vegetables — float in a zero-gravity arrangement as if just tossed out of the app. The items have subtle shadows creating depth, and they gently bob in CSS animation."

## 🗂️ Page Sections (in order)
1. **Navbar** — White with teal bottom line. Logo left (shopping basket icon + "TazaBazar" তাজাবাজার). Links: Categories, Deals, How It Works, App. Search bar center with lemon-zest focus state. Cart icon right. "First Order ৳100 Off 🎉" banner above in berry.
2. **Hero** — Center: phone mockup showing app (category browsing screen). Floating around phone: realistic grocery items (mango, hilsa fish, rice bag, eggs, green chilies, mustard oil) bobbing gently with parallax depth. Headline left-aligned: "Your Bazaar, Delivered Fresh." Subline: "From Karwan Bazar to your kitchen in 45 minutes." Two CTAs: "Start Shopping" (teal) and "Download App" (lemon outline). Location selector: "📍 Deliver to: Dhanmondi".
3. **Popular Categories** — Circular category buttons in a scrollable row: Fruits & Vegetables, Fish & Meat, Rice & Atta, Dairy & Eggs, Cooking Oil, Spices, Snacks, Beverages, Baby Care, Cleaning. Each circle has a food icon on a pastel background. Teal ring on hover.
4. **Today's Deals** — Grid of 4 deal cards: product photo, name ("Chinigura Rice 5kg"), original price ৳620 (strikethrough), deal price ৳499, discount badge ("20% OFF" in berry), "Add to Cart" teal button. Timer: "Ends today at 11:59 PM."
5. **How It Works** — Three illustrated steps: "1. Browse & Add to Cart" (phone with checkmarks), "2. We Pick the Freshest" (person selecting produce at market), "3. Delivered to Your Door" (smiling delivery person at door). Steps connected by dotted teal line.
6. **Freshness Promise** — Full-width lemon-zest background. Four trust badges: "Sourced from Karwan Bazar daily", "Quality-checked by hand", "Delivered in insulated bags", "100% money-back if not fresh". Each with an icon. This is the key conversion section.
7. **Customer Favorites** — Horizontal scroll of 8 popular products: each with photo, name, weight/quantity, price, rating, and quick "+" button to add to cart. Products include: "Amrapali Mango (1kg) ৳180", "Hilsa Fish (1pc) ৳950", "Desi Eggs (12pc) ৳180".
8. **Footer** — White background, teal top border. Four columns: Company + warehouse address (Mohammadpur), Delivery areas list (Dhanmondi, Gulshan, Banani, Uttara, Mirpur, Mohammadpur), Customer Support (phone, WhatsApp, FAQ), Download app + payment methods (bKash, Nagad, Visa, COD). "We deliver happiness, one bag at a time. 🛒"

## ✨ Animations & Interactions
- Page Load: Phone mockup slides up from center. Grocery items fly in from edges and settle into floating positions with gentle bounce. Headline fades in. Deal timer starts counting.
- Scroll Behavior: Category circles pop in with stagger. Deal cards flip up from bottom. How-It-Works steps reveal left to right with connector drawing. Customer favorites slide in from right.
- Hover States: Category circles scale with teal ring. Deal cards lift with berry shadow. Products show "Add to Cart" expanding button. Trust icons bounce. Floating grocery items react to mouse proximity (subtle parallax).
- Micro-interactions: "+" buttons have a satisfying tick animation when adding to cart. Cart icon bounces and updates count with animation. Deal timer digit flip. Search bar cycles placeholder: "Search mango...", "Search hilsa...", "Search oil...".

## 🧩 Key Components
1. **Floating grocery items around phone mockup** — CSS animated food items with depth shadows
2. **Category circle scroller** — Circular icon buttons with horizontal scroll and ring hover
3. **Deal timer cards** — Product cards with live countdown and discount visualization
4. **Quick-add product carousel** — Horizontal scroll with instant add-to-cart button
5. **Location selector** — Delivery area picker in hero with autocomplete

## 📱 Responsive Strategy
- Mobile (768px): Phone mockup stays, floating items reduce to 3 closest. Categories become a horizontal strip (always visible). Deals go 2-column. How-it-works becomes vertical. Products stay horizontal scrollable.
- Tablet (1024px): Full floating items. Deals stay 4-column. Categories show 6 before scroll.
- "Start Shopping" and cart become fixed bottom bar on mobile. Search accessible via sticky header. Location always visible.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
