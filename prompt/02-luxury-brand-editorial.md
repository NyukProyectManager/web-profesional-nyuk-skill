# Prompt 02 — Luxury Brand / Premium Service

## Design Style
Light background, refined typography, editorial spacing, subtle animations. Less is more. Every pixel earns its place.

## Page Sections (in order)

### NAVIGATION
- Fixed, full-width
- Logo left (wordmark, not icon)
- Links center (5 max): About / Services / Work / Journal / Contact
- CTA right: "Start a Project" (no button border, just underline hover)
- Background: white/cream with very subtle blur on scroll
- Mobile: hamburger → full-screen overlay menu

### HERO
- 100vh, split layout: 60% text / 40% image
- Large serif headline (3-4 words per line, 4-5 lines)
- Thin subtitle in uppercase tracking-widest
- One CTA: "Discover Our Work →" (arrow animates on hover)
- Background: off-white (#FAF9F6) or warm cream
- Image: full-bleed on right, overlaps navigation slightly

### MARQUEE / TICKER
- Single line: client name logos or short phrases
- Direction: right to left, continuous
- Height: 60px, border top + bottom (1px, #e0e0e0)
- No background change

### ABOUT / PHILOSOPHY
- 2-column: large number/stat left, paragraph right
- 3 stats stacked: "12 Years / 200+ Clients / 40 Countries"
- Clean, no cards, no icons — just type and space
- Section padding: 160px vertical

### SERVICES
- Full-width accordion (not cards)
- Each service: number (01, 02...) + name + arrow → expands to reveal description
- Border separator between each
- On expand: smooth height animation, description fades in
- Max 6 services

### SELECTED WORK (Portfolio)
- Asymmetric grid: large image left + small right, then inverted
- Each project: hover reveals overlay with project name + category
- Click → project detail page
- 4-6 projects shown

### PROCESS
- Horizontal scroll section (on desktop)
- 5 steps, each in its own "panel"
- Step number (large, light) + title + 2 sentences
- Drag or scroll-triggered

### TESTIMONIALS
- 1 testimonial at a time, large format
- Name + title + company, bottom right
- Navigation: previous/next arrows, no dots
- Quote: large serif, 3-4 lines

### JOURNAL / BLOG PREVIEW
- 3 latest articles
- Image + category tag + title + date
- No summary text (let the title do the work)

### CTA / CONTACT
- Simple: headline + email input + send
- OR: large headline + "contact@domain.com" as a link
- Generous whitespace

### FOOTER
- Minimal: logo + copyright + links in one line
- OR: 2 columns: logo/tagline + nav links

## Typography
- Display: Cormorant Garamond, Playfair Display, or Editorial New (serif for luxury)
- Body: Söhne, Helvetica Neue, or DM Sans (clean sans-serif)
- H1: 96-120px desktop, bold or light weight (contrast works)
- Line-height: 1.1 for headlines, 1.7 for body
- Letter-spacing: headlines -0.02em, uppercase labels +0.15em

## Color System
```css
--bg: #FAF9F6;           /* Warm off-white */
--bg-dark: #1A1A1A;      /* Near black for dark sections */
--text: #111111;
--text-muted: #888888;
--accent: #C9A96E;       /* Gold */
--border: #E5E5E0;
```

## Animations
- Page transition: fade (no sliding)
- Hero image: Ken Burns effect (slow scale 100% → 105% over 8s)
- Section entries: fade up, very gentle (20px, 0.8s)
- Hover states: underlines that draw from left, arrow slides right
- Cursor: dot cursor that grows on hover over interactive elements

## Key UX Rules
- Lots of whitespace — sections breathe
- Never center body text on desktop (left-aligned always)
- Images are always high contrast, never flat
- No more than 2 font weights per typeface
- Mobile: reduce headline sizes aggressively (H1 max 48px)
