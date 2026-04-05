# Online Course Platform — Design Plan

## 🎯 Client Profile
- **Industry**: EdTech, Online Learning & Skills Platform
- **Target Audience**: Young professionals (20-35) in Bangladesh seeking career-boosting skills (programming, design, marketing, English), university students supplementing education, and career-changers learning new fields
- **Business Goal of This Landing Page**: Drive course enrollments and free trial signups
- **BD Market Context**: Bangladesh's online learning market is exploding — platforms like 10 Minute School proved the demand. But most platform websites feel like marketplaces, not learning experiences. A design that communicates quality and outcomes wins the premium segment.
- **International Appeal**: The sleek product design of Coursera's newer pages or Brilliant.org — tech-forward, content-rich, and designed to make learning feel exciting, not obligatory

## 🎨 Visual Identity

### Aesthetic Direction
"Electric knowledge — dark, immersive, and tech-native, like stepping into a futuristic learning lab where every course is a portal to a new skill"

### Color System
- Primary: #6C63FF — Electric Violet (innovation, creativity, and the future of learning — stands out from typical blue EdTech brands)
- Secondary: #F8F7FF — Ghost White (lightest violet tint for content sections — creates cohesion with the primary)
- Accent: #00D9A6 — Neon Mint (success, completion, progress — used for progress bars, achievements, and primary CTAs)
- Background: #0E0E1A — Learning Dark (dark mode optimized for screen learning — reduces eye strain)
- Text: #E8E8F0 — Soft Lavender White (warm enough on dark backgrounds to read for hours)
- Rationale: Electric violet is the color of creativity and innovation — it immediately signals "this isn't your boring classroom." Dark backgrounds are preferred by the target tech-savvy audience and reduce eye fatigue for screen-based learning. Neon mint for CTAs creates an irresistible "start learning" energy.

### Typography
- Display Font: Space Grotesk — A proportional monospace-inspired sans-serif with a technical personality. It feels like the future of education — smart, slightly nerdy, and distinctly digital. Perfect for a platform that teaches tech skills.
- Body Font: Figtree — Modern, clean, and perfectly legible at screen reading sizes. Its open forms work beautifully on dark backgrounds and in course descriptions.
- Font Size Scale: Hero headline 64px, subheadline 22px, body 16px, CTA 15px semi-bold

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"The hero section features a live-animated mockup of the platform's course interface — a floating dashboard screenshot with course cards, progress bars, and completion badges, surrounded by decorative floating geometric elements (hexagons, dots, lines) that orbit slowly in 3D space, creating a sense of a living learning ecosystem"

## 🗂️ Page Sections (in order)
1. **Navbar** — Transparent on hero, solid dark on scroll. Logo left (geometric brain icon + "SkillForge" in Space Grotesk). Links: Courses, Paths, Pricing, For Teams. "Start Learning Free" neon mint button right. User avatar placeholder far right for logged-in state.
2. **Hero** — Dark background with floating platform screenshot (course dashboard mockup) centered, surrounded by orbiting geometric elements (hexagons, circles, connection lines). Left-aligned headline: "Master Skills That Matter." Subline: "500+ courses in Tech, Design & Business — built by industry experts." Two CTAs: "Explore Courses" (mint) and "Try Free for 7 Days" (violet outline). Decorative code snippets float faintly in background.
3. **Popular Courses** — Horizontal scroll of course cards (6 visible at a time with arrows): each card shows course thumbnail, title ("Python for Data Science"), instructor name, rating (4.8 ★), duration (12 hours), enrolled count (3,400+), price (৳1,500 or Free badge). Cards have violet top accent.
4. **Learning Paths** — Three large path cards: "Frontend Developer Path (6 courses, 3 months)", "Digital Marketing Pro (5 courses, 2 months)", "Data Analyst (7 courses, 4 months)". Each shows course thumbnails in a stacked cascade, completion time, and a progress visualization. Mint progress bars.
5. **How the Platform Works** — Animated 4-step horizontal flow: "Choose" (browse catalog) → "Learn" (video + interactive exercises) → "Build" (real projects) → "Certify" (verified certificate). Each step has a mockup screenshot. Connecting lines glow on scroll.
6. **Instructor Showcase** — Grid of 4 featured instructors: large photos with dark overlay, name (e.g., "Mehedi Hasan — Senior Developer, Grameenphone"), courses taught, student count. "Teach on SkillForge" small link at bottom.
7. **Student Success** — Testimonial + stats combo: left side has scrolling testimonials ("I got hired at bKash after completing the Frontend Path" — Sakib Al Hasan, 24), right side has three stats: "45,000+ students", "92% completion rate", "78% report career impact." Stats have mint accent.
8. **Footer** — Dark background. Four columns: Company, Popular Courses, Resources (blog, careers, help), Download App. Bottom: social icons + "Made in Bangladesh 🇧🇩 for the world" tagline.

## ✨ Animations & Interactions
- Page Load: Platform screenshot floats up from below center. Geometric elements begin orbiting (continuous CSS 3D transform). Headline reveals with a left-to-right wipe. Code snippets in background type themselves.
- Scroll Behavior: Course cards slide in with stagger. Learning path progress bars fill on scroll entry. How-it-works steps light up sequentially. Instructor photos parallax slightly. Stats count up.
- Hover States: Course cards lift with violet glow shadow and preview animation (thumbnail pulses). Path cards show progress bar animation. Instructor cards brighten. CTA buttons glow with mint aura.
- Micro-interactions: Course rating stars shimmer. Progress percentages tick up. "Free" badge has a subtle glow pulse. Background code stops typing and restarts on mouse move. Newsletter input border goes mint on focus.

## 🧩 Key Components
1. **Floating platform dashboard mockup** — 3D-perspective screenshot with orbiting geometric elements
2. **Course card carousel** — Rich cards with rating, duration, price, and enrollment stats
3. **Learning path progress visualizer** — Stacked course cascade with animated progress bar
4. **Background code typer** — Decorative code snippets that type themselves in the hero background
5. **Step connector glow flow** — How-it-works horizontal flow with scroll-activated glowing connections

## 📱 Responsive Strategy
- Mobile (768px): Platform mockup shrinks and orbiting elements reduce to 3 (from 8+). Course cards become full-width swipeable. Learning paths stack vertically. How-it-works becomes vertical timeline. Background code hidden for performance.
- Tablet (1024px): Platform mockup stays but with fewer orbiting elements. Course carousel shows 3 cards. Paths stay in row but compact.
- "Start Learning Free" becomes a sticky bottom bar on mobile. Course search accessible from every screen state.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
