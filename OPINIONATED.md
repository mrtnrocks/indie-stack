# Opinionated Stack

One pick per category. No decision fatigue. Just build.

---

## Core Stack

### Framework
**Use: [Next.js](https://nextjs.org)**
Full-stack React framework with file-based routing, API routes, and excellent Vercel integration.

### Language
**Use: [TypeScript](https://www.typescriptlang.org)**
Type safety catches bugs early and provides excellent IDE support.

### Styling
**Use: [Tailwind CSS](https://tailwindcss.com)**
Utility-first CSS that's fast to write and easy for AI tools to generate.

### UI Components
**Use: [shadcn/ui](https://ui.shadcn.com)**
Copy-paste components built on Radix UI. You own the code, fully customizable.

### Validation
**Use: [Zod](https://zod.dev)**
TypeScript-first schema validation with excellent inference.

---

## Data Layer

### Database
**Use: [Postgres](https://www.postgresql.org) via [Supabase](https://supabase.com) or [Neon](https://neon.tech)**
Industry standard. Supabase adds auth, storage, and realtime. Neon for serverless.

### ORM
**Use: [Drizzle](https://orm.drizzle.team)**
TypeScript-first, SQL-like syntax, excellent performance.

### Caching
**Use: [Upstash](https://upstash.com)**
Serverless Redis with generous free tier and edge support.

### BaaS
**Use: [Supabase](https://supabase.com)**
Postgres database, auth, storage, realtime, and edge functions in one platform.

---

## Backend Services

### Authentication
**Use: [Clerk](https://clerk.dev)**
Complete auth with social providers, webhooks, organizations, and great DX.

### Payments
**Use: [Stripe](https://stripe.com)**
Industry standard. Excellent docs, SDKs, and ecosystem.

### Email - Transactional
**Use: [Resend](https://resend.com)**
Modern email API with React Email support. Built for developers.

### Email - Marketing
**Use: [Loops](https://loops.so)**
Email marketing built for SaaS. Transactional + marketing in one.

### File Storage
**Use: [Cloudflare R2](https://www.cloudflare.com/products/r2)**
S3-compatible with zero egress fees.

### Background Jobs
**Use: [Trigger.dev](https://trigger.dev)**
Background jobs and workflows with great DX. Runs on your infrastructure.

---

## Infrastructure

### Hosting
**Use: [Vercel](https://vercel.com)**
Best Next.js hosting. Great DX, preview deployments, analytics.

### Edge/CDN
**Use: [Cloudflare](https://cloudflare.com)**
Global CDN, DNS, Workers, R2, D1. Generous free tier.

### Monitoring - Errors
**Use: [Sentry](https://sentry.io)**
Industry standard error tracking with excellent framework integrations.

### Monitoring - Uptime
**Use: [BetterStack](https://betterstack.com)**
Uptime monitoring, incident management, and logging.

### Analytics - Product
**Use: [PostHog](https://posthog.com)**
Product analytics, feature flags, session replay, A/B testing. Self-hostable.

### Analytics - Web
**Use: [Plausible](https://plausible.io)**
Privacy-friendly, lightweight, GDPR compliant.

---

## Cross-Platform

### Mobile
**Use: [Expo](https://expo.dev)**
The React Native framework. Managed workflow, EAS builds, OTA updates.

### Desktop
**Use: [Tauri](https://tauri.app)**
Lightweight desktop apps with web technologies. Rust core, small binaries.

### Browser Extensions
**Use: [WXT](https://wxt.dev)**
Next-gen framework for browser extensions. Vite-powered, TypeScript-first.

---

## Growth & Business

### SEO
**Use: [next-sitemap](https://github.com/iamvishnusankar/next-sitemap)**
Sitemap and robots.txt generation for Next.js.

### Feature Flags
**Use: [Vercel Flags SDK](https://flags-sdk.dev) or [PostHog](https://posthog.com/feature-flags)**
Vercel Flags for simple cases, PostHog for full product analytics integration.

### Waitlist
**Use: [Clerk Waitlist](https://clerk.com/changelog/2024-11-20-waitlist-sign-up-mode) or [Loops](https://loops.so)**
Clerk if using their auth, Loops for email-focused waitlists.

### Pricing/Billing
**Use: [Stripe Billing](https://stripe.com/billing)**
Subscriptions, usage-based billing, customer portal.

---

## Developer Tools

### Package Manager
**Use: [pnpm](https://pnpm.io)**
Fast, disk-efficient, great monorepo support.

### Linting
**Use: [ESLint](https://eslint.org) + [Prettier](https://prettier.io)**
Standard combo. Or [Biome](https://biomejs.dev) for an all-in-one solution.

### Testing
**Use: [Vitest](https://vitest.dev)**
Fast, Vite-native, Jest-compatible.

### E2E Testing
**Use: [Playwright](https://playwright.dev)**
Cross-browser testing with excellent DX.

---

## Extras

### Documentation
**Use: [Fumadocs](https://fumadocs.dev)**
Next.js-native docs framework. Or [Starlight](https://starlight.astro.build) for Astro.

### CMS
**Use: [Payload](https://payloadcms.com)**
Headless CMS that deploys with your Next.js app.

### Search
**Use: [Orama](https://orama.com)**
Full-text search that runs anywhere. Edge-compatible.

### Realtime
**Use: [Supabase Realtime](https://supabase.com/realtime) or [Liveblocks](https://liveblocks.io)**
Supabase for database sync, Liveblocks for collaborative features.

### i18n
**Use: [next-intl](https://next-intl.dev)**
Type-safe internationalization for Next.js.

### Notifications
**Use: [Novu](https://novu.co)**
Multi-channel notification infrastructure.

---

*This is what works. Ship it.*
