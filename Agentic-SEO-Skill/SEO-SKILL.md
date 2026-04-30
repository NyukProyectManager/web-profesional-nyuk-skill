# Agentic SEO Skill — Execution Protocol

Run this audit after the website build is complete. Check every item. Report pass/fail for each.

---

## 1. META TAGS AUDIT

For every page, verify:

```
✓ <title> — 50-60 characters, includes primary keyword + brand name
✓ <meta name="description"> — 150-160 characters, compelling, includes CTA
✓ <meta name="robots" content="index, follow">
✓ <link rel="canonical" href="[full URL]">
✓ <meta name="viewport" content="width=device-width, initial-scale=1">
```

**Next.js implementation check:**
```tsx
// Every page must have this pattern:
export const metadata: Metadata = {
  title: 'Page Title | Brand Name',
  description: '150-160 char description',
  canonical: 'https://domain.com/page',
}
```

---

## 2. OPEN GRAPH + SOCIAL AUDIT

```
✓ og:title
✓ og:description  
✓ og:image — Must be 1200x630px, under 1MB
✓ og:image:alt
✓ og:url
✓ og:type (website / article)
✓ og:site_name
✓ twitter:card — "summary_large_image"
✓ twitter:title
✓ twitter:description
✓ twitter:image
```

---

## 3. STRUCTURED DATA (JSON-LD)

Choose the appropriate schema based on business type:

### For local businesses:
```json
{
  "@context": "https://schema.org",
  "@type": "LocalBusiness",
  "name": "[Business Name]",
  "description": "[Description]",
  "url": "[URL]",
  "telephone": "[Phone]",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "[Address]",
    "addressLocality": "[City]",
    "addressCountry": "[Country]"
  },
  "openingHours": "[Hours]",
  "priceRange": "[Range]"
}
```

### For organizations/companies:
```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "[Name]",
  "url": "[URL]",
  "logo": "[Logo URL]",
  "sameAs": ["[Social URLs]"]
}
```

### For websites:
```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "[Name]",
  "url": "[URL]",
  "potentialAction": {
    "@type": "SearchAction",
    "target": "[URL]/search?q={search_term_string}",
    "query-input": "required name=search_term_string"
  }
}
```

---

## 4. TECHNICAL SEO AUDIT

### robots.txt (must exist at /public/robots.txt)
```
User-agent: *
Allow: /
Sitemap: https://yourdomain.com/sitemap.xml
Disallow: /api/
Disallow: /_next/
```

### Sitemap (auto-generate with next-sitemap)
```js
// next-sitemap.config.js
module.exports = {
  siteUrl: process.env.SITE_URL || 'https://domain.com',
  generateRobotsTxt: true,
  sitemapSize: 7000,
  exclude: ['/api/*', '/admin/*'],
}
```

Verify:
```
✓ /sitemap.xml exists and is accessible
✓ /robots.txt exists and is accessible
✓ All important pages are in sitemap
✓ No important pages are blocked by robots.txt
```

---

## 5. HEADING HIERARCHY AUDIT

For every page:
```
✓ Exactly ONE <h1> per page
✓ <h1> contains primary keyword
✓ <h2> used for main sections
✓ <h3> used for subsections
✓ No skipped heading levels (h1 → h3 without h2)
✓ Headings describe content accurately
```

---

## 6. IMAGE SEO AUDIT

For every image:
```
✓ alt="" present on all images
✓ alt text is descriptive (not "image1.jpg")
✓ alt text includes relevant keywords naturally
✓ Decorative images have alt=""
✓ All images use next/image component
✓ LCP image has priority={true}
✓ Images have explicit width and height
✓ WebP/AVIF format used where possible
```

---

## 7. CORE WEB VITALS CHECKLIST

### LCP (Largest Contentful Paint) — Target: < 2.5s
```
✓ Hero image/video uses priority loading
✓ No render-blocking resources
✓ Fonts preloaded: <link rel="preload" as="font">
✓ Critical CSS inlined
✓ Server response time < 200ms
```

### FID/INP (Interaction to Next Paint) — Target: < 200ms
```
✓ No heavy JavaScript on main thread
✓ Event handlers are lightweight
✓ Third-party scripts loaded async/defer
✓ No long tasks > 50ms
```

### CLS (Cumulative Layout Shift) — Target: < 0.1
```
✓ All images have explicit dimensions
✓ All videos have explicit dimensions
✓ Fonts use font-display: swap
✓ No dynamic content injected above existing content
✓ Ads/embeds have reserved space
```

---

## 8. MOBILE SEO AUDIT

```
✓ Viewport meta tag present
✓ Touch targets minimum 44x44px
✓ Text readable without zoom (16px minimum body)
✓ No horizontal scroll
✓ Tap targets not too close together
✓ Mobile page speed matches desktop
```

---

## 9. PERFORMANCE QUICK WINS

```
✓ next/font used (no external font requests)
✓ next/image used for all images
✓ next/link used for all internal links
✓ Dynamic imports for heavy components
✓ No unused CSS (Tailwind purge configured)
✓ Bundle analyzer run: ANALYZE=true next build
✓ Compression enabled (Vercel does this automatically)
```

---

## 10. SEO AUDIT REPORT FORMAT

Output this after running the audit:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  SEO AUDIT REPORT — [SITE NAME]
  Date: [Date]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

META TAGS          [PASS/FAIL] — [notes]
OPEN GRAPH         [PASS/FAIL] — [notes]  
STRUCTURED DATA    [PASS/FAIL] — [schema type used]
TECHNICAL SEO      [PASS/FAIL] — [robots.txt, sitemap]
HEADINGS           [PASS/FAIL] — [issues found]
IMAGES             [PASS/FAIL] — [X images missing alt]
CORE WEB VITALS    [PASS/FAIL] — [LCP/FID/CLS status]
MOBILE             [PASS/FAIL] — [notes]
PERFORMANCE        [PASS/FAIL] — [optimizations applied]

OVERALL SCORE:     [X/9 checks passed]
CRITICAL ISSUES:   [list any must-fix items]
RECOMMENDATIONS:   [list nice-to-have improvements]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```
