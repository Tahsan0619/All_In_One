# Coaching Center — Design Plan

## 🎯 Client Profile
- **Industry**: Tutorial/Coaching Center for Board Exam Preparation
- **Target Audience**: SSC and HSC students (14-18) and their parents in Dhaka seeking structured coaching for board exams, university admission tests, and competitive exams like BCS
- **Business Goal of This Landing Page**: Drive student enrollment inquiries for upcoming batches and free demo class registrations
- **BD Market Context**: Coaching centers are a massive industry in Bangladesh — nearly every student attends one. Competition is intense, and parents make decisions based on results, faculty reputation, and word-of-mouth. A data-driven website with proven results converts.
- **International Appeal**: Clean, results-oriented design that could work for SAT prep in the US or A-level tutoring in the UK — performance metrics front and center, with a modern educational platform feel

## 🎨 Visual Identity

### Aesthetic Direction
"Data-driven confidence with structured clarity — a coaching center that leads with results, not promises, wrapped in clean modern design"

### Color System
- Primary: #264653 — Deep Teal (intellectual depth, serious focus, and calm confidence — darker than typical teal, it says 'we mean business')
- Secondary: #E9F5F2 — Frost Teal (lightest teal wash for background sections — clean and studious)
- Accent: #E9C46A — Warm Gold (achievement, excellence, top scores — used for result highlights and CTAs)
- Background: #FFFFFF — Pure White (clean, structured, no distraction — an exam paper's canvas)
- Text: #1D3557 — Midnight Blue (deep, serious, professional — carries authority without harshness)
- Rationale: Deep teal communicates intellectual seriousness without the coldness of navy blue. Gold accent directly associates with achievement and top marks — every parent wants gold for their child. The overall palette feels like a prestigious institution, not a cramming shop.

### Typography
- Display Font: Sora — A geometric sans-serif with a futuristic, confident personality. Its wide proportions and clean forms feel like a modern performance dashboard — data-driven and precise.
- Body Font: Poppins — Geometric, highly readable, and universally clean. Its circular forms pair well with Sora's geometry while providing excellent body text legibility for course descriptions and schedules.
- Font Size Scale: Hero headline 58px, subheadline 22px, body 16px, CTA 15px semi-bold

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"A results-driven hero that leads with hard numbers — three massive animated counters in a row (GPA-5 count, University admission %, Years of operation) with a flowing line graph animation behind them that traces upward like a performance chart. The data IS the hero."

## 🗂️ Page Sections (in order)
1. **Navbar** — White, clean. Logo left (book + teal shield icon + center name "AcadeMind"). Links: Programs, Results, Faculty, Branches, Contact. "Enroll Now" warm gold button right. Thin teal top banner: "🎉 HSC 2025 Results: 312 students scored GPA-5!" Sticky.
2. **Hero** — Three massive stat counters spanning the width: "312 GPA-5 Students", "97.8% Pass Rate", "18 Years of Excellence." Behind the counters, a subtle animated SVG line graph traces upward (teal line on light background). Below: subheadline "Dhaka's Most Trusted Coaching Center" and two CTAs: "Enroll for 2027 Batch" (gold) and "Book Free Demo Class" (teal outline).
3. **Programs Offered** — Horizontal tab interface: SSC Preparation, HSC Science, HSC Commerce, HSC Arts, University Admission, BCS Preliminary. Each tab shows: subjects covered, batch schedule, class size (max 25 students), fee range (৳3,000-8,000/month), and start dates. Teal selected tab indicator.
4. **Our Results** — Full-width data visualization section: yearly results bar chart (animated) showing GPA-5 count growth over 5 years. Below: notable results cards — "Rafiq Islam — HSC 2025 Dhaka Board 3rd", "45 students admitted to DU in 2025", "18 Buet admissions." Gold accent on achievement numbers.
5. **Faculty** — Grid of 6 featured teachers: photo, name (e.g., "Masud Rahman Sir — M.Sc Physics, DU, 15 years experience"), subject, student rating (4.9/5.0), and one student testimonial quote. Cards have teal left border.
6. **Why AcadeMind** — Six comparison points (us vs. other centers): "25 students per batch vs. 60+", "Daily practice exams vs. occasional tests", "1-on-1 doubt clearing vs. no support", "Parent progress reports vs. none", "Digital class recordings vs. none", "Money-back guarantee vs. none." Presented as a comparison table with teal checkmarks vs. gray X marks.
7. **Branch Locations** — Card layout for 4 branches: Dhanmondi (main), Uttara, Mirpur, Chittagong. Each card has address, map thumbnail, operating hours, and "Visit This Branch" link. Cards have a subtle teal shadow.
8. **Footer** — White background, teal top border. Three columns: Company info + helpline (01XXX-XXXXXX, available 9AM-9PM), Programs quick links, Social media (Facebook, YouTube channel with class recordings). Bottom: "Registered with Ministry of Education. © 2026 AcadeMind."

## ✨ Animations & Interactions
- Page Load: Stat counters roll up from 0 to final numbers over 2.5 seconds. Line graph draws itself left-to-right behind the counters. Hero subheadline fades in after counters complete. Gold CTA pulses once.
- Scroll Behavior: Program tab content slides left-to-right on tab switch. Results bar chart bars grow upward when section enters view. Faculty cards stagger-fade in. Comparison checkmarks pop in sequentially.
- Hover States: Program tabs get teal underline slide. Faculty cards lift with deeper shadow showing full rating. Comparison row highlights with frost teal background. Branch cards show map zoom. CTA buttons darken with scale.
- Micro-interactions: Results banner at top of page has a subtle auto-scroll between multiple achievements. Tab switch has smooth content crossfade. Faculty stars shimmer on hover. Counter numbers have comma-separator animation.

## 🧩 Key Components
1. **Animated stat counter hero with SVG line graph** — Rolling counters with background chart animation
2. **Program tab interface** — Horizontal tabs switching between exam categories with schedule details
3. **Results bar chart visualization** — Animated yearly comparison chart with hover tooltips
4. **Comparison table** — Visual us-vs-competitors feature comparison
5. **Branch location cards with map thumbnails** — Location finder with embedded map previews

## 📱 Responsive Strategy
- Mobile (768px): Hero counters stack vertically (one per row) with chart behind. Programs tabs become a dropdown selector. Results chart becomes a simplified number list. Comparison table switches to accordion (each point expandable). Branch cards stack.
- Tablet (1024px): Hero counters stay in row but smaller. Programs tabs stay horizontal. Faculty goes 2x3.
- Results banner scrolls horizontally on mobile. "Enroll Now" becomes a sticky bottom bar.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
