# HR & Recruitment Agency — Design Plan

## 🎯 Client Profile
- **Industry**: Human Resources, Talent Acquisition & Recruitment
- **Target Audience**: HR managers at Bangladeshi companies looking to outsource recruitment, plus job-seeking professionals (mid-career, 25-40 age group) in Dhaka, Chittagong, and Sylhet
- **Business Goal of This Landing Page**: Dual conversion — employers submit a staffing request form; candidates upload their CV for the talent pool
- **BD Market Context**: Bangladesh's formal job market is booming with IT, pharma, and financial sectors competing for talent. Most recruitment agencies still rely on bKash-era websites. A modern platform builds instant credibility.
- **International Appeal**: Energetic, tech-forward design that feels like a global talent platform (think LinkedIn meets a boutique headhunter) — not a local job board

## 🎨 Visual Identity

### Aesthetic Direction
"Energetic professionalism with a human-first warmth — bold and optimistic like your best career day"

### Color System
- Primary: #E85D04 — Vibrant Tangerine (energetic, optimistic, action-oriented — signals momentum and opportunity)
- Secondary: #FFF3E4 — Warm Cream (softens the boldness, keeps pages feeling approachable)
- Accent: #1B4332 — Forest Depth (grounding contrast, used for text overlays and secondary CTAs)
- Background: #FFFFFF — Clean White (professional canvas that lets the orange pop)
- Text: #1A1A1A — Near Black (maximum readability for job descriptions and content-heavy areas)
- Rationale: Orange radiates energy and positivity — essential for a recruitment brand. Forest green grounds it and prevents the design from feeling too casual. The warm cream sections break up white space with coziness.

### Typography
- Display Font: Josefin Sans — A vintage-inspired geometric sans with elegant thin weights and distinctive character. It feels modern yet approachable, like a firm that values both tradition and innovation.
- Body Font: DM Sans — Clean, geometric, and highly readable. Its neutral personality lets the display font shine while keeping job listings and content easy to scan.
- Font Size Scale: Hero headline 68px, subheadline 20px, body 16px, CTA 15px semi-bold

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"An asymmetric hero grid with a dynamic search bar front and center — users can immediately type a job title or skill, and the entire hero section features colorful overlapping circles representing connected talent (like a living network visualization)"

## 🗂️ Page Sections (in order)
1. **Navbar** — White background, logo left (bold wordmark in tangerine), links center (For Employers, For Candidates, Industries, About), two side-by-side CTAs right: "Post a Job" (orange solid) and "Upload CV" (forest green outline). Sticky with shadow on scroll.
2. **Hero** — Asymmetric layout with a large search bar in the upper-center ("Search by job title, skill, or company..."). Background has overlapping colorful circles (orange, green, cream) creating a network/connection motif. Left side has headline "Find Your Next Chapter." Right side has a mosaic of small circular headshots of diverse professionals. Bottom has trending job tags.
3. **Employer Services** — Three feature cards in a row: "Executive Search" (headhunting for C-suite), "Volume Hiring" (bulk recruitment for factories/BPOs), "HR Outsourcing" (payroll + compliance). Each card has a unique illustration-style icon, description, and "Learn More" arrow link.
4. **How It Works (Dual Track)** — Split section: left side shows 4 steps for employers (Post → We Screen → Interview → Hire), right side shows 4 steps for candidates (Upload CV → Get Matched → Interview Prep → Land the Job). Connected by a vertical divider with a handshake icon at center.
5. **Industry Specializations** — Horizontal scrollable tags/badges for industries: IT & Software, Banking & Finance, Pharmaceuticals, Garments/RMG, Telecom, FMCG, NGO/Development. Clicking a tag shows a brief stat (e.g., "IT & Software: 340+ placements this year").
6. **Success Stories** — Alternating left-right testimonial blocks. Employer: "Zisan Mahmud, Head of HR, TechPulse BD — 'They filled 12 senior dev positions in 3 weeks.'" Candidate: "Fahmida Akter, UX Designer — 'Went from job hunting to a 60% salary jump in 45 days.'"
7. **Latest Openings** — Grid of 6 job cards with title, company, location (Dhaka/Chittagong/Remote), salary range (৳45K-70K/month), and "Apply Now" button. Cards have a tangerine left border and subtle hover animation.
8. **Footer** — White background with orange top border. Three columns: Company info (address: Uttara Sector 7, Dhaka), For Employers links, For Candidates links. Social icons (LinkedIn, Facebook). Bottom: copyright + privacy policy link.

## ✨ Animations & Interactions
- Page Load: Network circles in hero animate outward from center like ripples. Search bar slides down into position. Headline fades in with a subtle left-to-right reveal.
- Scroll Behavior: Employer service cards pop up with stagger. Dual-track steps animate sequentially (left side first, then right). Job cards slide in from bottom.
- Hover States: Service cards scale 1.03x with deeper shadow. Job cards get an orange left border that expands. Industry tags pop with orange background fill. CTA buttons shift color with a smooth 200ms transition.
- Micro-interactions: Search bar has a subtle pulse glow when focused. Industry tags show a brief counter animation when clicked. The handshake icon in the dual-track section rotates slightly on scroll.

## 🧩 Key Components
1. **Dual-purpose search bar** — Autocomplete-ready input with trending tags below
2. **Split employer/candidate process timeline** — Two parallel vertical timelines with central connector
3. **Job listing cards** — Compact cards with salary, location badges, and quick-apply button
4. **Industry tag horizontal scroller** — Scrollable badge row with click-triggered stats reveal
5. **Network circle animation** — CSS animated overlapping circles creating a talent connectivity visual

## 📱 Responsive Strategy
- Mobile (768px): Search bar takes full width with simplified hero (circles become a subtle background pattern). Dual-track splits into tabbed view (toggle between Employer/Candidate steps). Job cards stack vertically. Navbar collapses to hamburger with dual CTAs visible.
- Tablet (1024px): Hero grid simplifies — search bar centered with headshots row below. Service cards go 2+1 layout.
- Search bar remains prominent and accessible at all breakpoints. Job cards are thumb-friendly for mobile browsing.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
