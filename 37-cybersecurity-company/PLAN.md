# Cybersecurity Company — Design Plan

## 🎯 Client Profile
- **Industry**: Cybersecurity Services, Threat Protection & Managed Security
- **Target Audience**: CTOs, IT managers, and business owners (30-55) at mid-size companies and enterprises in Bangladesh and Southeast Asia who need cybersecurity audits, penetration testing, and managed security services
- **Business Goal of This Landing Page**: Generate qualified leads through free security audit booking and whitepaper downloads
- **BD Market Context**: Bangladesh's banking, fintech, and RMG sectors are rapidly digitizing but face massive cybersecurity gaps. BFIU requirements, bank digital transformations, and recent cyber-attacks on BD financial institutions make cybersecurity services urgent.
- **International Appeal**: Think CrowdStrike or Palo Alto Networks aesthetic — dark, commanding, technical authority with a sense of vigilance and protection

## 🎨 Visual Identity

### Aesthetic Direction
"Digital fortress — military-grade precision meets hacker-culture edge. The aesthetic is a hardened SOC (Security Operations Center) — dark monitors, green terminal text, and the quiet tension of a watch-floor at 3AM"

### Color System
- Primary: #00FF41 — Matrix Green (the universal color of hacker terminals — raw, electric green on black is THE cybersecurity color language)
- Secondary: #0D0D0D — Absolute Black (pure, impenetrable darkness — like a secure vault)
- Accent: #FF0033 — Breach Red (threat detected — sharp red that signals alertness and danger)
- Background: #0A0A0A — Terminal Black (the deep black of a terminal window at midnight)
- Text: #B0FFB0 — Soft Green Glow (slightly muted green to reduce eye strain on dark backgrounds while maintaining the terminal aesthetic)
- Rationale: Matrix green on black is the most universally recognized cybersecurity color language. It says "we live in the terminal" and signals deep technical credibility. Breach red as accent creates natural alert hierarchy.

### Typography
- Display Font: Chakra Petch — A Thai-inspired geometric sans-serif with angular, protective energy. Its sharp corners and precise geometry feel like armor — perfect for a cybersecurity brand. Somewhat futuristic but more grounded than Orbitron.
- Body Font: Fira Sans — A Mozilla Foundation font designed for technical readability. Clean, professional, and comfortable for reading threat reports and security documentation.
- Font Size Scale: Hero headline 52px uppercase tracking 3px, subheadline 16px, body 15px, stats 72px monospace

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"A live code-rain canvas animation (Matrix-style falling green characters) fills the hero background. Periodically, red 'breach' characters fall faster and a line of the terminal output reads 'THREAT DETECTED' then 'NEUTRALIZED'. A central shield/lock SVG icon assembles itself from the matrix characters on page load, forming the company logo."

## 🗂️ Page Sections (in order)
1. **Navbar** — Fixed top, transparent with green bottom border glow (1px). Logo: shield icon + "CyberSentinel" in Chakra Petch uppercase, green on black. Links: Services, Industries, Threat Intel, Resources, Contact. "Get Free Audit" button: green border, fills green on hover. Minimal, military.
2. **Hero** — Full-viewport code-rain canvas animation (green Matrix characters falling). Center: shield icon assembles from characters. Below icon: "YOUR DIGITAL FORTRESS" in Chakra Petch uppercase. Subtext: "24/7 Managed Security for Bangladesh's Digital Economy." Two buttons: "Schedule Free Audit" (green solid) and "View Threat Report" (green outline). Bottom: a real-time animated counter: "237 threats blocked today" ticking up.
3. **Threat Dashboard** — Dark section with a simulated SOC dashboard UI: a world map showing attack origins (dots connecting to Bangladesh), live threat feed scrolling, and key metrics: "99.97% Uptime", "< 4min Response Time", "23,000+ Threats Blocked/Month". All green on black, monospace numbers.
4. **Services** — Three large service blocks stacked: "Penetration Testing" (with terminal icon showing commands), "Managed SOC" (with shield + 24/7 badge), "Compliance & Audit" (with checklist icon — BFIU, PCI-DSS, ISO 27001). Each has title, description, and "Learn More →" in green.
5. **Industries We Protect** — Four-column grid: "Banking & Fintech" (bank icon), "Telecom" (signal icon), "Government" (building icon), "RMG & Manufacturing" (factory icon). Each with brief text on industry-specific threats. Icons are green line-art SVGs.
6. **Case Study** — Dark card with green border: "How We Stopped a ৳3.2 Crore Ransomware Attack on a Dhaka Bank". Summary of the incident, timeline, and resolution. "Read Full Case Study →" link. Redacted details (black bars over sensitive names) for authenticity.
7. **Trust & Certifications** — Horizontal bar: CREST Member, ISO 27001, OSCP, CEH certified, NTMC partnership. Grayscale logos on dark background with green separator lines.
8. **CTA Section** — Full-width dark section: "Is Your Business Secure? Most companies don't know until it's too late." "Get Your Free Security Audit" large green button. Below: "Our team responds within 2 hours. No strings attached."
9. **Footer** — Black with green text. Four columns: Services, Resources, Company, Legal. "CyberSentinel BD — Protecting Bangladesh's Digital Future Since 2019." Green social icons. PGP key link for secure communications.

## ✨ Animations & Interactions
- Page Load: Code-rain starts immediately. Shield icon forms from matrix characters (2s). Threat counter begins ticking. Red "breach" events fire every 15s.
- Scroll Behavior: Threat dashboard elements activate (map dots pulse, feed starts scrolling, numbers count up). Service blocks slide in from left. Case study card reveals with green glow.
- Hover States: Code-rain particles near mouse accelerate. Service blocks show terminal cursor blinking. Industry cards brighten green outline. Navigation links underline with green.
- Micro-interactions: Threat counter increments randomly (1-3 per second). Dashboard feed scrolls new entries. Red breach characters trigger brief screen-edge red flash. "NEUTRALIZED" text fades after 2 seconds.

## 🧩 Key Components
1. **Matrix code-rain canvas** — Full-screen falling character animation with breach events
2. **Shield assembly animation** — Logo forms from code-rain characters on load
3. **SOC threat dashboard** — Simulated security dashboard with map, feed, and metrics
4. **Live threat counter** — Real-time incrementing security metric
5. **Redacted case study card** — Authentic-looking security incident summary with blacked-out sections

## 📱 Responsive Strategy
- Mobile (768px): Code-rain simplified (fewer columns, slower fall). Shield forms instantly (no assembly animation). Threat dashboard collapses: map becomes full-width, metrics stack below, feed hides. Services stack vertically. Industry grid goes 2-column.
- Tablet (1024px): Full code-rain. Dashboard side-by-side (map + metrics). Services maintain blocks.
- "Get Free Audit" becomes sticky bottom CTA on mobile. Code-rain uses requestAnimationFrame with reduced columns on mobile for performance.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
