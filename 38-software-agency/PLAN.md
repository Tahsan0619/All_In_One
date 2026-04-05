# Software Agency — Design Plan

## 🎯 Client Profile
- **Industry**: Custom Software Development Agency, Web & Mobile App Development
- **Target Audience**: Business owners, startup founders, and project managers (25-50) in Bangladesh and globally who need custom web apps, mobile apps, ERPs, and digital transformation services
- **Business Goal of This Landing Page**: Generate project inquiry leads through a contact form and showcase portfolio credibility
- **BD Market Context**: Bangladesh's IT outsourcing industry generated $1.3B+ in exports. Dhaka's Basis Softexpo, BASIS membership, and thousands of software companies make this a competitive market — agencies need strong differentiation.
- **International Appeal**: Think Toptal or Thoughtbot level — clean, professional, data-driven proof of capability. International clients need to trust a BD agency with serious projects.

## 🎨 Visual Identity

### Aesthetic Direction
"Clean engineering precision — the aesthetic of a well-documented codebase. White space speaks confidence, blue communicates trust, and every element is as deliberate as clean code"

### Color System
- Primary: #3A86FF — Bright Blue (the color of trust, technology, and professional reliability — a blue that's vivid enough to feel modern but mature enough for enterprise clients)
- Secondary: #1A1A2E — Code Dark (dark navy for code blocks, headers, and contrast sections)
- Accent: #FF6B6B — Soft Coral (a warm human touch against the cool technical blue — used for CTAs and highlights)
- Background: #FAFBFC — GitHub White (the specific off-white of a code editor light theme — feels technical without being sterile)
- Text: #24292E — GitHub Dark (the text color of well-formatted documentation — optimal reading contrast)
- Rationale: Bright blue is the universal color of tech trust. GitHub-inspired whites and darks feel native to the software world. Coral accent adds approachability and draws eyes to conversion elements.

### Typography
- Display Font: Lexend — A font specifically designed for readability and reading proficiency by Dr. Bonnie Shaver-Troup. Its open letterforms and optimal spacing communicate "we care about user experience" — exactly what a software agency should say through typography.
- Body Font: Plus Jakarta Sans — A modern geometric sans-serif with personality. Cleaner than generic fonts, it handles both marketing copy and technical descriptions well.
- Font Size Scale: Hero headline 52px, subheadline 18px, body 16px, case study titles 28px, code snippets 14px monospace

### Theme
- [ ] Light  [ ] Dark  [x] Mixed

### Unique Visual Hook
"The hero features a 3x2 grid of actual project case study cards — each card shows a project screenshot, tech stack badges (React, Node, etc.), and a brief result metric ('↑ 340% user engagement'). On hover, each card flips to reveal the project details. The grid layout itself is arranged like a Kanban/Trello board — subtly communicating project management."

## 🗂️ Page Sections (in order)
1. **Navbar** — Clean white bar with subtle bottom shadow. Logo: "{CS}" monogram in bright blue + "CodeSphere" in Lexend. Links: Services, Portfolio, Process, Careers, Blog. "Start a Project" coral button right. Sticky with opacity transition.
2. **Hero** — Split: left side has large headline "We Build Software That Scales" in Lexend, subtext "From Dhaka to the world — 8 years, 200+ projects, 40+ engineers building the future of businesses." Below: "Start a Project" coral button + "View Our Work" blue outline button. Right side: 3x2 grid of actual case study cards (screenshots + tech badges + result metrics). Cards flip on hover.
3. **Client Logos** — Subtle gray logo strip: "Trusted by companies across Bangladesh and 12 countries." 8-10 client logos (Grameenphone, bKash, Pathao, Chaldal, and international logos) in grayscale, full color on hover.
4. **Services** — Three-column service cards on white: "Custom Web Applications" (React, Angular, Vue icons), "Mobile App Development" (iOS, Android, Flutter icons), "Enterprise Solutions" (ERP, CRM, API icons). Each card with icon cluster, description, and tech stack badges.
5. **Our Process** — Four-step horizontal timeline: "Discovery → Design → Develop → Deploy". Each step is a numbered circle with Lexend label and brief text. Active step highlighted in blue. Connected by a subtle blue line. Below each: estimated timeline range.
6. **Featured Projects** — Two large case studies side by side: "Inventory Management System for Rahman Group — React + Node.js + PostgreSQL. Reduced manual processing by 73%." and "Patient Portal for Popular Diagnostic — React Native + Firebase. 15,000+ monthly active users." Each with screenshot, tech badges, and results.
7. **Team & Culture** — Brief section: "40+ engineers, designers, and PMs. Remote-first since 2020." Grid of team photos (circular, slight shadow). "We're Hiring" coral badge link. Brief values: "Clean Code. Clear Communication. Client First."
8. **Testimonials** — Two client quotes on dark cards: "'CodeSphere rebuilt our entire logistics platform in 4 months. They feel like an extension of our team.' — Kamal Hossain, CTO, SwiftDeliver" + star ratings.
9. **CTA Section** — Light blue section: "Ready to Build Something Great?" "Tell us about your project and get a free estimation within 48 hours." "Start a Project →" coral button. Below: "Or email projects@codesphere.com.bd"
10. **Footer** — Dark navy section with white text. Four columns: Services, Company, Resources, Legal. "A proud member of BASIS. Made with ❤️ in Dhaka." Social icons. "ISO 9001:2015 Certified" badge.

## ✨ Animations & Interactions
- Page Load: Hero text slides in from left. Case study card grid assembles from bottom with stagger (each card 100ms delay). Logos fade in.
- Scroll Behavior: Client logos slide in. Service cards rise with stagger. Process timeline draws its connecting line progressively. Featured projects reveal with slide-up. Team photos pop in.
- Hover States: Case study cards in hero flip to reveal details (3D flip with backface). Service cards lift with blue shadow. Process steps pulse. Client logos colorize. Team photos scale slightly.
- Micro-interactions: Tech stack badges have subtle border glow. "Start a Project" button has gentle coral pulse. Step numbers increment on scroll. Case study metrics count up on reveal.

## 🧩 Key Components
1. **Flipping case study card grid** — 3x2 grid of project cards with 3D flip on hover showing details
2. **Tech stack badge system** — Styled technology logo badges (React, Node, etc.) reused across sections
3. **Progressive process timeline** — Four-step horizontal timeline that draws its connecting line on scroll
4. **Project metrics counters** — Animated count-up numbers for project results
5. **Client logo bar** — Grayscale to color hover transition for trust indicators

## 📱 Responsive Strategy
- Mobile (768px): Hero becomes stacked — text block full-width, case study grid becomes 2-column (showing 4 cards). Services stack single column. Process becomes vertical timeline. Featured projects stack. Team photos reduce to 6.
- Tablet (1024px): Hero stays split but with smaller card grid (2x2). Services stay 3-column. Process horizontal.
- "Start a Project" becomes sticky bottom bar on mobile. Card flip becomes card expand (slide down detail) on touch devices.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
