# Prompt 01 — SaaS Landing Page (Modern / Dark)

## Design Style
Dark background, glassmorphism cards, gradient accents, clean navigation with CTA in header.

## Page Sections (in order)

### HERO
- Full viewport height (100vh)
- Dark gradient background (#0a0a0a → #1a1a2e)
- Centered content: eyebrow tag + H1 + subtitle + 2 CTAs (primary + secondary)
- Floating UI mockup or dashboard preview on the right (animate in on load)
- Subtle particle or grid background effect
- Gradient text on key headline words

### SOCIAL PROOF BAR
- "Trusted by X+ companies" with logos (grayscale, hover to color)
- Slim section, 80px height
- Continuous scroll marquee animation

### FEATURES — 3-COLUMN GRID
- Background: slightly lighter than hero (#111)
- Card style: glassmorphism (rgba white border + blur)
- Each card: icon (gradient) + title + 2-line description
- 6 features total, 2 rows of 3
- Hover: card lifts + border glows

### HOW IT WORKS — NUMBERED STEPS
- Alternating layout: text left / visual right, then right / left
- Step numbers: large, gradient, 80% opacity
- Connected by vertical line
- Each step: title + 2-3 sentences + small illustration

### PRICING — 3 TIERS
- Most popular tier: highlighted with gradient border + "Popular" badge
- Toggle: Monthly / Annual (annual shows savings badge)
- Each card: tier name + price + feature list + CTA button
- Features use checkmarks (green) vs X (gray for unavailable)

### TESTIMONIALS
- Dark cards on darker background
- 3-column grid (or slider on mobile)
- Each: quote + stars + name + title + company logo
- Large quote mark decorative element

### FAQ — ACCORDION
- Clean accordion, border-bottom separator
- Smooth height animation on open/close
- Max-width: 760px, centered

### CTA BANNER
- Full-width gradient section (brand primary → secondary)
- Big centered headline + subline + 1 CTA button
- Optional: subtle texture overlay

### FOOTER
- Dark (#0a0a0a)
- 4-column layout: Logo+tagline / Product links / Company links / Social+newsletter
- Bottom bar: copyright + privacy + terms links

## Typography
- Display: Space Grotesk or Syne (headlines)
- Body: DM Sans or Outfit (readable, modern)
- Sizes: H1 72px desktop / 40px mobile | H2 48px | Body 17px

## Color System
```css
--primary: #6366f1;      /* Indigo */
--secondary: #8b5cf6;    /* Purple */
--accent: #06b6d4;       /* Cyan */
--bg-base: #0a0a0a;
--bg-surface: #111111;
--bg-card: rgba(255,255,255,0.04);
--text-primary: #f8fafc;
--text-secondary: #94a3b8;
--border: rgba(255,255,255,0.08);
```

## Animations
- Hero elements: staggered fade-up (0.1s delay each)
- Features: scroll-triggered reveal from bottom
- Numbers (stats): count-up animation on scroll
- Pricing toggle: smooth cross-fade
- CTA button: shimmer hover effect

## Key UX Rules
- CTA in hero above fold
- CTA repeated at pricing and final banner
- Mobile: all multi-column grids collapse to single column
- Sticky header: transparent → solid with blur on scroll
- Back to top button after 500px scroll
