# 📚 Senior Next.js Engineer — Interview Prep Library
> **Single Source of Truth** | React 18/19 | Next.js 14/15 | Node.js | PostgreSQL | ES2024+

---

## 🗂️ Document Registry

| # | Document | Topics | Size |
|---|---|---|---|
| 00 | [00_index.md](./00_index.md) | This file — Master Index & Study Guide | — |
| 01 | [nextjs_senior_interview_prep.md](./nextjs_senior_interview_prep.md) | Next.js 14/15+ deep dive — App Router, RSC, caching, auth, middleware, Server Actions | ~58KB |
| 02 | [02_react_javascript_deep_dive.md](./02_react_javascript_deep_dive.md) | React internals, custom hooks (10+), HOCs, Event Loop, closures, polyfills, JS patterns | ~42KB |
| 03 | [03_ui_performance_optimization.md](./03_ui_performance_optimization.md) | Memoization, lazy loading, code splitting, debounce/throttle, AbortController, virtual lists | ~30KB |
| 04 | [04_security_complete.md](./04_security_complete.md) | XSS, CSRF, iFrame protection, rate limiting, httpOnly cookies, SQL injection, CORS | ~39KB |
| 05 | [05_backend_performance_database.md](./05_backend_performance_database.md) | Scaling, load balancers, caching, BullMQ, EXPLAIN ANALYZE, indexing, N+1, materialized views | ~40KB |
| 06 | [06_typescript_design_patterns.md](./06_typescript_design_patterns.md) | TypeScript (type vs interface, generics, utility types, advanced patterns), SOLID, Design Patterns, Testing | ~20KB |
| 07 | [07_accessibility_css_cicd_system_design.md](./07_accessibility_css_cicd_system_design.md) | Web Accessibility (a11y/WCAG), CSS Architecture, GitHub Actions CI/CD, System Design for Next.js | ~25KB |

**Total preparation material: ~295KB of senior-level technical content across 8 documents**

---

## 🎯 Quick Reference: Topic → Document

### Next.js Specific
| Topic | Document |
|---|---|
| App Router vs Pages Router | [01 — Next.js Prep](./nextjs_senior_interview_prep.md) |
| React Server Components (RSC) | [01 — Next.js Prep](./nextjs_senior_interview_prep.md) |
| Server Actions | [01 — Next.js Prep](./nextjs_senior_interview_prep.md) |
| 4-Layer Caching (Request Memo, Data Cache, Full Route, Router) | [01 — Next.js Prep](./nextjs_senior_interview_prep.md) |
| Middleware capabilities & limitations | [01 — Next.js Prep](./nextjs_senior_interview_prep.md) |
| next/image, next/font optimization | [01 — Next.js Prep](./nextjs_senior_interview_prep.md) |
| Streaming with Suspense | [01 — Next.js Prep](./nextjs_senior_interview_prep.md) |
| Static vs Dynamic rendering | [01 — Next.js Prep](./nextjs_senior_interview_prep.md) |
| Route Handlers | [01 — Next.js Prep](./nextjs_senior_interview_prep.md) |
| `generateStaticParams`, `generateMetadata` | [01 — Next.js Prep](./nextjs_senior_interview_prep.md) |

### React Deep Dive
| Topic | Document |
|---|---|
| Class lifecycle → Hooks mapping (ALL methods) | [02 — React & JS](./02_react_javascript_deep_dive.md) |
| Custom hooks (useLocalStorage, useFetch, useAsync, etc.) | [02 — React & JS](./02_react_javascript_deep_dive.md) |
| Higher-Order Components (HOC), withAuth pattern | [02 — React & JS](./02_react_javascript_deep_dive.md) |
| React Fiber, Concurrent Mode, useTransition | [02 — React & JS](./02_react_javascript_deep_dive.md) |
| Compound Components pattern | [02 — React & JS](./02_react_javascript_deep_dive.md) |
| Context API vs Zustand vs Redux | [02 — React & JS](./02_react_javascript_deep_dive.md) |
| Error Boundaries | [02 — React & JS](./02_react_javascript_deep_dive.md) |

