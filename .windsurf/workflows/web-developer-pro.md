---
description: Build premium, production-grade websites using the Web Developer Pro AI skill system. Inspired by MotionSites.ai, UI UX Pro Max, Zera Studio, and top-tier design galleries.
---

# 🌐 WEB DEVELOPER PRO — AI SKILL

The definitive system for building premium, production-grade websites using AI.

## 📌 WHAT THIS SKILL IS

This is a structured reference document to produce Awwwards-level, production-ready websites consistently. It contains:

- Complete design system templates
- Industry-specific reasoning rules
- Cinematic hero prompts (MotionSites-style)
- CTA patterns (cta.gallery-inspired)
- Navbar patterns (navbar.gallery-inspired)
- Bento Grid layouts (bentogrids.com-inspired)
- Full-stack architecture (Next.js + Prisma + Neon + Cloudflare)
- Visual and interaction standards (liquid glass, motion, micro-interactions)
- Anti-pattern list (what NOT to do)
- Pre-delivery checklist

---

## 🚀 TECH STACK (DEFAULT)

| Component | Technology |
|-----------|------------|
| Framework | Next.js 14+ (App Router) |
| Styling | Tailwind CSS v3+ |
| ORM | Prisma |
| Database | Neon.tech (PostgreSQL, serverless) |
| Auth | NextAuth.js or Clerk |
| CDN/Security | Cloudflare |
| Deploy | Vercel |
| Icons | Lucide React / Heroicons |
| Fonts | Google Fonts |
| Animations | Framer Motion |
| Performance | npx unlighthouse --site <url> |

### Alternate Stacks (specify in prompt)

| Stack | When to use |
|-------|-------------|
| React + Vite + Tailwind | Landing pages, demos, static sites |
| Astro + Tailwind | Content-heavy, blog, documentation |
| Vue + Nuxt UI | Admin panels, dashboards |
| HTML + Tailwind | Pure static, ultra-fast prototypes |
| Laravel + Inertia | PHP-based full stack |

---

## 🎨 DESIGN SYSTEM GENERATOR

### Step 1 — Identify Product Type

Before writing code, identify the product from this list:

| Industry | Sub-types |
|----------|-----------|
| SaaS | Micro SaaS, B2B, Developer Tool, AI Platform, Cybersecurity |
| Finance | Fintech, Banking, Insurance, Personal Finance, Invoice Tool |
| Healthcare | Medical Clinic, Pharmacy, Dental, Mental Health, Wellness |
| E-commerce | Luxury, Marketplace, Subscription Box, Food Delivery |
| Services | Beauty/Spa, Restaurant, Hotel, Legal, Home Services, Booking |
| Creative | Portfolio, Agency, Photography, Gaming, Music, Video Editor |
| Web3/NFT | NFT Collection, DAO, DeFi, Crypto Exchange, Token Launch |
| Lifestyle | Habit Tracker, Recipe, Meditation, Diary, Mood Tracker |
| Education | LMS, Course Platform, Bootcamp, Tutoring, Kids App |

### Step 2 — Select UI Style

Pick the style that best matches the product:

| # | Style | Best For |
|---|-------|----------|
| 1 | Liquid Glass | Premium SaaS, NFT, high-end e-commerce |
| 2 | Glassmorphism | Modern SaaS, financial dashboards |
| 3 | Minimalism / Swiss | Enterprise, documentation, dashboards |
| 4 | Bento Box Grid | Portfolios, product features, dashboards |
| 5 | Dark Mode OLED | Coding platforms, fintech, NFT, gaming |
| 6 | Aurora UI | Creative agencies, modern SaaS |
| 7 | Claymorphism | Education, children's apps, SaaS |
| 8 | Neumorphism | Health/wellness, meditation platforms |
| 9 | Brutalism | Design portfolios, artistic projects |
| 10 | Neubrutalism | Gen Z brands, Figma-style, startups |
| 11 | Motion-Driven | Portfolio sites, storytelling brands |
| 12 | Kinetic Typography | Hero sections, marketing sites |
| 13 | Retro-Futurism | Gaming, entertainment, music |
| 14 | Cyberpunk UI | Gaming, tech products, crypto |
| 15 | HUD / Sci-Fi FUI | Space tech, cybersecurity, sci-fi games |
| 16 | Y2K Aesthetic | Fashion, music, Gen Z brands |
| 17 | Organic Biophilic | Wellness, sustainability, health |
| 18 | AI-Native UI | AI products, chatbots, copilots |
| 19 | Editorial Grid | Blogs, magazines, news sites |
| 20 | Parallax Storytelling | Brand storytelling, product launches |

### Step 3 — Apply Color Palette

#### Dark/Premium Palettes

