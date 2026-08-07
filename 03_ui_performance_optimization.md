# ⚡ UI Performance Optimization — Senior Interview Guide
> React | Next.js | Senior Software Engineer Level

---

## Table of Contents

- [Part A: React/UI Performance Optimization](#part-a-reactui-performance-optimization)
  - [1. Memoization](#1-memoization)
  - [2. Lazy Loading](#2-lazy-loading)
  - [3. Code Splitting](#3-code-splitting)
  - [4. Debounce & Throttle](#4-debounce--throttle)
  - [5. AbortController to Cancel API Calls](#5-abortcontroller-to-cancel-api-calls)
  - [6. Virtual Lists / Pagination](#6-virtual-lists--pagination)
  - [7. Additional UI Performance Topics](#7-additional-ui-performance-topics)
- [Senior-Level Q&A](#senior-level-qa)

> **Node.js/Backend Performance** (Event Loop, Memory Management, API Response Optimization, Clustering, Worker Threads) has been moved to **[🏗️ Doc 05 — Backend Performance & Database](./05_backend_performance_database.md)** where it belongs alongside scaling, load balancing, and SQL optimization.

---

## PART A: REACT/UI PERFORMANCE OPTIMIZATION

### 1. Memoization

#### React.memo

`React.memo` is a higher-order component that prevents a component from re-rendering if its props haven't changed. It uses **shallow equality comparison** (`Object.is`) by default.

**When it helps:** A component receives primitive props or stable reference props, and rendering is expensive.

**When it doesn't:** When a component receives unstable references (a newly created object or inline arrow function on every parent render). The memoization check itself has a cost — applying it to cheap components that frequently get new props is counterproductive.

```jsx
// React — requires React environment
// ❌ React.memo is useless here — onClick is a NEW function every render
const Parent = () => {
  const [count, setCount] = useState(0);
  const onClick = () => console.log('Clicked'); // New ref every render

  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>Count: {count}</button>
      <ExpensiveChild onClick={onClick} /> {/* Breaks memo */}
    </div>
  );
};

// ✅ Correct: Stabilize the reference
const ExpensiveChild = React.memo(({ onClick }) => {
  console.log('ExpensiveChild rendered'); // Should only render once
  return <button onClick={onClick}>Heavy Child</button>;
});

const Parent = () => {
  const [count, setCount] = useState(0);
  const onClick = useCallback(() => console.log('Clicked'), []); // Stable ref

  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>Count: {count}</button>
      <ExpensiveChild onClick={onClick} /> {/* Will NOT re-render */}
    </div>
  );
};
```

#### useMemo & useCallback

- **`useMemo`**: Caches the **result** of a calculation between renders.
- **`useCallback`**: Caches a **function definition** (`≡ useMemo(() => fn, deps)`).

```javascript
// React — requires React environment
// useMemo — expensive computation
const sortedList = useMemo(
  () => items.sort((a, b) => b.value - a.value),
  [items] // Only re-sort when items changes
);

// useCallback — stable function reference
const handleSubmit = useCallback(
  async (data) => {
    await submitForm(data, userId);
  },
  [userId] // Recreate only when userId changes
);
```

**Common Misuse (Premature Optimization):** Wrapping *every* value in `useMemo`/`useCallback` adds overhead. The dependency array allocation, equality check, and closure still consume memory.

#### The React Compiler (React 19)

The React Compiler (formerly React Forget) automatically memoizes values and functions during compilation — making manual `useMemo`, `useCallback`, and `React.memo` largely unnecessary.

```jsx
// React — requires React environment
// Before React Compiler
const ExpensiveComponent = React.memo(({ data }) => {
  const processed = useMemo(() => heavyProcess(data), [data]);
  const handleClick = useCallback(() => submit(processed), [processed]);
  return <div onClick={handleClick}>{processed}</div>;
});

// After React Compiler — identical performance, ZERO boilerplate
function ExpensiveComponent({ data }) {
  const processed = heavyProcess(data); // Compiler automatically memoizes
  const handleClick = () => submit(processed);
  return <div onClick={handleClick}>{processed}</div>;
}
```

#### Memoization in Plain JavaScript (Interview Implementation)

```javascript
function memoize(fn) {
  const cache = new Map();
  return function(...args) {
    const key = JSON.stringify(args);
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

// Usage
const expensiveFn = memoize((n) => {
  console.log('Computing...');
  return n * 2;
});

console.log(expensiveFn(5)); // Output: Computing... 
 10
console.log(expensiveFn(5)); // Output: 10 (cached)
```

#### Senior Decision Framework: When to Add Memoization

1. Is the component rendering **noticeably slow**? Profile it first with React DevTools.
2. Is an **expensive calculation** blocking the main thread? → `useMemo`
3. Is an **unstable reference** breaking a child's `React.memo`? → `useCallback`/`useMemo`
4. Is an **unstable reference** causing excessive `useEffect` runs? → Stabilize it.

Otherwise: **skip it**.

---

### 2. Lazy Loading

#### React.lazy + Suspense

```jsx
// React — requires React environment
import React, { Suspense } from 'react';

const HeavyChart = React.lazy(() => import('./HeavyChart'));
const PDFViewer = React.lazy(() => import('./PDFViewer'));

function Dashboard() {
  return (
    <div>
      <Suspense fallback={<ChartSkeleton />}>
        <HeavyChart />
      </Suspense>
      <Suspense fallback={<PDFSkeleton />}>
        <PDFViewer />
      </Suspense>
    </div>
  );
}
```

#### next/dynamic (Next.js)

```jsx
// Next.js — requires Next.js environment
import dynamic from 'next/dynamic';

// Disable SSR for browser-only libraries (e.g., heavy charting)
const ClientOnlyMap = dynamic(() => import('./Map'), {
  ssr: false,
  loading: () => <MapSkeleton />,
});

// With named export
const Modal = dynamic(
  () => import('./Modal').then(mod => mod.Modal),
  { ssr: false }
);
```

#### Image Lazy Loading

```jsx
// Next.js — requires Next.js environment
// ✅ next/image: auto-lazy, auto-WebP/AVIF, prevents CLS
import Image from 'next/image';

// Below the fold → lazy-load (default)
<Image src="/product.jpg" alt="Product" width={400} height={300} />

// Above the fold LCP image → NEVER lazy-load
<Image src="/hero.jpg" alt="Hero" width={1200} height={600} priority />
```

#### Preloading Strategies

```html
<!-- Preload: force browser to download critical resource immediately -->
<link rel="preload" href="/fonts/Inter.woff2" as="font" crossorigin>

<!-- Prefetch: hint browser to download during idle time for future navigation -->
<link rel="prefetch" href="/dashboard/bundle.js">
```

> **Senior insight:** Never apply `loading="lazy"` or use lazy components for LCP (Largest Contentful Paint) elements. This will tank your Lighthouse score.

---

### 3. Code Splitting

Code splitting breaks your bundle into smaller chunks, reducing the initial JavaScript payload and improving **Time to Interactive (TTI)**.

#### Route-Based Splitting (Automatic in Next.js)

Each route in Next.js is automatically a separate chunk. No config needed.

#### Component-Based Splitting

```javascript
// Next.js — requires Next.js environment
// Only load the PDF export library when user clicks Export
const handleExport = async () => {
  const { jsPDF } = await import('jspdf'); // Dynamic import on demand
  const doc = new jsPDF();
  doc.text('Export content', 10, 10);
  doc.save('report.pdf');
};

// Or for components
const HeavyEditor = dynamic(() => import('./RichTextEditor'), {
  loading: () => <EditorSkeleton />,
});
```

#### Tree Shaking & The Barrel File Anti-Pattern

Tree shaking removes unused code from bundles. **Barrel files** (`index.ts` exporting multiple modules) can accidentally defeat it:

```javascript
// ❌ Barrel file anti-pattern
// components/index.ts — exports EVERYTHING
export { Button } from './Button';     // 2KB
export { DataTable } from './DataTable'; // 150KB!
export { Modal } from './Modal';       // 30KB

// When you import only Button...
import { Button } from '@/components'; // Might still pull in DataTable (150KB)!

// ✅ Better: Direct imports
import { Button } from '@/components/Button'; // Only 2KB
```

**Fix:** Ensure your library has `"sideEffects": false` in `package.json`, or use direct imports.

#### Bundle Analysis

```bash
# Install
npm install --save-dev @next/bundle-analyzer

# next.config.ts
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
});
module.exports = withBundleAnalyzer({});

# Run
ANALYZE=true npm run build
```

Look for: duplicated packages, `moment.js` (use `date-fns`), unnecessarily large vendor chunks.

#### Prefetching for Instant Navigation

```jsx
// Next.js — requires Next.js environment
import Link from 'next/link';

// Next.js automatically prefetches in-viewport links during idle time
<Link href="/dashboard" prefetch={true}>Go to Dashboard</Link>

// Programmatic prefetch on hover
const router = useRouter();
<button onMouseEnter={() => router.prefetch('/checkout')}>
  Checkout
</button>
```

---

### 4. Debounce & Throttle

#### Core Difference

| | Debounce | Throttle |
|---|---|---|
| **Metaphor** | "Wait until it stops" | "Limit the frequency" |
| **Fires when** | After quiet period ends | At most once per interval |
| **Use case** | Search input, form auto-save | Scroll handler, resize, mousemove |

#### Implement Debounce from Scratch

```javascript
function debounce(func, wait, { leading = false, trailing = true } = {}) {
  let timeout;
  let lastCallTime;

  return function executedFunction(...args) {
    const isInvokeImmediately = leading && !timeout;

    clearTimeout(timeout);

    if (isInvokeImmediately) {
      func.apply(this, args);
    }

    timeout = setTimeout(() => {
      if (trailing && !isInvokeImmediately) {
        func.apply(this, args);
      }
      timeout = null;
    }, wait);
  };
}

// Usage
const searchAPI = (query) => console.log(`Searching for: ${query}`);
const debouncedSearch = debounce(searchAPI, 300);

debouncedSearch('a');
debouncedSearch('ab');
debouncedSearch('abc'); // Only 'abc' will be logged after 300ms
```

#### Implement Throttle from Scratch

```javascript
function throttle(func, limit) {
  let lastRan;
  let throttleTimeout;

  return function(...args) {
    const now = Date.now();

    if (!lastRan) {
      func.apply(this, args);
      lastRan = now;
    } else {
      clearTimeout(throttleTimeout);
      throttleTimeout = setTimeout(() => {
        if (now - lastRan >= limit) {
          func.apply(this, args);
          lastRan = now;
        }
      }, limit - (now - lastRan));
    }
  };
}

// Usage
const handleScroll = () => console.log('Scroll event processed at', new Date().toISOString());
const throttledScroll = throttle(handleScroll, 1000);

throttledScroll(); // Fires immediately
throttledScroll(); // Ignored
setTimeout(throttledScroll, 1200); // Fires after 1.2s
```

#### React Custom Hooks

```jsx
// React — requires React environment
// useDebounce — debounce a value (not a function)
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    // Cleanup: cancel timer if value changes before delay expires
    return () => clearTimeout(handler);
  }, [value, delay]);

  return debouncedValue;
}

// Usage
function SearchInput() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    if (debouncedQuery) {
      searchAPI(debouncedQuery); // Only fires 300ms after typing stops
    }
  }, [debouncedQuery]);

  return <input onChange={e => setQuery(e.target.value)} />;
}

// useThrottle — throttle a callback
function useThrottle(callback, limit) {
  const lastRan = useRef(0);
  const timeoutRef = useRef();

  return useCallback(
    (...args) => {
      const now = Date.now();
      if (now - lastRan.current >= limit) {
        callback(...args);
        lastRan.current = now;
      } else {
        clearTimeout(timeoutRef.current);
        timeoutRef.current = setTimeout(() => {
          callback(...args);
          lastRan.current = Date.now();
        }, limit - (now - lastRan.current));
      }
    },
    [callback, limit]
  );
}
```

> **Senior insight:** Always clean up debounced/throttled functions in `useEffect`. Forgetting the cleanup in a search component leads to state updates on unmounted components.

---

### 5. AbortController to Cancel API Calls

#### Why Cancellation Matters

Without cancellation:
1. **Race conditions:** User types "A" → "AB". Request "A" resolves after "AB" → wrong data shown.
2. **Memory leaks:** Unmounted component tries to `setState` after async resolves → React warning.
3. **Wasted bandwidth:** Old requests continue consuming server resources.

#### AbortController API

```javascript
const controller = new AbortController();
const signal = controller.signal;

fetch('https://jsonplaceholder.typicode.com/posts/1', { signal })
  .then(res => res.json())
  .then(data => console.log('Success:', data))
  .catch(err => {
    if (err.name === 'AbortError') {
      console.log('Fetch was intentionally cancelled');
      return;
    }
    console.error('Unexpected error:', err);
  });

// Cancel the request:
controller.abort();
```

#### Cancel on Component Unmount (useEffect Cleanup)

```jsx
// React — requires React environment
useEffect(() => {
  const controller = new AbortController();

  async function fetchData() {
    try {
      const res = await fetch(`/api/search?q=${query}`, {
        signal: controller.signal
      });
      const data = await res.json();
      setResults(data); // Only reaches here if component is still mounted
    } catch (err) {
      if (err.name !== 'AbortError') {
        setError(err.message); // Only show real errors
      }
    }
  }

  fetchData();

  // Cleanup runs on unmount OR before the effect runs again
  return () => controller.abort();
}, [query]); // Re-runs when query changes, aborting the previous request
```

#### Cancel Superseded Requests (Search Input Race Condition)

```jsx
// React — requires React environment
function useSearch(query) {
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    if (!query.trim()) {
      setResults([]);
      return;
    }

    const controller = new AbortController();
    setLoading(true);

    fetch(`/api/search?q=${query}`, { signal: controller.signal })
      .then(r => r.json())
      .then(data => {
        setResults(data);
        setLoading(false);
      })
      .catch(err => {
        if (err.name !== 'AbortError') {
          setLoading(false);
        }
        // AbortError: previous request was cancelled — don't update state
      });

    // This cleanup cancels the in-flight request when query changes
    return () => controller.abort();
  }, [query]);

  return { results, loading };
}
```

#### AbortSignal.timeout (Modern API)

```javascript
// Automatically cancels if request takes more than 5 seconds
fetch('https://jsonplaceholder.typicode.com/posts', {
  signal: AbortSignal.timeout(5000)
}).then(res => console.log('Timeout request finished'));

// Combine timeout with manual abort
const controller = new AbortController();
const timeoutSignal = AbortSignal.timeout(5000);
const combinedSignal = AbortSignal.any([controller.signal, timeoutSignal]);

fetch('https://jsonplaceholder.typicode.com/posts', { signal: combinedSignal })
  .then(res => console.log('Combined signal request finished'))
  .catch(err => console.error('Request failed or aborted:', err.name));
```

#### Using AbortController with Axios

```jsx
// React — requires React environment
import axios from 'axios';

useEffect(() => {
  const controller = new AbortController();

  axios.get('/api/data', {
    signal: controller.signal
  }).then(response => {
    setData(response.data);
  }).catch(err => {
    if (!axios.isCancel(err)) {
      setError(err.message);
    }
  });

  return () => controller.abort();
}, []);
```

---

### 6. Virtual Lists / Pagination

#### Why DOM Size Matters

10,000 rendered DOM nodes causes:
- **Layout thrashing:** Browser recalculates positions for every scroll
- **Excessive paint:** GPU must repaint all visible nodes
- **Memory pressure:** Each DOM node is a JavaScript object

#### Windowing/Virtualization Concept

Only render the DOM nodes **currently visible** in the viewport plus a small buffer. As the user scrolls, reuse or swap DOM node contents.

#### react-window Implementation

```jsx
// React — requires React environment
import { FixedSizeList, VariableSizeList } from 'react-window';

// @param users { name, avatar }
const UserList = ({ users }) => {
  const Row = ({ index, style }) => (
    <div style={style} className="row">
      <Avatar src={users[index].avatar} />
      <span>{users[index].name}</span>
    </div>
  );

  return (
    <FixedSizeList
      height={600}        // Viewport height
      itemCount={users.length}
      itemSize={72}       // Row height in px
      width="100%"
    >
      {Row}
    </FixedSizeList>
  );
};
```

#### Infinite Scroll with IntersectionObserver

```jsx
// React — requires React environment
function useInfiniteScroll(callback) {
  const observerRef = useRef(null);
  const sentinelRef = useCallback((node) => {
    if (observerRef.current) observerRef.current.disconnect();
    if (!node) return;

    observerRef.current = new IntersectionObserver(
      entries => {
        if (entries[0].isIntersecting) callback();
      },
      { threshold: 0.1 }
    );
    observerRef.current.observe(node);
  }, [callback]);

  return sentinelRef;
}

function PostsFeed() {
  const [posts, setPosts] = useState([]);
  const [cursor, setCursor] = useState(null);

  const loadMore = useCallback(async () => {
    const newPosts = await fetchPosts({ after: cursor });
    setPosts(prev => [...prev, ...newPosts.items]);
    setCursor(newPosts.nextCursor);
  }, [cursor]);

  const sentinelRef = useInfiniteScroll(loadMore);

  return (
    <div>
      {posts.map(post => <PostCard key={post.id} post={post} />)}
      <div ref={sentinelRef} /> {/* Trigger when this enters viewport */}
    </div>
  );
}
```

#### Cursor-Based vs Offset-Based Pagination

| Aspect | Offset (`page=2&limit=10`) | Cursor (`after=xyz&limit=10`) |
|---|---|---|
| **DB performance** | Degrades at high offsets (scans skipped rows) | O(1) — uses index |
| **Data consistency** | Duplicate/missing items if data changes | Consistent regardless |
| **Random access** | ✅ "Jump to page 50" | ❌ Must traverse |
| **Best for** | Small datasets, page numbers in URL | Infinite scroll, large datasets |

#### Optimistic UI (Instant Feedback)

```jsx
// React — requires React environment
'use client';
import { useOptimistic } from 'react';

// @param initialComments { id, text, status }
function CommentSection({ initialComments }) {
  const [optimisticComments, addOptimisticComment] = useOptimistic(
    initialComments,
    (state, newComment) => [...state, newComment]
  );

  async function handleAddComment(formData) {
    const text = formData.get('text');
    const tempComment = { id: crypto.randomUUID(), text, status: 'sending' };

    addOptimisticComment(tempComment); // Update UI immediately

    await createComment(text); // Server Action — fires in background
    // If it fails, React automatically rolls back the optimistic update
  }

  return (
    <form action={handleAddComment}>
      {optimisticComments.map(c => (
        <div key={c.id} className={c.status === 'sending' ? 'opacity-50' : ''}>
          {c.text}
        </div>
      ))}
      <input name="text" />
      <button type="submit">Comment</button>
    </form>
  );
}
```

---

### 7. Additional UI Performance Topics

#### Web Workers for Heavy Computation

```jsx
// React — requires React environment
// worker.js
self.onmessage = (e) => {
  const { data } = e;
  const result = processLargeDataset(data); // CPU-intensive task
  self.postMessage(result);
};

// Component.jsx
const workerRef = useRef();

useEffect(() => {
  workerRef.current = new Worker(new URL('./worker.js', import.meta.url));
  workerRef.current.onmessage = (e) => setResult(e.data);
  return () => workerRef.current?.terminate();
}, []);

const processData = (data) => {
  workerRef.current?.postMessage(data); // Non-blocking!
};
```

#### requestAnimationFrame for Smooth Animations

```javascript
// Conceptual — requires browser environment
// ❌ Causes layout thrashing
function animate() {
  element.style.left = (element.offsetLeft + 1) + 'px'; // Read + write!
  setTimeout(animate, 16);
}

// ✅ Sync with browser refresh rate (usually 60fps)
let position = 0;
function animate() {
  position += 1;
  element.style.transform = `translateX(${position}px)`; // write only
  requestAnimationFrame(animate);
}
requestAnimationFrame(animate);
```

#### Layout Thrashing Prevention

```javascript
// Conceptual — requires browser environment
// ❌ Thrashing: alternating reads and writes force synchronous reflow
elements.forEach(el => {
  const height = el.offsetHeight; // READ — forces reflow
  el.style.height = height + 10 + 'px'; // WRITE
});

// ✅ Batch: all reads first, then all writes
const heights = elements.map(el => el.offsetHeight); // READ phase
heights.forEach((height, i) => {
  elements[i].style.height = height + 10 + 'px'; // WRITE phase
});
```

#### CSS Containment & will-change

```css
/* Isolate layout calculation for this element and its subtree */
.card {
  contain: layout style; /* Tells browser this is isolated */
}

/* Hint browser to create a GPU layer for animated element */
.animated-element {
  will-change: transform; /* Use sparingly — creates GPU layers */
}
```

#### Service Worker Caching Strategies

```javascript
// Conceptual — requires browser environment
// sw.js — Cache First for static assets
self.addEventListener('fetch', event => {
  if (event.request.destination === 'image') {
    event.respondWith(
      caches.match(event.request).then(cached => {
        return cached || fetch(event.request).then(response => {
          const cache = caches.open('v1');
          cache.then(c => c.put(event.request, response.clone()));
          return response;
        });
      })
    );
  }
});
```

| Strategy | Description | Use For |
|---|---|---|
| **Cache First** | Cache → Network | Static assets (images, CSS) |
| **Network First** | Network → Cache fallback | API responses |
| **Stale-While-Revalidate** | Cache now, update in background | Dynamic content with tolerable staleness |

---

const config = {
  compress: true, // Default, uses gzip
};
```

#### ETag & Conditional Requests

```javascript
// Server sends ETag with response
res.setHeader('ETag', 'W/"abc123"');
res.setHeader('Cache-Control', 'max-age=0, must-revalidate');

// Client sends If-None-Match on subsequent request
if (req.headers['if-none-match'] === currentETag) {
  res.sendStatus(304); // 304 Not Modified — empty body, saves bandwidth!
  return;
}
// Otherwise send full response with new ETag
```

---

## Senior-Level Q&A

**Q: In React, if I have a huge list rendering slowly, should I use `React.memo` on the list items or virtualize the list?**

> **A:** Virtualize. `React.memo` only helps if items are *re-rendering unnecessarily*. If the problem is *initial mount* or scroll lag from 10,000 DOM nodes, `React.memo` does nothing — the browser layout/paint bottleneck remains. Virtualization solves the root cause by rendering only ~20 visible rows.

---

**Q: A search input with debounce seems to reset and immediately fire on every keystroke. What's wrong?**

> **A:** The `debounce` function is likely being **recreated on every render**. If you call `debounce(searchFn, 300)` directly inside a component, a new debounce instance (with its own timer) is created each render. Wrap it in `useCallback` or use a `useDebounce` hook with `useRef` to persist the timer across renders.

---

**Q: Explain the difference between Web Workers, Worker Threads, and the cluster module.**

> **A:** **Web Workers** (browser) run scripts in background threads, communicating via `postMessage`. No DOM access. **Worker Threads** (Node.js) run JavaScript in a separate thread within the same process — they can share memory via `SharedArrayBuffer`, ideal for CPU-bound tasks like image processing. **Cluster** (Node.js) forks the entire Node process — each worker is a separate OS process with its own memory space, sharing the same port via the OS load balancer. Cluster is for horizontal scaling across CPU cores; Worker Threads are for parallelizing heavy operations within a single server.

---

**Q: How do you identify a memory leak in a production Node.js app?**

> **A:** Monitor process memory metrics (Datadog, Prometheus). A "sawtooth" pattern that trends upward without returning to baseline indicates a leak. To isolate: (1) Enable `--inspect`, (2) Take a heap snapshot at baseline, (3) Trigger the suspected leak scenario, (4) Take another heap snapshot. Compare in Chrome DevTools > Memory > Comparison to see which objects are accumulating and follow the retaining paths to find what's holding references.

---

**Q: What is the problem with `OFFSET` pagination at scale, and how does cursor pagination solve it?**

> **A:** `OFFSET 100000 LIMIT 10` forces PostgreSQL to **read and discard** 100,000 rows before returning your 10 — it cannot skip to the offset without reading. Performance degrades linearly. Cursor pagination uses `WHERE id > :lastSeenId ORDER BY id LIMIT 10`, which traverses the B-Tree index to find `lastSeenId` and reads the next 10 — constant time regardless of depth. The trade-off: cursor pagination doesn't support jumping to arbitrary page numbers.

---

**Q: What does `will-change: transform` do and when should you NOT use it?**

> **A:** It hints to the browser to create a **composite layer** (GPU layer) for the element, allowing transforms and opacity changes to happen on the GPU without triggering layout or paint. This is great for animated elements. However, each GPU layer consumes **GPU memory**. Applying `will-change` to many elements simultaneously (like all list items) will exhaust GPU memory, causing jank instead of preventing it. Only apply it to actively animating elements, and remove it after the animation completes.