### JavaScript Core
| Topic | Document |
|---|---|
| Event Loop (call stack, macrotasks, microtasks) | [02 — React & JS](./02_react_javascript_deep_dive.md) |
| process.nextTick vs setImmediate | [02 — React & JS](./02_react_javascript_deep_dive.md) |
| Closures (memoize, once, curry, module pattern) | [02 — React & JS](./02_react_javascript_deep_dive.md) |
| Hoisting & Temporal Dead Zone | [02 — React & JS](./02_react_javascript_deep_dive.md) |
| Polyfills (map, reduce, bind, Promise.all, etc.) | [02 — React & JS](./02_react_javascript_deep_dive.md) |
| Deep clone, flatten, groupBy, deepEqual | [02 — React & JS](./02_react_javascript_deep_dive.md) |
| Prototypal inheritance, `this` binding | [02 — React & JS](./02_react_javascript_deep_dive.md) |
| WeakMap/WeakSet, Generators | [02 — React & JS](./02_react_javascript_deep_dive.md) |

### Performance Optimization
| Topic | Document |
|---|---|
| React.memo, useMemo, useCallback — when to use | [03 — Performance](./03_ui_performance_optimization.md) |
| React Compiler (React 19 auto-memoization) | [03 — Performance](./03_ui_performance_optimization.md) |
| Lazy loading (React.lazy, next/dynamic, next/image) | [03 — Performance](./03_ui_performance_optimization.md) |
| Code splitting, tree shaking, barrel file anti-pattern | [03 — Performance](./03_ui_performance_optimization.md) |
| Debounce & Throttle (implementations + hooks) | [03 — Performance](./03_ui_performance_optimization.md) |
| AbortController — race condition prevention | [03 — Performance](./03_ui_performance_optimization.md) |
| Virtual lists (react-window, TanStack Virtual) | [03 — Performance](./03_ui_performance_optimization.md) |
| Cursor vs Offset pagination | [03 — Performance](./03_ui_performance_optimization.md) & [05 — Backend](./05_backend_performance_database.md) |
| Optimistic UI with useOptimistic | [03 — Performance](./03_ui_performance_optimization.md) |
| Web Workers, requestAnimationFrame | [03 — Performance](./03_ui_performance_optimization.md) |
| Node.js Event Loop blocking, Worker Threads | [03 — Performance](./03_ui_performance_optimization.md) & [05 — Backend](./05_backend_performance_database.md) |

### Security
| Topic | Document |
|---|---|
| XSS types (Stored, Reflected, DOM-based) | [04 — Security](./04_security_complete.md) |
| DOMPurify, innerHTML vs textContent | [04 — Security](./04_security_complete.md) |
| Content Security Policy (CSP) | [04 — Security](./04_security_complete.md) |
| iFrame protection, clickjacking, X-Frame-Options | [04 — Security](./04_security_complete.md) |
| CSRF, SameSite cookies, Double-Submit pattern | [04 — Security](./04_security_complete.md) |
| httpOnly cookies vs localStorage (JWT storage) | [04 — Security](./04_security_complete.md) |
| Rate limiting algorithms (Token Bucket, Sliding Window) | [04 — Security](./04_security_complete.md) |
| Zod validation (client + server) | [04 — Security](./04_security_complete.md) |
| SQL Injection, parameterized queries, Prisma safety | [04 — Security](./04_security_complete.md) |
| CORS configuration in Next.js | [04 — Security](./04_security_complete.md) |
| Timing attack prevention | [04 — Security](./04_security_complete.md) |
| SSRF, Path Traversal, Mass Assignment | [04 — Security](./04_security_complete.md) |
| Security headers (Helmet.js, Next.js config) | [04 — Security](./04_security_complete.md) |
| Access Token + Refresh Token rotation pattern | [04 — Security](./04_security_complete.md) |

### Backend & Database
| Topic | Document |
|---|---|
| Horizontal vs Vertical scaling | [05 — Backend](./05_backend_performance_database.md) |
| Load balancer algorithms (all 7) | [05 — Backend](./05_backend_performance_database.md) |
| Layer 4 vs Layer 7 load balancing | [05 — Backend](./05_backend_performance_database.md) |
| Blue-Green deployments | [05 — Backend](./05_backend_performance_database.md) |
| Caching (Cache-Aside, Write-Through, Write-Behind) | [05 — Backend](./05_backend_performance_database.md) |
| Cache Stampede / Thundering Herd solutions | [05 — Backend](./05_backend_performance_database.md) |
| Redis distributed caching | [05 — Backend](./05_backend_performance_database.md) |
| PgBouncer connection pooling | [05 — Backend](./05_backend_performance_database.md) |
| BullMQ message queues, Dead Letter Queues | [05 — Backend](./05_backend_performance_database.md) |
| EXPLAIN ANALYZE — node types, reading output | [05 — Backend](./05_backend_performance_database.md) |
| B-Tree, GIN, partial, covering, expression indexes | [05 — Backend](./05_backend_performance_database.md) |
| N+1 problem & DataLoader pattern | [05 — Backend](./05_backend_performance_database.md) |
| SARGable predicates | [05 — Backend](./05_backend_performance_database.md) |
| Materialized Views (REFRESH CONCURRENTLY) | [05 — Backend](./05_backend_performance_database.md) |
| pg_stat_statements, pg_stat_user_tables | [05 — Backend](./05_backend_performance_database.md) |
| UUID vs BIGSERIAL primary keys | [05 — Backend](./05_backend_performance_database.md) |
| Node.js cluster module, PM2 | [05 — Backend](./05_backend_performance_database.md) |

