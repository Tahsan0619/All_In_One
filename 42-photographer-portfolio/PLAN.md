# Photographer Portfolio — Design Plan

## 🎯 Client Profile
- **Industry**: Professional Photography, Wedding & Event Photography Studio
- **Target Audience**: Couples planning weddings (22-35), families, corporate event organizers, and brands needing commercial photography in Bangladesh
- **Business Goal of This Landing Page**: Book photography sessions and wedding packages through inquiry form; showcase portfolio to attract premium clients
- **BD Market Context**: Wedding photography in Bangladesh is a ৳2,000+ crore industry. From holud ceremonies to reception events, Bangladeshi weddings have 5-7 events each. Premium photographers charge ৳50,000-৳3,00,000+ per wedding. Dhaka's photography community (Pathshala, DrikNEWS legacy) has a strong art-documentary tradition.
- **International Appeal**: The minimal, gallery-focused aesthetic of Brandon Woelfel or José Villa — let the photos speak. The website itself should feel like walking into a high-end gallery. White walls, perfect lighting, zero distraction from the art.

## 🎨 Visual Identity

### Aesthetic Direction
"Gallery silence — the hushed reverence of a fine art exhibition where every image on the wall is a masterwork. Zero visual noise. The website IS the frame — invisible, perfect, and designed only to make the photographs luminous"

### Color System
- Primary: #2D2D2D — Matte Black (the color of a professional camera body — authoritative, invisible, and lets photos dominate. This isn't darkness for drama — it's darkness for disappearance so art can emerge)
- Secondary: #FFFFFF — Pure White (gallery walls — clean, sacred space between images)
- Accent: #C8A96E — Gallery Gold (subtle warm metallic for borders, hover states, and the photographer's name — a touch of luxury framing)
- Background: #FAFAFA — Gallery White (the slightly warm white of museum walls — softer than pure white)
- Text: #1A1A1A — Matte Black (matching the primary — a unified monochrome palette that vanishes behind the photos)
- Rationale: Black and white is the ultimate photographer's palette — it says "this website exists only for the images." Gallery gold adds the barest touch of luxury that signals premium pricing. Every pixel of color on this page comes from the photographs.

### Typography
- Display Font: Abril Fatface — A display serif with dramatic thick-thin contrast and elegant curves. It looks like a fashion magazine masthead — editorial, high-end, and timeless. It pairs naturally with photography and says "fine art" without trying.
- Body Font: Karla — A clean, humanist sans-serif with excellent readability. Understated and invisible — exactly what you want from body text on a photography site. It never competes with the images.
- Font Size Scale: Hero name 72px, section headers 14px uppercase tracking 6px, body 15px, pricing 28px, photo captions 12px italic

### Theme
- [ ] Light  [ ] Dark  [x] Mixed

### Unique Visual Hook
"The hero is a single full-screen photograph — edge to edge, no text overlay, no gradient, no button. Just the photographer's absolute best image filling the entire viewport. The only text is the photographer's name in the bottom-left corner in small Abril Fatface + the scroll indicator (a thin gold line that slowly extends downward). On scroll, the image smoothly shrinks and recedes into a gallery wall context, revealing the navigation and portfolio below — as if you stepped back from examining a painting."

## 🗂️ Page Sections (in order)
1. **Navbar** — Hidden on hero. Reveals on scroll as a minimal white bar: photographer name left "Tahsin Ahmed Photography" in Abril Fatface. Links: Portfolio, About, Pricing, Contact. No button — just clean gold underline hover. Fixed position.
2. **Hero** — FULL-SCREEN SINGLE PHOTOGRAPH. No text overlay. No gradient. Edge-to-edge best image (a dreamy wedding photo — bride in red Benarasi against golden bokeh). Photographer name in bottom-left: "Tahsin Ahmed" in 14px uppercase gold. Thin gold line scroll indicator at bottom center, extending downward slowly.
3. **Portfolio Gallery** — Masonry grid of photographs organized by category. Tabs at top: "All | Weddings | Portraits | Events | Commercial". Images load in masonry layout with subtle fade-in. Hover: image darkens slightly with gold border frame appearing. Click: full-screen lightbox with arrow navigation and caption.
4. **Featured Wedding** — Dedicated section: "Sadia & Rafiq — Radisson Blu, Dhaka — December 2023." Horizontal scrolling gallery of 8-10 images from one wedding — holud, mehendi, nikah, reception. Storytelling flow: preparation → ceremony → celebration. Minimal text: date, venue, brief description.
5. **About** — Split layout: left is a portrait of the photographer (camera in hand, natural light), right is text: "I've been capturing love stories across Bangladesh for 12 years. From intimate nikah ceremonies in Old Dhaka to grand receptions in Gulshan — I believe every couple deserves images that make them feel again." Signed with a handwritten signature SVG.
6. **Pricing** — Three package cards on white: "Essential (1 photographer, 8 hours, 200 edited photos) — ৳65,000", "Premium (2 photographers, full day, 500 edited photos, album) — ৳1,25,000", "Luxury (2 photographers + videographer, multi-day, unlimited, cinematic film) — ৳2,50,000+". Gold top border on Premium (highlighted). "Custom packages available."
7. **Kind Words** — Two testimonial quotes on white: "'Tahsin captured moments we didn't even know happened. Every photo from our Nikah makes me cry happy tears.' — Sadia Rahman, Bride." Italic Karla, simple, quiet.
8. **Contact / Inquiry** — Dark section with gold accents: "Let's Create Something Beautiful." Form: Name, Event Date, Event Type (Wedding/Portrait/Commercial dropdown), Venue, Message. "Send Inquiry" gold button. Below: "Studio: House 18, Road 5, Banani, Dhaka. Available for destination weddings."
9. **Footer** — Minimal black: photographer name centered in Abril Fatface + gold line separator + Instagram icon (most important social for photographers) + email. Small copyright line.

## ✨ Animations & Interactions
- Page Load: Hero photo fades in from black (0.8s). Photographer name fades in at bottom-left (1.2s delay). Gold scroll indicator line slowly extends downward (continuous gentle animation).
- Scroll Behavior: Hero photo scales down (from 100% viewport to gallery wall position). Nav reveals. Portfolio masonry images fade in with stagger as they enter viewport. Featured wedding images slide in horizontally.
- Hover States: Portfolio images — subtle dark overlay with gold frame border appearing (transition: 0.3s). Package cards lift with shadow. Contact form fields highlight with gold underline.
- Micro-interactions: Lightbox opens with smooth zoom-from-position animation. Gallery category tabs underline with gold on active. Scroll indicator continues animation until first scroll. Featured wedding horizontal scroll has momentum/inertia.

## 🧩 Key Components
1. **Full-screen hero photograph** — Edge-to-edge single image with no UI overlay
2. **Masonry portfolio gallery** — Category-filtered photo grid with lightbox
3. **Horizontal story scroller** — Featured wedding horizontal gallery telling a story
4. **Package pricing cards** — Gold-accented tier cards with wedding-specific details
5. **Photographer signature SVG** — Hand-drawn signature element in about section

## 📱 Responsive Strategy
- Mobile (768px): Hero photo stays full-screen (portrait crop). Portfolio masonry goes 2-column. Featured wedding becomes swipeable carousel. Pricing stacks. About stacks (photo above text). Gallery lightbox becomes swipe gallery.
- Tablet (1024px): Hero full-screen. Masonry 3-column. Featured wedding horizontal scroll. Pricing side by side.
- Contact form becomes a floating "Inquire" gold button on mobile that opens a bottom sheet form. Portfolio loads progressively (first 12 images, then "Load More").

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
