# Government Department — Design Plan

## 🎯 Client Profile
- **Industry**: Government Department, Public Service Portal
- **Target Audience**: General citizens of Bangladesh (all ages, 18-70+) who need to access government services, download forms, check announcements, and find department contact info. Also: journalists, researchers, and other government agencies.
- **Business Goal of This Landing Page**: Provide efficient public access to department services, reduce in-person visits by enabling online form downloads and service tracking, and communicate official announcements transparently
- **BD Market Context**: Bangladesh's a2i (Access to Information) initiative has been digitizing government services. National portals, NID services, land records, and e-filing are active priorities. However, most government websites are outdated and confusing. A modern, accessible government portal would set a new standard.
- **International Appeal**: Think GOV.UK or Singapore's government portals — clean, accessible, bilingual, no-nonsense functionality. Government websites should be the most user-friendly sites that exist because they serve EVERYONE, including elderly, disabled, and non-tech-savvy users.

## 🎨 Visual Identity

### Aesthetic Direction
"Institutional clarity — the aesthetic of a well-organized public service. Zero decorative elements, maximum usability. Every pixel exists to help a citizen find what they need in the fewest clicks possible. This is design as public service."

### Color System
- Primary: #003366 — Government Blue (the universal color of governmental authority and trust — used by governments worldwide from the EU to the US. It communicates stability, security, and institutional permanence)
- Secondary: #006B3F — National Green (representing Bangladesh's flag — the lush green of Bengal. Used for success states, confirmed actions, and national identity elements)
- Accent: #C62828 — Alert Red (strictly for urgent notices, deadlines, and critical information — the red of Bangladesh's flag circle. Used sparingly and purposefully)
- Background: #F5F5F5 — Paper Gray (the color of a government form — neutral, functional, maximizes reading contrast for all ages)
- Text: #212121 — Ink Black (maximum contrast for accessibility — government text must be readable by everyone including elderly citizens with vision impairment)
- Rationale: Government blue is universal and non-partisan. National green connects to Bangladesh's identity. Alert red is reserved for urgency. The palette is deliberately boring — this is not a brand to be excited about, it's a service to trust and rely on.

### Typography
- Display Font: IBM Plex Serif — An institutional serif designed by IBM for global enterprise and government use. Its sturdy, clear letterforms communicate authority and permanence. It reads well in both English and has excellent multi-language support. Feels official without being stuffy.
- Body Font: Hind Siliguri — A Devanagari + Latin font family with excellent support for Bangla script adjacent rendering. Its open forms and generous x-height make it supremely readable — critical for a portal serving 170 million citizens with varying literacy levels.
- Font Size Scale: Department name 36px, section headers 24px, body 16px (minimum — accessibility), form labels 14px, notices 18px, emergency alerts 20px bold

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"The hero is a formal government header with the national emblem (Shapla flower) centered at top, followed by the department name in both Bangla and English. Below: a grid of 8 large, clearly-labeled service portal cards (each with an icon and Bangla + English label) — like a visual directory. Citizens click directly on the service they need: 'জন্ম নিবন্ধন (Birth Registration)', 'লাইসেন্স নবায়ন (License Renewal)', etc. No hero image, no marketing — pure utility."

