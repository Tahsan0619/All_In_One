# Accounting Firm — Design Plan

## 🎯 Client Profile
- **Industry**: Accounting, Tax Advisory & Audit Services
- **Target Audience**: SME owners in Dhaka and Chittagong who need reliable bookkeeping, tax filing, and audit compliance; also targeting startups needing financial setup
- **Business Goal of This Landing Page**: Drive visitors to request a free financial health check or schedule a meeting with a senior accountant
- **BD Market Context**: With NBR tightening tax enforcement and VAT digitization, Bangladeshi businesses urgently need professional accounting partners. Most local firms lack modern web presence.
- **International Appeal**: Clean, numbers-driven design that communicates precision and reliability — the visual language of global Big Four firms but at a local scale

## 🎨 Visual Identity

### Aesthetic Direction
"Crisp financial precision with understated confidence — a spreadsheet turned into art"

### Color System
- Primary: #1A3C34 — Deep Emerald (signals financial growth, stability, and prosperity)
- Secondary: #F0EDE5 — Warm Parchment (softens the serious green, adds approachability)
- Accent: #D4AF37 — Classic Gold (connotes wealth, success, and premium service)
- Background: #FAFAF7 — Soft Cream (clean, professional, and warm)
- Text: #2C2C2C — Charcoal (sharp readability without the harshness of pure black)
- Rationale: Green is universally associated with money and growth. The emerald shade avoids cliché by going deep and sophisticated. Gold accents reinforce the wealth-management angle. Warm background prevents the clinical feel that most accounting sites suffer from.

### Typography
- Display Font: Libre Baskerville — A refined transitional serif that balances tradition with clarity. It reads as trustworthy and established, perfect for financial services.
- Body Font: Work Sans — A clean geometric sans-serif that provides excellent readability for data-heavy content and pairs well with the traditional display font.
- Font Size Scale: Hero headline 64px, subheadline 22px, body 16px, CTA 15px semi-bold

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"An animated counter dashboard in the hero that shows real-time-styled ticking numbers — total tax saved for clients, businesses served, years of expertise — creating an irresistible sense of scale and credibility"

## 🗂️ Page Sections (in order)
1. **Navbar** — Solid white with a thin emerald bottom border. Logo left (wordmark in Deep Emerald), links center, "Get Free Consultation" emerald button right. Sticky with subtle shadow on scroll.
2. **Hero** — Centered headline "Your Numbers. Our Expertise." over a subtle animated grid pattern (like graph paper). Below the headline, three animated counters tick up: "৳12.5 Cr+ Tax Saved", "850+ Businesses", "18 Years". Single gold CTA button below.
3. **Services Grid** — 2x3 grid of service cards: Tax Advisory, Audit & Assurance, Bookkeeping, VAT Compliance, Company Registration, Payroll Management. Each card has a minimal line icon, title, and two-line description. Hover lifts card with emerald left border.
4. **Why Trust Us** — Left column: large emerald "18+" with "Years of Excellence" text. Right column: four checkmarks with brief trust signals (ICAB certified, 100% NBR compliance rate, dedicated account manager, 48-hour response guarantee).
5. **Process Steps** — Horizontal stepper with 4 steps: "Schedule a Call" → "Share Documents" → "We Analyze" → "You Grow". Connected by dotted lines that animate on scroll. Each step has a circular icon.
6. **Client Logos** — A subtle marquee of client company logos (fictional but realistic: "Greenfield Industries Ltd.", "Dhaka Textile Corp.", "Bengal Pharma Group") in grayscale, colorizing on hover.
7. **Testimonials** — Two-column layout with alternating sides. Each testimonial has a quote, name (e.g., "Nasreen Jahan, CEO, CleanTech BD"), and a star rating. Subtle emerald quote marks.
8. **Footer** — Light gray background. Three columns: Company Info (address: Motijheel, Dhaka-1000, phone, email), Quick Links, and a newsletter signup with emerald button. Bottom: copyright and ICAB membership badge.

## ✨ Animations & Interactions
- Page Load: Hero counters start at zero and tick up to their values over 2 seconds with easing. Grid pattern in hero subtly pulses.
- Scroll Behavior: Service cards stagger-fade in from bottom. Process stepper dots fill with emerald as you scroll past each step. Section headings slide in from left.
- Hover States: Service cards elevate with shadow + emerald left border slides in. CTA buttons darken 10% with slight scale. Client logos go from grayscale to color.
- Micro-interactions: Counter numbers have a slight bounce when they reach final value. Newsletter input field border transitions to gold on focus. Checkmark icons draw themselves when scrolled into view.

## 🧩 Key Components
1. **Animated number counters** — Smooth counting animation with locale-formatted numbers (Bengali numerals optional toggle)
2. **Horizontal process stepper** — Connected step indicators with scroll-triggered progression
3. **Service cards with sliding border accent** — Emerald border slides in from bottom on hover
4. **Client logo marquee** — Infinite horizontal scroll with grayscale-to-color hover
5. **Trust badge row** — ICAB, NBR compliance, and ISO certification badges with tooltip details

## 📱 Responsive Strategy
- Mobile (768px): Hero counters stack vertically. Services grid becomes single column with alternating emerald accent sides. Process stepper becomes vertical timeline. Navbar becomes hamburger with slide-in drawer.
- Tablet (1024px): Services grid goes to 2-column. Testimonials stack vertically.
- Counter animations trigger on mobile scroll-into-view. All tap targets 48px minimum.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
