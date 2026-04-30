# Prompt 03 — Local Business / Service Company

## Best for
Clinics, law firms, accounting firms, gyms, restaurants, real estate agencies, contractors, beauty salons, consultancies.

## Design Style
Trustworthy, clean, conversion-focused. Professional without being cold. Every section pushes toward a call-to-action.

## Page Sections (in order)

### HEADER
- Sticky on scroll
- Logo left | Phone number center (clickable tel: link) | CTA button right
- Thin top bar above header: address + hours + social icons
- Mobile: collapse to logo + hamburger

### HERO
- 70-80vh (not full screen — show content below the fold)
- Background: high-quality photo of the business/service/team
- Dark overlay (rgba 0,0,0,0.5) for text readability
- Headline: clear value proposition ("The Best [Service] in [City]")
- Subtitle: 1 line, what they do
- 2 CTAs: primary "Book Now" + secondary "Learn More"
- Trust badges below CTAs: "★★★★★ 200+ Reviews" / "Licensed & Insured" / "10 Years in Business"

### SERVICES — CARD GRID
- 3 or 4 column grid (cards)
- Each card: icon (line icon) + service name + 2-line description + "Learn More →"
- Hover: card border lights up in brand color
- Section title: "What We Offer" or "Our Services"

### WHY CHOOSE US — 3 COLUMNS
- Icon + title + short paragraph
- Values like: "Fast Response", "Certified Experts", "Satisfaction Guaranteed"
- Light background section to create visual break

### ABOUT
- 2 columns: image left (team/owner photo) + text right
- Headline: "About [Company Name]"
- 2-3 paragraphs: story, mission, differentiator
- Small stat row below: "Founded 2010 | 500+ Clients | 5-Star Rating"

### PROCESS / HOW IT WORKS
- Numbered steps: 3 or 4 steps
- Icon + number + title + 1-sentence description
- Connected by dashed line or arrow between steps
- Background: slightly different shade

### TESTIMONIALS / REVIEWS
- 3 cards or slider
- Star rating (5 stars) + quote + name + date
- Pull real Google/Yelp quote style
- Optional: Google Reviews badge

### SERVICE AREA (for local businesses)
- Google Maps embed (full width or contained)
- Text: "We serve [City] and surrounding areas:"
- List of neighborhoods/cities served
- CTA below map

### PRICING (if applicable)
- Simple table or 3 cards
- Transparent pricing builds trust
- If pricing varies: "Contact us for a free quote"

### FAQ
- Accordion, 6-8 questions
- Common objections and concerns
- Structured for SEO (FAQPage schema)

### CTA SECTION
- Full-width, brand color background
- "Ready to get started?" + phone number (large) + button
- Repeat trust signals: badges, certifications

### FOOTER
- Logo + short description
- Services links | Company links | Contact info
- Social media icons
- Bottom: copyright + privacy policy + terms

## Typography
- Display: Raleway, Nunito, or Poppins (friendly, professional)
- Body: Open Sans or Source Sans 3
- H1: 48-56px | H2: 36px | Body: 16px
- Line-height body: 1.6

## Color System
```css
/* Example: trustworthy blue */
--primary: #1D4ED8;
--primary-dark: #1E3A8A;
--accent: #F59E0B;       /* Warm CTA color */
--bg: #FFFFFF;
--bg-light: #F8FAFF;
--text: #1F2937;
--text-muted: #6B7280;
```

## Conversion Rules (CRITICAL for local business)
- Phone number visible at all times (header + hero + footer + CTA section)
- "Book Now" / "Get Quote" / "Call Us" CTA minimum 4 times on page
- Trust signals on every major section
- Mobile: click-to-call button always visible (floating or in header)
- Forms: short (name + email + phone + message) — fewer fields = more submissions
- Response time promise: "We respond within 24 hours"

## Animations
- Minimal: only fade-up on section entry
- Counter animation for stats
- No 3D (builds trust, keeps it professional)
- Form input focus states with smooth transitions