## 🗂️ Page Sections (in order)
1. **Header** — Government blue top bar: Bangladesh flag icon + "গণপ্রজাতন্ত্রী বাংলাদেশ সরকার | Government of the People's Republic of Bangladesh". Below: department-specific bar: national emblem (Shapla SVG) centered + "পরিবেশ, বন ও জলবায়ু পরিবর্তন মন্ত্রণালয় | Ministry of Environment, Forest and Climate Change". Navigation below: Home, Services, Notices, About, Contact. Accessibility toolbar: font size A+ A- buttons, high contrast toggle. Language toggle: বাংলা | English.
2. **Service Portal Grid** — Full-width paper gray section. 2x4 grid of service cards (large, touch-friendly): "Birth Registration | জন্ম নিবন্ধন" (form icon), "Environmental Clearance | পরিবেশগত ছাড়পত্র" (leaf icon), "Forest Permits | বন অনুমতিপত্র" (tree icon), "Complaint Filing | অভিযোগ দাখিল" (message icon), "Downloads & Forms | ডাউনলোড ও ফরম" (download icon), "Track Application | আবেদন ট্র্যাকিং" (search icon), "RTI Request | তথ্য অধিকার" (info icon), "Contact Directory | যোগাযোগ" (phone icon). All bilingual. Blue border on hover.
3. **Emergency / Important Notice** — Red-bordered alert bar: "⚠️ গুরুত্বপূর্ণ বিজ্ঞপ্তি: Environmental Impact Assessment deadline extended to 15 March 2025. Download revised guidelines → (PDF, 2.3MB)." Dismissible with X button. Only shown when active notices exist.
4. **Recent Announcements** — List format (no cards, no decoration): 5 most recent announcements with date, title (bilingual), and "Read More" link. Example: "02 Feb 2025 — নতুন বন সংরক্ষণ নীতিমালা ২০২৫ ঘোষিত | New Forest Conservation Policy 2025 Announced — Read More →". "View All Announcements →" link at bottom.
5. **Quick Links** — Three-column grid on white: "Download Forms" (list of 5 most-downloaded PDF forms with file sizes), "Important Links" (a2i, PMO, Cabinet Division, Bangladesh Parliament), "Useful Information" (office hours, holiday calendar, annual report). All with simple icons and clear labels.
6. **Minister / Secretary Section** — Brief: Photo + Name + Designation of the current Secretary/Minister. "Message from the Secretary: 'Our ministry is committed to transparent, efficient service delivery for all citizens of Bangladesh.'" Brief, formal, official.
7. **Office Information** — Two-column: Left: "Main Office: Building 6, Bangladesh Secretariat, Dhaka 1000. Office Hours: Sunday-Thursday, 9:00AM - 5:00PM." Phone: 02-9540123. Email: info@moefcc.gov.bd. Right: embedded map or simple address card. "District Offices →" link to full directory.
8. **Footer** — Government blue footer. Three columns: Services, Information, Policies. Bottom bar: "© 2025 Ministry of Environment, Forest and Climate Change, Government of Bangladesh. All rights reserved." a2i logo. National Portal link. "ওয়েবসাইট নীতিমালা | Website Policy | গোপনীয়তা নীতি | Privacy Policy."

## ✨ Animations & Interactions
- Page Load: Service grid loads immediately (ZERO loading delay — citizens need instant access). Alert notice slides down if active. Announcements are server-rendered for speed.
- Scroll Behavior: MINIMAL animations — this is a utility site, not a showcase. Quick links fade in. Office info appears. No flashy reveals. Content is immediately accessible.
- Hover States: Service cards — blue left-border and subtle shadow. Announcement links underline. Form download links show file size tooltip. Quick links highlight blue.
- Micro-interactions: Font size A+/A- buttons instantly resize all text. High contrast toggle switches to black/yellow scheme (WCAG AAA). Language toggle switches labels. Application tracking shows status steps. Alert notice dismisses with slide-up.

## 🧩 Key Components
1. **Service portal grid** — 8 bilingual service cards with icons as the primary navigation
2. **Emergency alert bar** — Dismissible red-bordered notice for critical announcements
3. **Accessibility toolbar** — Font size controls + high contrast mode + language toggle
4. **Application tracking widget** — Status checker for submitted applications
5. **Bilingual announcement list** — Date-ordered Bangla/English notice list with PDF links

## 📱 Responsive Strategy
- Mobile (768px): Service grid goes 2-column (still large touch targets — minimum 48x48px). Alert notice wraps text. Announcements full-width list. Quick links stack. Office info stacks. Footer simplifies. Accessibility toolbar stays visible.
- Tablet (1024px): Service grid stays 4-column. All sections maintain readability.
- CRITICAL: This site must work on low-end Android phones (Samsung J-series, Walton) and slow connections (2G/3G in rural Bangladesh). Zero JavaScript required for core navigation. Progressive enhancement only. Minimum font 16px. All images have alt text. Semantic HTML throughout.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
