# Stack Setup Guide
## Neon.tech + Prisma + Next.js + Vercel + Cloudflare

This is the base infrastructure for every website built with this skill.
The AI uses this as reference when generating configuration files.

---

## 1. Package.json (base dependencies)

```json
{
  "name": "project-name",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "db:push": "prisma db push",
    "db:generate": "prisma generate",
    "db:studio": "prisma studio"
  },
  "dependencies": {
    "next": "^14.2.0",
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "@prisma/client": "^5.14.0",
    "framer-motion": "^11.2.0",
    "react-hook-form": "^7.51.0",
    "zod": "^3.23.0",
    "@hookform/resolvers": "^3.6.0",
    "resend": "^3.2.0",
    "next-seo": "^6.5.0",
    "next-sitemap": "^4.2.3",
    "clsx": "^2.1.1",
    "tailwind-merge": "^2.3.0",
    "lucide-react": "^0.395.0",
    "@vercel/analytics": "^1.3.1"
  },
  "devDependencies": {
    "typescript": "^5.4.5",
    "@types/node": "^20.14.0",
    "@types/react": "^18.3.3",
    "@types/react-dom": "^18.3.0",
    "prisma": "^5.14.0",
    "tailwindcss": "^3.4.4",
    "postcss": "^8.4.38",
    "autoprefixer": "^10.4.19",
    "eslint": "^8.57.0",
    "eslint-config-next": "^14.2.0"
  }
}
```

---

## 2. Prisma Schema (base — extend per project)

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider  = "postgresql"
  url       = env("DATABASE_URL")
  directUrl = env("DIRECT_URL")
}

// Contact form submissions
model ContactSubmission {
  id        String   @id @default(cuid())
  name      String
  email     String
  phone     String?
  message   String
  createdAt DateTime @default(now())
  read      Boolean  @default(false)

  @@map("contact_submissions")
}

// Newsletter subscribers (if needed)
model Subscriber {
  id          String   @id @default(cuid())
  email       String   @unique
  subscribedAt DateTime @default(now())
  active      Boolean  @default(true)

  @@map("subscribers")
}
```

---

## 3. Environment Variables

```bash
# .env.example

# Database (Neon.tech)
DATABASE_URL="postgresql://user:password@host.neon.tech/dbname?sslmode=require"
DIRECT_URL="postgresql://user:password@host.neon.tech/dbname?sslmode=require"

# Email (Resend)
RESEND_API_KEY="re_xxxxxxxxxxxx"
RESEND_FROM_EMAIL="noreply@yourdomain.com"
CONTACT_EMAIL="owner@yourdomain.com"

# Site
NEXT_PUBLIC_SITE_URL="https://yourdomain.com"
NEXT_PUBLIC_GA_ID="G-XXXXXXXXXX"

# Optional: Cloudflare Turnstile (bot protection for forms)
NEXT_PUBLIC_TURNSTILE_SITE_KEY="xxxxxx"
TURNSTILE_SECRET_KEY="xxxxxx"
```

---

## 4. Prisma Client Singleton

```typescript
// src/lib/prisma.ts
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined
}

export const prisma =
  globalForPrisma.prisma ??
  new PrismaClient({
    log: process.env.NODE_ENV === 'development' ? ['query', 'error', 'warn'] : ['error'],
  })

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma
```

---

## 5. Contact Form API Route

```typescript
// src/app/api/contact/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { prisma } from '@/lib/prisma'
import { Resend } from 'resend'
import { z } from 'zod'

const resend = new Resend(process.env.RESEND_API_KEY)

const contactSchema = z.object({
  name: z.string().min(2).max(100),
  email: z.string().email(),
  phone: z.string().optional(),
  message: z.string().min(10).max(2000),
})

export async function POST(request: NextRequest) {
  try {
    const body = await request.json()
    const data = contactSchema.parse(body)

    // Save to database
    await prisma.contactSubmission.create({ data })

    // Send notification email
    await resend.emails.send({
      from: process.env.RESEND_FROM_EMAIL!,
      to: process.env.CONTACT_EMAIL!,
      subject: `New contact from ${data.name}`,
      html: `
        <h2>New Contact Form Submission</h2>
        <p><strong>Name:</strong> ${data.name}</p>
        <p><strong>Email:</strong> ${data.email}</p>
        <p><strong>Phone:</strong> ${data.phone || 'Not provided'}</p>
        <p><strong>Message:</strong></p>
        <p>${data.message}</p>
      `,
    })

    // Send confirmation to user
    await resend.emails.send({
      from: process.env.RESEND_FROM_EMAIL!,
      to: data.email,
      subject: `We received your message`,
      html: `
        <h2>Thank you, ${data.name}!</h2>
        <p>We've received your message and will get back to you within 24 hours.</p>
      `,
    })

    return NextResponse.json({ success: true })
  } catch (error) {
    if (error instanceof z.ZodError) {
      return NextResponse.json({ error: 'Invalid data', details: error.errors }, { status: 400 })
    }
    console.error('Contact form error:', error)
    return NextResponse.json({ error: 'Internal server error' }, { status: 500 })
  }
}
```

---

## 6. next.config.ts (base)

```typescript
// next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  images: {
    formats: ['image/avif', 'image/webp'],
    remotePatterns: [
      { protocol: 'https', hostname: '**.unsplash.com' },
      // Add your CDN domains here
    ],
  },
  compress: true,
  poweredByHeader: false,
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

export default nextConfig
```

---

## 7. Cloudflare Setup (after Vercel deploy)

```
1. Add site to Cloudflare (cloudflare.com → Add a Site)
2. Copy the 2 Cloudflare nameservers
3. Go to your domain registrar → Replace existing nameservers
4. Wait 24-48h for propagation

Cloudflare Settings to configure:
→ SSL/TLS: Full (strict)
→ Always Use HTTPS: ON
→ Auto Minify: JS + CSS + HTML
→ Brotli: ON
→ Bot Fight Mode: ON
→ Security Level: Medium
→ Browser Cache TTL: 4 hours

Page Rules:
→ yourdomain.com/* → Cache Level: Standard
→ yourdomain.com/api/* → Cache Level: Bypass
```

---

## 8. Vercel Deploy Checklist

```bash
# Before deploying
npm run build          # Must pass with 0 errors
npm run lint           # Must pass

# Environment variables to add in Vercel dashboard:
# DATABASE_URL, DIRECT_URL, RESEND_API_KEY, 
# RESEND_FROM_EMAIL, CONTACT_EMAIL,
# NEXT_PUBLIC_SITE_URL, NEXT_PUBLIC_GA_ID

# After deploying:
npx prisma db push     # Run from local with production DATABASE_URL
```
