# 🚀 Next.js Senior Software Engineer — Interview Preparation Guide

> **Scope:** Next.js 13–15+ | App Router | React 18/19 | Senior-level depth
> **Audience:** Engineers with strong React background leveling up to senior Next.js roles
> **Last Updated:** August 2026

---

## 📋 Table of Contents

1. [The Big Picture: Why Next.js?](#1-the-big-picture-why-nextjs)
2. [App Router vs. Pages Router — Deep Dive](#2-app-router-vs-pages-router--deep-dive)
3. [React Server Components (RSC)](#3-react-server-components-rsc)
4. [Rendering Strategies](#4-rendering-strategies)
5. [Data Fetching Patterns](#5-data-fetching-patterns)
6. [Caching Architecture (The "Senior Filter")](#6-caching-architecture-the-senior-filter)
7. [Routing & File Conventions](#7-routing--file-conventions)
8. [Server Actions](#8-server-actions)
9. [Streaming & Suspense](#9-streaming--suspense)
10. [Partial Prerendering (PPR)](#10-partial-prerendering-ppr)
11. [Middleware](#11-middleware)
12. [Performance Optimization](#12-performance-optimization)
13. [Authentication & Authorization](#13-authentication--authorization)
14. [Security Best Practices](#14-security-best-practices)
15. [Next.js API Routes & Route Handlers](#15-nextjs-api-routes--route-handlers)
16. [Turbopack](#16-turbopack)
17. [Testing in Next.js](#17-testing-in-nextjs)
18. [System Design Patterns](#18-system-design-patterns)
19. [Deployment & Infrastructure](#19-deployment--infrastructure)
20. [React 19 + Next.js Integration](#20-react-19--nextjs-integration)
21. [Senior-Level Interview Q&A Bank](#21-senior-level-interview-qa-bank)
22. [Behavioral & Leadership Questions](#22-behavioral--leadership-questions)
23. [Quick-Reference Cheat Sheet](#23-quick-reference-cheat-sheet)
24. [References & Official Docs](#24-references--official-docs)

---

## 1. The Big Picture: Why Next.js?

Next.js is a **full-stack React framework** built by Vercel that solves the core problems React alone cannot solve:

| Problem | Next.js Solution |
|---|---|
| SEO (React is a CSR framework) | SSR, SSG, ISR |
| Performance (large JS bundles) | Code splitting, RSC (zero-bundle server components) |
| Routing boilerplate | File-system routing |
| Image & font optimization | `next/image`, `next/font` |
| Full-stack API in one repo | API Routes / Route Handlers |
| Complex data fetching | Built-in fetch extensions + Server Actions |

> **Senior insight:** Be ready to argue *when NOT to use Next.js* (e.g., highly interactive SPAs with no SEO concern, apps where the team lacks server-side knowledge, cost-sensitive projects that don't warrant SSR complexity).

---

## 2. App Router vs. Pages Router — Deep Dive

### Philosophical Difference

| Aspect | Pages Router | App Router |
|---|---|---|
| **Default component type** | Client Component | Server Component |
| **Data fetching** | `getServerSideProps`, `getStaticProps` | `async/await` directly in components |
| **Layout system** | `_app.js` (re-renders on every navigation) | Nested `layout.js` (persistent, no re-render) |
| **Loading states** | Manual spinners | `loading.js` (auto Suspense boundary) |
| **Error handling** | `_error.js` (global) | `error.js` (per-segment, with reset) |
| **Streaming** | ❌ Not supported | ✅ Built-in via React Suspense |
| **React Server Components** | ❌ | ✅ Default |
| **Metadata** | `<Head>` from `next/head` | `metadata` export / `generateMetadata()` |

### Directory Structure Comparison

```
Pages Router                  App Router
/pages                        /app
  _app.tsx                      layout.tsx          (root layout)
  _document.tsx                 page.tsx            (home route)
  index.tsx                     loading.tsx         (auto Suspense)
  about.tsx                     error.tsx           (error boundary)
  [slug].tsx                    not-found.tsx
  api/
    hello.ts                  /app/api/hello/
                                route.ts
```

### Critical Interview Point: When to Choose What

- **Greenfield projects (2024+):** App Router is the answer.
- **Legacy codebases:** You can run both simultaneously — Pages Router files in `/pages`, App Router in `/app`.
- **Migration strategy:** Incremental migration. Start with low-risk static routes.

> **⚠️ Gotcha:** The `_app.js` pattern causes the whole page to unmount/remount during navigation. App Router's `layout.js` keeps the shell alive — crucial for animations, persistent media players, or complex sidebars.

---

## 3. React Server Components (RSC)

### What Are RSCs?

RSCs are React components that run **exclusively on the server**. They produce UI (HTML) that is streamed to the client but ship **zero JavaScript** to the browser.

```jsx
// Next.js App Router — requires Next.js project
// This runs on the server. No JS is sent to the browser for this component.
// app/users/page.tsx
async function UsersPage() {
  const users = await db.query('SELECT * FROM users'); // Direct DB access!
  return (
    <ul>
      {users.map(u => <li key={u.id}>{u.name}</li>)}
    </ul>
  );
}
```

### RSC vs. Client Component vs. Traditional SSR

| | Traditional SSR | Client Component | Server Component |
|---|---|---|---|
| **Where it runs** | Server (per request) | Browser | Server only |
| **JS shipped** | Full bundle | Yes (component JS) | **Zero** |
| **Can use hooks** | ❌ | ✅ | ❌ |
| **Can access DB** | Via getServerSideProps | ❌ | ✅ |
| **Can use browser APIs** | ❌ | ✅ | ❌ |
| **Hydration needed** | Yes | Yes | **No** |

### The RSC Payload

Next.js renders Server Components into a binary stream called the **RSC Payload**, which contains:
1. Rendered UI tree (what to show)
2. Placeholder slots for Client Components
3. Props passed to Client Components
4. References to Client Component JS files to load

```
Server renders → RSC Payload → Client receives → React reconciles → Selectively hydrates Client Components
```

### Server/Client Boundary Rules

```jsx
// React/JSX — requires React environment
// ✅ Valid: Server Component can import Client Component
// app/page.tsx (Server)
import InteractiveButton from './InteractiveButton'; // 'use client'
export default function Page() {
  return <InteractiveButton />;
}

// ✅ Valid: Passing Server Component as children prop to Client Component
// Avoids "Client-ifying" the whole subtree
import ServerData from './ServerData';
import ClientWrapper from './ClientWrapper';
export default function Page() {
  return (
    <ClientWrapper>
      <ServerData /> {/* Rendered on server, passed as already-rendered RSC payload */}
    </ClientWrapper>
  );
}

// ❌ Invalid: Server Component cannot be imported INTO a Client Component
// ClientWrapper.tsx ('use client')
import ServerData from './ServerData'; // ❌ This will error!
```

### `'use client'` vs `'use server'`

| Directive | Purpose | Scope |
|---|---|---|
| `'use client'` | Marks component tree as Client Component boundary | File-level |
| `'use server'` | Marks a function as a Server Action (callable from client) | Function-level or file-level |

> **Senior insight:** `'use client'` is a **boundary declaration**, not a runtime instruction. Everything below a `'use client'` in the import graph becomes a client bundle. Minimize surface area by pushing `'use client'` as deep (leaf) as possible.

---

## 4. Rendering Strategies

### The Full Spectrum

```
Build Time ←————————————————————————————→ Request Time
    SSG          ISR          SSR          Dynamic
(Most Static)                          (Most Dynamic)
```

### 1. Static Site Generation (SSG)

- HTML generated at **build time**
- Cached by CDN indefinitely
- Best for: Blogs, marketing pages, documentation

```jsx
// Next.js App Router — requires Next.js project
// App Router: no async data = static by default
export default function AboutPage() {
  return <h1>About Us</h1>; // Statically generated
}

// With static data at build time
export async function generateStaticParams() {
  const posts = await fetch('https://api.example.com/posts').then(r => r.json());
  return posts.map(post => ({ slug: post.slug }));
}
```

### 2. Server-Side Rendering (SSR)

- HTML generated **per request**
- Never cached (or very short TTL)
- Best for: Authenticated dashboards, real-time data, personalized content

```jsx
// Next.js App Router — requires Next.js project
// App Router: using dynamic APIs forces SSR
import { cookies, headers } from 'next/headers';

export default async function Dashboard() {
  const cookieStore = cookies(); // Makes this route dynamic (SSR)
  const user = await getUser(cookieStore.get('token'));
  return <Dashboard user={user} />;
}

// Or explicitly opt into dynamic rendering:
export const dynamic = 'force-dynamic';
```

### 3. Incremental Static Regeneration (ISR)

- Static page that **regenerates in the background** after a set interval
- Best for: Product pages, news articles, anything needing freshness but not per-request

```jsx
// React/JSX — requires React environment
// App Router
async function ProductPage({ params }) {
  const product = await fetch(`/api/products/${params.id}`, {
    next: { revalidate: 3600 } // Revalidate every hour
  }).then(r => r.json());
  return <ProductView product={product} />;
}
```

### 4. On-Demand ISR (Revalidation)

```javascript
// Next.js App Router — requires Next.js project
// app/api/revalidate/route.ts
import { revalidatePath, revalidateTag } from 'next/cache';

export async function POST(request) {
  const { secret, path } = await request.json();
  if (secret !== process.env.REVALIDATION_SECRET) {
    return Response.json({ error: 'Unauthorized' }, { status: 401 });
  }
  revalidatePath(path);       // Revalidate specific path
  // OR
  revalidateTag('products');   // Revalidate all fetches with this tag
  return Response.json({ revalidated: true });
}
```

### Rendering Decision Framework

```
Is the page fully personalized per user?
  Yes → SSR (or Client Fetch after static shell)
  No → Is the data updated frequently?
    No (never or rarely) → SSG
    Yes, but tolerable delay → ISR
    Yes, real-time required → SSR + Streaming
```

---

## 5. Data Fetching Patterns

### App Router: Fetch Directly in Server Components

```jsx
// React/JSX — requires React environment
// The recommended pattern — co-locate data with the component
async function ProductDetails({ id }) {
  // fetch() in Next.js is extended with caching options
  const product = await fetch(`https://api.example.com/products/${id}`, {
    next: {
      revalidate: 3600,       // ISR: revalidate every hour
      tags: ['products', `product-${id}`] // for tag-based revalidation
    }
  }).then(res => res.json());

  return <div>{product.name}</div>;
}
```

### Request Memoization (Auto-dedup)

Next.js automatically **deduplicates** identical `fetch()` calls in the same render pass:

```jsx
// React/JSX — requires React environment
// These two components can both call the same endpoint independently
// Next.js will only make ONE network request
async function Header() {
  const user = await getUser(); // fetch('/api/me')
  return <nav>{user.name}</nav>;
}

async function Sidebar() {
  const user = await getUser(); // fetch('/api/me') — DEDUPLICATED!
  return <aside>Hello {user.name}</aside>;
}
```

> **Senior insight:** This enables **co-location** of data fetching logic. Each component can fetch its own data without worrying about performance duplication. The dedup scope is per-request (server) or per-render (client).

### Parallel vs. Sequential Data Fetching

```jsx
// React/JSX — requires React environment
// ❌ Sequential (waterfall) — slow
async function Page() {
  const user = await getUser();         // wait...
  const posts = await getPosts(user.id); // wait after user resolves
  return <Layout user={user} posts={posts} />;
}

// ✅ Parallel — fast
async function Page() {
  const [user, posts] = await Promise.all([
    getUser(),
    getPosts()
  ]);
  return <Layout user={user} posts={posts} />;
}

// ✅ Even better with Suspense (progressive rendering)
function Page() {
  return (
    <>
      <Suspense fallback={<UserSkeleton />}>
        <UserProfile />      {/* Fetches its own data */}
      </Suspense>
      <Suspense fallback={<PostsSkeleton />}>
        <PostsList />        {/* Independent data fetch */}
      </Suspense>
    </>
  );
}
```

### Client-Side Fetching: When & Why

Use SWR or TanStack Query for client fetching when:
- Data must be **very fresh** (polling, real-time dashboards)
- Behind authentication where SSR adds latency
- User-specific data that changes based on client interactions

```jsx
// React/JSX — requires React environment
'use client';
import useSWR from 'swr';

function LivePrice({ ticker }) {
  const { data, isLoading } = useSWR(`/api/price/${ticker}`, fetcher, {
    refreshInterval: 5000 // Poll every 5 seconds
  });
  if (isLoading) return <Skeleton />;
  return <span>${data.price}</span>;
}
```

---

## 6. Caching Architecture (The "Senior Filter")

This is the topic that separates mid-level from senior Next.js engineers. There are **4 caching layers**:

```
Request → [Router Cache] → [Full Route Cache] → [Data Cache] → [Request Memoization] → Origin
            (Client)           (Server/CDN)        (Server)            (Server)
```

### Layer 1: Request Memoization

- **Scope:** Single render/request lifecycle
- **What it caches:** Identical `fetch()` requests
- **Duration:** Auto-cleared after request completes
- **Storage:** In-memory (server RAM)
- **You control:** Nothing (automatic)

### Layer 2: Data Cache

- **Scope:** Persistent across requests and deployments (unless invalidated)
- **What it caches:** Individual `fetch()` responses
- **Duration:** Indefinite by default (Next.js 14) | **No cache by default (Next.js 15+)**
- **Storage:** Server filesystem or Vercel's data cache
- **You control:**

```javascript
// Next.js App Router — requires Next.js project
fetch(url, { cache: 'no-store' });           // Skip cache entirely
fetch(url, { next: { revalidate: 60 } });    // Revalidate after 60s
fetch(url, { next: { tags: ['products'] } }); // Tag for on-demand revalidation
```

### Layer 3: Full Route Cache

- **Scope:** Entire rendered route
- **What it caches:** Static routes (HTML + RSC Payload)
- **Duration:** Until a new deployment or on-demand revalidation
- **You control:**

```javascript
// Next.js App Router — requires Next.js project
// Route Segment Config Options
export const dynamic = 'auto'; // Or 'force-dynamic', 'error', 'force-static'
export const revalidate = 0; // false = indefinite, or number in seconds
export const fetchCache = 'auto'; // Or 'force-no-store', 'only-no-store'
```

### Layer 4: Router Cache

- **Scope:** Client-side, per-browser session
- **What it caches:** RSC payloads of visited routes
- **Duration:**
  - Static routes: 5 minutes
  - Dynamic routes: 30 seconds
- **You control:**

```javascript
// Next.js App Router — requires Next.js project
import { useRouter } from 'next/navigation';
const router = useRouter();
router.refresh(); // Bust the Router Cache for the current route
```

### Next.js 14 vs. 15 Caching Defaults

| Behavior | Next.js 14 | Next.js 15 |
|---|---|---|
| `fetch()` default | Cached (`force-cache`) | **NOT cached** (`no-store`) |
| `GET` Route Handlers | Cached if no dynamic usage | **NOT cached** |
| Client Router Cache | Auto 30s/5min TTL | Same but more configurable |

> **Senior insight:** The shift in Next.js 15 to "opt-in caching" was controversial but important. Know how to configure it explicitly and explain the trade-offs.

### `use cache` Directive (Next.js 15+)

```javascript
// Next.js App Router — requires Next.js project
// New granular caching primitive
async function getProducts() {
  'use cache';
  cacheTag('products');      // Tag for invalidation
  cacheLife('hours');        // Built-in TTL profiles
  return await db.products.findAll();
}
```

---

## 7. Routing & File Conventions

### File Convention Reference

| File | Purpose |
|---|---|
| `page.tsx` | UI for the route, makes it publicly accessible |
| `layout.tsx` | Shared UI that wraps children, persists across navigation |
| `loading.tsx` | Auto Suspense fallback while page loads |
| `error.tsx` | Error UI with `reset()` function |
| `not-found.tsx` | 404 UI (triggered by `notFound()`) |
| `route.ts` | API endpoint (Route Handler) |
| `middleware.ts` | Runs before every matching request |
| `template.tsx` | Like layout but re-renders on every navigation |
| `default.tsx` | Fallback for Parallel Routes |
| `opengraph-image.tsx` | Dynamic OG image generation |
| `sitemap.ts` | Dynamic sitemap generation |
| `robots.ts` | Robots.txt generation |

### Dynamic Route Segments

```
app/
  blog/
    [slug]/          → /blog/my-post
      page.tsx
    [...slug]/       → /blog/a/b/c (catch-all)
      page.tsx
    [[...slug]]/     → /blog or /blog/a/b (optional catch-all)
      page.tsx
```

### Route Groups

```
app/
  (marketing)/       → No URL segment, just organizational grouping
    layout.tsx       → Different layout from (app)
    page.tsx         → /
    about/page.tsx   → /about
  (app)/
    layout.tsx       → Authenticated layout
    dashboard/page.tsx → /dashboard
```

### Parallel Routes

```
app/
  @sidebar/
    default.tsx      → Default sidebar content
    settings/
      page.tsx       → /settings renders sidebar/settings/page.tsx in parallel
  @main/
    default.tsx
    settings/
      page.tsx
  layout.tsx         → Receives @sidebar and @main as slot props
```

```jsx
// React/JSX — requires React environment
// layout.tsx — receives named slots
export default function Layout({
  children,
  sidebar,
  main
}) {
  return (
    <div className="grid-layout">
      {sidebar}
      {main}
      {children}
    </div>
  );
}
```

### Intercepting Routes

```
app/
  feed/
    page.tsx           → /feed (shows feed)
  (.)photo/[id]/
    page.tsx           → Intercepts /photo/123 when navigated from feed
                         Shows a modal instead of full page
  photo/[id]/
    page.tsx           → /photo/123 direct URL shows full page
```

**Conventions:**
- `(.)` — same level
- `(..)` — one level up
- `(..)(..)` — two levels up
- `(...)` — root

---

## 8. Server Actions

Server Actions are async functions that run on the server but are callable from the client (from forms, event handlers, etc.).

### Basic Usage

```javascript
// Next.js App Router — requires Next.js project
// app/actions.ts
'use server';

import { revalidatePath } from 'next/cache';
import { redirect } from 'next/navigation';
import { z } from 'zod';

const CreatePostSchema = z.object({
  title: z.string().min(1).max(100),
  content: z.string().min(10),
});

export async function createPost(formData) {
  // 1. Authenticate
  const session = await getSession();
  if (!session) throw new Error('Unauthorized');

  // 2. Validate
  const parsed = CreatePostSchema.safeParse({
    title: formData.get('title'),
    content: formData.get('content'),
  });
  if (!parsed.success) return { error: parsed.error.flatten() };

  // 3. Authorize (can this user create posts?)
  if (!session.user.permissions.includes('CREATE_POST')) {
    throw new Error('Forbidden');
  }

  // 4. Act
  await db.posts.create({ data: { ...parsed.data, userId: session.user.id } });

  // 5. Revalidate & redirect
  revalidatePath('/posts');
  redirect('/posts');
}
```

### Using with React 19 `useActionState`

```jsx
// React/JSX — requires React environment
'use client';
import { useActionState } from 'react';
import { createPost } from './actions';

export function CreatePostForm() {
  const [state, action, isPending] = useActionState(createPost, null);

  return (
    <form action={action}>
      {state?.error && <ErrorDisplay errors={state.error} />}
      <input name="title" />
      <textarea name="content" />
      <button disabled={isPending}>
        {isPending ? 'Creating...' : 'Create Post'}
      </button>
    </form>
  );
}
```

### Server Actions vs. Route Handlers

| Aspect | Server Actions | Route Handlers |
|---|---|---|
| **Invoked via** | Form `action`, `startTransition`, direct call | HTTP request (fetch, external services) |
| **CSRF protection** | ✅ Built-in (same-origin enforcement, encrypted endpoint) | ❌ Must implement manually |
| **Progressive enhancement** | ✅ Works without JS | ❌ Requires client JS |
| **Best for** | Form mutations, user-triggered writes | External webhooks, public APIs, SDK-like endpoints |
| **Security** | Encrypted, unguessable URLs | Must validate auth on every request |

> **Senior insight:** Server Actions are not silver bullets. For external-facing APIs or webhook receivers (Stripe, GitHub), use Route Handlers. For user-initiated mutations within your app, Server Actions with progressive enhancement.

### Security in Server Actions

```javascript
// Next.js App Router — requires Next.js project
'use server';

export async function deletePost(postId) {
  // ❌ WRONG: Trust the input blindly
  await db.posts.delete({ where: { id: postId } });

  // ✅ CORRECT: Verify session + ownership before acting
  const session = await getSession();
  if (!session?.user) throw new Error('Unauthenticated');

  const post = await db.posts.findUnique({ where: { id: postId } });
  if (!post) throw new Error('Not Found');
  if (post.userId !== session.user.id && session.user.role !== 'ADMIN') {
    throw new Error('Forbidden');
  }

  await db.posts.delete({ where: { id: postId } });
  revalidatePath('/posts');
}
```

---

## 9. Streaming & Suspense

### Traditional SSR vs. Streaming SSR

```
Traditional SSR (all-or-nothing):
Client → Request → [Wait for ALL data] → Server sends HTML → Hydrate

Streaming SSR (progressive):
Client → Request → Server streams shell immediately →
  → Streams chunk 1 (layout) →
  → Streams chunk 2 (fast data) →
  → Streams chunk 3 (slow data — no longer blocking!)
```

### Implementation Pattern

```jsx
// React/JSX — requires React environment
// app/dashboard/page.tsx
import { Suspense } from 'react';

export default function DashboardPage() {
  return (
    <main>
      {/* Rendered immediately — no data dependency */}
      <DashboardHeader />

      {/* Independent suspense boundaries */}
      <Suspense fallback={<RevenueCardSkeleton />}>
        <RevenueCard />         {/* Fetches revenue data */}
      </Suspense>

      <Suspense fallback={<RecentOrdersSkeleton />}>
        <RecentOrders />        {/* Fetches orders data */}
      </Suspense>

      <Suspense fallback={<UserActivitySkeleton />}>
        <UserActivity />        {/* Fetches slow analytics */}
      </Suspense>
    </main>
  );
}
```

### How it Works Under the Hood

1. Next.js sends the HTML shell (`<html>`, `<head>`, static content) immediately via **HTTP chunked transfer encoding**.
2. For each Suspense boundary, the `fallback` is sent as a placeholder.
3. As each async component resolves, Next.js streams an `<script>` tag that **replaces the placeholder** in the DOM.
4. React's **Selective Hydration** hydrates Client Components as they arrive, prioritizing what the user is interacting with.

### `loading.tsx` Convention

```jsx
// React/JSX — requires React environment
// app/dashboard/loading.tsx
// Automatically wraps /dashboard in <Suspense fallback={<Loading />}>
export default function DashboardLoading() {
  return <DashboardSkeleton />;
}
```

> **⚠️ Gotcha:** Buffering proxies (corporate firewalls, some CDNs) can buffer the entire stream before sending it to the client, negating streaming benefits. Always test in your actual deployment environment.

---

## 10. Partial Prerendering (PPR)

PPR is a **hybrid rendering mode** that combines static and dynamic in a single route — no trade-off required.

### Concept

```
Without PPR: You must choose ONE rendering mode per route.
With PPR:    One route can have static parts + dynamic streaming parts.
```

```
Request arrives
  ↓
Serve static HTML shell instantly (from CDN/build time)
  ↓  ↑ The "static shell" — like a static site
  ↓
Stream dynamic "holes" via React Suspense (from server)
  ↓  ↑ The dynamic parts — like SSR
Final page appears progressively
```

### Enabling PPR

```javascript
// next.config.ts
const config = {
  experimental: {
    ppr: 'incremental', // or true for all routes
  },
};

export default config;

// In your route segment:
// app/dashboard/page.tsx
export const experimental_ppr = true;
```

### Example: E-commerce Product Page

```jsx
// React/JSX — requires React environment
// The static shell renders at build time
export default function ProductPage({ params }) {
  return (
    <div>
      {/* STATIC — rendered at build time, served from CDN */}
      <ProductHeader productId={params.id} />
      <ProductDescription productId={params.id} />

      {/* DYNAMIC — streamed at request time */}
      <Suspense fallback={<PriceSkeleton />}>
        <LivePrice productId={params.id} />     {/* Changes frequently */}
      </Suspense>

      <Suspense fallback={<InventorySkeleton />}>
        <InventoryStatus productId={params.id} /> {/* Real-time stock */}
      </Suspense>
    </div>
  );
}
```

> **Senior insight:** PPR is the evolution of ISR. ISR revalidates the entire page; PPR keeps the static parts static while the dynamic parts are always fresh.

---

## 11. Middleware

Middleware runs **at the Edge** before every matching request — before authentication, before rendering, before everything.

### What Middleware Can Do

- Redirect or rewrite requests
- Set/read request cookies and headers
- Implement feature flags
- Rate limiting / IP blocking
- A/B testing
- Localization (routing by locale)

### What Middleware CANNOT Do

- Access the database with Node.js APIs (Edge Runtime only — no `fs`, no native modules)
- Run for more than the edge timeout (typically ~50ms)
- Be the SOLE security layer (it can be bypassed — see CVE-2025-29927)

### Matcher Configuration

```javascript
// Next.js App Router — requires Next.js project
// middleware.ts
import { NextResponse } from 'next/server';

export function middleware(request) {
  const token = request.cookies.get('auth-token')?.value;

  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  // Add a custom header to every request
  const requestHeaders = new Headers(request.headers);
  requestHeaders.set('x-user-id', getUserIdFromToken(token));

  return NextResponse.next({ request: { headers: requestHeaders } });
}

export const config = {
  matcher: [
    // Match all paths EXCEPT static files, images, and API routes
    '/((?!_next/static|_next/image|favicon.ico|api/public).*)',
  ],
};
```

### Middleware Security Architecture

```
Edge Middleware (Fast gatekeeper — route-level auth)
        ↓
Server Component (RSC — fetch user data, check roles)
        ↓
Server Action / Route Handler (FINAL authorization — source of truth)
        ↓
Data Access Layer (row-level security in DB — last line of defense)
```

> **CVE-2025-29927:** A middleware bypass was discovered where the `x-middleware-subrequest` header could be spoofed to skip middleware execution. **Lesson:** Always revalidate auth in Server Components and Server Actions. Never rely solely on middleware for security.

---

## 12. Performance Optimization

### Core Web Vitals & Next.js

| Metric | Meaning | Next.js Fix |
|---|---|---|
| **LCP** (Largest Contentful Paint) | Time to render the largest element | `next/image` priority, eliminate render-blocking resources |
| **INP** (Interaction to Next Paint) | Responsiveness to interactions | Reduce JS bundle, `useTransition`, avoid heavy main thread work |
| **CLS** (Cumulative Layout Shift) | Visual stability | `next/image` with explicit width/height, `next/font` |
| **TTFB** (Time to First Byte) | Server response speed | SSG/ISR, CDN caching, PPR static shell |
| **FCP** (First Contentful Paint) | Time to first rendered content | Streaming, eliminate blocking scripts |

### `next/image` Best Practices

```jsx
// React/JSX — requires React environment
import Image from 'next/image';

// ✅ Best practice for LCP hero image
<Image
  src="/hero.jpg"
  alt="Hero image"
  width={1200}
  height={600}
  priority          // Don't lazy-load LCP images!
  sizes="(max-width: 768px) 100vw, 1200px" // Responsive images
  quality={85}      // Balance quality vs. size
/>

// ✅ For images below the fold — lazy load
<Image
  src="/product.jpg"
  alt="Product"
  fill              // For CSS-positioned parent
  className="object-cover"
  sizes="(max-width: 768px) 50vw, 33vw"
/>
```

### `next/font` (Zero Layout Shift Fonts)

```jsx
// React/JSX — requires React environment
// app/layout.tsx
import { Inter, Playfair_Display } from 'next/font/google';

const inter = Inter({
  subsets: ['latin'],
  variable: '--font-inter',
  display: 'swap',
});

const playfair = Playfair_Display({
  subsets: ['latin'],
  weight: ['700'],
  variable: '--font-playfair',
});

export default function RootLayout({ children }) {
  return (
    <html className={`${inter.variable} ${playfair.variable}`}>
      <body className={inter.className}>{children}</body>
    </html>
  );
}
```

> **Why this matters:** Next.js downloads the font files at build time and self-hosts them. No layout shift from FOUT (Flash of Unstyled Text). No external network request to Google Fonts.

### `next/dynamic` (Code Splitting)

```jsx
// React/JSX — requires React environment
import dynamic from 'next/dynamic';

// Lazy load a heavy component
const HeavyChart = dynamic(() => import('./HeavyChart'), {
  loading: () => <ChartSkeleton />,
  ssr: false, // Only render on client (for browser-only libraries)
});

// Dynamic import with named export
const Modal = dynamic(
  () => import('./Modal').then(mod => mod.Modal),
  { ssr: false }
);
```

### `next/script` (Script Optimization)

```jsx
// React/JSX — requires React environment
import Script from 'next/script';

// Options: beforeInteractive | afterInteractive | lazyOnload | worker
<Script
  src="https://analytics.example.com/script.js"
  strategy="lazyOnload"          // Load after page is interactive
  onLoad={() => console.log('Analytics loaded')}
/>

// Partytown: offload third-party scripts to a web worker
<Script
  src="https://gtm.js"
  strategy="worker"              // Zero main-thread cost
/>
```

### Bundle Analysis

```bash
# Analyze your bundle
npm install @next/bundle-analyzer
# In next.config.js:
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
});

ANALYZE=true npm run build
```

---

## 13. Authentication & Authorization

### Defense-in-Depth Pattern

Never rely on a single layer. Implement auth at every level:

```
Layer 1: Middleware     → Fast redirect for unauthenticated users
Layer 2: Server Components → Fetch and verify session, pass to UI
Layer 3: Server Actions → Re-verify before every mutation
Layer 4: Database       → Row-level security (RLS)
```

### Recommended Libraries

| Library | Best For |
|---|---|
| **Auth.js (NextAuth.js v5)** | Open-source, self-hosted, OAuth, credentials |
| **Clerk** | Managed auth, great DX, pre-built UI components |
| **Lucia** | Lightweight, fully custom, session management |
| **Kinde** | B2B auth, RBAC, enterprise features |

### JWT vs. Database Sessions

| | JWT (Stateless) | Database Sessions (Stateful) |
|---|---|---|
| **Revocation** | ❌ Hard (must wait for expiry) | ✅ Delete from DB immediately |
| **Scalability** | ✅ No DB hit for validation | ❌ DB hit on every request |
| **Security** | ❌ Leakage = full expiry window | ✅ Can invalidate instantly |
| **Best for** | Microservices, edge runtime | Traditional web apps, high-security |

### Secure Cookie Pattern

```javascript
// Conceptual — requires React/Next.js environment
// Always set these flags
const sessionOptions = {
  httpOnly: true,    // Not accessible via document.cookie (XSS protection)
  secure: true,      // Only sent over HTTPS
  sameSite: 'lax',   // CSRF protection
  path: '/',
  maxAge: 60 * 60 * 24 * 7, // 1 week
};
```

### Role-Based Access Control (RBAC)

```jsx
// React/JSX — requires React environment
// utils/auth.ts
export async function requirePermission(permission) {
  const session = await getSession();
  if (!session) redirect('/login');

  if (!session.user.permissions.includes(permission)) {
    redirect('/unauthorized');
  }

  return session.user;
}

// Usage in Server Component
export default async function AdminPage() {
  const user = await requirePermission('MANAGE_USERS');
  return <AdminDashboard user={user} />;
}
```

---

## 14. Security Best Practices

### Environment Variables

```bash
# .env.local
DATABASE_URL=postgresql://...     # Server-only (no NEXT_PUBLIC prefix)
JWT_SECRET=your-secret-here       # Server-only
NEXT_PUBLIC_API_URL=https://...   # Exposed to browser (safe to be public)
```

> **⚠️ Critical:** Any variable without `NEXT_PUBLIC_` is server-only and never sent to the browser. Never put secrets in `NEXT_PUBLIC_` variables.

### Input Validation & Sanitization

```javascript
// Next.js App Router — requires Next.js project
'use server';
import { z } from 'zod';
import DOMPurify from 'dompurify'; // For HTML content

const schema = z.object({
  email: z.string().email(),
  message: z.string().min(1).max(1000),
});

export async function contactForm(formData) {
  const result = schema.safeParse(Object.fromEntries(formData));
  if (!result.success) {
    return { error: result.error.flatten() };
  }
  // Always sanitize HTML content
  const safeMessage = DOMPurify.sanitize(result.data.message);
}
```

### Content Security Policy (CSP)

```javascript
// Next.js App Router — requires Next.js project
// middleware.ts
const nonce = Buffer.from(crypto.randomUUID()).toString('base64');

const cspHeader = `
  default-src 'self';
  script-src 'self' 'nonce-${nonce}' 'strict-dynamic';
  style-src 'self' 'nonce-${nonce}';
  img-src 'self' blob: data: https://cdn.example.com;
  connect-src 'self' https://api.example.com;
  frame-ancestors 'none';
`;

response.headers.set('Content-Security-Policy', cspHeader.replace(/\n/g, ' '));
response.headers.set('X-Frame-Options', 'DENY');
response.headers.set('X-Content-Type-Options', 'nosniff');
```

### SSRF Prevention

```javascript
// Next.js App Router — requires Next.js project
// ❌ Dangerous: User-controlled URL
export async function fetchUrl(url) {
  return fetch(url); // Could fetch internal services!
}

// ✅ Safe: Allowlist approach
const ALLOWED_DOMAINS = ['api.example.com', 'cdn.example.com'];

export async function fetchUrl(url) {
  const parsed = new URL(url);
  if (!ALLOWED_DOMAINS.includes(parsed.hostname)) {
    throw new Error('Domain not allowed');
  }
  return fetch(url);
}
```

---

## 15. Next.js API Routes & Route Handlers

### Route Handler Syntax

```javascript
// Next.js App Router — requires Next.js project
// app/api/posts/route.ts
import { NextResponse } from 'next/server';

export async function GET(request) {
  const searchParams = request.nextUrl.searchParams;
  const page = Number(searchParams.get('page') ?? 1);

  const posts = await db.posts.findMany({
    skip: (page - 1) * 10,
    take: 10,
  });

  return NextResponse.json({ posts, page });
}

export async function POST(request) {
  // Always auth-check in Route Handlers
  const session = await getSession(request);
  if (!session) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });

  const body = await request.json();
  const post = await db.posts.create({ data: { ...body, userId: session.user.id } });

  return NextResponse.json(post, { status: 201 });
}
```

### Dynamic Route Handlers

```javascript
// Next.js App Router — requires Next.js project
// app/api/posts/[id]/route.ts
export async function GET(
  request,
  { params } // Note: params is now a Promise in Next.js 15
) {
  const { id } = await params;
  const post = await db.posts.findUnique({ where: { id } });
  if (!post) return NextResponse.json({ error: 'Not Found' }, { status: 404 });
  return NextResponse.json(post);
}
```

### Route Handler Caching (Next.js 15 Behavior)

```javascript
// Next.js App Router — requires Next.js project
// GET route handlers are NOT cached by default in Next.js 15
// To opt into caching:
export const dynamic = 'force-static'; // Static / cached response

// Or for revalidation:
export const revalidate = 60; // Revalidate every 60 seconds
```

### Edge Runtime for Route Handlers

```javascript
// Next.js App Router — requires Next.js project
// Deploy this handler to edge infrastructure (lower latency globally)
export const runtime = 'edge';

export async function GET() {
  // Limited APIs: no fs, no native modules
  // But: faster cold starts, global distribution
  return new Response('Hello from the Edge!');
}
```

---

## 16. Turbopack

Turbopack is Next.js's Rust-based bundler, replacing Webpack.

### Why Turbopack?

| Metric | Webpack | Turbopack |
|---|---|---|
| **Cold start** | ~15s (large apps) | ~1s |
| **HMR (Hot Reload)** | 2-8s | <100ms |
| **Technology** | JavaScript | Rust (parallel) |
| **Incremental computation** | Limited | Built-in (memoizes all work) |

### Key Architecture Differences

- **Incremental computation:** Every function is memoized. Only changed modules are recomputed.
- **Request-based bundling:** Only bundles what's needed for the current page, not the whole app.
- **Native parallelization:** Rust's thread model allows true parallel module processing.

### Usage

```bash
# Development (stable in Next.js 15)
next dev --turbopack

# Production (gradually rolling out)
next build --turbopack
```

### What Doesn't Work with Turbopack (yet)

- Some Webpack-specific loaders/plugins may not be compatible.
- Always check `nextjs.org/docs/app/api-reference/turbopack` for compatibility.

---

## 17. Testing in Next.js

### Testing Strategy

```
Unit Tests (Jest + Testing Library)
  → Individual components and utility functions

Integration Tests (Playwright / Cypress)
  → Full page flows, form submissions, navigation

E2E Tests (Playwright)
  → Critical user journeys (checkout, signup, etc.)
```

### Unit Testing Server Components

```jsx
// Conceptual — requires React/Next.js environment
// Testing Server Components requires mocking Next.js internals
import { render, screen } from '@testing-library/react';
import ProductPage from '../app/products/[id]/page';

// Mock Next.js navigation and cache
jest.mock('next/navigation', () => ({
  notFound: jest.fn(),
}));

// Mock the data fetching
jest.mock('../lib/db', () => ({
  products: {
    findUnique: jest.fn().mockResolvedValue({
      id: '1', name: 'Test Product', price: 99.99
    }),
  },
}));

it('renders product details', async () => {
  const jsx = await ProductPage({ params: { id: '1' } });
  render(jsx);
  expect(screen.getByText('Test Product')).toBeInTheDocument();
});
```

### E2E Testing with Playwright

```javascript
// Conceptual — requires React/Next.js environment
// e2e/checkout.spec.ts
import { test, expect } from '@playwright/test';

test('complete checkout flow', async ({ page }) => {
  await page.goto('/products/1');
  await page.getByTestId('add-to-cart').click();
  await page.getByTestId('checkout-button').click();

  await expect(page).toHaveURL('/checkout');
  await page.fill('[name="email"]', 'test@example.com');

  // Test Server Action form submission
  await page.getByRole('button', { name: 'Place Order' }).click();
  await expect(page).toHaveURL('/order-confirmation');
});
```

### Testing Server Actions

```javascript
// Conceptual — requires React/Next.js environment
// Testing Server Actions directly (unit test)
import { createPost } from '../app/actions';
import { getSession } from '../lib/auth';

jest.mock('../lib/auth');
jest.mock('../lib/db');

it('throws when unauthenticated', async () => {
  getSession.mockResolvedValue(null);
  const formData = new FormData();
  await expect(createPost(formData)).rejects.toThrow('Unauthorized');
});
```

---

## 18. System Design Patterns

### Project Structure for Large Apps

```
my-app/
├── app/                    # Next.js App Router
│   ├── (auth)/             # Route group: auth layout
│   │   ├── login/
│   │   └── register/
│   ├── (dashboard)/        # Route group: dashboard layout
│   │   ├── analytics/
│   │   ├── settings/
│   │   └── users/
│   └── api/
├── components/
│   ├── ui/                 # Base design system components
│   └── features/           # Feature-specific components
├── lib/
│   ├── db/                 # Database client (Prisma/Drizzle)
│   ├── auth/               # Auth utilities
│   └── utils/              # Shared utilities
├── actions/                # Server Actions (organized by domain)
│   ├── posts.ts
│   └── users.ts
└── types/                  # Shared TypeScript types
```

### Data Access Layer Pattern

```javascript
// Next.js App Router — requires Next.js project
// lib/db/posts.ts — Isolate all DB queries
// This layer is NEVER imported by Client Components

export async function getPostById(id) {
  const session = await getSession();
  if (!session) throw new AuthError('Unauthenticated');

  return await db.posts.findFirst({
    where: {
      id,
      // Row-level: users only see their own posts (unless admin)
      OR: [
        { userId: session.user.id },
        { isPublished: true },
      ],
    },
  });
}
```

### Monorepo with Turborepo

```
apps/
  web/             (Next.js customer app)
  admin/           (Next.js admin panel)
  docs/            (Next.js documentation)
packages/
  ui/              (Shared React components)
  db/              (Prisma schema + client)
  auth/            (Shared auth utilities)
  config/          (Shared ESLint, TypeScript configs)
```

```bash
# Run only what changed, in parallel
turbo build --filter=[HEAD^1]
turbo dev --filter=web...  # web and all its dependencies
```

### Rendering Architecture Decisions

| Use Case | Recommended Approach |
|---|---|
| Marketing site | SSG + ISR for dynamic sections |
| E-commerce product pages | ISR with on-demand revalidation |
| Blog | SSG with on-demand ISR |
| User dashboard | SSR or Static shell + client fetch |
| Real-time analytics | Static shell (PPR) + client-side polling |
| Public API | Route Handlers with appropriate caching |
| Admin CRUD | Server Actions + SSR |

---

## 19. Deployment & Infrastructure

### Vercel vs. Self-Hosting

| Feature | Vercel | Self-Hosted |
|---|---|---|
| **ISR** | Full support, global CDN | Requires external cache (Redis) |
| **Edge Middleware** | 100+ edge locations | Manual setup |
| **Image Optimization** | Automatic | Requires separate service |
| **Analytics** | Built-in | OpenTelemetry + custom |
| **Cost** | $$$ at scale | Control over costs |
| **Control** | Limited | Full |

### Self-Hosting with Docker

```dockerfile
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV production

# Only copy production artifacts
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public

EXPOSE 3000
CMD ["node", "server.js"]
```

```javascript
// next.config.js — enable standalone output
const config = {
  output: 'standalone',
};
module.exports = config;
```

### ISR in Self-Hosted Environments

Self-hosted ISR requires a **shared cache backend** (since multiple server instances each have their own local cache):

```javascript
// next.config.js — Custom cache handler
const config = {
  cacheHandler: require.resolve('./cache-handler.js'),
  cacheMaxMemorySize: 0, // Disable in-memory caching
};
module.exports = config;
```

Use libraries like `@neshca/cache-handler` to back Next.js cache with Redis.

### Environment-Specific Config

```javascript
// next.config.js
const config = {
  env: {
    APP_VERSION: process.env.npm_package_version,
  },
  // Redirect www to non-www
  async redirects() {
    return [
      {
        source: '/:path*',
        has: [{ type: 'host', value: 'www.example.com' }],
        destination: 'https://example.com/:path*',
        permanent: true,
      },
    ];
  },
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          { key: 'X-Frame-Options', value: 'DENY' },
          { key: 'X-Content-Type-Options', value: 'nosniff' },
        ],
      },
    ];
  },
};
module.exports = config;
```

---

## 20. React 19 + Next.js Integration

### Key React 19 Features Used in Next.js

#### `useActionState` (formerly `useFormState`)

```jsx
// React/JSX — requires React environment
'use client';
import { useActionState } from 'react';

function Form() {
  const [state, formAction, isPending] = useActionState(serverAction, initialState);
  return (
    <form action={formAction}>
      <button disabled={isPending}>Submit</button>
    </form>
  );
}
```

#### `useOptimistic`

```jsx
// React/JSX — requires React environment
'use client';
import { useOptimistic } from 'react';

function LikeButton({ post }) {
  const [optimisticLikes, addOptimisticLike] = useOptimistic(
    post.likes,
    (currentLikes, change) => currentLikes + change
  );

  async function handleLike() {
    addOptimisticLike(1); // Immediately update UI
    await likePost(post.id); // Then sync with server
  }

  return <button onClick={handleLike}>{optimisticLikes} ❤️</button>;
}
```

#### React Compiler (formerly React Forget)

React 19 ships with the React Compiler, which automatically memoizes components. You no longer need to manually use `useMemo`, `useCallback`, or `React.memo` in most cases.

```jsx
// React/JSX — requires React environment
// Before React Compiler
const ExpensiveComponent = React.memo(({ data }) => {
  const processed = useMemo(() => process(data), [data]);
  const handleClick = useCallback(() => submit(processed), [processed]);
  return <div onClick={handleClick}>{processed}</div>;
});

// After React Compiler — identical performance, zero boilerplate
function ExpensiveComponent({ data }) {
  const processed = process(data);
  const handleClick = () => submit(processed);
  return <div onClick={handleClick}>{processed}</div>;
}
```

#### `use()` Hook (Data Reading in Client Components)

```jsx
// React/JSX — requires React environment
'use client';
import { use } from 'react';

// Pass a Promise to a Client Component from a Server Component
function ClientComponent({ dataPromise }) {
  const data = use(dataPromise); // Suspense-compatible — suspends until resolved
  return <div>{data.name}</div>;
}

// Server Component
export default function Page() {
  const dataPromise = fetchData(); // Not awaited — passed as promise!
  return (
    <Suspense fallback={<Skeleton />}>
      <ClientComponent dataPromise={dataPromise} />
    </Suspense>
  );
}
```

---

## 25. Internationalization (i18n) in Next.js

Next.js provides locale-aware routing and formatting capabilities. The recommended standard in App Router is `next-intl`.

### Built-in i18n Routing (Pages Router) vs App Router Routing

```javascript
// Pages Router (next.config.js)
module.exports = {
  i18n: {
    locales: ['en', 'fr', 'es', 'ar'],
    defaultLocale: 'en',
    localeDetection: true, // Auto-detects from browser Accept-Language header
  },
};
```

### App Router Implementation with `next-intl`

In App Router, locale routing is implemented via dynamic root segments: `app/[locale]/layout.js`.

```javascript
// messages/en.json
// { "Index": { "title": "Senior Engineer Portal", "welcome": "Welcome back, {user}!" } }

// messages/fr.json
// { "Index": { "title": "Portail d'ingénieur senior", "welcome": "Bienvenue, {user}!" } }

// i18n/request.js — Request configuration
import { getRequestConfig } from 'next-intl/server';

export default getRequestConfig(async ({ locale }) => {
  return {
    messages: (await import(`../messages/${locale}.json`)).default,
  };
});
```

```jsx
// app/[locale]/layout.js — Root Locale Layout
import { NextIntlClientProvider } from 'next-intl';
import { getMessages } from 'next-intl/server';

const RTL_LOCALES = ['ar', 'he', 'fa'];

export default async function LocaleLayout({ children, params }) {
  const { locale } = await params;
  const messages = await getMessages();
  const direction = RTL_LOCALES.includes(locale) ? 'rtl' : 'ltr';

  return (
    <html lang={locale} dir={direction}>
      <body>
        <NextIntlClientProvider messages={messages}>
          {children}
        </NextIntlClientProvider>
      </body>
    </html>
  );
}
```

```jsx
// app/[locale]/page.js — Server Component with Translations
import { useTranslations } from 'next-intl';

export default function HomePage() {
  const t = useTranslations('Index');

  return (
    <main>
      <h1>{t('title')}</h1>
      <p>{t('welcome', { user: 'Yogesh' })}</p>
    </main>
  );
}

// Generate static routes for all supported locales at build time
export function generateStaticParams() {
  return [{ locale: 'en' }, { locale: 'fr' }, { locale: 'es' }, { locale: 'ar' }];
}
```

---

## 26. Parallel Routes & Intercepting Routes

### Parallel Routes (`@slot`)

Parallel Routes let you render multiple independent pages simultaneously inside the same layout (split-pane interfaces, conditional dashboards, interactive modals).

```
app/
├── layout.js              ← receives `children`, `analytics`, and `notifications`
├── page.js                ← default main children
├── @analytics/
│   ├── page.js            ← analytics slot
│   └── loading.js         ← independent loading skeleton for analytics
└── @notifications/
    ├── page.js            ← notifications slot
    └── error.js           ← independent error boundary for notifications
```

```jsx
// app/layout.js — Parallel slots rendered side-by-side
import React, { Suspense } from 'react';

export default function DashboardLayout({ children, analytics, notifications }) {
  return (
    <div className="dashboard-grid">
      <section className="main-content">{children}</section>
      <aside className="analytics-pane">
        <Suspense fallback={<p>Loading analytics...</p>}>
          {analytics}
        </Suspense>
      </aside>
      <aside className="notifications-pane">
        <Suspense fallback={<p>Loading notifications...</p>}>
          {notifications}
        </Suspense>
      </aside>
    </div>
  );
}
```

### Route Interception (`(.)`, `(..)`)

Route Interception allows loading a route from another part of the application inside the current layout context (e.g. opening a photo inside a modal from a feed, while sharing the URL for direct navigation).

```
app/
├── feed/
│   ├── page.js                    ← Photo feed page
│   └── @modal/
│       └── (.)photo/[id]/
│           └── page.js            ← Intercepts /photo/[id] when navigating FROM /feed
└── photo/
    └── [id]/
        └── page.js                ← Full page view when directly accessed or refreshed
```

```jsx
// app/feed/@modal/(.)photo/[id]/page.js — Intercepted Modal View
import { Modal } from '@/components/Modal';

export default async function InterceptedPhotoModal({ params }) {
  const { id } = await params;
  const photo = await getPhotoById(id);

  return (
    <Modal>
      <img src={photo.url} alt={photo.title} style={{ maxWidth: '100%' }} />
      <h2>{photo.title}</h2>
    </Modal>
  );
}
```

---

## 27. `next/image` Deep Dive & Layout Shift Prevention

`next/image` extends HTML `<img>` with automatic modern format conversion (WebP/AVIF), viewport resizing, blur placeholder loading, and visual stability (Zero CLS).

```jsx
// React/JSX — requires Next.js environment
import Image from 'next/image';

export function ProductHero({ product }) {
  return (
    <div className="hero-container" style={{ position: 'relative', height: '400px' }}>
      {/* 1. LCP Priority Image (above the fold) */}
      <Image
        src={product.imageUrl}
        alt={product.name}
        fill                           // Fills parent container (parent must be relative)
        priority                       // Disables lazy loading, preloads in <head>
        quality={85}                   // WebP/AVIF quality level
        sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
        style={{ objectFit: 'cover' }}
      />
    </div>
  );
}

export function ThumbnailImage({ src, alt }) {
  return (
    // 2. Fixed Dimension with Blur Placeholder
    <Image
      src={src}
      alt={alt}
      width={300}
      height={200}
      placeholder="blur"
      blurDataURL="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg=="
      loading="lazy"
    />
  );
}
```

**Senior Rules for `next/image`:**
1. **Always provide `sizes` when using `fill`:** Without `sizes`, Next.js defaults to `100vw`, forcing mobile devices to download oversized desktop images.
2. **Never mark non-LCP images as `priority`:** Priority preloading steals network bandwidth from critical CSS and JavaScript bundles.
3. **Configure `remotePatterns` strictly:** Avoid wildcards in `next.config.js` to protect against image optimization server SSRF vulnerabilities.

---

## 28. `next/font` & FOUT / FOIT Elimination

`next/font` downloads Google or local font files at build time, self-hosts them with the deployment bundle, and automatically calculates fallback metrics to eliminate Layout Shift and Flash of Unstyled Text.

```javascript
// app/layout.js — Configured at root
import { Inter, Playfair_Display } from 'next/font/google';
import localFont from 'next/font/local';

// Google Variable Font
const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
  variable: '--font-inter',
});

// Google Static Serif Font
const playfair = Playfair_Display({
  subsets: ['latin'],
  weight: ['400', '700'],
  variable: '--font-playfair',
});

// Self-hosted Custom Font
const customFont = localFont({
  src: [
    { path: '../public/fonts/Custom-Regular.woff2', weight: '400', style: 'normal' },
    { path: '../public/fonts/Custom-Bold.woff2', weight: '700', style: 'normal' }
  ],
  variable: '--font-custom',
});

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={`${inter.variable} ${playfair.variable} ${customFont.variable}`}>
      <body className="font-sans antialiased">{children}</body>
    </html>
  );
}
```

```css
/* globals.css — Reference font variables directly */
body {
  font-family: var(--font-inter), system-ui, sans-serif;
}

h1, h2, h3 {
  font-family: var(--font-playfair), Georgia, serif;
}
```

---

## 21. Senior-Level Interview Q&A Bank

### Architecture & Fundamentals

**Q: Explain the App Router's caching model and how you would diagnose a stale data issue in production.**

> A: The App Router has four caching layers: Request Memoization (per-render dedup), Data Cache (persistent fetch cache), Full Route Cache (cached rendered routes), and Router Cache (client-side RSC payload cache). To diagnose stale data: (1) Add `console.log` + timestamps to identify which cache is stale; (2) Check if the route segment uses `export const dynamic = 'force-dynamic'` or if a dynamic function like `cookies()` should be making it dynamic; (3) Check if the Data Cache is holding stale data — use `revalidateTag` or `no-store` to test; (4) Check the Router Cache (client) — `router.refresh()` to bypass it.

---

**Q: When would you choose ISR over SSR, and what are the trade-offs?**

> A: ISR is appropriate when: data changes predictably (e.g., product catalog, blog posts), SEO is critical, and you can tolerate a brief window of stale data. SSR is appropriate when: data is user-specific or must be always fresh (e.g., bank balance, real-time inventory), or when personalized content is the primary concern. The trade-off is TTFB — ISR routes are served instantly from CDN; SSR routes have a database round-trip on every request. For e-commerce product pages, ISR + on-demand revalidation is often the sweet spot.

---

**Q: How does selective hydration work and why does it matter?**

> A: In traditional SSR, React had to hydrate the entire component tree before anything became interactive (single-pass). With React 18's selective hydration: (1) Components stream in as they complete; (2) React hydrates components in priority order — if a user clicks/hovers on a component, React hydrates that one first even if others are still loading; (3) Server Components require ZERO hydration since they're fully server-rendered. This matters for INP (Interaction to Next Paint) — users can interact with streamed components while the rest of the page is still loading.

---

**Q: What is the "Client Component boundary" and how do you minimize its impact?**

> A: `'use client'` marks a file as the boundary where the component graph transitions from server to client. Everything that a client component imports also becomes client-side. To minimize impact: (1) Push `'use client'` to the leaf nodes (smallest possible components); (2) Use the "children pattern" to pass Server Components into Client wrappers; (3) Extract only the interactive parts to client and keep data-fetching logic in Server Components; (4) Use `next/dynamic` to lazy-load heavy client components.

---

**Q: A page has a critical SEO section but also contains real-time stock prices. How would you architect it?**

> A: Use Partial Prerendering (PPR) or a combination of Server Component + Suspense. The product description, images, and structured data are Server Components rendered statically. The stock price is wrapped in `<Suspense fallback={<PriceSkeleton />}>` with its own Server Component that fetches fresh data per request. Alternatively, in the client: use `'use client'` only for the price widget with SWR polling. The key is that search engines see the static content immediately, while users see a skeleton then fresh price.

---

**Q: How would you migrate a large Pages Router codebase to App Router?**

> A: Incrementally — Next.js supports both routers simultaneously. Strategy: (1) Create `/app` directory alongside `/pages`; (2) Start with new features in App Router; (3) Migrate simple, static pages first (no complex data fetching); (4) Update data fetching patterns — replace `getServerSideProps` with async Server Components, `getStaticProps` with static async components; (5) Replace `_app.js` global layout with `app/layout.tsx`; (6) Update API routes to Route Handlers (directory-based, not file-based); (7) Migrate `next/head` usages to `metadata` export; (8) Address client-only code with `'use client'` directive; (9) Finally migrate the home page and remove `/pages`.

---

**Q: How do Server Actions differ from a traditional REST API, and what are their security implications?**

> A: Server Actions are server-side functions directly callable from client code. Key differences: (1) They're not HTTP-based (don't use methods/URLs you define); (2) They have unguessable, encrypted endpoints; (3) Built-in CSRF protection; (4) Support progressive enhancement with `<form action={serverAction}>`; (5) Security implications — they're exposed as POST endpoints, so: always authenticate the caller, always authorize the specific operation, validate all inputs, and never trust the function arguments as-is since they come from an untrusted network boundary.

---

**Q: Explain how you'd implement real-time features in Next.js.**

> A: Options in order of complexity: (1) **Polling** — client fetches every N seconds (simple, works anywhere); (2) **SSE (Server-Sent Events)** — Route Handler returns a `ReadableStream` for server-to-client events; (3) **WebSockets** — requires a separate WebSocket server (Next.js doesn't natively support persistent connections); (4) **Third-party** (Pusher, Ably, Supabase Realtime) — managed WebSocket services. For dashboards, SSE via a Route Handler is often the right balance. The Route Handler keeps the connection open and pushes updates.

---

**Q: How would you handle hydration mismatches?**

> A: Hydration mismatches occur when server HTML doesn't match what React expects to render on the client. Common causes: (1) Using `Date.now()` or `Math.random()` in render; (2) Accessing `window`/`localStorage` during SSR; (3) Locale-specific formatting. Solutions: (1) Use `suppressHydrationWarning` for legitimately dynamic attributes like timestamps; (2) Move browser-only code behind `useEffect` or `'use client'`; (3) Use dynamic imports with `ssr: false`; (4) Use `<ClientOnly>` wrapper components; (5) Ensure stable keys for lists.

---

### Performance & Optimization

**Q: Walk me through debugging a slow LCP in a Next.js application.**

> A: (1) **Identify the LCP element** using Chrome DevTools / Lighthouse; (2) If it's an image: add `priority` prop to `next/image`, ensure correct `sizes` attribute, check image format (WebP/AVIF); (3) If it's text: check for render-blocking CSS, implement `next/font`, check TTFB; (4) **Check TTFB** — if TTFB is high, route is likely doing SSR with a slow database query; add streaming or switch to ISR/PPR; (5) **Check for waterfalls** — sequential fetches in Server Components; convert to `Promise.all()` or split into parallel Suspense boundaries; (6) Run Vercel Analytics or `reportWebVitals()` for real-user data vs. lab data.

---

**Q: What is the difference between `revalidatePath` and `revalidateTag`?**

> A: `revalidatePath('/products')` invalidates the Full Route Cache for a specific URL path. `revalidateTag('products')` invalidates all Data Cache entries tagged with 'products' — regardless of which pages use them. Use tag-based revalidation when the same data (e.g., product pricing) is used across multiple pages. When a price changes, `revalidateTag('products')` instantly invalidates all affected pages without needing to know their URLs. This is the recommended pattern for content-heavy sites.

---

## 22. Behavioral & Leadership Questions

### Common Behavioral Scenarios for Senior Engineers

**Q: Tell me about a time you improved performance of a Next.js application.**

*Framework: Situation → Problem → Analysis → Solution → Result*

Prepare a story involving: identifying a bottleneck (Lighthouse, Vercel Analytics), choosing the right rendering strategy change, measuring before/after metrics (LCP, TTFB, bundle size).

---

**Q: How have you mentored junior engineers on Next.js?**

Talking points:
- Explaining RSC/Client Component boundaries conceptually before code
- Code review practices: catching unnecessary `'use client'` sprawl
- Establishing team conventions (where data fetching lives, folder structure)
- Pair programming on complex caching scenarios

---

**Q: How do you stay current with Next.js's rapidly evolving ecosystem?**

- Follow the [Next.js changelog](https://nextjs.org/blog) and GitHub releases
- Monitor the Vercel blog for architectural patterns
- Follow [Lee Robinson](https://leerob.io/), [Delba de Oliveira](https://twitter.com/delba_oliveira) (Next.js team)
- Read RFCs on the [Next.js GitHub discussions](https://github.com/vercel/next.js/discussions)
- Subscribe to [This Week in React](https://thisweekinreact.com/)

---

**Q: Describe how you'd onboard a React developer to Next.js on your team.**

Key transition points to teach:
1. **Rendering mental model shift** — components are server by default
2. **No more lifecycle-based data fetching** — `async` components replace `useEffect` for initial data
3. **File-based routing** — conventions over configuration
4. **When to use `'use client'`** — interactivity, not data fetching
5. **Caching model** — the most confusing part; start with "everything is cached by default" (v14) or "opt-in to caching" (v15)

---

## 23. Quick-Reference Cheat Sheet

### Route Segment Config

```javascript
// Next.js App Router — requires Next.js project
export const dynamic = 'auto'; // Or 'force-dynamic', 'error', 'force-static'
export const revalidate = false; // Or number
export const fetchCache = 'auto'; // Or 'force-no-store', 'force-cache', 'default-no-store', 'default-cache'
export const runtime = 'nodejs'; // Or 'edge'
export const preferredRegion = 'auto'; // Or 'global', 'home', string, string[]
```

### Key Next.js APIs

| API | Import | Use Case |
|---|---|---|
| `redirect()` | `next/navigation` | Redirect in Server Components / Actions |
| `notFound()` | `next/navigation` | Trigger 404 page |
| `useRouter()` | `next/navigation` | Client-side navigation |
| `usePathname()` | `next/navigation` | Get current pathname |
| `useSearchParams()` | `next/navigation` | Read query params client-side |
| `cookies()` | `next/headers` | Read/write cookies server-side |
| `headers()` | `next/headers` | Read request headers |
| `revalidatePath()` | `next/cache` | Invalidate route cache |
| `revalidateTag()` | `next/cache` | Invalidate tagged fetch cache |
| `unstable_cache()` | `next/cache` | Cache any async function |

### Rendering Checklist

```
✅ Does this data change per-user? → SSR or Client Fetch
✅ Does this route need SEO? → Server Component or SSG
✅ Does this component need onClick/useState? → 'use client'
✅ Is this a form mutation? → Server Action
✅ Is this a webhook/public API? → Route Handler
✅ Is this a heavy library (charts, editors)? → dynamic() import
✅ Is this an LCP image? → next/image with priority
✅ Is this a third-party script? → next/script with strategy
```

---

## 24. References & Official Docs

### 📚 Official Documentation

| Resource | URL |
|---|---|
| Next.js Docs | https://nextjs.org/docs |
| Next.js Blog (changelog) | https://nextjs.org/blog |
| React Docs | https://react.dev |
| React Server Components RFC | https://github.com/reactjs/rfcs/blob/main/text/0188-server-components.md |
| Vercel Templates | https://vercel.com/templates/next.js |

### 🎓 Deep-Dive Resources

| Resource | Description |
|---|---|
| [Next.js Learn (Official)](https://nextjs.org/learn) | Interactive course by the Next.js team |
| [Patterns.dev — Next.js](https://www.patterns.dev/) | Architectural patterns and rendering strategies |
| [Next.js GitHub Discussions](https://github.com/vercel/next.js/discussions) | RFCs, new feature discussions |
| [Web.dev Core Web Vitals](https://web.dev/explore/learn-core-web-vitals) | Google's definitive CWV guide |
| [TotalTypeScript](https://www.totaltypescript.com/) | TypeScript mastery (heavily used with Next.js) |

### 🎤 Follow These People

| Person | Role | Platform |
|---|---|---|
| Lee Robinson | VP DX, Vercel | [leerob.io](https://leerob.io) / [YouTube](https://youtube.com/@leerob) |
| Delba de Oliveira | Next.js Team | [@delba_oliveira](https://twitter.com/delba_oliveira) |
| Josh W. Comeau | Independent | [joshwcomeau.com](https://www.joshwcomeau.com/) |
| Kent C. Dodds | React Expert | [kentcdodds.com](https://kentcdodds.com) |
| Theo Browne | Indie / T3 Stack | [YouTube](https://youtube.com/@t3dotgg) |

### 📰 Stay Updated

- [This Week in React](https://thisweekinreact.com/) — Weekly newsletter
- [Next.js Weekly](https://nextjsweekly.com/) — Next.js-specific updates
- [Bytes](https://bytes.dev/) — Entertaining dev news

---

> **Good luck! 🎯** You have 8+ years of React depth — your job is to demonstrate that you understand the *why* behind Next.js decisions, not just the *how*. Lead with reasoning, discuss trade-offs, and show systems-level thinking.
