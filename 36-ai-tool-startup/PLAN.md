# AI Tool Startup — Design Plan

## 🎯 Client Profile
- **Industry**: Artificial Intelligence SaaS, AI-Powered Content Tool
- **Target Audience**: Content creators, marketers, and small business owners (22-40) in Bangladesh and globally who need AI-powered writing, image generation, and content automation tools
- **Business Goal of This Landing Page**: Convert visitors into free-tier signups with upgrade path to paid plans
- **BD Market Context**: Bangladesh's digital marketing and freelance sectors are massive. AI tools are in demand but most are international products with no local pricing. A locally-priced AI tool with Bangla support has huge potential.
- **International Appeal**: The futuristic, brand-forward design of OpenAI's site or Jasper AI — cutting-edge, confident, and designed to make AI feel accessible and exciting rather than intimidating

## 🎨 Visual Identity

### Aesthetic Direction
"Futuristic neon on void — the aesthetic of an AI awakening, where every element pulses with digital intelligence and the dark canvas makes technology glow"

### Color System
- Primary: #0EF6CC — Neon Cyan (the color of a neural network firing — bright, electric, futuristic, and unmistakably AI)
- Secondary: #0A0E17 — Neural Dark (the deepest possible blue-black — like looking into an infinite neural network)
- Accent: #FF6B9D — Digital Rose (a warm, unexpected contrast to the cold cyan — adds humanity to AI aesthetics)
- Background: #050810 — Absolute Void (nearly pure black with the slightest blue — maximizes neon glow)
- Text: #D0E9FF — Ice Blue White (cool, sharp, digital-feeling white that glows on the void)
- Rationale: Neon cyan is THE color of AI and futurism — it glows on dark backgrounds like a digital synapse. The void background maximizes the visual impact of the cyan glow. Digital rose adds warmth and humanity — a crucial balance for an AI brand.

### Typography
- Display Font: Orbitron — A geometric, futuristic display font that looks like it came from a sci-fi interface. Its square proportions and strict geometry feel machine-made — perfect for an AI brand. Used only for headlines.
- Body Font: Space Grotesk — A proportional monospace-inspired font with futuristic DNA. It handles technical content (API docs, feature descriptions) while maintaining the sci-fi aesthetic.
- Font Size Scale: Hero headline 60px, subheadline 18px, body 15px, CTA 14px uppercase tracking 2px

### Theme
- [ ] Light  [x] Dark  [ ] Mixed

### Unique Visual Hook
"An animated particle mesh network fills the hero background — hundreds of tiny cyan dots connected by thin lines, simulating a neural network. The mesh subtly responds to mouse movement (particles near the cursor connect and glow brighter). Text types itself like a terminal prompt: '> What will you create today?' Then the response generates word by word as if the AI is typing it."

## 🗂️ Page Sections (in order)
1. **Navbar** — Transparent on dark hero. Logo left (geometric brain icon glowing cyan + "NeuralCraft" in Orbitron). Links: Features, Pricing, API, Blog. "Try Free" cyan button right with glow. Login link. Sticky with blur on scroll.
2. **Hero** — Full-viewport particle mesh animation (moving cyan dots with connection lines on void). Center: terminal-style prompt "> What will you create today?" types itself. Then AI "responds": "I'll write your blog post, design your thumbnail, and draft your marketing email — in seconds." typed word-by-word. Below: "Try NeuralCraft Free" cyan glowing button + "No credit card required." Rose accent on "Free."
3. **Product Demo** — Three tabbed views: "AI Writer" (text generation interface mockup), "AI Image" (image generation with prompt and result), "AI Assistant" (chat interface mockup). Each tab shows a live-looking interface with sample inputs/outputs. Tabs switch with smooth content transition.
4. **Features Grid** — 2x3 grid of feature cards on dark background: "Content Generation", "Image Creation", "SEO Optimization", "Bangla Support", "API Access", "Team Collaboration". Each card: neon icon, title, two-line description. Cards float with cyan glow on hover.
5. **Pricing** — Three dark cards with cyan gradient top border: "Free (1,000 words/day, 5 images)", "Pro ৳499/month (Unlimited words, 100 images/day)", "Business ৳1,499/month (API access, team features)". Annual toggle. Pro highlighted with "MOST POPULAR" badge.
6. **Use Cases** — Horizontal scroll of use case cards: "Blog Writing", "Social Media Posts", "Product Descriptions", "Email Marketing", "Academic Writing", "Bangla Content". Each with a before (manual) vs after (AI) time comparison: "Blog post: 3 hours → 5 minutes."
7. **Testimonials** — Two testimonial blocks on dark cards: "'I run a digital agency in Dhaka. NeuralCraft cut our content production time by 80%.' — Mushfiq Rahman, CEO, PixelBD". Star ratings in cyan.
8. **Footer** — Void background. Four columns: Product, Resources, Company, Legal. "Built with AI. Powered by Bangladesh. 🧠" + social icons. API documentation link prominent.

## ✨ Animations & Interactions
- Page Load: Particle mesh initializes (dots appear and connect). Mouse tracking begins. Terminal cursor blinks, then prompt types, then response generates word by word. CTAs glow in.
- Scroll Behavior: Product demo tabs reveal with horizontal slide. Feature cards float up with stagger and cyan glow. Pricing cards rise. Use case cards slide in from right. Stats count.
- Hover States: Particle mesh responds to mouse (nearby particles attract). Feature cards intensify glow. Pricing cards lift with brighter border gradient. Tab interfaces show activity (cursor blinks, text highlights).
- Micro-interactions: Terminal cursor blinks continuously after typing. Particle connections near mouse form temporary triangles. "MOST POPULAR" badge pulses. Time comparison numbers morph from manual to AI speed.

## 🧩 Key Components
1. **Interactive particle mesh neural network** — Canvas-based particle animation with mouse interaction
2. **Terminal-style typewriter prompt** — AI conversation simulation with typing effect
3. **Tabbed product demo interface** — Three-view product showcase with live-looking mockups
4. **Feature cards with neon glow** — Dark cards with cyan glow border on hover
5. **Time comparison use case cards** — Before/after time metric cards showing AI efficiency

## 📱 Responsive Strategy
- Mobile (768px): Particle mesh simplified (fewer particles, no mouse tracking). Terminal text types faster. Product demo tabs become a swipeable carousel. Feature grid goes 2-column then 1-column. Pricing stacks.
- Tablet (1024px): Full particle mesh. Product tabs stay tabbed. Features in 3-column.
- "Try Free" becomes a sticky bottom bar on mobile. Particle animation uses requestAnimationFrame with fallback for low-power devices.

## ⚠️ Design Rules (DO NOT VIOLATE)
- [x] This page MUST NOT use the same primary color as any previously planned page
- [x] This page MUST NOT use the same display font as any previously planned page
- [x] The hero layout MUST be structurally different from all previous hero layouts
- [x] No generic purple gradient backgrounds
- [x] No Inter, Roboto, or Arial fonts
- [x] All placeholder text must feel real and contextual (Bangladeshi names, local addresses, realistic content)
