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

```tsx
// Accessible Accordion Example
import React, { useState, useId } from 'react';

type AccordionProps = {
  title: string;
  children: React.ReactNode;
};

export const Accordion = ({ title, children }: AccordionProps) => {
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

```tsx
// React useFocusTrap hook implementation
import { useEffect, useRef, RefObject } from 'react';

export const useFocusTrap = (isActive: boolean): RefObject<HTMLDivElement> => {
  const containerRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    if (!isActive) return;
    const container = containerRef.current;
    if (!container) return;

    const focusableElements = container.querySelectorAll<HTMLElement>(
      'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
    );
    if (focusableElements.length === 0) return;

    const firstElement = focusableElements[0];
    const lastElement = focusableElements[focusableElements.length - 1];

    const handleKeyDown = (e: KeyboardEvent) => {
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

```tsx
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

## References
- [W3C ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/)
- [Web Content Accessibility Guidelines (WCAG) 2.1](https://www.w3.org/TR/WCAG21/)
- [Next.js Documentation: Accessibility](https://nextjs.org/docs/app/building-your-application/routing/pages-and-layouts)
- [MDN Web Docs: CSS Container Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Container_Queries)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Next.js Docker Deployment](https://nextjs.org/docs/app/building-your-application/deploying#docker-image)
