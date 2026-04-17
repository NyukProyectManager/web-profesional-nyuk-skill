# 🎯 Website Request Prompt Template

Use this template when requesting a website from the AI. Copy and fill in the brackets.

---

## QUICK PROMPT (Minimal)

```
Using the Web Developer Pro skill from my repository:
- Product: [SaaS / E-commerce / Portfolio / etc.]
- Industry: [Healthcare / Finance / Education / etc.]
- Style: [Liquid Glass / Minimalism / Dark OLED / etc.]
- Colors: [Space Dark / Soft White / Deep Navy / etc.]
- Stack: [Next.js + Tailwind / React + Vite / Astro]

Build a [landing page / full website / dashboard] for [describe your business/product in 1-2 sentences].
```

---

## DETAILED PROMPT (Complete)

```
Using the Web Developer Pro skill from my repository (https://github.com/yourusername/web-profesional-nyuk):

### PROJECT OVERVIEW
Company: [Your Company Name]
Objective: [What does this website need to achieve?]
Target Audience: [Who will use this website?]

### DESIGN SPECIFICATIONS
Product Type: [SaaS / Finance / Healthcare / E-commerce / Services / Creative / Web3/NFT / Lifestyle / Education]
UI Style: [Select 1-20 from the style list]
Color Palette: [Space Dark / OLED Black / Deep Navy / Midnight Purple / Soft White / Warm Cream / Pure White]
Custom Colors (optional):
  - Background: [#hexcode]
  - Text: [#hexcode]
  - Accent: [#hexcode]
  - Secondary: [#hexcode]

Typography:
  - Heading Font: [Font name from Google Fonts]
  - Body Font: [Font name from Google Fonts]
  - Accent Font: [Font name from Google Fonts, if needed]

### TECHNICAL REQUIREMENTS
Framework: [Next.js 14+ / React + Vite / Astro / Vue + Nuxt]
Styling: [Tailwind CSS v3+]
Animations: [Framer Motion / CSS only / GSAP]
Backend (if needed): [Prisma + Neon / Supabase / None]
Auth (if needed): [NextAuth.js / Clerk / None]

### CONTENT SECTIONS
Required Sections:
- [ ] Hero with [video background / gradient / image]
- [ ] Navigation [sticky / liquid glass / floating]
- [ ] Features showcase
- [ ] How it works / Process
- [ ] Testimonials
- [ ] Pricing tiers
- [ ] FAQ accordion
- [ ] Final CTA
- [ ] Footer

### SPECIAL FEATURES
- [ ] Dark/Light mode toggle
- [ ] Multi-language support
- [ ] Authentication system
- [ ] Payment integration
- [ ] Contact form
- [ ] Blog/Content section
- [ ] Admin dashboard
- [ ] Real-time features (WebSockets)

### REFERENCE MATERIALS
Competitor/Inspiration Websites:
- [URL 1]
- [URL 2]
- [URL 3]

Assets Provided:
- [ ] Logo (SVG/PNG)
- [ ] Brand guidelines
- [ ] Product images
- [ ] Video content
- [ ] Copy/content document

### ADDITIONAL NOTES
[Any specific requirements, brand voice, or constraints]
```

---

## STYLE QUICK REFERENCE

### UI Styles (Pick One)

| # | Style Name | Best For |
|---|------------|----------|
| 1 | **Liquid Glass** | Premium SaaS, NFT, high-end e-commerce |
| 2 | **Glassmorphism** | Modern SaaS, financial dashboards |
| 3 | **Minimalism / Swiss** | Enterprise, documentation, dashboards |
| 4 | **Bento Box Grid** | Portfolios, product features, dashboards |
| 5 | **Dark Mode OLED** | Coding platforms, fintech, NFT, gaming |
| 6 | **Aurora UI** | Creative agencies, modern SaaS |
| 7 | **Claymorphism** | Education, children's apps, SaaS |
| 8 | **Neumorphism** | Health/wellness, meditation platforms |
| 9 | **Brutalism** | Design portfolios, artistic projects |
| 10 | **Neubrutalism** | Gen Z brands, Figma-style, startups |
| 11 | **Motion-Driven** | Portfolio sites, storytelling brands |
| 12 | **Kinetic Typography** | Hero sections, marketing sites |
| 13 | **Retro-Futurism** | Gaming, entertainment, music |
| 14 | **Cyberpunk UI** | Gaming, tech products, crypto |
| 15 | **HUD / Sci-Fi FUI** | Space tech, cybersecurity, sci-fi games |
| 16 | **Y2K Aesthetic** | Fashion, music, Gen Z brands |
| 17 | **Organic Biophilic** | Wellness, sustainability, health |
| 18 | **AI-Native UI** | AI products, chatbots, copilots |
| 19 | **Editorial Grid** | Blogs, magazines, news sites |
| 20 | **Parallax Storytelling** | Brand storytelling, product launches |

