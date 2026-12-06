# Complete Migration Guide: Angular 21 to Next.js (App Router)

This guide is a complete, file-by-file blueprint for migrating **Naveen Portfolio (`naveenweb.site`)** from **Angular 21** to **Next.js (App Router + TypeScript + Tailwind CSS v4)** while preserving all animations, WebGL effects, SEO metadata, local landing pages, cookie consent, analytics, and Vercel deployment settings.

---

## Table of Contents

1. [Why Migrate to Next.js?](#1-why-migrate-to-nextjs)
2. [Pre-Migration Setup & Git Safety](#2-pre-migration-setup--git-safety)
3. [Dependency & Library Mapping](#3-dependency--library-mapping)
4. [Target Next.js Folder Structure](#4-target-nextjs-folder-structure)
5. [Step-by-Step Migration Phases](#5-step-by-step-migration-phases)
   - [Phase 1: Initialize Next.js & Install Packages](#phase-1-initialize-nextjs--install-packages)
   - [Phase 2: Copy Framework-Agnostic Files (Zero Rewrite)](#phase-2-copy-framework-agnostic-files-zero-rewrite)
   - [Phase 3: Root Layout, Fonts, Analytics & Global Providers](#phase-3-root-layout-fonts-analytics--global-providers)
   - [Phase 4: Routing & Local SEO Landing Pages (SSG)](#phase-4-routing--local-seo-landing-pages-ssg)
   - [Phase 5: Services & Directives → Hooks & Contexts](#phase-5-services--directives--hooks--contexts)
   - [Phase 6: Component-by-Component Conversion Guide](#phase-6-component-by-component-conversion-guide)
   - [Phase 7: Sitemap, Robots, Headers & Vercel Config](#phase-7-sitemap-robots-headers--vercel-config)
6. [Angular-to-Next.js Syntax Cheat Sheet](#6-angular-to-nextjs-syntax-cheat-sheet)
7. [Complete File-by-File Checklist](#7-complete-file-by-file-checklist)
8. [Testing, Verification & Go-Live Checklist](#8-testing-verification--go-live-checklist)

---

## 1. Why Migrate to Next.js?

- **True SSR / Static Site Generation (SSG):** Your homepage (`/`) and 4 Delhi NCR SEO landing pages (`/web-developer-in-delhi`, `/full-stack-developer-in-delhi`, `/mern-stack-developer-delhi`, `/react-developer-in-delhi`) render as full HTML at build time instead of client-side SPA shells — boosting Google & AI search crawlability.
- **Native Metadata, Sitemap & Robots APIs:** Replaces `SeoService`, `OffPageSeoService`, and manual `generate-sitemap.js` with built-in `metadata`, `generateMetadata()`, `sitemap.ts`, and `robots.ts`.
- **Automatic Image & Font Optimization:** `next/image` and `next/font/google` (`Outfit`, `JetBrains Mono`) improve LCP and eliminate CLS.
- **Stack Alignment:** Aligns your portfolio codebase with your primary MERN / React / Next.js positioning.

---

## 2. Pre-Migration Setup & Git Safety

Never overwrite your live Angular production branch directly. Create a dedicated migration branch:

```powershell
git checkout -b migrate/nextjs
```

Verify Node.js version (Next.js 15+ requires Node `>= 18.18`, recommended Node `20+` or `22+`):

```powershell
node -v
npm -v
```

---

## 3. Dependency & Library Mapping

Exact 1-to-1 mapping from your current `package.json`:

| Current (Angular 21) | Next.js Replacement | Notes |
|---|---|---|
| `@angular/core`, `@angular/common`, `@angular/compiler`, `@angular/platform-browser`, `@angular/router`, `@angular/forms`, `@angular/animations` | `next`, `react`, `react-dom`, `@types/react`, `@types/react-dom` | Core framework swap |
| `@angular/build`, `@angular/cli`, `@angular/compiler-cli` | Built into `next` (Turbopack / Webpack) | Removes `angular.json` |
| `rxjs`, `tslib` | Native React state, Context, `async/await` | Not needed in Next.js |
| `@angular/material`, `@angular/cdk` (`mat-icon`, `matTooltip`) | `lucide-react` + CSS tooltips (or `@radix-ui/react-tooltip`) | Lightweight & tree-shakable |
| `ng-hcaptcha` | `@hcaptcha/react-hcaptcha` | Same siteKey (`50b2fe65-b00b-4b9e-ad62-3ba471098be2`) |
| `ngx-toastr` | `sonner` | `<Toaster position="bottom-right" duration={3000} />` |
| `angular-eslint` | `eslint-config-next` | Next.js lint rules |
| `tailwindcss` `^4.1.12`, `@tailwindcss/postcss`, `postcss` | **Keep as-is** | Tailwind v4 works natively with Next.js |
| `gsap` `^3.15.0` | **Keep as-is** | Use with `gsap.context()` inside `useEffect` |
| `lenis` `^1.3.19` | **Keep as-is** | Mount in a client `SmoothScrollProvider` |
| `ogl` `^1.0.11` | **Keep as-is** | Mount in `'use client'` WebGL components (`ssr: false`) |
| `sharp`, `imagemin`, `imagemin-webp` | Optional (`next/image` optimizes automatically) | Keep only if running `scripts/compress-images.js` |
| `vitest`, `e2e-playwright/` | **Keep as-is** | Update Playwright base URL to `http://localhost:3000` |

---

## 4. Target Next.js Folder Structure

```text
portfolio-next/
├── public/                              # Copied directly from current public/
│   ├── favicon.png
│   ├── manifest.json
│   ├── og-image.png
│   ├── llms.txt
│   ├── llms-full.txt
│   └── *.webp                           # All portfolio & project images
├── scripts/
│   ├── compress-images.js               # Optional (keep as-is)
│   └── submit-indexnow.js               # Keep as-is
├── src/
│   ├── app/
│   │   ├── globals.css                  # Migrated from src/styles.css
│   │   ├── layout.tsx                   # Replaces src/index.html + src/main.ts + src/app/main.ts
│   │   ├── page.tsx                     # Replaces src/app/pages/home-page.component.ts
│   │   ├── not-found.tsx                # Replaces { path: '**', redirectTo: '' }
│   │   ├── sitemap.ts                   # Replaces scripts/generate-sitemap.js & src/sitemap.xml
│   │   ├── robots.ts                    # Replaces src/robots.txt
│   │   └── [slug]/
│   │       └── page.tsx                 # Replaces LocalLandingPageComponent (4 Delhi SEO pages)
│   ├── components/
│   │   ├── Providers.tsx                # ThemeProvider, Toaster, Lenis, LinkTracking, CookieConsent
│   │   ├── Magnetic.tsx                 # Replaces src/app/directives/magnetic.directive.ts
│   │   ├── Navbar.tsx
│   │   ├── Hero.tsx
│   │   ├── About.tsx
│   │   ├── Skills.tsx
│   │   ├── Projects.tsx
│   │   ├── Experience.tsx
│   │   ├── AcademicActivity.tsx
│   │   ├── Storyline.tsx
│   │   ├── Faq.tsx
│   │   ├── Contact.tsx
│   │   ├── Footer.tsx
│   │   ├── DownloadResume.tsx
│   │   ├── BackToTop.tsx
│   │   ├── Loader.tsx
│   │   ├── Cursor.tsx
│   │   ├── CookieBanner.tsx
│   │   ├── CookiePreferencesModal.tsx
│   │   ├── CookieSettingsButton.tsx
│   │   └── effects/                     # Heavy WebGL/Canvas components (dynamic ssr: false)
│   │       ├── AsciiRipple.tsx
│   │       ├── CrystalizedBall.tsx      # Already exists in React!
│   │       ├── CrystalizedBall.css
│   │       ├── Gallaxy.tsx
│   │       └── Orb.tsx
│   ├── context/
│   │   └── CookieConsentContext.tsx     # Replaces cookie-consent.service.ts
│   ├── data/
│   │   ├── portfolio.data.ts            # Copied directly from src/app/data/portfolio.data.ts
│   │   ├── landing-pages.ts             # Extracted landingCopy from src/app/app.routes.ts
│   │   └── json-ld.ts                   # Extracted JSON-LD @graph from src/index.html
│   ├── hooks/
│   │   └── useLinkTracking.ts           # Replaces link-tracking.service.ts
│   └── types/
│       ├── portfolio.ts                 # Copied from src/app/models/portfolio.models.ts
│       └── cookie-consent.ts            # Copied from src/app/models/cookie-consent.models.ts
├── next.config.ts                       # Replaces angular.json + Vercel headers
├── postcss.config.mjs                   # Tailwind v4 PostCSS config
├── tsconfig.json
├── vercel.json                          # Simplified (SPA rewrites removed)
└── package.json
```

---

## 5. Step-by-Step Migration Phases

### Phase 1: Initialize Next.js & Install Packages

Scaffold a fresh Next.js project alongside your repo (or replace inside your `migrate/nextjs` branch):

```powershell
npx create-next-app@latest portfolio-next --ts --tailwind --eslint --app --src-dir --import-alias "@/*"
cd portfolio-next
npm install gsap lenis ogl lucide-react sonner @hcaptcha/react-hcaptcha next-themes
```

---

### Phase 2: Copy Framework-Agnostic Files (Zero Rewrite)

Copy these directly without changing their core logic:

1. **`public/`** → Copy all images (`.webp`, `og-image.png`, `favicon.png`), `manifest.json`, `llms.txt`, `llms-full.txt`, and your resume PDF into `portfolio-next/public/`.
2. **Data & Types:**
   - `src/app/data/portfolio.data.ts` → `src/data/portfolio.data.ts`
   - `src/app/models/portfolio.models.ts` → `src/types/portfolio.ts`
   - `src/app/models/cookie-consent.models.ts` → `src/types/cookie-consent.ts`
   - Update the import path on line 1 of `src/data/portfolio.data.ts` to `@/types/portfolio`.
3. **Global CSS:**
   - Copy custom CSS variables (`--bg-primary`, `--bg-secondary`, `--text-primary`, `--text-secondary`, `--glass-border`), `.liquid-glass`, `.bg-grid-pattern`, and keyframe animations from `src/styles.css` into `src/app/globals.css`.
   - Keep `@import "tailwindcss";` at the top.
4. **Already-React Component:**
   - Copy `src/app/components/CrystalizedBall.tsx` and `CrystalizedBall.css` into `src/components/effects/` and add `'use client';` at line 1.
5. **Scripts:**
   - Copy `scripts/submit-indexnow.js` and `scripts/compress-images.js` into `scripts/`.

---

### Phase 3: Root Layout, Fonts, Analytics & Global Providers

#### 3.1 `src/app/layout.tsx`
Replaces `src/index.html`, `src/main.ts`, and `src/app/main.ts`:

```tsx
import type { Metadata, Viewport } from 'next';
import { Outfit, JetBrains_Mono } from 'next/font/google';
import Script from 'next/script';
import { Providers } from '@/components/Providers';
import { homeJsonLd } from '@/data/json-ld';
import './globals.css';

const outfit = Outfit({
  subsets: ['latin'],
  weight: ['300', '400', '600', '800', '900'],
  variable: '--font-outfit',
  display: 'swap',
});

const jetbrainsMono = JetBrains_Mono({
  subsets: ['latin'],
  weight: ['400', '500'],
  variable: '--font-jetbrains-mono',
  display: 'swap',
});

export const viewport: Viewport = {
  themeColor: '#050505',
  width: 'device-width',
  initialScale: 1,
};

export const metadata: Metadata = {
  metadataBase: new URL('https://naveenweb.site'),
  title: {
    default: 'Naveen Kumar | Full Stack MERN Developer & React Expert in Delhi NCR, India',
    template: '%s | Naveen Kumar',
  },
  description:
    'Hire Naveen Kumar — a top-rated Full Stack MERN Developer from Delhi NCR, India. Expert in React.js, Next.js, Node.js, MongoDB, TypeScript & AI-integrated SaaS apps.',
  authors: [{ name: 'Naveen Kumar', url: 'https://naveenweb.site' }],
  alternates: {
    canonical: '/',
  },
  icons: {
    icon: '/favicon.png',
    apple: '/favicon.png',
  },
  manifest: '/manifest.json',
  openGraph: {
    type: 'website',
    url: 'https://naveenweb.site/',
    title: 'Naveen Kumar | Full Stack MERN Developer & React Expert in Delhi NCR, India',
    description:
      'Naveen Kumar is a Full Stack MERN Developer in Delhi NCR, India. Expert in React.js, Next.js, Node.js, MongoDB & AI-integrated SaaS applications.',
    siteName: 'Naveen Kumar | Full Stack Developer Portfolio',
    locale: 'en_IN',
    images: [{ url: '/og-image.png', width: 1200, height: 630, alt: 'Naveen Kumar Portfolio' }],
  },
  twitter: {
    card: 'summary_large_image',
    creator: '@naveenkumar_dev',
    site: '@naveenkumar_dev',
    images: ['/og-image.png'],
  },
  other: {
    'msvalidate.01': '8F5787C1FF6CDA510AECAD4807CDA02F',
    'geo.region': 'IN-DL',
    'geo.placename': 'New Delhi',
    'geo.position': '28.6139;77.2090',
    ICBM: '28.6139, 77.2090',
  },
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" suppressHydrationWarning className={`${outfit.variable} ${jetbrainsMono.variable}`}>
      <head>
        <link rel="alternate" type="text/markdown" href="/llms.txt" title="LLM and AI Agent Context" />
        <link rel="alternate" type="text/markdown" href="/llms-full.txt" title="Comprehensive LLM and Deep Context" />
        <link rel="me" href="https://github.com/Naveen-Kumar48" />
        <link rel="me" href="https://www.linkedin.com/in/naveen-kumar-dev/" />
        <link rel="me" href="https://twitter.com/naveenkumar_dev" />
        <script
          type="application/ld+json"
          dangerouslySetInnerHTML={{ __html: JSON.stringify(homeJsonLd) }}
        />
      </head>
      <body className="bg-[var(--bg-primary)] min-h-screen text-[var(--text-primary)] overflow-x-hidden selection:bg-transparent">
        {/* Google Analytics (gtag.js) */}
        <Script
          src="https://www.googletagmanager.com/gtag/js?id=G-RLJGE4BXLC"
          strategy="afterInteractive"
        />
        <Script id="google-analytics" strategy="afterInteractive">
          {`
            window.dataLayer = window.dataLayer || [];
            function gtag(){dataLayer.push(arguments);}
            gtag('js', new Date());
            gtag('config', 'G-RLJGE4BXLC');
          `}
        </Script>

        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

#### 3.2 `src/components/Providers.tsx`
Handles `next-themes`, `sonner` toasts, `Lenis` + `GSAP ScrollTrigger`, `CookieConsentProvider`, and global floating UI:

```tsx
'use client';

import { useEffect } from 'react';
import { ThemeProvider } from 'next-themes';
import { Toaster } from 'sonner';
import Lenis from 'lenis';
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';
import { CookieConsentProvider } from '@/context/CookieConsentContext';
import { Loader } from './Loader';
import { Cursor } from './Cursor';
import { BackToTop } from './BackToTop';
import { CookieBanner } from './CookieBanner';
import { CookiePreferencesModal } from './CookiePreferencesModal';
import { CookieSettingsButton } from './CookieSettingsButton';

export function Providers({ children }: { children: React.ReactNode }) {
  useEffect(() => {
    gsap.registerPlugin(ScrollTrigger);

    const lenis = new Lenis({
      duration: 1.2,
      easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
      lerp: 0.15,
      touchMultiplier: 2.5,
    });

    lenis.on('scroll', ScrollTrigger.update);

    const tick = (time: number) => lenis.raf(time * 1000);
    gsap.ticker.add(tick);
    gsap.ticker.lagSmoothing(0);

    return () => {
      gsap.ticker.remove(tick);
      lenis.destroy();
    };
  }, []);

  return (
    <ThemeProvider attribute="class" defaultTheme="dark" enableSystem>
      <CookieConsentProvider>
        <Loader />
        <Cursor />
        <main>{children}</main>
        <BackToTop />
        <CookieBanner />
        <CookiePreferencesModal />
        <CookieSettingsButton />
        <Toaster position="bottom-right" duration={3000} richColors />
      </CookieConsentProvider>
    </ThemeProvider>
  );
}
```

---

### Phase 4: Routing & Local SEO Landing Pages (SSG)

#### 4.1 Homepage (`src/app/page.tsx`)
Replaces `src/app/pages/home-page.component.ts`. Notice how Angular's `@defer (on idle; on viewport)` translates cleanly to `next/dynamic`:

```tsx
import dynamic from 'next/dynamic';
import { Navbar } from '@/components/Navbar';
import { Hero } from '@/components/Hero';
import { Footer } from '@/components/Footer';

const About = dynamic(() => import('@/components/About').then((m) => m.About), {
  loading: () => <div className="h-[600px] w-full bg-[var(--bg-primary)]" />,
});
const Skills = dynamic(() => import('@/components/Skills').then((m) => m.Skills), {
  loading: () => <div className="h-[500px] w-full bg-[var(--bg-secondary)]" />,
});
const Projects = dynamic(() => import('@/components/Projects').then((m) => m.Projects), {
  loading: () => <div className="h-[800px] w-full bg-[var(--bg-primary)]" />,
});
const Experience = dynamic(() => import('@/components/Experience').then((m) => m.Experience), {
  loading: () => <div className="h-[700px] w-full bg-[var(--bg-secondary)]" />,
});
const AcademicActivity = dynamic(
  () => import('@/components/AcademicActivity').then((m) => m.AcademicActivity),
  { loading: () => <div className="h-[600px] w-full bg-[var(--bg-primary)]" /> }
);
const Faq = dynamic(() => import('@/components/Faq').then((m) => m.Faq), {
  loading: () => <div className="h-[600px] w-full bg-[var(--bg-primary)]" />,
});
const Contact = dynamic(() => import('@/components/Contact').then((m) => m.Contact), {
  loading: () => <div className="h-[500px] w-full bg-[var(--bg-secondary)]" />,
});

export default function HomePage() {
  return (
    <>
      <Navbar />
      <Hero />
      <About />
      <Skills />
      <Projects />
      <Experience />
      <AcademicActivity />
      <Faq />
      <Contact />
      <Footer />
    </>
  );
}
```

#### 4.2 Local SEO Landing Pages (`src/app/[slug]/page.tsx`)
Extract `landingCopy` from `src/app/app.routes.ts` into `src/data/landing-pages.ts`, then render all 4 routes statically:

```tsx
import type { Metadata } from 'next';
import { notFound } from 'next/navigation';
import { landingCopy, type LandingSlug } from '@/data/landing-pages';

export function generateStaticParams() {
  return Object.keys(landingCopy).map((slug) => ({ slug }));
}

export async function generateMetadata({
  params,
}: {
  params: Promise<{ slug: string }>;
}): Promise<Metadata> {
  const { slug } = await params;
  const copy = landingCopy[slug as LandingSlug];
  if (!copy) return {};

  return {
    title: copy.title,
    description: copy.description,
    keywords: [...copy.keywordList],
    alternates: { canonical: copy.canonical },
  };
}

export default async function LocalLandingPage({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const copy = landingCopy[slug as LandingSlug];
  if (!copy) notFound();

  // Port your template from src/app/pages/local-landing-page.component.ts here
  return <section>{/* render copy.h1, copy.intro, copy.services, copy.benefits, copy.faqs */}</section>;
}
```

---

### Phase 5: Services & Directives → Hooks & Contexts

| Angular Service / Directive | Next.js Replacement | Implementation Details |
|---|---|---|
| `theme.service.ts` | `useTheme()` (`next-themes`) | Call `const { theme, setTheme } = useTheme()` in `Navbar.tsx`. |
| `seo.service.ts` | `metadata` / `generateMetadata()` | Server-rendered `<head>` tags per route; no client DOM manipulation needed. |
| `off-page-seo.service.ts` | `layout.tsx` `<head>` + `json-ld.ts` | Static `rel="me"` links and JSON-LD `@graph` rendered on the server. |
| `cookie-consent.service.ts` | `CookieConsentContext.tsx` | React Context storing consent preferences in `localStorage` + modal open state. |
| `script-loader.service.ts` | `next/script` | Conditionally render `<Script>` components based on cookie consent state. |
| `link-tracking.service.ts` | `useLinkTracking()` hook | Attach a single delegated `click` listener on `document` inside `useEffect` in `Providers.tsx`. |
| `index-now.service.ts` | `scripts/submit-indexnow.js` | Run post-deploy (`npm run indexnow`) or expose a protected `src/app/api/indexnow/route.ts`. |
| `magnetic.directive.ts` | `<Magnetic>` wrapper component | `'use client'` component with `useRef<HTMLDivElement>` + `onMouseMove` / `onMouseLeave` GSAP transform. |

---

### Phase 6: Component-by-Component Conversion Guide

#### 6.1 GSAP ScrollTrigger Pattern (e.g., `Skills.tsx`, `About.tsx`, `Projects.tsx`)
In React 19 / Next.js Strict Mode, always wrap GSAP animations in `gsap.context()` and revert on unmount:

```tsx
'use client';

import { useEffect, useRef } from 'react';
import { gsap } from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

export function Skills() {
  const sectionRef = useRef<HTMLElement>(null);

  useEffect(() => {
    gsap.registerPlugin(ScrollTrigger);
    const ctx = gsap.context(() => {
      gsap.to('.skill-card', {
        opacity: 1,
        y: 0,
        duration: 0.5,
        stagger: 0.1,
        scrollTrigger: { trigger: '.skills-grid', start: 'top 85%' },
      });
    }, sectionRef);

    return () => ctx.revert();
  }, []);

  return <section ref={sectionRef}>{/* ... */}</section>;
}
```

#### 6.2 Contact Form (`Contact.tsx`)
Replace `ReactiveFormsModule`, `HttpClient`, `ng-hcaptcha`, and `ngx-toastr`:

```tsx
'use client';

import { useRef, useState } from 'react';
import HCaptcha from '@hcaptcha/react-hcaptcha';
import { toast } from 'sonner';

export function Contact() {
  const [captchaToken, setCaptchaToken] = useState<string | null>(null);
  const [submitting, setSubmitting] = useState(false);
  const captchaRef = useRef<HCaptcha>(null);

  async function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault();
    if (!captchaToken) {
      toast.error('Please complete the captcha verification.');
      return;
    }

    setSubmitting(true);
    try {
      const formData = new FormData(e.currentTarget);
      formData.append('h-captcha-response', captchaToken);

      const res = await fetch('https://api.web3forms.com/submit', {
        method: 'POST',
        body: formData,
      });
      const data = await res.json();

      if (data.success) {
        toast.success('Message sent successfully!');
        e.currentTarget.reset();
        captchaRef.current?.resetCaptcha();
        setCaptchaToken(null);
      } else {
        toast.error(data.message || 'Failed to send message.');
      }
    } catch {
      toast.error('Network error. Please try again.');
    } finally {
      setSubmitting(false);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      {/* fields */}
      <HCaptcha
        ref={captchaRef}
        sitekey="50b2fe65-b00b-4b9e-ad62-3ba471098be2"
        onVerify={(token) => setCaptchaToken(token)}
      />
      <button type="submit" disabled={submitting}>Send</button>
    </form>
  );
}
```

#### 6.3 WebGL / Canvas Components (`Orb.tsx`, `Gallaxy.tsx`, `CrystalizedBall.tsx`, `AsciiRipple.tsx`)
Import these dynamically with `ssr: false` inside parent components so `window` / `WebGLRenderingContext` never execute on the server:

```tsx
import dynamic from 'next/dynamic';

const Orb = dynamic(() => import('@/components/effects/Orb').then((m) => m.Orb), {
  ssr: false,
});
```

#### 6.4 Icons (`mat-icon` → `lucide-react`)
Replace `<mat-icon>` names with `lucide-react` equivalents:
- `verified` → `<BadgeCheck />`
- `terminal` → `<Terminal />`
- `web` → `<Globe />`
- `settings_ethernet` → `<Server />`
- `storage` → `<Database />`
- `build` → `<Wrench />`
- `code` → `<Code2 />`
- `school` → `<GraduationCap />`
- `menu_book` → `<BookOpen />`

---

### Phase 7: Sitemap, Robots, Headers & Vercel Config

#### 7.1 `src/app/sitemap.ts`
Replaces `scripts/generate-sitemap.js` and `src/sitemap.xml`:

```ts
import type { MetadataRoute } from 'next';

export default function sitemap(): MetadataRoute.Sitemap {
  const baseUrl = 'https://naveenweb.site';
  const routes = [
    '',
    '/web-developer-in-delhi',
    '/full-stack-developer-in-delhi',
    '/mern-stack-developer-delhi',
    '/react-developer-in-delhi',
  ];

  return routes.map((route) => ({
    url: `${baseUrl}${route}`,
    lastModified: new Date(),
    changeFrequency: route === '' ? 'weekly' : 'monthly',
    priority: route === '' ? 1.0 : 0.85,
  }));
}
```

#### 7.2 `src/app/robots.ts`
Replaces `src/robots.txt`:

```ts
import type { MetadataRoute } from 'next';

export default function robots(): MetadataRoute.Robots {
  return {
    rules: [{ userAgent: '*', allow: '/' }],
    sitemap: 'https://naveenweb.site/sitemap.xml',
  };
}
```

#### 7.3 `next.config.ts`
Move your security headers and `/llms.txt` headers from `vercel.json` into `next.config.ts` (and allow external skill icons if using `next/image`):

```ts
import type { NextConfig } from 'next';

const nextConfig: NextConfig = {
  images: {
    dangerouslyAllowSVG: true,
    remotePatterns: [
      { protocol: 'https', hostname: 'skillicons.dev' },
    ],
  },
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          { key: 'Strict-Transport-Security', value: 'max-age=31536000; includeSubDomains; preload' },
          { key: 'X-Content-Type-Options', value: 'nosniff' },
          { key: 'X-Frame-Options', value: 'DENY' },
          { key: 'X-XSS-Protection', value: '1; mode=block' },
        ],
      },
      {
        source: '/llms.txt',
        headers: [
          { key: 'Content-Type', value: 'text/markdown; charset=utf-8' },
          { key: 'Access-Control-Allow-Origin', value: '*' },
          { key: 'Cache-Control', value: 'public, max-age=86400' },
        ],
      },
      {
        source: '/llms-full.txt',
        headers: [
          { key: 'Content-Type', value: 'text/markdown; charset=utf-8' },
          { key: 'Access-Control-Allow-Origin', value: '*' },
          { key: 'Cache-Control', value: 'public, max-age=86400' },
        ],
      },
    ];
  },
};

export default nextConfig;
```

#### 7.4 `vercel.json`
Remove the Angular SPA catch-all rewrite (`"destination": "/index.html"`). Vercel automatically detects Next.js and handles routing, caching, and static optimization. If all headers live in `next.config.ts`, you can delete `vercel.json` completely.

---

## 6. Angular-to-Next.js Syntax Cheat Sheet

| Angular 21 | Next.js / React |
|---|---|
| `@for (item of items; track item.id) { ... }` | `{items.map((item) => <div key={item.id}>...</div>)}` |
| `@if (cond) { ... } @else { ... }` | `{cond ? (...) : (...)}` |
| `@defer (on viewport) { <app-x /> }` | `dynamic(() => import(...), { loading: () => <Skeleton /> })` |
| `[class.active]="isActive"` | `className={isActive ? 'active' : ''}` |
| `(click)="onClick()"` | `onClick={onClick}` |
| `[style.width.%]="skill.level"` | `style={{ width: `${skill.level}%` }}` |
| `@Input() text = '...'` | `function Comp({ text = '...' }: { text?: string })` |
| `@ViewChild('grid') gridRef!: ElementRef` | `const gridRef = useRef<HTMLDivElement>(null)` |
| `ngAfterViewInit()` + `isPlatformBrowser` | `useEffect(() => { ... }, [])` (runs only in browser) |
| `routerLink="/mern-stack-developer-delhi"` | `<Link href="/mern-stack-developer-delhi">` |
| `ChangeDetectionStrategy.OnPush` | Default in React (use `React.memo` only if profiling shows need) |

---

## 7. Complete File-by-File Checklist

### Config & Core
- [ ] `package.json` — replaced Angular deps with Next.js + React deps
- [ ] `next.config.ts` — configured images & headers
- [ ] `vercel.json` — removed SPA rewrite (or deleted file)
- [ ] Removed Angular-only files: `angular.json`, `tsconfig.app.json`, `tsconfig.spec.json`, `.angular/`
- [ ] `src/app/globals.css` — migrated from `src/styles.css`
- [ ] `src/app/layout.tsx` — fonts, metadata, JSON-LD, GA4/GTM, `<Providers>`
- [ ] `src/app/sitemap.ts` & `src/app/robots.ts`

### Pages & Routes
- [ ] `src/app/page.tsx` (`home-page.component.ts`)
- [ ] `src/app/[slug]/page.tsx` (`local-landing-page.component.ts` + 4 routes from `app.routes.ts`)
- [ ] `src/app/not-found.tsx`

### Data, Types, Contexts & Hooks
- [ ] `src/data/portfolio.data.ts`
- [ ] `src/data/landing-pages.ts`
- [ ] `src/data/json-ld.ts`
- [ ] `src/types/portfolio.ts` & `src/types/cookie-consent.ts`
- [ ] `src/context/CookieConsentContext.tsx`
- [ ] `src/hooks/useLinkTracking.ts`
- [ ] `src/components/Magnetic.tsx`

### Components (Recommended Order)
- [ ] **Batch 1 (Static):** `Footer`, `AcademicActivity`, `Experience`, `Faq`, `About`
- [ ] **Batch 2 (Interactive):** `Navbar`, `Skills`, `Projects`, `Storyline`, `DownloadResume`, `BackToTop`, `Loader`
- [ ] **Batch 3 (Forms & Consent):** `Contact`, `CookieBanner`, `CookiePreferencesModal`, `CookieSettingsButton`
- [ ] **Batch 4 (Canvas / WebGL):** `Hero`, `Cursor`, `Orb`, `Gallaxy`, `AsciiRipple`, `CrystalizedBall`

---

## 8. Testing, Verification & Go-Live Checklist

1. **Production build check (catches TypeScript, SSR & metadata errors):**
   ```powershell
   npm run build
   npm run start
   ```
2. **Verify SSR/SSG HTML output:** Open `http://localhost:3000` and all 4 `/...-delhi` pages, right-click → **View Page Source**, and confirm `<title>`, `<meta name="description">`, `<link rel="canonical">`, and JSON-LD `<script type="application/ld+json">` are present in raw HTML.
3. **Check Hydration & Console:** Confirm zero React hydration warnings in Chrome DevTools across dark/light mode toggles and page refreshes.
4. **Verify Interactive Flows:**
   - Theme toggle persists across refresh without flash.
   - GSAP ScrollTrigger animations & Lenis smooth scrolling work on desktop and mobile.
   - Contact form + hCaptcha + Web3Forms + Sonner toast succeed end-to-end.
   - Resume download & cookie consent banner/modal work properly.
   - `/sitemap.xml`, `/robots.txt`, `/llms.txt`, and `/llms-full.txt` return HTTP `200`.
5. **Run E2E & Lighthouse:**
   - Run Playwright suite (`e2e-playwright/`) against `http://localhost:3000`.
   - Deploy `migrate/nextjs` to a **Vercel Preview URL** and verify Lighthouse Performance, Accessibility, Best Practices, and SEO scores (`95+`).
6. **Merge & Submit IndexNow:**
   - Merge `migrate/nextjs` → `main` on Vercel.
   - Run `npm run indexnow` after production deployment to notify search engines.
