# Book Store — Design Plan

## 🎯 Client Profile
- **Industry**: Online Bookshop & Literary Community
- **Target Audience**: Avid readers (18-50) in Bangladesh — university students seeking textbooks and literature, book-club members discovering new titles, parents buying children's books, and the growing Bangla-language fiction readership
- **Business Goal of This Landing Page**: Drive book purchases, pre-orders for new releases, and memberships for the book-of-the-month club
- **BD Market Context**: Bangladesh has a vibrant literary culture — Ekushey Book Fair demonstrates massive demand. But online book buying has friction (distrust of delivery, lack of curation). A beautifully designed bookshop creates trust and literary credibility.
- **International Appeal**: The curated warmth of Waterstones or Powell's Books — literary, inviting, and designed for people who love the ritual of finding their next great read

## 🎨 Visual Identity

### Aesthetic Direction
"Literary warmth in a cozy reading nook — the feeling of stepping into an old bookshop with wooden shelves, warm lighting, and the smell of new pages"

### Color System
- Primary: #5C4033 — Rich Walnut (the color of warm wooden bookshelves — literary, warm, intellectual without being cold)
- Secondary: #F5EDDE — Aged Parchment (book pages, old manuscripts — warm and literary)
- Accent: #B44E2B — Fired Brick (the spine of a classic hardcover — warm, bold, and used for CTAs)
- Background: #FBF7F0 — Off-White Paper (the very lightest parchment — a reading-friendly canvas)
- Text: #2C1810 — Dark Espresso (deep brown-black like printed text on quality paper)
- Rationale: Walnut is the color of bookshop furniture — it immediately evokes warm literary spaces. Parchment backgrounds create the sensation of reading. Brick accent is the bold color of hardcover spines and library stamps.

### Typography
- Display Font: Spectral — A high-quality serif design built specifically for digital reading. Its elegant forms are literary but modern — it looks like a novel's title page. Beautiful at large display sizes.
- Body Font: Literata — Literally designed for Google Books. Its carefully crafted letterforms make reading comfortable for extended periods — important for a book-focused website.
- Font Size Scale: Hero headline 56px, subheadline 20px, body 17px (generous for reading comfort), CTA 14px

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"The hero is designed like the spine view of a bookshelf — a row of vertical book spines at the top of the page in different colors and widths, each clickable to its category. Below the shelf, a single featured book lies 'open' with its cover angled on one side and a literary quote from the book on the other, as if you just pulled it from the shelf."

## 🗂️ Page Sections (in order)
1. **Navbar** — Parchment background with walnut bottom border. Logo left (open book icon + "BoiGhor" বইঘর in Spectral). Links: Browse, New Arrivals, Book Club, Bangla Books, Contact. Search with book icon. "Join Book Club" brick button right. Sticky.
2. **Hero** — Top: row of colorful book spines (CSS-styled vertical rectangles in varied colors/widths), each labeled with a category (Fiction, Non-Fiction, Poetry, Children's, Academic, Bangla Literature). Clickable — scrolls to that category. Below: featured book displayed open-angle: left side shows book cover mockup, right side has a literary quote, book title, author, brief description, price (৳450), and "Add to Cart" brick button. Author name: "Jhumpa Lahiri" or Bangladeshi author "Shaheen Akhtar".
3. **New Arrivals** — Horizontal scroll of book cards (8 books): each shows cover image, title, author, price, and rating. Cards tilt slightly on hover like being pulled off a shelf. Section header: "Fresh Off the Press 📚"
4. **Staff Picks** — Three large recommendation cards: each with book cover, staff member name + photo ("Recommended by Farhan, our fiction curator"), a personal review excerpt, and "Shop This Pick" link. Cards on parchment background with torn-edge bottom.
5. **Book of the Month Club** — Centered promotional section: "Join 2,400+ readers. Get a curated book + exclusive discussion guide every month. ৳500/month." Large CTA: "Subscribe Now." Visual: three past book-of-the-month covers fanned like a hand of cards.
6. **Categories** — Grid of 6 category cards: Bangla Fiction, English Literature, Self-Help & Business, Children's & Young Adult, Academic & Textbooks, Poetry & Comics. Each card has a thematic color, icon, and book count (e.g., "1,200+ titles").
7. **Bestsellers** — Numbered list layout (1-10): each entry shows rank, cover thumbnail, title, author, weeks on list, price. Designed like a newspaper bestseller chart. Clean walnut borders.
8. **Footer** — Parchment background, walnut accents. Three columns: shop address (Nilkhet, Dhaka + Bangla Academy area), Customer Support + delivery info, Book Club + gift cards link. Quote at bottom: "A room without books is like a body without a soul. — Cicero" Social: Facebook Reading Group link.

## ✨ Animations & Interactions
- Page Load: Book spines slide up from below (like books being shelved). Featured book rotates from flat to angled position. Literary quote types itself. Categories load with a page-flip effect.
- Scroll Behavior: New Arrivals cards slide in from right (like being pulled from a shelf). Staff Picks fade in with stagger. Bestseller rankings count from 10 to 1 with stagger. Category cards flip in.
- Hover States: Book spines pull upward slightly (like being pulled off shelf). New Arrival cards tilt 3-5 degrees. Staff Pick cards gain a warm glow. Bestseller entries highlight with parchment background. Category cards warm in color.
- Micro-interactions: Featured book cover has a subtle page-flip corner animation. "Add to Cart" has a book-dropping-in-bag animation. Search placeholder cycles: "Search by title...", "Search by author...", "Search by ISBN...". Rating stars fill on hover.

## 🧩 Key Components
1. **Book spine navigation shelf** — CSS vertical rectangles as category nav, each clickable
2. **Angled featured book display** — 3D CSS perspective on book cover with quote reveal
3. **Staff pick recommendation cards** — Personalized curator picks with torn-edge aesthetic
4. **Bestseller chart layout** — Ranked numbered list mimicking newspaper bestseller formatting
5. **Book-of-the-month card fan** — Past selections fanned like playing cards with subscribe CTA

## 📱 Responsive Strategy
- Mobile (768px): Book spine row becomes a horizontal scroll strip. Featured book goes from angled to flat (cover on top, info below). New Arrivals swipeable. Staff Picks stack. Bestseller list goes full-width. Categories go 2-column.
- Tablet (1024px): Spine row stays but tighter. Featured book keeps angle at reduced size. New Arrivals show 3.5 books.
- Search always accessible. "Join Book Club" becomes a floating bottom banner on mobile.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