```css
/* Space Dark (NFT, Web3, Cinematic) */
--bg: #010828;
--text: #EFF4FF;
--accent: #6FFF00;
--secondary: #b724ff;

/* OLED Black (Gaming, Fintech) */
--bg: #000000;
--text: #F5F5F5;
--accent: #00FF88;
--secondary: #7C3AED;

/* Deep Navy (SaaS, B2B) */
--bg: #0A0F1E;
--text: #E8E8F0;
--accent: #3B82F6;
--secondary: #8B5CF6;

/* Midnight Purple (AI, Tech) */
--bg: #0D0D1A;
--text: #F0EEFF;
--accent: #A855F7;
--secondary: #06B6D4;
```

#### Light/Clean Palettes

```css
/* Soft White (Wellness, Spa) */
--bg: #FFF5F5;
--text: #2D3436;
--primary: #E8B4B8;
--secondary: #A8D5BA;
--cta: #D4AF37;

/* Warm Cream (Luxury, Fashion) */
--bg: #FAF8F4;
--text: #1A1A1A;
--primary: #C9A96E;
--secondary: #8B6E47;

/* Pure White (Minimalism, SaaS) */
--bg: #FFFFFF;
--text: #111827;
--primary: #3B82F6;
--secondary: #6366F1;
--muted: #6B7280;
```

### Step 4 — Typography System

#### Font Pairings (Google Fonts)

| Style | Fonts |
|-------|-------|
| Cinematic/NFT | Anton (headings) + Condiment (accent) + Monospace (body) |
| Premium SaaS | Inter + Geist Sans (headings) + Geist Mono (code) |
| Luxury/Fashion | Cormorant Garamond + Montserrat |
| Editorial/Agency | Playfair Display + DM Sans |
| Tech/Startup | Space Grotesk + Inter |
| Gaming/Cyberpunk | Orbitron + Rajdhani |
| Wellness/Health | Lora + Nunito |
| Bold/Brutalist | Bebas Neue + Barlow |
| Creative/Portfolio | Clash Display + Satoshi |
| Modern/Clean | General Sans + Plus Jakarta Sans |

#### Typography Scale (Tailwind)

```css
/* Hero heading — Responsive */
.hero-heading {
  font-size: clamp(2.5rem, 8vw, 7rem);
  line-height: 1.0;
  letter-spacing: -0.02em;
  font-weight: 700;
}

/* Section heading */
.section-heading {
  font-size: clamp(2rem, 5vw, 4rem);
  line-height: 1.1;
}

/* Body */
.body-text {
  font-size: clamp(0.875rem, 1.5vw, 1.125rem);
  line-height: 1.6;
}
```

---

## ✨ CINEMATIC HERO PROMPTS (MotionSites-Inspired)

### PROMPT 1 — Cinematic Dark Hero with Video Background

Build a full-viewport dark-themed hero section with:
- Framework: React + Vite + Tailwind CSS
- Full-bleed looping muted autoplay background video (autoPlay loop muted playsInline)
- Video overlaid with gradient: from-black/60 via-transparent to-black/40
- Full-screen fixed texture overlay (mix-blend-mode: lighten, opacity: 0.6)
- Liquid glass navbar: backdrop-filter blur(4px), bg-white/5, border border-white/10, rounded-full px-12 py-4
- Logo left, nav links center (uppercase Anton/Space Grotesk font), CTA button right
- Hero content: massive heading (clamp 2.5rem to 7rem), uppercase, tight leading-[1.0]
- Cursive accent text (Condiment font) overlaid on heading, neon green, mix-blend-mode: exclusion
- Social icons (56x56px squares, liquid glass, stacked vertically on right edge, desktop only)
- Scroll indicator: animated bouncing chevron at bottom center
- All animations: framer-motion fade-in + slide-up, staggered 0.15s delays
- Anti-slop rules: NO generic gradients, NO purple/pink AI look, NO emoji icons (SVG only)
- Mobile: responsive with breakpoints at 375px, 768px, 1024px, 1440px

### PROMPT 2 — Full Landing Page Blueprint (SaaS)

Build a complete multi-section SaaS landing page with:

**DESIGN SYSTEM:**
- Colors: bg #0A0F1E, text #E8E8F0, accent #3B82F6, secondary #8B5CF6
- Fonts: Space Grotesk (headings, 700), Inter (body, 400/500)
- Border radius: 16px cards, 9999px pills, 8px inputs
- Shadows: 0 0 40px rgba(59,130,246,0.15) glow on accent elements

