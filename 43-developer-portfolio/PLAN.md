# Developer Portfolio — Design Plan

## 🎯 Client Profile
- **Industry**: Software Developer Personal Portfolio, Full-Stack / Frontend Engineer
- **Target Audience**: Tech recruiters, hiring managers, startup founders, and fellow developers (25-45) globally who are evaluating a Bangladeshi developer for remote positions, freelance contracts, or collaboration
- **Business Goal of This Landing Page**: Attract job offers, freelance contracts, and open-source collaborators by showcasing skills, projects, and professional credibility
- **BD Market Context**: Bangladesh has 600,000+ IT professionals, many working remotely for international clients. The developer portfolio is their #1 marketing tool. Competition is fierce — a BD developer needs to stand out against Indian, Pakistani, and Eastern European developers on platforms like Toptal, Upwork, and direct applications.
- **International Appeal**: The benchmark is Brittany Chiang's v4 (brittanychiang.com) — dark, terminal-inspired, technically impressive, and effortlessly cool. The site itself should BE a portfolio piece, demonstrating the developer's coding skills through its implementation.

## 🎨 Visual Identity

### Aesthetic Direction
"Code is poetry — the aesthetic of a perfectly configured VS Code setup at 2AM. Dark backgrounds, syntax-highlighted text, terminal green accents, and the meditative focus of a developer in flow state. The website itself is a demonstration of skill."

### Color System
- Primary: #64FFDA — Terminal Green (the iconic accent color of developer portfolios — it says 'I live in the terminal'. Bright enough to highlight on dark backgrounds, specific enough to feel intentional)
- Secondary: #0A192F — Deep Navy (the dark blue-black of a premium code editor theme — warmer than pure black, easier on developer eyes accustomed to dark meetings)
- Accent: #FF6B6B — Error Red (used sparingly for hover states and important links — like a syntax error that demands attention)
- Background: #0A192F — Deep Navy (same as secondary — unified dark canvas)
- Text: #CCD6F6 — Slate Light (the soft blue-gray of code comments — readable without the harshness of pure white on dark)
- Rationale: This is the developer's native color space — dark editor themes, terminal greens, careful accent colors. It signals "I'm a real developer, not a designer playing developer." The palette is battle-tested across thousands of dev portfolios for a reason.

### Typography
- Display Font: JetBrains Mono — THE developer's font. A monospace typeface designed by JetBrains specifically for developers. Using it as a display font says "code is my design language." Its ligatures and clean forms are instantly recognizable to any developer.
- Body Font: Figtree — A geometric sans-serif with excellent readability on dark backgrounds. Modern, clean, and slightly warmer than typical technical fonts — adding a human touch to the developer aesthetic.
- Font Size Scale: Hero name 64px monospace, section headers 28px, body 16px, code snippets 14px monospace with syntax highlighting, project titles 22px

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"The hero simulates a terminal session. On load, a blinking cursor appears on a dark screen with a prompt: '$ cat about.txt' — then the developer's introduction types out line by line as if reading a file. Then '$ ls projects/' shows a directory listing of projects. Each line is clickable and scrolls to that project section. The entire hero feels like SSHing into the developer's brain."

