# Kids Learning App — Design Plan

## 🎯 Client Profile
- **Industry**: Children's Educational Technology (Ages 3-10)
- **Target Audience**: Bangladeshi parents of young children (3-10) seeking engaging, screen-time-positive educational tools; tech-savvy millennial parents in Dhaka and urban areas who want bilingual (Bangla + English) learning content
- **Business Goal of This Landing Page**: Get parents to download the app for a free trial or subscribe to the premium plan
- **BD Market Context**: Bangladesh has 30M+ children under 10. Most parents worry about unproductive screen time. An engaging educational app that teaches in Bangla and English fills a massive gap. Competing primarily with YouTube, not other apps.
- **International Appeal**: The playful, polished design of Khan Academy Kids or Duolingo's landing page — fun enough for kids to love, trustworthy enough for parents to approve

## 🎨 Visual Identity

### Aesthetic Direction
"Pure childhood joy — bubble gum colors, friendly shapes, and a design that makes you smile whether you're 5 or 35. Every element feels like a toy you want to play with."

### Color System
- Primary: #FFD166 — Sunshine Yellow (pure joy, warmth, and energy — the happiest color for children, like a field of sunflowers)
- Secondary: #06D6A0 — Minty Fresh (playful, cool contrast to the warm yellow — represents growth and learning)
- Accent: #EF476F — Bubblegum Pink (fun, exciting, action-oriented — used for download CTAs and interactive elements)
- Background: #FFFEF5 — Soft Warm White (gentler than pure white for young eyes)
- Text: #2D3047 — Friendly Dark (dark enough to read, soft enough not to intimidate little learners)
- Rationale: Yellow is scientifically proven to stimulate creativity and happiness in children. Mint provides a cool-warm balance that's gender-neutral. Bubblegum pink for CTAs creates excitement without aggression. The entire palette is colorful but harmonious — no color fatigue.

### Typography
- Display Font: Fredoka — A rounded, bold, playful font designed for children's content. Its bouncy letterforms look like inflatable letters — friendly, safe, and impossible not to smile at. Perfect for a kids' brand.
- Body Font: Nunito Sans — Rounded sans-serif that's highly readable and gentle. Its soft terminals make it perfect for parents reading about the app while maintaining the playful family feel.
- Font Size Scale: Hero headline 48px, subheadline 20px, body 16px, CTA 16px bold

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"A hero with playful animated blob shapes (yellow, mint, pink) that gently morph and bounce. In the center, a tablet/phone mockup shows the app with animated characters (a friendly owl mascot and a tiger cub) waving at the user. Small educational icons (ABCs, 123s, planets, paint brushes) float around in a continuous gentle orbit."

## 🗂️ Page Sections (in order)
1. **Navbar** — Soft warm white, rounded edges. Mascot icon (owl) + "ChobiShikhi" (চবিশিখি) wordmark left in Fredoka. Links: Features, Subjects, Parents' Guide, Pricing. "Download Free" bubblegum pink button right, pill-shaped with rounded corners. Sticky with playful bounce shadow.
2. **Hero** — Centered tablet mockup showing app screenshot with animated owl mascot waving (CSS bounce). Surrounding the device: floating icons (letters অ, আ, A, B, numbers ১, ২, 3, planets, crayons) in gentle orbiting rotation. Background: large morphing blob shapes in yellow, mint, and pink with slow animation. Headline above: "Learning is an Adventure! 🦉" Two CTAs below: "Download Free" (pink) and "Watch Demo" (mint outline).
3. **Learning Subjects** — Six colorful rounded cards in 3x2 grid: Bangla Alphabet (yellow), English ABC (mint), Math Fun (pink), Science World (yellow), Drawing & Art (mint), Stories & Rhymes (pink). Each card has a playful illustration icon, subject name, and lesson count (e.g., "45+ lessons"). Cards bounce on hover.
4. **How Kids Learn** — Horizontal illustrated flow (designed like a game map): "Watch" (animated lessons) → "Play" (interactive games) → "Practice" (quizzes) → "Earn" (stars and badges). Each step is a bubble on a winding path with a short description.
5. **For Parents** — Split section: left side lists parent features (Progress Dashboard, Screen Time Controls, Offline Mode, No Ads Ever, Teacher-Designed Curriculum). Right side shows parent dashboard screenshot mockup. Clean, reassuring design for the adult audience.
6. **Pricing** — Two fun cards: "Free Explorer — ৳0" (10 lessons per subject, basic games) and "Premium Star — ৳299/month" (unlimited lessons, all subjects, progress reports, offline mode). Premium card is larger with a sparkle animation and "Most Popular ⭐" badge. Family plan: "৳499/month for up to 4 children."
7. **Reviews from Parents** — Three review cards with parent photo, name, child's age: "'My 5-year-old learned the Bangla alphabet in 2 weeks!' — Nasreen Akter, mother of Aryan (5)." Star ratings. Cards have pastel-colored backgrounds.
8. **Footer** — Warm white background with colorful top border (striped in yellow, mint, pink). Two columns: App download (iOS/Android badges + QR), Company info + support email. Mascot owl waving goodbye. "Made with ❤️ in Bangladesh for every curious child."

## ✨ Animations & Interactions
- Page Load: Blob shapes begin morphing on page load. Tablet mockup floats up from bottom with bounce. Owl mascot waves (CSS sprite animation). Floating icons start orbiting. Headline bounces in letter by letter.
- Scroll Behavior: Subject cards bounce in with spring physics (one by one with stagger). Game map path draws itself on scroll. Parent features check themselves one by one. Pricing cards pop in with confetti on Premium.
- Hover States: Subject cards bounce (spring effect) and slightly rotate. Blob shapes shift color subtly on nearby hover. Parent features highlight with mint background. Download buttons pulse.
- Micro-interactions: Owl mascot has idle animations (blinks, tilts head) continuously. Stars on Premium card sparkle intermittently. Floating education icons gently spin. QR code has a subtle pulse inviting scan.

## 🧩 Key Components
1. **Morphing blob background shapes** — CSS animated organic shapes with color transitions
2. **Device mockup with animated mascot** — Tablet showing app screenshot with CSS-animated owl character
3. **Orbiting educational icons** — Floating ABCs, numbers, and subject icons in circular CSS animation
4. **Game-map learning flow** — Winding illustrated path connecting learning steps
5. **Spring-physics card interactions** — Bouncy hover effects on subject and pricing cards

## 📱 Responsive Strategy
- Mobile (768px): Blob shapes reduce in number and size. Tablet mockup scales to phone mockup. Orbiting icons reduce to 4. Subject grid goes 2-column. Game map becomes vertical. Pricing stacks with Premium on top.
- Tablet (1024px): Full blob animation. Subject grid stays 3x2. Device mockup stays tablet size.
- Download CTA becomes a full-width sticky bottom bar on mobile. All animations simplified for performance on older devices (common for parents using affordable phones).

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