**SECTIONS (in order):**
1. NAVBAR: Sticky, liquid-glass, logo + nav links + CTA button "Get Started"
2. HERO: Full viewport, gradient mesh background, large headline, subtext, dual CTA buttons, product mockup/screenshot below fold
3. LOGO MARQUEE: "Trusted by" brands scrolling infinitely (framer-motion or CSS animation)
4. FEATURES: 3-column bento grid, each card has icon + title + description, hover glow effect
5. HOW IT WORKS: 3-step numbered timeline, alternating left/right layout
6. TESTIMONIALS: Masonry grid of testimonial cards, user avatars, star ratings
7. PRICING: 3-tier cards (Free/Pro/Enterprise), highlighted middle card, feature comparison list
8. FAQ: Accordion, clean expand/collapse
9. CTA FINAL: Full-width gradient section, big headline, single CTA button, social proof numbers
10. FOOTER: 4-column links, social icons, copyright

**INTERACTIONS:**
- All section entries: scroll-triggered fade-in + slide-up (Intersection Observer or Framer Motion)
- Hover states: 150-300ms transitions on all interactive elements
- Smooth scroll between sections
- cursor-pointer on all clickable elements

### PROMPT 3 — Liquid Glass & Micro-Interactions UI

Build a premium UI with liquid glass morphism effects:

**CSS LIQUID GLASS CLASS (use on navbar, cards, modals, overlays):**

```css
.liquid-glass {
  background: rgba(255, 255, 255, 0.01);
  background-blend-mode: luminosity;
  backdrop-filter: blur(4px);
  -webkit-backdrop-filter: blur(4px);
  border: none;
  box-shadow: inset 0 1px 1px rgba(255, 255, 255, 0.1);
  position: relative;
  overflow: hidden;
}
.liquid-glass::before {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  padding: 1.4px;
  background: linear-gradient(180deg,
    rgba(255,255,255,0.45) 0%, rgba(255,255,255,0.15) 20%,
    rgba(255,255,255,0) 40%, rgba(255,255,255,0) 60%,
    rgba(255,255,255,0.15) 80%, rgba(255,255,255,0.45) 100%);
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
}
```

**MICRO-INTERACTIONS:**
- Button hover: scale(1.02) + box-shadow glow, 150ms ease
- Card hover: translateY(-4px) + shadow increase, 200ms ease
- Link hover: color transition + underline scale from left, 200ms ease
- Icon buttons: bg-white/10 on hover, rounded corners, 150ms
- Input focus: border-color transition + subtle glow ring, 200ms
- Toggle/switch: spring animation, 300ms
- Dropdown: opacity + translateY(8px) → 0, 200ms ease-out

### PROMPT 4 — NFT / Web3 Collection Page

Build a dark space-themed NFT collection landing page:

**DESIGN SYSTEM:**
- Background: #010828 (deep dark navy)
- Text (cream): #EFF4FF
- Accent (neon): #6FFF00
- Heading font: Anton (uppercase, tight leading)
- Accent font: Condiment (cursive, neon green, mix-blend-mode: exclusion)
- Body font: System monospace

**SECTIONS:**
1. HERO: Full-bleed video background, liquid-glass navbar, massive uppercase heading, cursive overlay text, social icon buttons (liquid-glass, 56x56px squares)
2. ABOUT: Video background, "Hello! I'm [name]" heading with cursive overlay, short monospace paragraph, decorative low-opacity text columns
3. NFT GRID: Solid dark background, 3-column grid (lg), each card is liquid-glass rounded-[32px], inside has square video (pb-[100%] aspect ratio), bottom overlay bar shows RARITY SCORE + purple gradient action button
4. CTA FINAL: Full-width video (native aspect ratio, not object-cover), right-aligned text block, "JOIN US / REVEAL / DEFINE / FOLLOW" headings, social icons bottom-left in vertical liquid-glass container