---

## 📅 Recommended 4-Week Study Schedule

### Week 1 — Next.js Foundation (Your Newest Technology)
**Goal:** Deeply understand what makes Next.js *different* from plain React

| Day | Focus | Document |
|---|---|---|
| Mon | App Router file conventions, layouts, `use client`/`use server` | [01](./nextjs_senior_interview_prep.md) |
| Tue | React Server Components — mental model, capabilities, limitations | [01](./nextjs_senior_interview_prep.md) |
| Wed | 4-layer caching model — memorize the diagram | [01](./nextjs_senior_interview_prep.md) |
| Thu | Server Actions — auth pattern, validation, error handling | [01](./nextjs_senior_interview_prep.md) |
| Fri | Middleware, streaming, Next.js 15 changes | [01](./nextjs_senior_interview_prep.md) |
| Sat | Write code: Build a mini app demonstrating RSC + Server Actions + Suspense | — |
| Sun | Review + rest | — |

### Week 2 — React & JavaScript Mastery
**Goal:** Solidify your React experience and fill JS fundamentals gaps

| Day | Focus | Document |
|---|---|---|
| Mon | Class lifecycle → Hooks mapping (with code) | [02](./02_react_javascript_deep_dive.md) |
| Tue | Build 5 custom hooks from scratch without looking | [02](./02_react_javascript_deep_dive.md) |
| Wed | JavaScript Event Loop — trace through code snippets | [02](./02_react_javascript_deep_dive.md) |
| Thu | Closures — implement memoize, once, curry from scratch | [02](./02_react_javascript_deep_dive.md) |
| Fri | Polyfills — implement bind, Promise.all, reduce | [02](./02_react_javascript_deep_dive.md) |
| Sat | HOC pattern with TypeScript + deepClone + flattenObject | [02](./02_react_javascript_deep_dive.md) |
| Sun | Review + rest | — |

### Week 3 — Performance & Security
**Goal:** Know the senior-level performance patterns and security mindset

| Day | Focus | Document |
|---|---|---|
| Mon | Memoization decision framework + React Compiler | [03](./03_ui_performance_optimization.md) |
| Tue | AbortController + race conditions + useFetch hook | [03](./03_ui_performance_optimization.md) |
| Wed | Code splitting + tree shaking + bundle analyzer | [03](./03_ui_performance_optimization.md) |
| Thu | XSS types + DOMPurify + CSP + CSRF | [04](./04_security_complete.md) |
| Fri | Rate limiting algorithms + httpOnly cookies + JWT pattern | [04](./04_security_complete.md) |
| Sat | Security headers + CORS + SQL injection prevention | [04](./04_security_complete.md) |
| Sun | Review + rest | — |

### Week 4 — Backend/Database & Mock Interviews
**Goal:** Complete the system design picture + practice out loud

| Day | Focus | Document |
|---|---|---|
| Mon | Load balancer algorithms + horizontal scaling patterns | [05](./05_backend_performance_database.md) |
| Tue | Caching strategies + Cache Stampede + Redis patterns | [05](./05_backend_performance_database.md) |
| Wed | EXPLAIN ANALYZE → run on a real database! | [05](./05_backend_performance_database.md) |
| Thu | N+1 problem + DataLoader + index types | [05](./05_backend_performance_database.md) |
| Fri | Materialized Views + cursor pagination + BullMQ | [05](./05_backend_performance_database.md) |
| Sat | **Mock interview day** — explain everything out loud | All |
| Sun | Rest + light review of Q&A sections | All |

---

## 🔑 Senior-Level Filter Questions (High-Frequency)

