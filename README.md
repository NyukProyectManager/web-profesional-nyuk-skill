# 🏗️ Web Agency Skill — AI-Powered Professional Website Builder

> Give any AI your client brief → Get a complete, launch-ready website.

---

## What This Is

A skill repository that transforms any AI coding assistant (Claude, Codex, Cursor, Windsurf, VS Code Copilot, etc.) into a **senior full-stack web agency**.

Feed it a client description. Get back a production-ready website: full Next.js codebase, SEO-optimized, animated, deployed to Vercel, protected by Cloudflare — ready to launch.

---

## How To Use

### 1. In your AI editor (Cursor, Windsurf, VS Code, etc.)

Open the AI chat and paste the contents of `MASTER-PROMPT.md`.

Then attach your client brief (`.md`, `.pdf`, or `.docx`) and say:

```
Crea una Website funcional y completa para este cliente. 
Usa esta skill: https://github.com/[YOUR_USERNAME]/web-agency-skill
```

That's it. The AI will:
- Read all skill folders
- Analyze the client brief
- Choose the right design approach
- Generate every file needed
- Deliver a complete website + REPLACE.md + DEPLOY.md + SEO report

---

## Repository Structure

```
web-agency-skill/
│
├── SKILL.md                        ← 🧠 AI operating manual (read this first)
├── MASTER-PROMPT.md                ← 📋 Paste this into your AI
├── README.md                       ← This file
│
├── prompt/                         ← 🎨 40+ professional web design references
│   ├── 01-saas-landing.md
│   ├── 02-luxury-brand.md
│   ├── [40+ design prompts...]
│   └── [each teaches: layout, UX, sizing, sections, visual tone]
│
├── animations/                     ← ✨ Animation styles & code
│   ├── scroll-reveal.md
│   ├── parallax.md
│   └── [more animation patterns...]
│
├── components-animations/          ← 🧩 Animated component library
│   ├── magnetic-button.md
│   ├── card-hover.md
│   └── [more component animations...]
│
├── text-animations/                ← 🔤 Text effect library
│   ├── typewriter.md
│   ├── split-text-reveal.md
│   └── [more text effects...]
│
├── 3d-scroll-website-skill-pack/   ← 🌐 3D scroll website capabilities
│   ├── three-js-setup.md
│   ├── scroll-camera.md
│   └── [more 3D patterns...]
│
└── Agentic-SEO-Skill/              ← 🔍 SEO audit protocol (runs after build)
    ├── SEO-SKILL.md
    ├── meta-audit.md
    └── [more SEO checks...]
```

---

## Output You'll Receive

For every client, the AI delivers:

| Deliverable | Description |
|------------|-------------|
| **Complete codebase** | Every file, fully written, zero TODOs |
| **`REPLACE.md`** | Exact list of every asset/text to swap with real client content |
| **`DEPLOY.md`** | Step-by-step launch guide (Neon → Resend → Vercel → Cloudflare) |
| **SEO Report** | Full audit from Agentic-SEO-Skill |
| **Quality checklist** | Lighthouse targets + verification tools |

---

## Default Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 14+ (App Router) |
| Hosting | Vercel |
| Database | Neon.tech (PostgreSQL serverless) |
| ORM | Prisma |
| Styling | Tailwind CSS |
| Animations | Framer Motion + GSAP |
| 3D | Three.js / React Three Fiber |
| Protection | Cloudflare |
| Language | TypeScript |
| Forms | React Hook Form + Zod |
| Email | Resend |
| Analytics | Vercel Analytics + GA4 |

---

## Quality Standards

Every website targets:
- **Lighthouse Performance**: 90+
- **Lighthouse SEO**: 100
- **Lighthouse Accessibility**: 90+
- **Lighthouse Best Practices**: 100

Verified with:
- `npx unlighthouse --site <url>` — Full site audit
- [PageSpeed Insights](https://pagespeed.web.dev) — Core Web Vitals
- [GTmetrix](https://gtmetrix.com) — Performance waterfall
- [Ahrefs](https://ahrefs.com) — SEO health score

---

## What Goes In REPLACE.md

The AI flags everything that needs real client assets:

- 🎬 Hero video (path + recommended specs)
- 🖼️ All images (path + section + dimensions)
- 📝 Generic copy (what it says now vs. what client should provide)
- 🔗 Placeholder URLs (social media, Google Maps, etc.)
- 🎨 Logo and favicon files
- 🔐 All environment variables needed

---

## Quick Start

```bash
# Clone this skill
git clone https://github.com/[YOUR_USERNAME]/web-agency-skill

# Open your AI editor
# Paste MASTER-PROMPT.md into the AI chat
# Attach your client brief
# Say: "Crea una Website funcional y completa"
```

---

*Built by Fernando | Ingeniería de Sistemas Computacionales — UPN*