## 🗂️ Page Sections (in order)
1. **Navbar** — Fixed left sidebar (desktop) / top bar (mobile). Logo: "<FA />" monogram in terminal green JetBrains Mono. Navigation links numbered: "01. About", "02. Experience", "03. Projects", "04. Contact". "Resume" button: green outline. Social icons at sidebar bottom: GitHub, LinkedIn, Twitter/X, email.
2. **Hero** — Full-viewport deep navy. Left-aligned terminal simulation: "$ whoami → Farhan Alam", "$ cat about.txt →" then typing: "Full-stack developer from Dhaka, Bangladesh. I build accessible, pixel-perfect web experiences." Then "$ ls projects/ →" shows: "bkash-dashboard/   e-commerce-platform/   open-source-cli/   ai-chatbot/" Each entry is clickable. Right side: subtle geometric line art (constellation dots connected by thin green lines).
3. **About** — Two-column: left is text: "Hello! I'm Farhan. I started coding in 2016 when I built a terrible calculator app and never stopped. Today I've worked with startups, agencies, and enterprises to build products used by millions. Currently, I'm a Senior Frontend Engineer at bKash building payment experiences for 65 million users." Right: casual photo (developer at desk with monitors showing code). Below text: tech stack grid — small icons/badges: JavaScript, TypeScript, React, Next.js, Node.js, Python, PostgreSQL, AWS, Docker, Git.
4. **Experience** — Tabbed timeline: tabs on left are company names: "bKash", "Pathao", "CodeCrafters Agency", "Freelance". Clicking each tab shows: role title, duration, and 3-4 bullet points of achievements. Date range shown. Active tab has green left-border. Content area shows role details.
5. **Featured Projects** — Three large project cards on dark: each card shows project screenshot/mockup, title, description (2 lines), tech stack badges, and two links: GitHub icon + External link icon. Featured projects: "bKash Merchant Dashboard — React, Node.js, PostgreSQL. Built the merchant analytics dashboard used by 50,000+ merchants." / "Bazaar — A full-stack e-commerce platform. Next.js, Stripe, MongoDB." / "osm-cli — An open-source CLI tool for code scaffolding. 800+ GitHub stars."
6. **Other Projects** — 2x3 grid of smaller project cards: each with folder icon, title, brief description (1 line), tech stack, and GitHub/live links. Projects: "Weather Dashboard", "Bengali NLP Toolkit", "VS Code Theme", "REST API Boilerplate", "Redux State Visualizer", "markdown-to-pdf".
7. **Open Source** — Brief section: GitHub contribution graph (CSS recreation of the green squares). "1,200+ contributions in 2024." Link to GitHub profile. "I believe in giving back to the community that taught me everything."
8. **Contact** — Centered section: "Get In Touch" — "I'm currently open to new opportunities. Whether you have a question or just want to say hi, my inbox is always open." "Say Hello →" green button (opens mailto). Below: email address displayed.
9. **Footer** — Minimal: "Designed & Built by Farhan Alam" in small text. "Built with vanilla HTML, CSS & JS. View source on GitHub." Green text. Clicking footer text scrolls to top.

## ✨ Animations & Interactions
- Page Load: Terminal cursor blinks for 1s. Then commands type character by character (typewriter effect). "$ whoami" types, pauses, response appears. "$ cat about.txt" types, response types line by line. "$ ls projects/" types, directory listing appears line by line. Total sequence: ~6-8 seconds.
- Scroll Behavior: Section headers fade in from bottom. Project cards slide up with stagger. Tech stack badges pop in. Experience timeline draws. GitHub graph squares fill left to right.
- Hover States: Project cards — screenshot image lifts, background darkens, links highlight green. Tech stack badges scale slightly and show tool tip. Navigation numbers highlight green. Smaller project cards lift with green border glow.
- Micro-interactions: Terminal cursor blinks continuously. Constellation dots in hero have subtle parallax on mouse move. Section numbers in nav update to highlight current section on scroll (scroll spy). External link icons rotate 45° on hover.

## 🧩 Key Components
1. **Terminal hero simulation** — Command-line typing animation with interactive directory listing
2. **Left sidebar navigation** — Fixed vertical nav with numbered sections and social links
3. **Tabbed experience timeline** — Company-tab interface showing role details
4. **Project showcase cards** — Dark cards with screenshots, tech badges, and dual action links
5. **GitHub contribution graph** — CSS recreation of the contribution calendar squares

## 📱 Responsive Strategy
- Mobile (768px): Left sidebar becomes top horizontal nav with hamburger menu. Terminal hero text types faster (shorter sequence). About stacks (photo above text). Experience tabs become an accordion (company name header, expandable detail). Project cards stack full-width. Other projects grid goes 1-column. GitHub graph simplifies.
- Tablet (1024px): Left sidebar stays as narrow sidebar. Projects 2-column. Experience tabs horizontal.
- Navigation becomes a hamburger menu on mobile. Terminal animation can be skipped with tap. "Resume" button prominent in mobile nav. Scroll spy highlights current section in mobile nav.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