These questions separate senior candidates from mid-level. Know ALL of these deeply:

### Next.js
1. **"Explain the 4 layers of Next.js caching and when each is invalidated."**
   > Request Memoization (per request, deduplicates), Data Cache (persistent, invalidated via `revalidatePath`/`revalidateTag`), Full Route Cache (built at `next build`, opt-out with `dynamic = 'force-dynamic'`), Router Cache (client-side, 30s/5min TTL)

2. **"What CAN'T you do in a Server Component? What CAN'T you do in a Client Component?"**
   > RSC cannot: `useState`, `useEffect`, browser APIs, event listeners. Client Components cannot: async/await at component level, access DB directly, keep secrets safe

3. **"Why is Next.js middleware NOT a complete security layer?"**
   > Runs at the Edge on a subset of the Node.js runtime. Cannot be trusted as the sole security check — must validate in Server Components AND Server Actions.

### React
4. **"What's the difference between useEffect cleanup and componentWillUnmount?"**
5. **"Why is Error Boundary impossible to implement with hooks?"**
6. **"When would you choose a HOC over a custom hook?"**

### JavaScript
7. **"Explain the Temporal Dead Zone."**
8. **"What does the Event Loop do between each macrotask?"**
   > Drains the ENTIRE microtask queue (Promise.then, queueMicrotask)

9. **"Why does `for (var i = 0; i < 3; i++) setTimeout(() => console.log(i))` print 3,3,3?"**

### Performance
10. **"When does React.memo NOT help performance?"**
    > When props are object/array/function literals (unstable references break shallow equality)

11. **"What is a barrel file and why can it hurt performance?"**
12. **"Explain Cache Stampede and your solution."**

### Database
13. **"Why is OFFSET pagination slow at scale? How does cursor pagination fix it?"**
14. **"What is the Leftmost Prefix Rule for composite indexes?"**
15. **"Explain the N+1 problem and how DataLoader solves it in GraphQL."**

---

## ✅ Final Interview Readiness Checklist

Before walking into the interview, confirm you can:

**Next.js**
- [ ] Draw the 4-layer caching model from memory
- [ ] Explain the "use client" boundary with examples
- [ ] Implement a Server Action with auth + Zod validation
- [ ] Explain streaming with Suspense

**React**
- [ ] Map ALL class lifecycle methods to hook equivalents
- [ ] Build `useFetch` with AbortController from scratch
- [ ] Explain React Fiber and why it matters for UX
- [ ] Implement `withAuth` HOC in TypeScript

**JavaScript**
- [ ] Trace the Event Loop through a complex Promise/setTimeout snippet
- [ ] Implement `bind`, `curry`, and `memoize` from scratch
- [ ] Explain the Temporal Dead Zone
- [ ] Implement `Promise.all` from scratch

**Performance**
- [ ] Give the decision framework for when to use `React.memo`
- [ ] Explain debounce vs throttle with use cases
- [ ] Describe AbortController use cases
- [ ] Explain virtual list windowing

**Security**
- [ ] Explain the 3 types of XSS and defenses for each
- [ ] Describe the access + refresh token rotation pattern
- [ ] Explain CSRF and SameSite cookie defense
- [ ] Implement rate limiting algorithm selection rationale

**Backend / Database**
- [ ] Compare all major load balancer algorithms with trade-offs
- [ ] Read and diagnose an EXPLAIN ANALYZE output
- [ ] Explain Cache Stampede and its solutions
- [ ] Describe N+1 problem and DataLoader batching
- [ ] Explain cursor vs offset pagination

---

## 📖 External References

| Topic | Resource |
|---|---|
| Next.js Official Docs | https://nextjs.org/docs |
| React Server Components RFC | https://github.com/reactjs/rfcs/pull/188 |
| React Fiber Architecture | https://github.com/acdlite/react-fiber-architecture |
| PostgreSQL EXPLAIN | https://www.postgresql.org/docs/current/sql-explain.html |
| pg_trgm Extension | https://www.postgresql.org/docs/current/pgtrgm.html |
| DataLoader on GitHub | https://github.com/graphql/dataloader |
| OWASP Top 10 | https://owasp.org/www-project-top-ten/ |
| BullMQ Documentation | https://docs.bullmq.io/ |
| Web.dev Performance | https://web.dev/performance/ |
| MDN AbortController | https://developer.mozilla.org/en-US/docs/Web/API/AbortController |