### Color Palettes (Pick One)

**Dark/Premium:**
- **Space Dark** — `#010828` bg, `#EFF4FF` text, `#6FFF00` accent (NFT, Web3, Cinematic)
- **OLED Black** — `#000000` bg, `#F5F5F5` text, `#00FF88` accent (Gaming, Fintech)
- **Deep Navy** — `#0A0F1E` bg, `#E8E8F0` text, `#3B82F6` accent (SaaS, B2B)
- **Midnight Purple** — `#0D0D1A` bg, `#F0EEFF` text, `#A855F7` accent (AI, Tech)

**Light/Clean:**
- **Soft White** — `#FFF5F5` bg, `#2D3436` text, `#E8B4B8` primary (Wellness, Spa)
- **Warm Cream** — `#FAF8F4` bg, `#1A1A1A` text, `#C9A96E` primary (Luxury, Fashion)
- **Pure White** — `#FFFFFF` bg, `#111827` text, `#3B82F6` primary (Minimalism, SaaS)

### Typography Pairings

| Style | Heading Font | Body Font |
|-------|--------------|-----------|
| Cinematic/NFT | Anton | Monospace |
| Premium SaaS | Geist Sans | Inter |
| Luxury/Fashion | Cormorant Garamond | Montserrat |
| Editorial/Agency | Playfair Display | DM Sans |
| Tech/Startup | Space Grotesk | Inter |
| Gaming/Cyberpunk | Orbitron | Rajdhani |
| Wellness/Health | Lora | Nunito |
| Bold/Brutalist | Bebas Neue | Barlow |
| Creative/Portfolio | Clash Display | Satoshi |
| Modern/Clean | General Sans | Plus Jakarta Sans |

---

## EXAMPLE COMPLETED PROMPTS

### Example 1: SaaS Landing Page

```
Using the Web Developer Pro skill from my repository:

PROJECT OVERVIEW
Company: TaskFlow
Objective: Convert visitors to trial signups for a project management SaaS
Target Audience: Remote teams, 25-50 employees, tech startups

DESIGN SPECIFICATIONS
Product Type: SaaS (B2B Developer Tool)
UI Style: 3 - Minimalism / Swiss
Color Palette: Deep Navy
Typography: Space Grotesk (headings) + Inter (body)

TECHNICAL REQUIREMENTS
Framework: Next.js 14+
Styling: Tailwind CSS v3+
Animations: Framer Motion
Backend: Prisma + Neon
Auth: NextAuth.js

CONTENT SECTIONS
Required Sections:
- [x] Hero with gradient background
- [x] Sticky liquid glass navigation
- [x] Logo marquee (trusted by)
- [x] 3-column features bento grid
- [x] How it works (3 steps)
- [x] Testimonials grid
- [x] 3-tier pricing cards
- [x] FAQ accordion
- [x] Final CTA section
- [x] Footer

Build a complete landing page following all anti-pattern rules and pre-delivery checklist.
```

### Example 2: NFT Collection

```
Using the Web Developer Pro skill:

- Product: Web3/NFT Collection
- Style: 1 - Liquid Glass
- Colors: Space Dark (#010828, #EFF4FF, #6FFF00, #b724ff)
- Fonts: Anton (headings) + Condiment (accent) + Monospace (body)
- Stack: React + Vite + Tailwind

Build a dark space-themed NFT landing page with:
1. Full-bleed video hero
2. Liquid glass navbar and social icons
3. 3-column NFT grid with liquid glass cards
4. Full-width CTA section with video background

Include texture overlay, all micro-interactions, and hover states.
```

### Example 3: Creative Agency Portfolio

```
Using the Web Developer Pro skill:

- Product: Creative Agency
- Style: 11 - Motion-Driven
- Colors: OLED Black with custom accent
- Fonts: Clash Display + Satoshi
- Stack: Next.js + Framer Motion

Build an award-level agency portfolio with:
1. Animated gradient mesh hero
2. Split layout (headline left, featured project right)
3. Custom cursor that follows mouse
4. Marquee ticker with services
5. Stats row with animated numbers
6. Project gallery with hover reveals

All with staggered entry animations and prefers-reduced-motion support.
```

---

**Tip:** The more specific you are with the design specifications, the better the result. Reference specific styles, colors, and fonts from the skill documentation for best results.
