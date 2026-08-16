# 🌐 Accessibility, CSS Architecture, CI/CD & System Design — Senior Interview Guide
> Web Accessibility | CSS | GitHub Actions | System Design for Next.js | Senior Software Engineer Level

## Table of Contents
- [PART A: WEB ACCESSIBILITY (a11y)](#part-a-web-accessibility-a11y)
  - [1. Why Accessibility Matters at Senior Level](#1-why-accessibility-matters-at-senior-level)
  - [2. Semantic HTML — The Foundation](#2-semantic-html--the-foundation)
  - [3. ARIA (Accessible Rich Internet Applications)](#3-aria-accessible-rich-internet-applications)
  - [4. Keyboard Navigation](#4-keyboard-navigation)
  - [5. Color, Contrast & Visual Design](#5-color-contrast--visual-design)
  - [6. Images, Icons & Media](#6-images-icons--media)
  - [7. React + Next.js Accessibility Patterns](#7-react--nextjs-accessibility-patterns)
- [PART B: CSS ARCHITECTURE FOR LARGE APPS](#part-b-css-architecture-for-large-apps)
  - [1. CSS Methodologies](#1-css-methodologies)
  - [2. Design Tokens & CSS Custom Properties](#2-design-tokens--css-custom-properties)
  - [3. Modern CSS Features (Senior Level)](#3-modern-css-features-senior-level)
  - [4. Performance-Focused CSS](#4-performance-focused-css)
  - [5. Responsive Design Patterns](#5-responsive-design-patterns)
- [PART C: CI/CD & DEVOPS FOR NEXT.JS](#part-c-cicd--devops-for-nextjs)
  - [1. GitHub Actions — Complete Guide](#1-github-actions--complete-guide)
  - [2. Branching Strategy](#2-branching-strategy)
  - [3. Environment Management](#3-environment-management)
  - [4. Docker for Next.js](#4-docker-for-nextjs)
  - [5. Deployment Strategies](#5-deployment-strategies)
  - [6. Monitoring & Observability](#6-monitoring--observability)
- [PART D: SYSTEM DESIGN FOR NEXT.JS APPLICATIONS](#part-d-system-design-for-nextjs-applications)
  - [1. System Design Interview Framework](#1-system-design-interview-framework)
  - [2. Designing a Real-Time Dashboard (Next.js)](#2-designing-a-real-time-dashboard-nextjs)
  - [3. Designing a Multi-Tenant SaaS Application](#3-designing-a-multi-tenant-saas-application)
  - [4. Micro-Frontends with Next.js](#4-micro-frontends-with-nextjs)
  - [5. Monorepo Architecture with Turborepo](#5-monorepo-architecture-with-turborepo)
  - [6. Edge vs Serverless vs Server Architecture](#6-edge-vs-serverless-vs-server-architecture)
- [Senior Q&A Bank](#senior-qa-bank)
- [References](#references)

---

## PART A: WEB Accessibility (a11y)

### 1. Why Accessibility Matters at Senior Level
At the senior level, accessibility (a11y) is no longer just "adding alt text." It is a fundamental architecture requirement that impacts legal compliance, business reach, and engineering culture.

- **Legal Requirements:** Non-compliance with the ADA (Americans with Disabilities Act) or Section 508 can lead to high-profile lawsuits. Organizations often target WCAG (Web Content Accessibility Guidelines) 2.1 AA compliance as the baseline.
- **The 4 WCAG Principles (POUR):**
  1. **Perceivable:** Information and UI components must be presentable to users in ways they can perceive.
  2. **Operable:** User interface components and navigation must be operable (full keyboard access).
  3. **Understandable:** Information and the operation of the UI must be understandable.
  4. **Robust:** Content must be robust enough to be interpreted reliably by a wide variety of user agents, including assistive technologies (AT).
- **Business Impact:** Approximately 15% of the global population experiences some form of disability. Building accessible products directly translates to a larger, more engaged audience.
- **Senior Responsibility:** Bake a11y into the process: catching issues in design reviews, enforcing semantic code in PRs, and ensuring internal component libraries are intrinsically accessible.

> [!TIP]
> **Senior Insight:** True accessibility starts in Figma, not in VS Code. If a design relies purely on color to denote states or has poor contrast, the developer is already fighting a losing battle. Push back during design hand-offs.

### 2. Semantic HTML — The Foundation
Writing semantic HTML is the single most effective way to ensure a baseline of accessibility.

- **Correct Element Usage:** Use landmark elements (`<nav>`, `<main>`, `<aside>`, `<article>`, `<section>`, `<header>`, `<footer>`) instead of generic `<div>`s to help screen reader users navigate structurally. Heading order (`<h1>` through `<h6>`) must be strictly sequential—do not skip levels.
- **Button vs Anchor:** 
  - `<button>`: Triggers an action on the page.
  - `<a>`: Navigates to a new URL or a different section of the current page.
- **Table Accessibility:** Provide a `<caption>`. Use `<th>` with `scope="col"` or `scope="row"`.
- **Form Accessibility:** Every `<input>` must have an associated `<label>`. For grouped inputs, wrap them in a `<fieldset>` with a `<legend>`.
- **Lists:** Use `<ul>`, `<ol>`, or `<dl>` so screen readers can announce the total number of items.
- **Common Violations:** 
  - **Div Soup:** Wrapping everything in unsemantic `<div>` and `<span>`.
  - **Clickable Divs:** Adding `onClick` to a `<div>` without keyboard handlers, focus management, or ARIA roles.
  - **Wrong Heading Order:** Jumping from `<h2>` to `<h4>`.

### 3. ARIA (Accessible Rich Internet Applications)
ARIA attributes bridge the gap when native HTML cannot express complex, interactive UI patterns.

- **The ARIA Authoring Practices Guide** defines expected interactions for widgets.
- **First Rule of ARIA:** *No ARIA is better than bad ARIA.* If native HTML does the job, use native HTML.
- **Critical ARIA Patterns:**
  - `aria-label`: Provides an invisible label for an element (e.g., an icon-only button).
  - `aria-labelledby`: Points to the ID of another element that serves as the label.
  - `aria-describedby`: Points to additional descriptive text (e.g., form field errors).
  - `aria-hidden="true"`: Removes an element from the accessibility tree without visually hiding it.
  - `aria-live`: Used for dynamic content ("polite" vs "assertive").
  - `aria-expanded`: Indicates whether a collapsible element (accordion, dropdown) is open or closed.
  - `aria-selected` / `aria-checked`: Denotes state in custom tabs or toggle widgets.
  - `aria-required`, `aria-invalid`: Explicitly state form field requirements and validity.
  - `role="dialog"` + `aria-modal="true"`: Indicates a modal window that traps focus.
  - `aria-disabled="true"` vs `disabled`: `disabled` removes the element from the tab order. `aria-disabled="true"` keeps it in the tab order but announces it as disabled.

```jsx
// Conceptual — requires React/Next.js environment
// Accessible Accordion Example
import React, { useState, useId } from 'react';

// @param props { title, children }
export const Accordion = ({ title, children }) => {
  const [isOpen, setIsOpen] = useState(false);
  const contentId = useId();
  const headerId = useId();

  return (
    <div className="accordion-item">
      <h3>
        <button
          id={headerId}
          aria-expanded={isOpen}
          aria-controls={contentId}
          onClick={() => setIsOpen(!isOpen)}
          className="accordion-trigger"
        >
          {title}
          <span aria-hidden="true">{isOpen ? '−' : '+'}</span>
        </button>
      </h3>
      <div
        id={contentId}
        role="region"
        aria-labelledby={headerId}
        hidden={!isOpen}
        className="accordion-content"
      >
        {children}
      </div>
    </div>
  );
};
```

### 4. Keyboard Navigation
Every interactive element must be operable via a keyboard.

- **Tab Order:** Rely on the natural DOM order. 
  - `tabIndex="0"`: Makes a non-interactive element focusable.
  - `tabIndex="-1"`: Makes an element focusable via JavaScript but removes it from the tab order.
  - `tabIndex=">0"`: **Never use this.** It breaks natural flow.
- **Focus Management:**
  - Moving focus: When opening a modal, focus should move to the first interactive element. When closing, return to the trigger.
  - Focus trapping: Essential for modals to prevent the user from tabbing to elements behind the overlay.

```jsx
// React/JSX — requires React environment
// React useFocusTrap hook implementation
import { useEffect, useRef } from 'react';

export const useFocusTrap = (isActive) => {
  const containerRef = useRef(null);

  useEffect(() => {
    if (!isActive) return;
    const container = containerRef.current;
    if (!container) return;

    const focusableElements = container.querySelectorAll(
      'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
    );
    if (focusableElements.length === 0) return;

    const firstElement = focusableElements[0];
    const lastElement = focusableElements[focusableElements.length - 1];

    const handleKeyDown = (e) => {
      if (e.key !== 'Tab') return;
      if (e.shiftKey) {
        if (document.activeElement === firstElement) {
          lastElement.focus();
          e.preventDefault();
        }
      } else {
        if (document.activeElement === lastElement) {
          firstElement.focus();
          e.preventDefault();
        }
      }
    };

    firstElement.focus();
    container.addEventListener('keydown', handleKeyDown);
    return () => container.removeEventListener('keydown', handleKeyDown);
  }, [isActive]);

  return containerRef;
};
```

- **Skip Navigation Links:** `<a href="#main" class="skip-link">Skip to main content</a>`.
- **Visible Focus Styles:** Never set `outline: none` without providing an alternative focus style (`:focus-visible`).

### 5. Color, Contrast & Visual Design
- **WCAG Contrast Ratios:** 4.5:1 for normal text (AA), 3:1 for large text.
- **Don't Rely on Color Alone:** Use icons or text alongside color changes.
- **Respecting prefers-reduced-motion:**

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

- **Dark mode:** Use `prefers-color-scheme` to load proper themes.
- **Text Resizing:** Text should remain readable at 200% zoom without layout breakage.

### 6. Images, Icons & Media
- **Alt Text:** Decorative (`alt=""`), informative (describe content), functional (describe purpose).
- **Complex images:** Use `<figure>` and `<figcaption>`.
- **SVG accessibility:** Include `<title>`, `<desc>`, `aria-label`, and `role="img"`.
- **Icon-only buttons:** Must have an `aria-label`.
- **Video:** Require captions, transcripts, and audio descriptions.
- **next/image:** Enforces `alt` prop at compile time.

### 7. React + Next.js Accessibility Patterns
- **next/link:** Use `aria-current="page"` for active links.
- **Focus management:** Utilize `useRef` heavily to imperatively move focus.
- **Route Change Announcements:**

```jsx
// React/JSX — requires React environment
// Announcing route changes in SPAs
import { useEffect, useState } from 'react';
import { usePathname } from 'next/navigation';

export const RouteAnnouncer = () => {
  const pathname = usePathname();
  const [message, setMessage] = useState('');

  useEffect(() => {
    const timeout = setTimeout(() => setMessage(`Navigated to ${document.title}`), 500);
    return () => clearTimeout(timeout);
  }, [pathname]);

  return (
    <div aria-live="polite" aria-atomic="true" className="sr-only">
      {message}
    </div>
  );
};
```

- **Testing Tools:** `eslint-plugin-jsx-a11y`, `axe-core`, Lighthouse, VoiceOver/NVDA.

---

## PART B: CSS ARCHITECTURE FOR LARGE APPS

### 1. CSS Methodologies
- **BEM (Block Element Modifier):** `.block__element--modifier`. Good for global scoping, but verbose.
- **SMACSS:** Organizes into Base, Layout, Module, State, Theme.
- **Atomic CSS (Tailwind):** Tiny bundle, consistent system. Cons: HTML verbosity.
- **CSS-in-JS (styled-components):** Colocation, dynamic props. Cons: runtime overhead, SSR complexity.
- **CSS Modules:** Local scoping by default. Excellent integration with Next.js.
- **CSS Layers (@layer):** The modern cascade management to avoid specificity wars.

### 2. Design Tokens & CSS Custom Properties
- **Design Tokens:** The single source of truth for colors, spacing, typography.
- **CSS Custom Properties (Variables):** Used for lightweight theming without JS.

```css
:root {
  --color-primary: #0070f3;
}
[data-theme='dark'] {
  --color-primary: #3291ff;
}
```
- Can be integrated tightly with Tailwind (theme extension) and strongly typed with TypeScript tooling.

### 3. Modern CSS Features (Senior Level)
- **Container Queries:** Allows components to style based on their parent's width.
- **Grid vs Flexbox:** Grid for 2D complex layouts; Flexbox for 1D space distribution.
- **Logical Properties:** `margin-inline`, `padding-block` natively support RTL (Right-to-Left) languages.
- **CSS Subgrid:** Align nested grids to the parent's grid tracks.
- **`:has()` Selector:** The parent selector. E.g., `.card:has(img) { padding: 0; }`
- **`@layer` and `@scope`:** Ultimate control over the cascade and component boundaries.
- **`clamp()`:** Fluid typography (e.g., `font-size: clamp(1rem, 2vw, 2rem)`).

### 4. Performance-Focused CSS
- **CSS Containment:** `contain: layout style paint;` prevents layout thrashing.
- **`will-change`:** Use sparingly for known animations to promote elements to the GPU.
- **Critical CSS extraction:** Handled natively by Next.js in production builds.
- **FOUT/FOIT:** Use `font-display: swap` to ensure text is immediately visible.
- **Specificity Wars:** Avoid them using utility classes, BEM, or `@layer`.

### 5. Responsive Design Patterns
- **Mobile-first:** Define base styles for mobile, enhance via `min-width` media queries.
- **Fluid Layouts:** Using `min()`, `max()`, and `clamp()`.
- **Intrinsic Sizing:** `min-content`, `max-content`, `fit-content`.
- **CSS Grid without Media Queries:** `grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));`

---

## PART C: CI/CD & DEVOPS FOR NEXT.JS

### 1. GitHub Actions — Complete Guide
Core concepts: Workflow, Job, Step, Action, Runner, Event. Triggered by push, pull_request, etc.

```yaml
# .github/workflows/ci.yml
name: Next.js CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  lint-test-build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
      - run: npm ci
      - run: npm run lint
      - run: npm run test
      - run: npm run build

  e2e-tests:
    needs: lint-test-build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npm run test:e2e
```

### 2. Branching Strategy
- **GitFlow:** Heavy overhead, multiple branches (`develop`, `feature/*`, `release/*`).
- **GitHub Flow:** `main` + short-lived feature branches + PRs.
- **Trunk-Based Development:** Push directly to `main` frequently, hiding incomplete work behind feature flags. Great for CI/CD.

### 3. Environment Management
- Next.js `.env` hierarchy: `.env.local` (unversioned), `.env.development`, `.env.production`.
- `NEXT_PUBLIC_` exposes variables to the browser.
- **Secrets Management:** Use GitHub Secrets, Vault, or AWS SSM. Never commit secrets.
- **Feature Flags:** Allow safe deployments to production without branching logic.

### 4. Docker for Next.js
Use a Multi-stage Dockerfile taking advantage of Next.js `standalone` mode to shrink the final image.

```dockerfile
# Stage 1: deps
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

# Stage 2: builder
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# Stage 3: runner
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV production
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
EXPOSE 3000
CMD ["node", "server.js"]
```

### 5. Deployment Strategies
- **Vercel:** Automatic preview deployments, zero-config caching, edge network.
- **AWS:** Amplify vs ECS vs Lambda@Edge.
- **Rolling Deployment:** Gradually replace old instances.
- **Blue-Green:** Maintain two environments, switch load balancer traffic instantly.
- **Canary:** Route 5% traffic to new version, monitor, ramp up.

### 6. Monitoring & Observability
- **Three Pillars:** Logs, Metrics, Traces.
- **Error Tracking:** Sentry (must configure for client, edge, and node).
- **Core Web Vitals:** Vercel Analytics or Datadog RUM to track LCP, FID/INP, CLS in production.
- **Structured Logging:** Use libraries like `pino` for JSON logs.

---

## PART D: SYSTEM DESIGN FOR NEXT.JS APPLICATIONS

### 1. System Design Interview Framework
1. **Clarify Requirements:** Functional and Non-functional.
2. **Estimate Scale:** Users, QPS, Data limits.
3. **API Contracts:** REST, GraphQL, tRPC.
4. **Data Model:** Schema design.
5. **High-Level Architecture:** Diagram components.
6. **Drill into Critical Components.**
7. **Trade-offs:** Discuss bottlenecks and scaling.

### 2. Designing a Real-Time Dashboard (Next.js)
- **WebSockets:** Stateful, bi-directional, tough to scale horizontally without Redis Pub/Sub.
- **Server-Sent Events (SSE):** Uni-directional, native HTTP. Perfect for dashboards.
- **Polling:** Simple, easy to cache, often sufficient.
- **Data Fetching:** tRPC for strong typing in monorepos.

### 3. Designing a Multi-Tenant SaaS Application
- **Tenant Isolation:**
  - Database per tenant (highest isolation).
  - Schema per tenant (PostgreSQL schemas).
  - Row-level isolation (shared tables with `tenant_id` + Row Level Security).
- **URL Strategy:** `tenant.app.com` (Subdomain) vs `app.com/tenant` (Path).
- **Next.js Middleware:** Used to resolve the tenant domain and rewrite requests to internal dynamic routes.

### 4. Micro-Frontends with Next.js
- Allows multiple teams to deploy independently.
- Achieved via Webpack 5 Module Federation in Next.js.
- **Trade-offs:** Operational complexity vs team autonomy. A common alternative is a strictly governed Monorepo.

### 5. Monorepo Architecture with Turborepo
- Structure: `apps/` (Next.js apps) and `packages/` (UI kit, config, utils).
- **Turborepo Tasks:** Defines the dependency graph for `build`, `lint`, `test`.
- **Remote Caching:** Vercel Remote Cache speeds up CI dramatically by sharing build artifacts.
- Shared TS and ESLint configurations reduce duplication.

### 6. Edge vs Serverless vs Server Architecture
- **Edge (Vercel Edge/Cloudflare Workers):** No cold starts, runs close to user, no Node.js APIs. Great for auth middleware and geo-routing.
- **Serverless (Lambda/Vercel Functions):** Can suffer from cold starts. Scales to zero. Great for standard API routes and webhooks.
- **Long-running Server (ECS/EC2):** Always warm. Needed for heavy compute, persistent WebSocket servers, or cron jobs.

---

## Senior Q&A Bank

**Q1: How do you handle focus management when a React modal unmounts unexpectedly?**
*A:* A robust `useFocusTrap` must keep a ref to `document.activeElement` *before* opening. On unmount, it calls `.focus()` back to that ref, ensuring the user's keyboard context isn't lost.

**Q2: What is the difference between `aria-hidden` and `display: none`?**
*A:* `display: none` removes the element from visual layout AND the accessibility tree. `aria-hidden="true"` removes it *only* from the accessibility tree, leaving it visible visually.

**Q3: How do you prevent layout thrashing in a complex React UI?**
*A:* Use CSS `contain: layout` to restrict the scope of recalculations. Avoid reading DOM properties (like `offsetHeight`) and immediately writing to them in tight loops or without batching.

**Q4: Explain CSS Specificity and how to avoid specificity wars.**
*A:* Specificity is the rule algorithm (ID > Class > Element). To avoid wars, keep selectors flat using BEM, use utility classes, or utilize modern CSS `@layer`s to define explicit cascade precedence.

**Q5: In a GitHub Actions workflow, how do you pass data between jobs?**
*A:* You use artifacts or job outputs. For strings, set an output in Job A and reference via `needs.jobA.outputs.var`. For files, use `actions/upload-artifact` and `actions/download-artifact`.

**Q6: What is a "Cold Start" in Serverless, and how do you mitigate it in Next.js?**
*A:* A cold start occurs when scaling from zero. The cloud provider provisions a container and boots Node.js. Mitigate by keeping functions small, using Edge runtime (V8 isolates), or using provisioned concurrency.

**Q7: How do you handle database migrations in a CI/CD pipeline for zero-downtime deployments?**
*A:* Decouple DB changes from code changes. 1) Deploy additive DB changes. 2) Deploy code that writes to both but reads from old. 3) Deploy code that reads from new. 4) Drop old column.

**Q8: If designing a highly scalable Next.js app, where do you cache data?**
*A:* 1. **CDN/Edge:** Static assets, ISR pages. 2. **Next.js Data Cache:** `fetch` requests across deployments. 3. **Application State (Redis):** Heavy DB queries. 4. **Client-side:** SWR/React Query for in-browser caching during navigation.

---

## PART A (EXPANDED): CRITICAL A11Y CODE IMPLEMENTATIONS

### `useFocusTrap` Hook — Complete Implementation

Focus trapping is mandatory for accessible modals. When a modal opens, keyboard focus must be confined within it.

```jsx
// React/JSX — requires React environment
import { useEffect, useRef } from 'react';

const FOCUSABLE_SELECTORS = [
  'a[href]',
  'button:not([disabled])',
  'textarea:not([disabled])',
  'input:not([disabled])',
  'select:not([disabled])',
  '[tabindex]:not([tabindex="-1"])',
].join(', ');

export function useFocusTrap(isActive) {
  const containerRef = useRef(null);

  useEffect(() => {
    if (!isActive || !containerRef.current) return;

    const container = containerRef.current;
    const focusableElements = Array.from(
      container.querySelectorAll(FOCUSABLE_SELECTORS)
    ).filter(el => !el.closest('[hidden]'));

    if (focusableElements.length === 0) return;

    const firstFocusable = focusableElements[0];
    const lastFocusable = focusableElements[focusableElements.length - 1];

    // Move focus into the trap
    firstFocusable.focus();

    const handleKeyDown = (e) => {
      if (e.key !== 'Tab') return;

      if (e.shiftKey) {
        // Shift+Tab: going backwards
        if (document.activeElement === firstFocusable) {
          e.preventDefault();
          lastFocusable.focus(); // Wrap to last
        }
      } else {
        // Tab: going forward
        if (document.activeElement === lastFocusable) {
          e.preventDefault();
          firstFocusable.focus(); // Wrap to first
        }
      }
    };

    container.addEventListener('keydown', handleKeyDown);
    return () => container.removeEventListener('keydown', handleKeyDown);
  }, [isActive]);

  return containerRef;
}

// Accessible Modal using the hook
// @param props { isOpen, onClose, title, children }
function Modal({ isOpen, onClose, title, children }) {
  const containerRef = useFocusTrap(isOpen);
  const triggerRef = useRef(null); // Button that opened the modal

  // Return focus to trigger when modal closes
  useEffect(() => {
    if (!isOpen) {
      triggerRef.current?.focus();
    }
  }, [isOpen]);

  // Close on Escape
  useEffect(() => {
    const handleEsc = (e) => {
      if (e.key === 'Escape') onClose();
    };
    if (isOpen) document.addEventListener('keydown', handleEsc);
    return () => document.removeEventListener('keydown', handleEsc);
  }, [isOpen, onClose]);

  if (!isOpen) return null;

  return (
    <div
      role="dialog"
      aria-modal="true"
      aria-labelledby="modal-title"
      ref={containerRef}
      className="modal-overlay"
    >
      <div className="modal-content">
        <h2 id="modal-title">{title}</h2>
        {children}
        <button onClick={onClose} aria-label="Close dialog">✕</button>
      </div>
    </div>
  );
}
```

### Route Change Announcements in Next.js SPAs

Screen readers announce new pages when doing a full page load. In SPAs with client-side routing, there is **no page reload** — screen reader users get no feedback that navigation happened.

```jsx
// React/JSX — requires React environment
// components/RouteAnnouncer.jsx
'use client';

import { useEffect, useRef } from 'react';
import { usePathname } from 'next/navigation';

export function RouteAnnouncer() {
  const pathname = usePathname();
  const announcerRef = useRef(null);
  const isFirstRender = useRef(true);

  useEffect(() => {
    // Skip announcement on initial page load (server renders the title already)
    if (isFirstRender.current) {
      isFirstRender.current = false;
      return;
    }

    if (!announcerRef.current) return;

    // Get the page title for a meaningful announcement
    const pageTitle = document.title || pathname;

    // Clear first, then set — forces screen reader to re-announce
    announcerRef.current.textContent = '';

    // Small delay ensures the DOM has updated before announcement
    const timer = setTimeout(() => {
      if (announcerRef.current) {
        announcerRef.current.textContent = `Navigated to ${pageTitle}`;
      }
    }, 100);

    return () => clearTimeout(timer);
  }, [pathname]);

  return (
    <p
      ref={announcerRef}
      role="status"
      aria-live="polite"
      aria-atomic="true"
      style={{
        // Visually hidden but available to screen readers
        position: 'absolute',
        width: '1px',
        height: '1px',
        padding: '0',
        margin: '-1px',
        overflow: 'hidden',
        clip: 'rect(0,0,0,0)',
        whiteSpace: 'nowrap',
        border: '0',
      }}
    />
  );
}

// Add to app/layout.jsx
// @param props { children }
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <RouteAnnouncer />
        {children}
      </body>
    </html>
  );
}
```

---

## PART B (EXPANDED): MODERN CSS WITH CODE

### CSS Container Queries

Container queries let components respond to their **container's size**, not the viewport. This enables truly reusable components.

```css
/* Step 1: Declare a containment context */
.card-wrapper {
  container-type: inline-size; /* Track inline (horizontal) size */
  container-name: card;        /* Optional name for targeting */
}

/* Step 2: Write container queries (like media queries, but for the container) */
.card {
  display: block;   /* Default: stacked layout (narrow container) */
}

@container card (min-width: 400px) {
  .card {
    display: flex;  /* Side-by-side layout (wider container) */
    gap: 1rem;
  }

  .card__image {
    width: 200px;
    flex-shrink: 0;
  }
}

@container card (min-width: 600px) {
  .card {
    gap: 2rem;
  }

  .card__title {
    font-size: clamp(1.25rem, 3cqi, 2rem); /* cqi = container query inline unit */
  }
}
```

```jsx
// Conceptual — requires React/Next.js environment
// The SAME Card component works in a narrow sidebar AND a wide main area
// No prop drilling needed for layout changes!
function Page() {
  return (
    <>
      {/* Narrow sidebar — card renders stacked */}
      <aside className="card-wrapper" style={{ width: '250px' }}>
        <Card />
      </aside>

      {/* Wide main area — card renders side-by-side */}
      <main className="card-wrapper" style={{ width: '800px' }}>
        <Card />
      </main>
    </>
  );
}
```

### CSS `:has()` Selector — The Parent Selector

```css
/* Style a form field wrapper when its input is invalid */
.field:has(input:invalid) {
  border-color: red;
  background: #fff5f5;
}

/* Style a nav item when any child link is the current page */
nav li:has(a[aria-current="page"]) {
  font-weight: bold;
  border-left: 3px solid blue;
}

/* Show a label as optional only when input is NOT required */
.field:not(:has(input[required])) .label::after {
  content: ' (optional)';
  color: gray;
  font-size: 0.875rem;
}

/* Layout change: if a grid has more than 3 children, switch to 2-column */
.grid:has(:nth-child(4)) {
  grid-template-columns: repeat(2, 1fr);
}
```

### CSS `@layer` — Taming the Cascade

`@layer` lets you explicitly control specificity ordering. Lower layers lose to higher layers regardless of selector specificity.

```css
/* Declare layer order — later layers WIN over earlier ones */
@layer reset, base, components, utilities;

/* Each layer's styles:
   utilities > components > base > reset (regardless of selector specificity!) */

@layer reset {
  *, *::before, *::after { box-sizing: border-box; }
  body { margin: 0; }
}

@layer base {
  h1 { font-size: 2rem; color: #333; }
  a { color: blue; }
}

@layer components {
  /* A component h1 with lower specificity BUT it wins over base because
     components layer > base layer */
  .card h1 { font-size: 1.25rem; color: inherit; }
}

@layer utilities {
  /* Always wins — utility layer is highest */
  .text-red { color: red !important; } /* !important within @layer is scoped! */
}
```

```javascript
// Conceptual — requires React/Next.js environment
// In Next.js — import CSS layers in correct order in layout.jsx
import '@/styles/reset.css';      // @layer reset
import '@/styles/base.css';       // @layer base
import '@/styles/components.css'; // @layer components
import '@/styles/utilities.css';  // @layer utilities

// Or declare all in a single entry file:
// globals.css
// @import url('./reset.css') layer(reset);
// @import url('./base.css') layer(base);
```

---

## PART C (EXPANDED): FULL CI/CD IMPLEMENTATIONS

### Complete GitHub Actions Workflow for Next.js

```yaml
# .github/workflows/ci.yml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  NODE_VERSION: '20'

jobs:
  # ─────────────────────────────────────────
  # Job 1: Lint & Type Check
  # ─────────────────────────────────────────
  lint:
    name: Lint & Type Check
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run ESLint
        run: npm run lint

      - name: TypeScript type check
        run: npx tsc --noEmit

  # ─────────────────────────────────────────
  # Job 2: Unit & Integration Tests
  # ─────────────────────────────────────────
  test:
    name: Unit Tests
    runs-on: ubuntu-latest
    needs: lint  # Only run if lint passes
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run tests with coverage
        run: npm run test:ci  # vitest run --coverage

      - name: Upload coverage report
        uses: codecov/codecov-action@v4
        with:
          token: ${{ secrets.CODECOV_TOKEN }}

  # ─────────────────────────────────────────
  # Job 3: Build
  # ─────────────────────────────────────────
  build:
    name: Build
    runs-on: ubuntu-latest
    needs: test
    env:
      NEXT_PUBLIC_API_URL: ${{ vars.NEXT_PUBLIC_API_URL }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Build Next.js app
        run: npm run build

      - name: Cache build output
        uses: actions/cache@v4
        with:
          path: .next
          key: ${{ runner.os }}-nextjs-${{ github.sha }}

  # ─────────────────────────────────────────
  # Job 4: E2E Tests (Playwright)
  # ─────────────────────────────────────────
  e2e:
    name: E2E Tests
    runs-on: ubuntu-latest
    needs: build
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Restore build cache
        uses: actions/cache@v4
        with:
          path: .next
          key: ${{ runner.os }}-nextjs-${{ github.sha }}

      - name: Run E2E tests
        run: npx playwright test
        env:
          BASE_URL: http://localhost:3000

      - name: Upload Playwright report
        uses: actions/upload-artifact@v4
        if: failure()  # Only upload on failure
        with:
          name: playwright-report
          path: playwright-report/

  # ─────────────────────────────────────────
  # Job 5: Deploy (only on main branch)
  # ─────────────────────────────────────────
  deploy:
    name: Deploy to Production
    runs-on: ubuntu-latest
    needs: [build, e2e]
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    environment: production  # Requires manual approval in GitHub
    steps:
      - uses: actions/checkout@v4

      - name: Deploy to Vercel
        run: npx vercel --prod --token=${{ secrets.VERCEL_TOKEN }}
        env:
          VERCEL_ORG_ID: ${{ secrets.VERCEL_ORG_ID }}
          VERCEL_PROJECT_ID: ${{ secrets.VERCEL_PROJECT_ID }}
```

### Multi-Stage Dockerfile for Next.js

```dockerfile
# Stage 1: Install dependencies
FROM node:20-alpine AS deps
WORKDIR /app

# Copy only package files for layer caching
COPY package.json package-lock.json ./
RUN npm ci --only=production

# Stage 2: Build the application
FROM node:20-alpine AS builder
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Build args for environment variables needed at build time
ARG NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL

# Enable Next.js standalone output (copies only necessary files)
ENV NEXT_TELEMETRY_DISABLED 1
RUN npm run build

# Stage 3: Minimal production image
FROM node:20-alpine AS runner
WORKDIR /app

ENV NODE_ENV production
ENV NEXT_TELEMETRY_DISABLED 1

# Create non-root user for security
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# Copy only what's needed for runtime (standalone mode)
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs
EXPOSE 3000
ENV PORT 3000
ENV HOSTNAME "0.0.0.0"

# Run the standalone server (not `next start`)
CMD ["node", "server.js"]
```

```javascript
// next.config.js — Required for standalone Dockerfile
const config = {
  output: 'standalone', // ← Copies only needed files into .next/standalone
};
```

```yaml
# docker-compose.yml — Local development
services:
  app:
    build:
      context: .
      args:
        NEXT_PUBLIC_API_URL: http://localhost:4000
    ports:
      - '3000:3000'
    environment:
      DATABASE_URL: postgresql://postgres:password@db:5432/myapp
      REDIS_URL: redis://cache:6379
    depends_on:
      - db
      - cache

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: password
      POSTGRES_DB: myapp
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - '5432:5432'

  cache:
    image: redis:7-alpine
    ports:
      - '6379:6379'

volumes:
  postgres_data:
```

---

## PART D (EXPANDED): SSE IN NEXT.JS + TURBOREPO

### Server-Sent Events (SSE) in Next.js Route Handler

SSE provides real-time server → client streaming over a single HTTP connection. Simpler than WebSockets for one-way data flow.

```javascript
// Next.js App Router — requires Next.js project
// app/api/events/route.js

export const runtime = 'nodejs'; // Required — Edge runtime doesn't support streaming responses well
export const dynamic = 'force-dynamic'; // Prevent caching of this route

export async function GET(request) {
  const encoder = new TextEncoder();

  const stream = new ReadableStream({
    async start(controller) {
      const sendEvent = (event, data) => {
        // SSE format: event name + JSON data + double newline
        const message = `event: ${event}\ndata: ${JSON.stringify(data)}\n\n`;
        controller.enqueue(encoder.encode(message));
      };

      // Send initial connection acknowledgment
      sendEvent('connected', { timestamp: Date.now() });

      // Subscribe to real-time updates (e.g., from Redis pub/sub)
      const unsubscribe = await subscribeToUpdates((update) => {
        sendEvent('update', update);
      });

      // Handle client disconnect
      request.signal.addEventListener('abort', () => {
        unsubscribe();
        controller.close();
      });

      // Keep-alive ping every 30 seconds to prevent connection timeout
      const pingInterval = setInterval(() => {
        try {
          controller.enqueue(encoder.encode(': ping\n\n'));
        } catch {
          clearInterval(pingInterval);
        }
      }, 30_000);
    },
  });

  return new Response(stream, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache, no-transform',
      'Connection': 'keep-alive',
      'X-Accel-Buffering': 'no', // Disable Nginx buffering
    },
  });
}
```

```jsx
// React/JSX — requires React environment
// Client-side hook
import { useState, useEffect } from 'react';

function useServerSentEvents(url) {
  const [data, setData] = useState(null);
  const [status, setStatus] = useState('connecting');

  useEffect(() => {
    const eventSource = new EventSource(url);

    eventSource.addEventListener('connected', () => setStatus('connected'));

    eventSource.addEventListener('update', (e) => {
      setData(JSON.parse(e.data));
    });

    eventSource.onerror = () => {
      setStatus('error');
      eventSource.close();
    };

    return () => eventSource.close();
  }, [url]);

  return { data, status };
}
```

### Turborepo Workspace Example

```
my-company/
├── apps/
│   ├── web/          ← Next.js main app
│   ├── admin/        ← Next.js admin dashboard
│   └── docs/         ← Docusaurus documentation site
├── packages/
│   ├── ui/           ← Shared React component library
│   ├── utils/        ← Shared TypeScript utilities
│   ├── config/
│   │   ├── eslint/   ← Shared ESLint config
│   │   └── tsconfig/ ← Shared TypeScript configs
│   └── db/           ← Prisma schema + generated client
├── turbo.json
└── package.json      ← Root workspace config
```

```json
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": ["**/.env.*local"],
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],  // Build deps (packages) first
      "outputs": [".next/**", "dist/**", "!.next/cache/**"]
    },
    "test": {
      "dependsOn": ["^build"],
      "outputs": ["coverage/**"]
    },
    "lint": {
      "outputs": []
    },
    "dev": {
      "cache": false,     // Never cache dev server
      "persistent": true  // Long-running task
    }
  }
}
```

```json
// package.json (root)
{
  "name": "my-company",
  "private": true,
  "workspaces": ["apps/*", "packages/*"],
  "scripts": {
    "build": "turbo build",
    "dev": "turbo dev",
    "lint": "turbo lint",
    "test": "turbo test"
  },
  "devDependencies": {
    "turbo": "latest"
  }
}
```

```json
// apps/web/package.json
{
  "name": "web",
  "dependencies": {
    "@my-company/ui": "*",     // Reference internal packages with workspace:*
    "@my-company/utils": "*"
  }
}
```

---

## PART B (EXPANDED): CSS CUSTOM PROPERTIES & MODERN SELECTORS

### CSS Custom Properties (Variables) — Complete Architectural Guide

CSS Custom Properties are reactive, inheritable, scoped, and dynamically readable/writable by JavaScript.

```css
/* 1. Global Design System Tokens (:root scope) */
:root {
  --color-primary: #2563eb;
  --color-primary-hover: #1d4ed8;
  --color-surface: #ffffff;
  --color-text: #0f172a;
  --space-unit: 8px;
  --radius-md: 8px;
  --font-base: system-ui, -apple-system, sans-serif;
}

/* 2. Dynamic Dark Mode Theming (Zero JavaScript required!) */
@media (prefers-color-scheme: dark) {
  :root {
    --color-surface: #0f172a;
    --color-text: #f8fafc;
    --color-primary: #3b82f6;
  }
}

/* 3. Class/Attribute override for manual theme toggle */
[data-theme='dark'] {
  --color-surface: #0f172a;
  --color-text: #f8fafc;
  --color-primary: #3b82f6;
}

/* 4. Component-Level Locally Scoped Variables */
.btn {
  /* Local default values */
  --btn-bg: var(--color-primary);
  --btn-color: #ffffff;
  --btn-padding: calc(var(--space-unit) * 1.5) calc(var(--space-unit) * 3);

  background-color: var(--btn-bg);
  color: var(--btn-color);
  padding: var(--btn-padding);
  border-radius: var(--radius-md);
  border: none;
  font-family: var(--font-base);
  cursor: pointer;
}

.btn-secondary {
  --btn-bg: #e2e8f0;
  --btn-color: #1e293b;
}

.btn-danger {
  --btn-bg: #ef4444;
  --btn-color: #ffffff;
}
```

```javascript
// JavaScript Integration: Reading & Writing CSS Variables dynamically

// 1. Read computed CSS variable
const rootStyles = getComputedStyle(document.documentElement);
const primaryColor = rootStyles.getPropertyValue('--color-primary').trim();
console.log('Current primary color:', primaryColor);

// 2. Dynamically modify CSS variable from JavaScript (instant runtime theme update)
function applyBrandTheme(hexColor) {
  document.documentElement.style.setProperty('--color-primary', hexColor);
  console.log(`[Theme] Updated --color-primary to ${hexColor}`);
}

// 3. Coordinate mouse position with radial gradient spotlight
window.addEventListener('pointermove', (e) => {
  document.documentElement.style.setProperty('--cursor-x', `${e.clientX}px`);
  document.documentElement.style.setProperty('--cursor-y', `${e.clientY}px`);
});
```

### CSS `@scope` — Component Scoping Without Class Name Gymnastics

The `@scope` rule allows scoping styles to a specific DOM subtree, preventing style leakage without requiring CSS Modules or BEM conventions.

```css
/* Basic Scoped Block: only matches inside <article class="post-card"> */
@scope (.post-card) {
  h2 {
    font-size: 1.5rem;
    color: var(--color-primary);
  }

  p {
    line-height: 1.6;
    color: var(--color-text);
  }

  a {
    text-decoration: underline;
  }
}

/* Donut Scoping (Lower Boundary): styles apply inside .card EXCEPT inside .card-media */
@scope (.card) to (.card-media) {
  img {
    border-radius: 4px;
  }
  p {
    font-size: 0.95rem;
  }
}
```

---

## PART C (EXPANDED): RELEASES & VISUAL TESTING

### Changesets — Automated SemVer & Changelog in Monorepos

Changesets solves the multi-package version coordination problem in modern monorepos (pnpm/turborepo workspaces).

```bash
# 1. Initialize Changesets
pnpm add -Dw @changesets/cli
pnpm changeset init

# 2. Developer Workflow: Generate changeset after feature work
pnpm changeset
# Interactive prompt asks:
# - Which packages should be bumped? (@my-org/ui, @my-org/utils)
# - Major, Minor, or Patch? (minor)
# - Summary of change? ("Added accessible Modal and Portals")
# -> Generates a markdown file in .changeset/cool-dragons-fly.md

# 3. CI Versioning & Release Workflow
pnpm changeset version # Reads .changeset/*.md files, bumps package.json files, generates CHANGELOG.md
pnpm changeset publish # Publishes updated packages to npm registry
```

```yaml
# .github/workflows/release.yml
name: Release Packages
on:
  push:
    branches: [main]

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: pnpm install --frozen-lockfile
      - name: Create Release Pull Request or Publish to NPM
        uses: changesets/action@v1
        with:
          publish: pnpm changeset publish
          version: pnpm changeset version
          commit: 'chore(release): version packages'
          title: 'chore(release): version packages'
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

### Chromatic — Visual Regression Testing in CI/CD

Chromatic runs automated pixel-by-pixel regression testing on Storybook components across Chrome, Firefox, Safari, and Edge.

```bash
# Install Chromatic
pnpm add -D chromatic

# Run visual build against project token
pnpm chromatic --project-token=ch_project_token_here --exit-zero-on-changes
```

```yaml
# .github/workflows/chromatic.yml
name: Chromatic Visual Regression Testing
on: [push, pull_request]

jobs:
  visual-testing:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0 # Full git history required for baseline diffing
      - uses: actions/setup-node@v4
        with:
          node-version: 20
      - run: pnpm install --frozen-lockfile
      - name: Run Chromatic
        uses: chromaui/action@latest
        with:
          projectToken: ${{ secrets.CHROMATIC_PROJECT_TOKEN }}
          onlyChanged: true # Turbo mode: only tests stories touched by the PR!
          autoAcceptChanges: 'main' # Automatically accepts changes on main branch
```

---

## References
- [WCAG 2.1 Guidelines](https://www.w3.org/TR/WCAG21/)
- [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [MDN — Container Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries)
- [MDN — :has() selector](https://developer.mozilla.org/en-US/docs/Web/CSS/:has)
- [MDN — CSS @layer](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Next.js Docker Deployment](https://nextjs.org/docs/app/building-your-application/deploying#docker-image)
- [Turborepo Documentation](https://turbo.build/repo/docs)
- [Playwright Best Practices](https://playwright.dev/docs/best-practices)
- [MDN — Server-Sent Events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events)
