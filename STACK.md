# Stack Guide

Primary recommendations with alternatives. Make informed decisions.

---

## Core Stack

### Framework

#### Primary: [Next.js](https://nextjs.org)
Full-stack React framework with App Router, Server Components, API routes, and seamless Vercel deployment. The most popular choice in the React ecosystem with extensive community resources.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Remix](https://remix.run) | Nested routing, progressive enhancement, data loading patterns |
| [Astro](https://astro.build) | Content-heavy sites, blogs, documentation, partial hydration |
| [TanStack Start](https://tanstack.com/start) | Full-stack type safety, RSC alternative |
| [Hono](https://hono.dev) | Lightweight APIs, edge-first, multi-runtime |

---

### Language

#### Primary: [TypeScript](https://www.typescriptlang.org)
Type safety prevents bugs, improves refactoring, and provides better IDE support. Required for professional development.

#### Alternatives
| Tool | Best For |
|------|----------|
| JavaScript + JSDoc | Gradual typing without build step |

---

### Styling

#### Primary: [Tailwind CSS](https://tailwindcss.com)
Utility-first CSS that's fast to write, easy to maintain, and works great with AI code generation. Includes built-in design system.

#### Alternatives
| Tool | Best For |
|------|----------|
| [CSS Modules](https://github.com/css-modules/css-modules) | Scoped CSS without utility classes |
| [Vanilla Extract](https://vanilla-extract.style) | Type-safe CSS-in-TS |
| [Panda CSS](https://panda-css.com) | Type-safe utility CSS |

---

### UI Components

#### Primary: [shadcn/ui](https://ui.shadcn.com)
Copy-paste components built on Radix UI primitives. You own and customize the code. Excellent ecosystem with extensions like Magic UI and Aceternity UI.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Radix UI](https://www.radix-ui.com) | Unstyled primitives for custom design systems |
| [Headless UI](https://headlessui.com) | Tailwind Labs official, integrates with Tailwind |
| [NextUI](https://nextui.org) | Pre-styled components, less customization needed |
| [DaisyUI](https://daisyui.com) | Tailwind plugin, semantic class names |
| [Base UI](https://base-ui.com) | MUI's unstyled primitives |

---

### Validation

#### Primary: [Zod](https://zod.dev)
TypeScript-first schema validation with excellent type inference. Works great with form libraries and API validation.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Valibot](https://valibot.dev) | Smaller bundle size |
| [ArkType](https://arktype.io) | Runtime performance |
| [Yup](https://github.com/jquense/yup) | Legacy projects, Formik integration |

---

## Data Layer

### Database

#### Primary: [Postgres](https://www.postgresql.org)
Industry standard relational database. Use managed services for simplicity.

| Provider | Best For |
|----------|----------|
| [Supabase](https://supabase.com) | Full BaaS with auth, storage, realtime |
| [Neon](https://neon.tech) | Serverless Postgres, branching |
| [Vercel Postgres](https://vercel.com/storage/postgres) | Vercel integration |

#### Alternatives
| Tool | Best For |
|------|----------|
| [SQLite](https://www.sqlite.org) via [Turso](https://turso.tech) | Edge deployment, embedded, distributed |
| [PlanetScale](https://planetscale.com) | MySQL, serverless, branching |
| [MongoDB](https://www.mongodb.com) | Document storage, flexible schema |

---

### ORM

#### Primary: [Drizzle](https://orm.drizzle.team)
TypeScript-first with SQL-like syntax. Lightweight, fast, great developer experience.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Prisma](https://www.prisma.io) | Schema-first, migrations, Prisma Studio |
| [Kysely](https://kysely.dev) | Type-safe query builder, no codegen |

---

### Caching

#### Primary: [Upstash](https://upstash.com)
Serverless Redis with HTTP API. Works at the edge, generous free tier.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Vercel KV](https://vercel.com/storage/kv) | Vercel projects |
| [Redis Cloud](https://redis.com) | Traditional Redis hosting |

---

### BaaS

#### Primary: [Supabase](https://supabase.com)
Open-source Firebase alternative. Postgres, auth, storage, realtime, edge functions.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Convex](https://convex.dev) | Realtime-first, reactive queries |
| [Firebase](https://firebase.google.com) | Google ecosystem, mobile-first |
| [PocketBase](https://pocketbase.io) | Single-file backend, self-hosted |
| [Appwrite](https://appwrite.io) | Self-hosted, open-source |

---

## Backend Services

### Authentication

#### Primary: [Clerk](https://clerk.dev)
Complete user management with social providers, webhooks, organizations, and excellent React/Next.js integration.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Better Auth](https://better-auth.com) | Self-hosted, TypeScript-first, full control |
| [Auth.js](https://authjs.dev) | Lightweight, open-source |
| [Supabase Auth](https://supabase.com/auth) | Already using Supabase |
| [WorkOS](https://workos.com) | Enterprise SSO, directory sync |
| [Kinde](https://kinde.com) | Auth + feature flags |
| [Stack Auth](https://stack-auth.com) | Open-source, self-hostable |
| [Logto](https://logto.io) | Identity infrastructure, OIDC |

---

### Payments

#### Primary: [Stripe](https://stripe.com)
Industry standard. Subscriptions, one-time payments, invoicing, customer portal. Excellent documentation and SDKs.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Lemon Squeezy](https://lemonsqueezy.com) | Merchant of record, handles taxes/VAT |
| [Paddle](https://paddle.com) | Merchant of record, B2B focus |
| [Polar](https://polar.sh) | Open-source monetization |

---

### Email - Transactional

#### Primary: [Resend](https://resend.com)
Modern email API with React Email support. Great developer experience, built by developers.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Postmark](https://postmarkapp.com) | Deliverability focus |
| [SendGrid](https://sendgrid.com) | High volume |
| [Amazon SES](https://aws.amazon.com/ses) | Cost at scale |

---

### Email - Marketing

#### Primary: [Loops](https://loops.so)
Email marketing designed for SaaS. Combines transactional and marketing email.

#### Alternatives
| Tool | Best For |
|------|----------|
| [ConvertKit](https://convertkit.com) | Creator-focused |
| [Mailchimp](https://mailchimp.com) | General marketing |
| [Listmonk](https://listmonk.app) | Self-hosted, open-source |

---

### File Storage

#### Primary: [Cloudflare R2](https://www.cloudflare.com/products/r2)
S3-compatible object storage with zero egress fees.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Supabase Storage](https://supabase.com/storage) | Already using Supabase |
| [Vercel Blob](https://vercel.com/storage/blob) | Vercel projects |
| [AWS S3](https://aws.amazon.com/s3) | Enterprise, complex workflows |
| [Uploadthing](https://uploadthing.com) | Simple file uploads for Next.js |

---

### Background Jobs

#### Primary: [Trigger.dev](https://trigger.dev)
Background jobs and workflows with great DX. Reliable, observable, runs on your infrastructure.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Inngest](https://inngest.com) | Event-driven workflows, durable functions |
| [Upstash QStash](https://upstash.com/qstash) | Serverless message queue |
| [BullMQ](https://bullmq.io) | Self-hosted, Redis-based |

---

## Infrastructure

### Hosting

#### Primary: [Vercel](https://vercel.com)
Best-in-class Next.js hosting. Preview deployments, analytics, edge functions, great DX.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Cloudflare Pages](https://pages.cloudflare.com) | Edge-first, Workers integration |
| [Railway](https://railway.app) | Full-stack, databases included |
| [Render](https://render.com) | Simple PaaS, Docker support |
| [Fly.io](https://fly.io) | Edge VMs, multi-region |
| [Coolify](https://coolify.io) | Self-hosted PaaS |

---

### Monitoring - Errors

#### Primary: [Sentry](https://sentry.io)
Industry standard error tracking. Excellent framework integrations, source maps, performance monitoring.

#### Alternatives
| Tool | Best For |
|------|----------|
| [BetterStack](https://betterstack.com) | Combined logging and uptime |
| [LogRocket](https://logrocket.com) | Session replay included |

---

### Monitoring - Uptime

#### Primary: [BetterStack](https://betterstack.com)
Uptime monitoring, incident management, status pages, logging.

#### Alternatives
| Tool | Best For |
|------|----------|
| [OnlineOrNot](https://onlineornot.com) | Indie-friendly pricing |
| [UptimeFlare](https://github.com/DIYgod/UptimeFlare) | Self-hosted on Cloudflare |

---

### Analytics - Product

#### Primary: [PostHog](https://posthog.com)
All-in-one product analytics. Event tracking, feature flags, session replay, A/B testing. Self-hostable.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Mixpanel](https://mixpanel.com) | Advanced analytics |
| [Amplitude](https://amplitude.com) | Product intelligence |
| [June](https://june.so) | B2B SaaS analytics |

---

### Analytics - Web

#### Primary: [Plausible](https://plausible.io)
Privacy-friendly, lightweight, GDPR compliant. No cookie banner needed.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Fathom](https://usefathom.com) | Privacy-focused |
| [Simple Analytics](https://simpleanalytics.com) | Privacy-focused |
| [Counterscale](https://counterscale.dev) | Self-hosted on Cloudflare |
| [Rybbit](https://rybbit.io) | Open-source |

---

### Security

#### Primary: [Arcjet](https://arcjet.com)
Rate limiting, bot detection, email validation, attack protection. SDK-based.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Cloudflare](https://cloudflare.com) | WAF, DDoS protection |

---

## Cross-Platform

### Mobile

#### Primary: [Expo](https://expo.dev)
The React Native framework. Managed workflow, EAS builds, OTA updates, excellent DX.

#### Alternatives
| Tool | Best For |
|------|----------|
| [React Native CLI](https://reactnative.dev) | More control, native modules |
| [NativeWind](https://nativewind.dev) | Tailwind for React Native |

---

### Desktop

#### Primary: [Tauri](https://tauri.app)
Lightweight desktop apps with web technologies. Rust core, small binaries, secure.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Electron](https://electronjs.org) | Mature ecosystem, more resources |
| [ToDesktop](https://todesktop.com) | Electron wrapper, simple deployment |

---

### Browser Extensions

#### Primary: [WXT](https://wxt.dev)
Next-gen framework for browser extensions. Vite-powered, TypeScript-first, HMR.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Plasmo](https://plasmo.com) | React-first, marketplace |

---

## Growth & Business

### Feature Flags

#### Primary: [PostHog](https://posthog.com/feature-flags) or [Vercel Flags SDK](https://flags-sdk.dev)
PostHog for full product analytics integration. Vercel Flags SDK for simple flag management.

#### Alternatives
| Tool | Best For |
|------|----------|
| [LaunchDarkly](https://launchdarkly.com) | Enterprise, complex targeting |
| [Hypertune](https://hypertune.com) | Type-safe, Git-based |

---

### Waitlist

#### Primary: [Clerk Waitlist](https://clerk.com)
Built into Clerk auth. Enable waitlist mode for your app.

#### Alternatives
| Tool | Best For |
|------|----------|
| [GetWaitlist](https://getwaitlist.com) | Standalone service |
| [Loops](https://loops.so) | Email-focused waitlist |

---

### Pricing/Billing

#### Primary: [Stripe Billing](https://stripe.com/billing)
Subscriptions, usage-based billing, invoicing, customer portal.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Lemon Squeezy](https://lemonsqueezy.com) | Handles taxes as merchant of record |
| [Lago](https://getlago.com) | Open-source metering and billing |
| [Stigg](https://stigg.io) | Pricing experimentation |

---

## Developer Tools

### Package Manager

#### Primary: [pnpm](https://pnpm.io)
Fast, disk-efficient, excellent monorepo support.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Bun](https://bun.sh) | All-in-one runtime + package manager |
| [npm](https://npmjs.com) | Standard, no additional setup |

---

### Linting & Formatting

#### Primary: [ESLint](https://eslint.org) + [Prettier](https://prettier.io)
Standard combination. Widely supported, extensive plugin ecosystem.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Biome](https://biomejs.dev) | All-in-one, faster |

---

### Testing

#### Primary: [Vitest](https://vitest.dev)
Vite-native test runner. Jest-compatible, fast, great DX.

#### Primary (E2E): [Playwright](https://playwright.dev)
Cross-browser end-to-end testing. Excellent tooling, trace viewer.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Jest](https://jestjs.io) | Mature ecosystem |
| [Cypress](https://cypress.io) | Component testing, dashboard |

---

## Extras

### Documentation

#### Primary: [Fumadocs](https://fumadocs.dev)
Next.js-native documentation framework. MDX support, search, versioning.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Starlight](https://starlight.astro.build) | Astro-based, content-focused |
| [Nextra](https://nextra.site) | Next.js + MDX |
| [Mintlify](https://mintlify.com) | Managed, beautiful defaults |

---

### CMS

#### Primary: [Payload](https://payloadcms.com)
Headless CMS that deploys with your Next.js app. Open-source.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Sanity](https://sanity.io) | Real-time collaboration |
| [Contentful](https://contentful.com) | Enterprise |
| [Directus](https://directus.io) | Self-hosted, SQL-based |

---

### Search

#### Primary: [Orama](https://orama.com)
Full-text search that runs anywhere including the edge. JavaScript-native.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Algolia](https://algolia.com) | Instant search, enterprise |
| [Meilisearch](https://meilisearch.com) | Self-hosted, typo-tolerant |
| [Typesense](https://typesense.org) | Open-source, fast |

---

### Rich Text Editor

#### Primary: [Tiptap](https://tiptap.dev)
Headless editor built on ProseMirror. Highly extensible, collaborative editing.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Plate](https://platejs.org) | React + shadcn/ui integration |
| [BlockNote](https://blocknotejs.org) | Notion-like blocks |
| [Novel](https://novel.sh) | Notion-style, AI-ready |
| [Lexical](https://lexical.dev) | Meta's editor framework |

---

### Realtime & Collaboration

#### Primary: [Liveblocks](https://liveblocks.io)
Collaborative features: presence, cursors, comments, notifications.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Supabase Realtime](https://supabase.com/realtime) | Database sync |
| [PartyKit](https://partykit.io) | Edge-native realtime |
| [Y.js](https://yjs.dev) | CRDT-based sync |

---

### i18n

#### Primary: [next-intl](https://next-intl.dev)
Type-safe internationalization for Next.js App Router.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Paraglide](https://inlang.com/m/osslbuzt/paraglide-next-i18n) | Compile-time i18n |
| [Lingui](https://lingui.dev) | ICU message format |

---

### Notifications

#### Primary: [Novu](https://novu.co)
Multi-channel notification infrastructure. Email, SMS, push, in-app.

#### Alternatives
| Tool | Best For |
|------|----------|
| [Knock](https://knock.app) | Simpler API |
| [Dittofeed](https://dittofeed.com) | Open-source |

---

*Choose what fits your project. Ship it.*