**EFFECTS:**
- Texture overlay: fixed z-50, mix-blend-mode: lighten, opacity: 0.6
- All videos: autoPlay loop muted playsInline
- Cards: hover:bg-white/10 transition-all duration-300
- Purple CTA button: bg-gradient-to-br from-[#b724ff] to-[#7c3aed], shadow-lg shadow-purple-500/50, hover:scale-110 transition

### PROMPT 5 — Agency / Portfolio Hero

Build an award-level creative agency hero with:
- Dark background with animated gradient mesh (CSS @keyframes)
- Split layout: left side = massive bold headline, right side = featured project thumbnail
- Navbar: logo + navigation + "Let's Talk" CTA pill button
- Headline uses mix of regular + italic weights for visual contrast
- Small decorative elements: numbered labels (01, 02...), horizontal rule dividers
- Stats row: 3-4 numbers (years/clients/projects) with small labels
- Marquee ticker: scrolling text of service keywords
- Hover on project thumbnail: subtle scale + reveal overlay
- framer-motion: staggered entry animations (each element 0.1s delay)
- Cursor: custom cursor dot that follows mouse (CSS + JS)

### PROMPT 6 — One-Shot Premium Website (Claude Master Prompt)

You are an expert senior frontend engineer with taste level equivalent to Awwwards SOTD winners.

**TASK:** Build a complete, production-ready [PRODUCT TYPE] website from scratch.

**ABSOLUTE RULES:**
1. NO generic "AI aesthetic" (no purple/pink/blue gradients unless intentional)
2. NO emoji as icons — use Lucide React or Heroicons SVG only
3. NO placeholder text — write real, compelling copy for the industry
4. NO default Tailwind shadows — customize them to the design system
5. cursor-pointer on ALL interactive elements
6. Hover states on ALL buttons, links, cards (150-300ms transition)
7. Minimum 4.5:1 color contrast ratio (WCAG AA)
8. Fully responsive: 375px / 768px / 1024px / 1440px
9. prefers-reduced-motion respected for all animations
10. Focus states visible for keyboard navigation

**DESIGN SYSTEM (define before any code):**
- Define CSS custom properties for: colors, spacing scale, border-radius, shadows, font sizes
- Define font imports from Google Fonts
- Define animation tokens (duration, easing, delays)

**OUTPUT FORMAT:**
- Single-file React component or modular Next.js structure
- Tailwind config with custom theme extensions
- All styles in Tailwind utility classes (no inline style= except for dynamic values)
- Comments explaining each section

### PROMPT 7 — Animated Presentation / Pitch Deck (Web-Based)

Build an animated web-based pitch deck with:
- Full-screen slides with keyboard navigation (← → arrows) and click
- Each slide: unique layout, motion entry animation (framer-motion)
- Slide progress indicator (dots or counter top-right)
- Dark theme with brand color accent
- Slide types: Title, Problem, Solution, Market Size, Product Demo, Team, CTA
- Smooth slide transitions: fade + scale or horizontal slide
- Background: subtle animated gradient or particle effect
- Typography: massive headings, minimal body text (one idea per slide)
- Export-friendly: print CSS for PDF output option

---

## 🧩 CTA PATTERNS (cta.gallery-Inspired)

### Button CTAs

```jsx
{/* Primary CTA — Gradient with glow */}
<button className="
  px-8 py-4 rounded-full font-semibold text-white
  bg-gradient-to-r from-violet-600 to-indigo-600
  shadow-lg shadow-violet-500/30
  hover:shadow-violet-500/50 hover:scale-105
  transition-all duration-300 cursor-pointer
">
  Get Started Free
</button>

{/* Secondary CTA — Outlined */}
<button className="
  px-8 py-4 rounded-full font-semibold
  border border-white/20 text-white
  hover:bg-white/10 hover:border-white/40
  transition-all duration-300 cursor-pointer
">
  See Demo
</button>

{/* Pill CTA with arrow icon */}
<button className="
  inline-flex items-center gap-2
  px-6 py-3 rounded-full font-medium
  bg-white text-black
  hover:gap-4 transition-all duration-300 cursor-pointer
">
  Learn More <ArrowRight size={16} />
</button>

{/* Neon accent CTA */}
<button className="
  px-8 py-4 rounded-full font-bold uppercase tracking-widest
  bg-[#6FFF00] text-[#010828]
  hover:bg-white hover:scale-105
  transition-all duration-200 cursor-pointer
">
  Join Now
</button>
```

### Form CTAs (Newsletter / Waitlist)

```jsx
{/* Email capture inline form */}
<div className="flex gap-2 p-1.5 rounded-full bg-white/10 border border-white/20">
  <input
    type="email"
    placeholder="your@email.com"
    className="
      flex-1 bg-transparent px-4 py-2 text-white
      placeholder:text-white/40 outline-none
    "
  />
  <button className="
    px-6 py-2 rounded-full bg-white text-black
    font-semibold hover:bg-accent transition-colors
    cursor-pointer
  ">
    Join Waitlist
  </button>
</div>
```

### Pricing CTAs

```jsx
{/* Pricing card CTA — Highlighted tier */}
<div className="relative p-8 rounded-2xl bg-gradient-to-b from-violet-600/20 to-violet-600/5 border border-violet-500/30">
  <div className="absolute -top-3 left-1/2 -translate-x-1/2">
    <span className="px-4 py-1 rounded-full bg-violet-600 text-white text-xs font-bold">
      MOST POPULAR
    </span>
  </div>
  <h3>Pro</h3>
  <p className="text-4xl font-bold">$49<span className="text-base font-normal">/mo</span></p>
  <button className="
    w-full py-3 rounded-xl bg-violet-600 text-white font-semibold
    hover:bg-violet-500 transition-colors cursor-pointer mt-6
  ">
    Start Free Trial
  </button>
</div>
```

---

## 🗺️ NAVBAR PATTERNS (navbar.gallery-Inspired)

### Pattern 1 — Liquid Glass Floating Navbar

```jsx
<nav className="
  fixed top-6 left-1/2 -translate-x-1/2 z-50
  flex items-center gap-8
  px-8 py-4 rounded-full
  liquid-glass
">
  <span className="font-bold text-white">Logo</span>
  <div className="hidden lg:flex items-center gap-6">
    {['Home', 'About', 'Work', 'Contact'].map(link => (
      <a key={link} className="
        text-sm uppercase tracking-wider text-white/70
        hover:text-white transition-colors duration-200 cursor-pointer
      ">{link}</a>
    ))}
  </div>
  <button className="
    px-5 py-2 rounded-full bg-white text-black text-sm font-semibold
    hover:scale-105 transition-transform cursor-pointer
  ">
    Get Started
  </button>
</nav>
```

### Pattern 2 — Full-Width Sticky with Border

```jsx
<nav className="
  sticky top-0 z-50 w-full
  bg-background/80 backdrop-blur-xl
  border-b border-white/10
  px-6 lg:px-12 py-4
  flex items-center justify-between
">
  <Logo />
  <NavLinks />
  <div className="flex items-center gap-3">
    <button className="text-sm text-white/70 hover:text-white cursor-pointer">Login</button>
    <button className="px-4 py-2 rounded-lg bg-accent text-black font-semibold cursor-pointer">
      Sign Up Free
    </button>
  </div>
</nav>
```

### Pattern 3 — Sidebar Nav (Portfolio)

```jsx
<aside className="
  fixed left-0 top-0 h-full w-16 lg:w-20 z-50
  flex flex-col items-center justify-between
  py-8 border-r border-white/10
  bg-black/40 backdrop-blur-md
">
  <Logo />
  <div className="flex flex-col gap-6">
    {navItems.map(item => (
      <NavIcon key={item.label} icon={item.icon} label={item.label} />
    ))}
  </div>
  <SocialIcons />
</aside>
```

---

## 📦 BENTO GRID LAYOUTS (bentogrids.com-Inspired)

### 3-Column Feature Grid

```jsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 max-w-6xl mx-auto">
  {/* Large card — spans 2 columns */}
  <div className="md:col-span-2 p-8 rounded-3xl bg-white/5 border border-white/10 hover:bg-white/10 transition-all duration-300">
    <FeatureIcon />
    <h3 className="text-2xl font-bold mt-4">Main Feature</h3>
    <p className="text-white/60 mt-2">Description text here</p>
  </div>

  {/* Standard card */}
  <div className="p-8 rounded-3xl bg-white/5 border border-white/10 hover:bg-white/10 transition-all duration-300">
    <FeatureIcon />
    <h3 className="text-xl font-bold mt-4">Feature</h3>
  </div>

  {/* Tall card — spans 2 rows */}
  <div className="md:row-span-2 p-8 rounded-3xl bg-gradient-to-b from-violet-600/20 to-transparent border border-violet-500/20">
    <Chart />
    <h3>Analytics</h3>
  </div>
</div>
```

### Dashboard Stats Bento

```jsx
<div className="grid grid-cols-2 lg:grid-cols-4 gap-4">
  {stats.map(stat => (
    <div key={stat.label} className="
      p-6 rounded-2xl bg-white/5 border border-white/10
      hover:border-accent/30 transition-all duration-300
    ">
      <p className="text-white/50 text-sm">{stat.label}</p>
      <p className="text-3xl font-bold mt-1">{stat.value}</p>
      <p className="text-green-400 text-sm mt-1">+{stat.change}%</p>
    </div>
  ))}
</div>
```

---

## 🏗️ FULL-STACK ARCHITECTURE

### Next.js + Prisma + Neon + Cloudflare

#### Project Structure

```
my-app/
├── app/
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   └── register/page.tsx
│   ├── (dashboard)/
│   │   ├── layout.tsx
│   │   └── dashboard/page.tsx
│   ├── api/
│   │   ├── auth/[...nextauth]/route.ts
│   │   └── [...]/route.ts
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── ui/           (shadcn/ui or custom)
│   ├── sections/     (Hero, Features, Pricing...)
│   └── layout/       (Navbar, Footer, Sidebar)
├── lib/
│   ├── db.ts         (Prisma client)
│   ├── auth.ts       (NextAuth config)
│   └── utils.ts
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
├── public/
├── .env.local
├── next.config.js
├── tailwind.config.ts
└── tsconfig.json
```

#### Prisma + Neon Setup

```typescript
// lib/db.ts
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined
}

export const prisma = globalForPrisma.prisma ?? new PrismaClient()

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma
```

```prisma
// prisma/schema.prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")  // Neon.tech connection string
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  image     String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  
  // Relations
  posts     Post[]
}
```

```bash
# .env.local
DATABASE_URL="postgresql://username:password@ep-xxx.us-east-1.aws.neon.tech/neondb?sslmode=require"
NEXTAUTH_SECRET="your-secret-here"
NEXTAUTH_URL="http://localhost:3000"
```

#### Cloudflare Configuration

```javascript
// next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  images: {
    remotePatterns: [
      { hostname: '*.cloudfront.net' },
      { hostname: '*.cloudflare.com' },
    ],
  },
  headers: async () => [
    {
      source: '/(.*)',
      headers: [
        { key: 'X-Frame-Options', value: 'DENY' },
        { key: 'X-Content-Type-Options', value: 'nosniff' },
        { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
      ],
    },
  ],
}
```

```toml
# wrangler.toml (Cloudflare Workers / Pages)
name = "my-app"
compatibility_date = "2024-01-01"

[site]
bucket = ".next/static"
```

#### API Route Pattern

```typescript
// app/api/example/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { prisma } from '@/lib/db'

export async function GET(req: NextRequest) {
  try {
    const data = await prisma.user.findMany({
      select: { id: true, name: true, email: true }
    })
    return NextResponse.json({ data })
  } catch (error) {
    return NextResponse.json({ error: 'Internal error' }, { status: 500 })
  }
}

export async function POST(req: NextRequest) {
  try {
    const body = await req.json()
    const record = await prisma.user.create({ data: body })
    return NextResponse.json({ data: record }, { status: 201 })
  } catch (error) {
    return NextResponse.json({ error: 'Invalid data' }, { status: 400 })
  }
}
```

---

## 🎬 ANIMATION SYSTEM

### Framer Motion Tokens

```typescript
// lib/animations.ts
export const fadeInUp = {
  initial: { opacity: 0, y: 24 },
  animate: { opacity: 1, y: 0 },
  transition: { duration: 0.5, ease: [0.25, 0.4, 0.25, 1] }
}

export const staggerContainer = {
  animate: { transition: { staggerChildren: 0.1 } }
}

export const scaleIn = {
  initial: { opacity: 0, scale: 0.95 },
  animate: { opacity: 1, scale: 1 },
  transition: { duration: 0.4, ease: 'easeOut' }
}

export const slideInLeft = {
  initial: { opacity: 0, x: -40 },
  animate: { opacity: 1, x: 0 },
  transition: { duration: 0.6, ease: [0.25, 0.4, 0.25, 1] }
}

// Scroll-triggered section reveal
export const sectionReveal = {
  initial: { opacity: 0, y: 40 },
  whileInView: { opacity: 1, y: 0 },
  viewport: { once: true, margin: '-100px' },
  transition: { duration: 0.7, ease: [0.25, 0.4, 0.25, 1] }
}
```

### CSS Animations (No Library Required)

```css
/* Floating animation */
@keyframes float {
  0%, 100% { transform: translateY(0px); }
  50% { transform: translateY(-12px); }
}
.float { animation: float 4s ease-in-out infinite; }

/* Shimmer / skeleton loading */
@keyframes shimmer {
  0% { background-position: -200% 0; }
  100% { background-position: 200% 0; }
}
.shimmer {
  background: linear-gradient(90deg, #1a1a2e 25%, #252545 50%, #1a1a2e 75%);
  background-size: 200% 100%;
  animation: shimmer 1.5s infinite;
}

/* Gradient text */
.gradient-text {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

/* Glow pulse */
@keyframes glow-pulse {
  0%, 100% { box-shadow: 0 0 20px rgba(111,255,0,0.3); }
  50% { box-shadow: 0 0 40px rgba(111,255,0,0.6); }
}
```

---

## 🎯 PERFORMANCE AUDIT

### Unlighthouse Setup

```bash
# Run performance audit on any site
npx unlighthouse --site https://yoursite.com

# With auth (for protected routes)
npx unlighthouse --site https://yoursite.com \
  --auth.username admin \
  --auth.password yourpassword

# Save report
npx unlighthouse --site https://yoursite.com \
  --output-path ./lighthouse-report
```

### Core Web Vitals Targets

| Metric | Target |
|--------|--------|
| LCP (Largest Contentful Paint) | < 2.5s |
| FID (First Input Delay) | < 100ms |
| CLS (Cumulative Layout Shift) | < 0.1 |
| FCP (First Contentful Paint) | < 1.8s |
| TTFB (Time to First Byte) | < 800ms |

### Optimization Checklist

**Images:**
- [ ] Use Next.js `<Image>` component for automatic optimization
- [ ] WebP/AVIF format
- [ ] Proper sizes attribute for responsive images
- [ ] Lazy loading below the fold
- [ ] Preload hero image/video

**Fonts:**
- [ ] Load from Google Fonts with display=swap
- [ ] Preconnect to fonts.googleapis.com
- [ ] Subset fonts to characters used
- [ ] Use font-display: optional for body fonts

**Code:**
- [ ] Dynamic imports for heavy components
- [ ] Tree-shaking (check bundle with @next/bundle-analyzer)
- [ ] Remove unused CSS (PurgeCSS or Tailwind purge)
- [ ] Minimize third-party scripts

**Caching (Cloudflare):**
- [ ] Set Cache-Control headers for static assets
- [ ] Enable Cloudflare caching rules
- [ ] Use ISR (Incremental Static Regeneration) in Next.js

---

## 📐 LAYOUT SYSTEM

### Max Width Standard

- Content max-width: 1280px (standard) or 1831px (cinematic/full-bleed)
- Horizontal padding: px-4 (mobile) px-8 (tablet) px-12 (desktop)
- Section padding: py-16 (mobile) py-24 (tablet) py-32 (desktop)

### Responsive Breakpoints

```css
/* Mobile-first always */
xs: 375px   /* minimum — test here */
sm: 640px   /* large phones */
md: 768px   /* tablets */
lg: 1024px  /* laptops */
xl: 1280px  /* desktops */
2xl: 1536px /* large screens */
```

### Z-Index System

| z-index | Use |
|---------|-----|
| z-0 | Background elements |
| z-10 | Content layers |
| z-20 | Cards, dropdowns |
| z-30 | Modals, drawers |
| z-40 | Toasts, notifications |
| z-50 | Navbar, texture overlay, cursor |
| z-[100] | Critical overlays |

---

## 🛡️ SECURITY (Cloudflare)

### Cloudflare Setup Checklist

- [ ] Enable Cloudflare proxy (orange cloud) for DNS records
- [ ] Enable Auto HTTPS / HSTS
- [ ] Set WAF rules for bot protection
- [ ] Enable DDoS protection (automatic)
- [ ] Configure Page Rules or Transform Rules
- [ ] Set up Rate Limiting on API routes
- [ ] Enable Turnstile (CAPTCHA alternative) for forms
- [ ] Cache static assets (TTL: 1 year for fonts/images)
- [ ] Enable Argo Smart Routing (paid, optional)
- [ ] Set Security Level: Medium or High for API routes

### Next.js Security Headers

```javascript
// next.config.js
const securityHeaders = [
  { key: 'X-DNS-Prefetch-Control', value: 'on' },
  { key: 'X-Frame-Options', value: 'SAMEORIGIN' },
  { key: 'X-Content-Type-Options', value: 'nosniff' },
  { key: 'Referrer-Policy', value: 'origin-when-cross-origin' },
  {
    key: 'Content-Security-Policy',
    value: "default-src 'self'; script-src 'self' 'unsafe-eval' 'unsafe-inline'; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src https://fonts.gstatic.com;"
  }
]
```

---

## 🚫 ANTI-PATTERN LIST (NEVER DO THESE)

### Visual Anti-Patterns

- ❌ Generic AI purple/pink/blue diagonal gradients as primary background
- ❌ Overused glassmorphism without substance behind it (needs real content layers)
- ❌ Dark mode with pure #000000 black (use #0A0A0A or #0D0D0D minimum)
- ❌ Light mode: light gray text on white (fails contrast — min 4.5:1)
- ❌ Emoji as icons (use SVG: Lucide, Heroicons, Phosphor)
- ❌ Stock photo hero images that look generic
- ❌ Lorem ipsum placeholder text in final builds
- ❌ Default Tailwind shadow (shadow-md) — customize to brand
- ❌ Inconsistent border-radius (mix of sharp/round without system)
- ❌ Multiple competing fonts (max 2 font families)
- ❌ All-caps body text (headings only)
- ❌ Centered body text (left-align paragraphs)

### Interaction Anti-Patterns

- ❌ No hover states on clickable elements
- ❌ Missing cursor-pointer on buttons/links
- ❌ Animation on every element (creates noise)
- ❌ Too-fast animations (< 100ms — imperceptible)
- ❌ Too-slow animations (> 600ms — feels laggy)
- ❌ No loading states for async actions
- ❌ No error states for forms
- ❌ No empty states for data lists
- ❌ Missing focus styles (breaks keyboard navigation)
- ❌ Ignoring prefers-reduced-motion

### Technical Anti-Patterns

- ❌ Inline styles for values that should be CSS variables
- ❌ Hardcoded colors not in design system
- ❌ useEffect for data that should be server-fetched
- ❌ No error boundaries in React
- ❌ Missing meta description and OG tags
- ❌ No skeleton loaders (flash of blank content)
- ❌ Non-semantic HTML (div soup instead of article/section/nav/header)
- ❌ Missing alt text on images
- ❌ Unoptimized images (no Next.js Image or lazy loading)
- ❌ API keys in frontend code

---

## ✅ PRE-DELIVERY CHECKLIST

### Visual Quality

- [ ] No emojis used as icons (SVG only)
- [ ] cursor-pointer on ALL clickable elements
- [ ] Hover states on ALL interactive elements (150-300ms transitions)
- [ ] Focus states visible for keyboard navigation
- [ ] Light mode: text contrast ratio 4.5:1 minimum
- [ ] Dark mode: text contrast ratio 4.5:1 minimum
- [ ] No placeholder text (Lorem Ipsum) in any section
- [ ] Consistent spacing scale (not arbitrary pixel values)
- [ ] Consistent border-radius across components
- [ ] No mixed font families beyond the defined system

### Responsive

- [ ] Tested at 375px (minimum mobile)
- [ ] Tested at 768px (tablet)
- [ ] Tested at 1024px (laptop)
- [ ] Tested at 1440px (desktop)
- [ ] No horizontal scroll on any breakpoint
- [ ] Hamburger menu works on mobile
- [ ] Touch targets minimum 44x44px on mobile
- [ ] Images don't overflow containers
- [ ] Text readable at all sizes (no overflow/truncation issues)

### Accessibility

- [ ] Semantic HTML structure (h1 → h2 → h3 hierarchy)
- [ ] Alt text on all images
- [ ] Form labels connected to inputs
- [ ] ARIA labels on icon-only buttons
- [ ] Skip navigation link for screen readers
- [ ] prefers-reduced-motion honored
- [ ] Color not the only way to convey information

### Performance

- [ ] Images optimized (WebP, proper sizing)
- [ ] Fonts loaded with display=swap
- [ ] No render-blocking resources
- [ ] Lazy loading on below-fold content
- [ ] Lighthouse score > 90 on all categories
- [ ] Run: npx unlighthouse --site <url>

### SEO & Meta

- [ ] `<title>` tag unique and descriptive
- [ ] `<meta description>` 150-160 chars
- [ ] Open Graph tags (og:title, og:description, og:image, og:url)
- [ ] Twitter Card tags
- [ ] Canonical URL set
- [ ] robots.txt present
- [ ] sitemap.xml generated
- [ ] Structured data (JSON-LD) for business type
- [ ] Favicon and apple-touch-icon present

---

## 🔗 REFERENCE RESOURCES

### Inspiration & Component Galleries

| Resource | URL | What to find |
|----------|-----|--------------|
| MotionSites.ai | https://motionsites.ai | Hero prompts, animated site templates |
| CTA Gallery | https://www.cta.gallery | CTA design patterns (Button, Form, Pricing) |
| Navbar Gallery | https://www.navbar.gallery | Navigation design patterns |
| Bento Grids | https://bentogrids.com | Grid layout inspiration |
| Supahero | https://supahero.io | Hero section examples |
| Icoon.co | https://www.icoon.co | Icon library |
| Awwwards | https://www.awwwards.com | Award-winning site inspiration |
| Siteinspire | https://www.siteinspire.com | Curated web design |
| Dribbble | https://dribbble.com | UI design shots |

### Code & Templates

| Resource | URL | What to use |
|----------|-----|-------------|
| Rocket.new Templates | https://www.rocket.new | Interactive landing page templates |
| Zera Studio System | https://zerasoftwarestudio.com/webdeveloper | Design → premium web system |
| UI UX Pro Max | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | 67 styles, 161 rules, CLI install |
| Shadcn/UI | https://ui.shadcn.com | Accessible React components |
| MagicUI | https://magicui.design | Animated React components |
| React Bits | https://reactbits.dev | Animated UI bits |

### Performance & SEO

| Tool | Command/URL | Purpose |
|------|-------------|---------|
| Unlighthouse | npx unlighthouse --site <url> | Full site audit |
| PageSpeed | https://pagespeed.web.dev | Core Web Vitals |
| GTmetrix | https://gtmetrix.com | Performance waterfall |
| Ahrefs | https://ahrefs.com | SEO analysis |

---

## 💡 QUICK START PROMPTS

### For Cursor / Windsurf / Claude Code / Gemini CLI:

**New landing page:**
```
Using the Web Developer Pro skill:
- Product: [your product type]
- Style: [pick from the 20 styles listed]
- Color: [light/dark + specific palette]
- Stack: Next.js + Tailwind
Build a complete landing page following all anti-pattern rules and pre-delivery checklist.
```

**Improve existing page:**
```
Using the Web Developer Pro pre-delivery checklist and anti-pattern list,
review and improve this component: [paste code]
Focus on: hover states, cursor-pointer, contrast, animations, responsive layout.
```

**Design system first:**
```
Before writing any code, generate a complete design system for:
Product type: [type]
Using Web Developer Pro reasoning rules, output:
- Color palette with CSS variables
- Typography scale with Google Fonts import
- Spacing system
- Component tokens (border-radius, shadows, transitions)
- 3 sections to build with exact layout description
```
