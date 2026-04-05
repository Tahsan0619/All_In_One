# School Website — Design Plan

## 🎯 Client Profile
- **Industry**: K-12 Education, Primary & Secondary School
- **Target Audience**: Parents of school-age children (3-17) in Dhaka seeking quality English-medium or bilingual education; current parents needing a school portal; prospective students researching schools
- **Business Goal of This Landing Page**: Drive parents to submit an admission inquiry form or book a campus visit
- **BD Market Context**: Bangladesh's private school market is fiercely competitive in Dhaka. Parents in Gulshan, Dhanmondi, and Uttara compare schools obsessively. A polished, informative website that showcases campus life and results wins admissions.
- **International Appeal**: The warm, modern energy of top international school websites (think United World Colleges or Singapore American School) — informative yet emotionally engaging, showing happy students learning

## 🎨 Visual Identity

### Aesthetic Direction
"Playful optimism with academic confidence — a school that clearly prioritizes both joy and excellence, where learning looks like an adventure"

### Color System
- Primary: #FF6B35 — Playful Tangerine (warm, energetic, and optimistic — the color of childhood enthusiasm and creative energy)
- Secondary: #1B4965 — Academic Navy (grounding, trustworthy, institutional — provides the serious backbone parents need to see)
- Accent: #FFD23F — Sunshine Yellow (bright, cheerful, highlight color for badges and callouts)
- Background: #FFF9F2 — Warm Parchment (soft, welcoming, like a new textbook)
- Text: #2D2D2D — Dark Charcoal (readable and friendly, not intimidating)
- Rationale: Tangerine is warm and approachable without being childish — it's serious enough for a school that values academics but joyful enough to show student life. Navy provides institutional credibility. Yellow highlights create sun-drenched energy.

### Typography
- Display Font: Baloo 2 — A rounded, friendly display font with South Asian character support. Its warm, bubbly letterforms are perfect for a school: approachable, cheerful, and age-appropriate for both kids and parents.
- Body Font: Hind Siliguri — Designed for Bangla and Latin, excellent for bilingual school content. Clean, wide, and highly readable — perfect for academic information that parents will carefully read.
- Font Size Scale: Hero headline 52px, subheadline 20px, body 16px, CTA 15px semi-bold

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"An illustrated hero with animated characters — CSS-animated children reading books, doing science experiments, and playing sports, drawn in a colorful flat-illustration style. The illustrations surround the headline like a school mural, and small elements (birds, stars, books) gently float upward in a continuous loop."

## 🗂️ Page Sections (in order)
1. **Navbar** — Warm parchment background with school crest/logo left (shield with book icon + school name). Links: Admissions, Academics, Campus Life, Parents Portal. "Apply Now" tangerine button right. "📞 Parent Helpline: 01XXX-XXXXXX" above navbar in a thin navy bar. Sticky.
2. **Hero** — Illustrated scene: flat-design characters of students in school uniforms (diverse ages, activities) surround the centered headline "Where Curiosity Meets Confidence." Small animated elements float upward (book icons, stars, pencils). Below: "Admissions Open for 2027" sunshine yellow badge and two CTAs: "Apply Now" (tangerine) and "Book Campus Visit" (navy outline).
3. **Academic Programs** — Four tabs: Pre-School (3-5), Primary (6-10), Secondary (11-14), Higher Secondary (15-17). Each tab reveals: curriculum overview (Cambridge/National), key subjects, unique features. Tab headers are tangerine with navy selected-state.
4. **Why This School** — Six icon blocks in 3x2 grid: "Cambridge Curriculum", "Bilingual Excellence", "25-Student Class Size", "99.2% SSC Pass Rate", "34 Clubs & Societies", "Smart Classroom Tech". Each with a colorful icon, stat, and one-line explanation.
5. **Campus Gallery** — Image carousel of campus photos: classrooms, science lab, library, playground, auditorium, art room. Large photos with small caption tags. Manual navigation dots + auto-advance.
6. **Student Achievements** — Horizontal scroll of achievement cards: "Rafi Ahmed — National Math Olympiad Gold 2025", "Robotics Team — Regional Champions", "Debate Society — Interschool Finals." Cards have sunshine-yellow left accent and student photo.
7. **Admission Process** — Vertical timeline: "Step 1: Online Application" → "Step 2: Entrance Assessment" → "Step 3: Parent Interview" → "Step 4: Welcome to the Family." Timeline in tangerine with navy dots. Each step has a brief description and required documents.
8. **Footer** — Navy background with white text. Three columns: School address (Uttara Sector 4, Dhaka) + Google Maps link, Quick Links (Admissions, Calendar, Fee Structure, Careers), Contact (phone, email, Facebook page). Bottom: "Affiliated with University of Cambridge International Examinations" badge.

## ✨ Animations & Interactions
- Page Load: Illustrated characters animate in from sides (students walk/run into position). Floating elements (books, stars) begin their upward drift. Headline bounces in with spring easing. "Admissions Open" badge pops in with confetti-like particles.
- Scroll Behavior: Academic tabs reveal with slide-up. Why/stats icons pop in with stagger (each 0.15s delay). Gallery photos crossfade on auto-advance. Achievement cards slide in from right.
- Hover States: Academic tabs glow with tangerine background. Why-icons bounce. Gallery dots scale. Achievement cards elevate with shadow. CTA buttons warm in color.
- Micro-interactions: Academic tab switch has smooth content crossfade. "Admissions Open" badge has a subtle pulse. Illustrated characters have idle animations (a student turns a book page, another bounces a ball). Campus Visit CTA has a calendar icon that flips.

## 🧩 Key Components
1. **Animated illustrated hero characters** — Flat-design CSS animated school children with floating element particles
2. **Tabbed academic program viewer** — Tab interface switching between age groups with smooth content transitions
3. **Achievement scroll strip** — Horizontal scrolling cards with student photos and accomplishment details
4. **Vertical admission timeline** — Step-by-step visual process with tangerine progression
5. **Campus photo carousel** — Large format image carousel with captions and navigation dots

## 📱 Responsive Strategy
- Mobile (768px): Illustrated hero simplifies (fewer characters, smaller scene). Academic tabs become an accordion (expandable sections). Stats grid goes 2-column. Gallery becomes swipeable full-width. Admission timeline stays vertical.
- Tablet (1024px): Hero illustration scales down but maintains composition. Stats grid stays 3x2. Gallery shows 1.5 images for peek effect.
- Parent helpline number always visible. "Apply Now" becomes a sticky bottom button on mobile.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
