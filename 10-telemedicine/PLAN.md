# Telemedicine — Design Plan

## 🎯 Client Profile
- **Industry**: Digital Healthcare, Telemedicine & Virtual Consultations
- **Target Audience**: Busy urban professionals (25-45) in Dhaka who want instant doctor access from home, rural patients in Sylhet/Rangpur/Khulna who lack nearby specialists, and tech-savvy parents seeking quick pediatric advice
- **Business Goal of This Landing Page**: Get users to download the app or book their first video consultation
- **BD Market Context**: Telemedicine boomed during COVID and stays relevant — Bangladesh has 1 doctor per 1,581 people. Rural areas are severely underserved. Digital health bridges this gap and the government is actively promoting it.
- **International Appeal**: The design polish of Teladoc or Babylon Health — a tech product that happens to save lives. Clean, trustworthy, and product-forward.

## 🎨 Visual Identity

### Aesthetic Direction
"Friendly digital health companion — approachable tech with clinical confidence and a warm human touch"

### Color System
- Primary: #00B4D8 — Vital Cyan (fresh, clean, digitally native — bridges technology and healthcare without being cold)
- Secondary: #CAF0F8 — Whisper Blue (lightest possible blue, creates airy sections that feel calming)
- Accent: #FF6B6B — Pulse Red (used sparingly for urgency indicators, primary CTAs, and the heartbeat motif — a warm, friendly red)
- Background: #FFFFFF — Pure White (clean medical canvas)
- Text: #1B2631 — Deep Slate (grounded readability for health information)
- Rationale: Cyan communicates digital modernity while staying in the healthcare blue family. The whisper blue background keeps the experience soothing. Pulse red provides urgency for CTAs without alarming — it's the color of a heartbeat, not a warning.

### Typography
- Display Font: Nunito — Rounded terminals give it a friendly, approachable personality that reduces the intimidation of healthcare. It's modern, clean, and warm — like a doctor who greets you with a smile.
- Body Font: Nunito Sans — The sans-serif companion to Nunito. Shares DNA but with sharper terminals for body text legibility. Creates a harmonious typographic system.
- Font Size Scale: Hero headline 56px, subheadline 20px, body 16px, CTA 16px semi-bold

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"A centered phone mockup in the hero shows the app's consultation screen with an animated video call simulation — the doctor's placeholder image blinks and nods slightly (CSS animation). Feature icons orbit around the phone like planets around a star, creating a sense of a complete health ecosystem."

## 🗂️ Page Sections (in order)
1. **Navbar** — White with subtle bottom border. Logo left (wordmark + small heartbeat line icon in cyan). Links: How It Works, Specialties, Pricing, For Doctors. "Consult Now" pulse-red button right. Sticky.
2. **Hero** — Centered composition: phone mockup in the middle showing a simulated video call screen with "Dr. Amina Rahman" name tag and a stethoscope icon. Around the phone, 6 feature icons orbit in a gentle circle: 24/7 Access, Prescriptions, Lab Reports, Follow-up, Health Records, Pharmacy. Headline above: "Your Doctor, One Tap Away." Two CTAs below: "Book Consultation" (red) + app store badges.
3. **How It Works** — Horizontal 3-step flow: "1. Choose a Doctor" (browse by specialty/rating), "2. Video Call" (instant or scheduled), "3. Get Prescription" (digital prescription + pharmacy delivery). Each step has an illustration-style icon and connecting arrow.
4. **Specialties** — Grid of 10 specialty chips: General Medicine, Pediatrics, Gynecology, Dermatology, Mental Health, Orthopedics, Cardiology, ENT, Diabetes, Nutrition. Each chip has a small icon and doctor count ("23 doctors"). Chips have cyan border, fill on hover.
5. **App Features** — Alternating left-right image-text blocks (3 blocks): "Video Consultation in HD" (phone mockup), "Digital Prescriptions" (prescription screenshot), "Health Timeline" (patient history interface). Each block emphasizes a key feature.
6. **Trust & Safety** — Horizontal trust bar: "All Doctors BMDC Verified", "End-to-End Encrypted", "100% Refund Policy", "5-Star Average Rating (4,200+ reviews)". Icons with short text on a whisper-blue background.
7. **Pricing** — Two simple cards: "Single Consultation ৳500" and "Monthly Unlimited ৳1,200/mo". Each lists what's included. Cards have rounded corners and subtle shadow. "Consult Now" red button.
8. **Footer** — White background, cyan top border. Three columns: Company (address, about, careers), Support (FAQ, refund, contact), Download (app store badges, QR code). Bottom: BTRC license number and privacy/terms links.

## ✨ Animations & Interactions
- Page Load: Phone mockup scales up from 0.8 to 1.0 with subtle bounce. Orbiting feature icons start their circular animation. Headline fades in from above.
- Scroll Behavior: How-It-Works steps reveal left-to-right with connecting arrows drawing themselves. Specialty chips stagger-pop in. App feature blocks slide in from alternating sides (left, right, left).
- Hover States: Specialty chips fill with cyan background and white text. Pricing cards elevate with shadow. Orbiting icons pause and enlarge on hover to show tooltip. CTA buttons darken with gentle scale.
- Micro-interactions: Video call mockup has a subtle pulse ring (like an active call). Heartbeat icon in the navbar has a subtle beat animation. Doctor's image in phone has a gentle idle animation (CSS keyframe).

## 🧩 Key Components
1. **Phone mockup with orbiting feature icons** — Central device mockup with CSS-animated circling icons
2. **Video call simulation UI** — Fake video consultation interface with animated elements
3. **Specialty chip selector grid** — Interactive medical specialty badges with fill animation
4. **3-step process flow with animated connectors** — Horizontal stepper with self-drawing arrow connections
5. **Trust badge horizontal bar** — Compact certification and trust indicators on tinted background

## 📱 Responsive Strategy
- Mobile (768px): Phone mockup stays centered but orbiting icons stack into a grid below the phone. How-It-Works becomes vertical timeline. Specialty grid goes to 2-column. App features stack without alternation.
- Tablet (1024px): Orbiting animation slows. Features stay alternating. Specialty grid goes 5-column (2 rows).
- App download badges featured prominently at all breakpoints. Video call CTA stays persistent.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
