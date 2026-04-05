# Hospital & Clinic — Design Plan

## 🎯 Client Profile
- **Industry**: Healthcare — Multi-specialty Hospital & Clinic
- **Target Audience**: Dhaka-based upper-middle-class families seeking private hospital services, patients needing specialist consultations, and health-conscious individuals looking for preventive care packages
- **Business Goal of This Landing Page**: Drive online appointment bookings and health package inquiries
- **BD Market Context**: Private healthcare in Bangladesh is rapidly professionalizing. Patients increasingly research hospitals online before choosing. A trustworthy, information-rich website converts walk-in hesitation into pre-booked confidence.
- **International Appeal**: Clean, calming, and information-forward design that matches the digital standards of Singapore's Mount Elizabeth or India's Apollo Hospitals — building trust through transparency

## 🎨 Visual Identity

### Aesthetic Direction
"Clinical clarity with human warmth — a hospital that feels like it cares before you even walk through the door"

### Color System
- Primary: #0077B6 — Healing Blue (universally associated with healthcare, trust, and calm. A slightly brighter shade than corporate blue to feel hopeful rather than institutional)
- Secondary: #90E0EF — Soft Sky (a gentle light blue for backgrounds and section breaks — airy and soothing)
- Accent: #00B4D8 — Aqua Vitality (energetic but calming, used for CTA buttons and icons — conveys health and vitality)
- Background: #F8FDFF — Ice White (the cleanest, most clinical white with the slightest blue tint — hygienic feel)
- Text: #023E58 — Medical Navy (dark enough for readability, blue enough to stay within the healthcare palette)
- Rationale: Blue is non-negotiable for healthcare — it's the color of trust, cleanliness, and calm. The gradient from deep blue to soft sky creates a sense of care and openness. Aqua accent adds vitality and modernity without the sterility of green.

### Typography
- Display Font: Lora — A well-balanced serif with moderate contrast and brushed curves. It brings warmth and humanity to healthcare content — feels like a caring doctor's handwriting refined into type.
- Body Font: Open Sans — Wide, open letterforms with excellent readability at all sizes. Its neutrality lets medical content shine without typographic distraction. Optimized for long-form reading.
- Font Size Scale: Hero headline 60px, subheadline 20px, body 16px, CTA 15px semi-bold

### Theme
- [x] Light  [ ] Dark  [ ] Mixed

### Unique Visual Hook
"The hero splits into two complementary halves — left side has the headline, trust badges, and an instant appointment form; right side shows a full-height photo of a smiling doctor in a modern clinic setting. The appointment form is THE hero — it's not hidden in a contact page, it's the first thing you interact with."

## 🗂️ Page Sections (in order)
1. **Navbar** — Solid white, logo left (hospital crest + name in Medical Navy), center links (Departments, Doctors, Packages, About). Emergency hotline number in red on far right ("🚨 Emergency: 10666"). "Book Appointment" aqua button. Sticky with soft shadow.
2. **Hero** — Split layout: left 55% has headline "World-Class Care, Right Here in Dhaka", three trust badges below (JCI-accredited, 500+ beds, 24/7 Emergency), and a compact appointment form (Select Department dropdown, Date picker, Name, Phone, "Book Now" aqua button). Right 45% is a warm photo of a doctor consulting with a patient, softly fading into the background.
3. **Departments** — Grid of 8 department cards (2x4): Cardiology, Neurology, Orthopedics, Oncology, Gynecology, Pediatrics, Gastroenterology, ENT. Each has a custom line icon, department name, and "15+ specialists" type descriptor. Cards have a soft blue left border.
4. **Featured Doctors** — Horizontal scroll of doctor cards: photo, name (e.g., "Prof. Dr. Mahbub Ul Alam"), specialty, degrees (MBBS, FCPS, FRCS), available days. Cards have a white background with soft shadow. "View Full Profile" link in aqua.
5. **Health Packages** — Three cards: "Basic Checkup ৳3,500", "Comprehensive ৳8,000", "Executive ৳15,000". Each lists included tests. Cards have aqua top border. "Book This Package" button.
6. **Why Choose Us** — Horizontal icon strip: "State-of-art Lab", "International Specialists", "Cashless Insurance", "Online Reports Portal", "Free Follow-up". Each with icon and one-line text. Alternating white and soft sky backgrounds.
7. **Patient Stories** — Two large testimonial cards side by side with patient photo (with consent note), quote, and treatment journey. e.g., "'After my heart surgery here, I walked my daughter down the aisle.' — Abdul Karim, 62, Mirpur"
8. **Footer** — Light blue-gray background. Four columns: Hospital address (Dhanmondi 27, Dhaka) + map link, Departments quick links, Emergency contacts (multiple numbers), Social media + app download badges. "© 2026 Dhaka Central Hospital. All rights reserved."

## ✨ Animations & Interactions
- Page Load: Hero appointment form slides in from left with a subtle bounce. Doctor photo fades in from right. Trust badges pop in sequentially (0.2s stagger).
- Scroll Behavior: Department cards stagger-fade in from bottom. Doctor scroll has smooth momentum. Health package cards slide up. "Why Choose Us" icons bounce in one by one.
- Hover States: Department cards elevate with blue glow shadow. Doctor cards show "View Profile" button sliding up from bottom. Package cards shift border from top to full outline. CTA buttons darken with smooth transition.
- Micro-interactions: Appointment form fields animate with a focus glow. Department icons subtly pulse when hovered. Emergency phone number has a gentle shake animation to draw attention.

## 🧩 Key Components
1. **Inline appointment booking form** — Compact form embedded in hero with department dropdown, date picker, and instant booking
2. **Department card grid with line icons** — Custom SVG medical icons with blue accent interactions
3. **Doctor profile scroll cards** — Horizontal snap-scroll with photo, credentials, and availability
4. **Health package comparison cards** — Feature-list cards with pricing and direct booking CTA
5. **Emergency hotline sticky indicator** — Red-highlighted phone number visible on scroll, clickable on mobile

## 📱 Responsive Strategy
- Mobile (768px): Hero becomes stacked — headline + form on top, doctor photo below (or hidden). Appointment form gets full width and is prominently positioned. Departments go to 2-column grid. Doctors become swipeable cards.
- Tablet (1024px): Hero split stays but with 60/40 ratio. Departments grid 2x4 stays. Packages stack or go 3-in-row tighter.
- Emergency number always visible. Appointment form floats as a sticky bottom bar on mobile (collapsed, expandable).

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
