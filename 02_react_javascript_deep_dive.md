# ⚛️ React Deep Dive & JavaScript Core — Senior Interview Guide
> For Senior Software Engineers | React 18/19 | ES2024+ | Node.js

---

## Table of Contents

- [Part A: React Deep Dive](#part-a-react-deep-dive)
  - [1. Class Lifecycle → Hooks Mapping](#1-class-lifecycle--hooks-mapping)
  - [2. Custom Hooks — 10+ Implementations](#2-custom-hooks--10-implementations)
  - [3. Higher-Order Components (HOC)](#3-higher-order-components-hoc)
  - [4. Advanced React Patterns](#4-advanced-react-patterns)
- [Part B: JavaScript Core](#part-b-javascript-core)
  - [1. The Event Loop](#1-the-event-loop)
  - [2. process.nextTick vs setImmediate](#2-processnexttick-vs-setimmediate)
  - [3. Closures — Deep Dive & Use Cases](#3-closures--deep-dive--use-cases)
  - [4. Hoisting & Temporal Dead Zone](#4-hoisting--temporal-dead-zone)
  - [5. Polyfills — Complete Implementations](#5-polyfills--complete-implementations)
  - [6. Nested Object / Array Flatten & Utilities](#6-nested-object--array-flatten--utilities)
  - [7. Advanced JavaScript Topics](#7-advanced-javascript-topics)
- [Senior-Level Q&A](#senior-level-qa)

---

## PART A: REACT DEEP DIVE

### 1. Class Lifecycle → Hooks Mapping

> **Senior insight:** The mental model shift: class components follow lifecycle events (mount/update/unmount). Hooks follow **synchronization** — `useEffect` synchronizes side effects with the current prop/state values.

#### Complete Mapping Table

| Class Lifecycle | Hook Equivalent | Key Difference |
|---|---|---|
| `constructor` | `useState(() => ...)`, `useRef` | Lazy initializer for expensive init |
| `componentDidMount` | `useEffect(fn, [])` | Runs after paint; use `useLayoutEffect` if you need pre-paint |
| `componentDidUpdate` | `useEffect(fn, [deps])` | Also runs on mount! Use `isMounted` ref to skip first run |
| `componentWillUnmount` | `useEffect` cleanup `return` | Runs before component is removed |
| `shouldComponentUpdate` | `React.memo`, `useMemo` | `memo` compares props; `useMemo` compares values |
| `getDerivedStateFromProps` | Compute during render (no state needed) | Derive during render, not in effect |
| `getSnapshotBeforeUpdate` | `useLayoutEffect` | Runs synchronously before browser paint |
| `componentDidCatch` | ❌ **No hook equivalent** | Must use class Error Boundaries |
| `getDerivedStateFromError` | ❌ **No hook equivalent** | Must use class Error Boundaries |
| `PureComponent` | `React.memo` | Shallow prop comparison |

#### Side-by-Side Code Examples

```tsx
// ========== constructor → useState ==========
// Class
class MyComp extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
    this.expensiveData = heavyInit(); // Runs every render!
  }
}

// Hook
function MyComp() {
  const [count, setCount] = useState(0);
  const [data] = useState(() => heavyInit()); // Lazy: runs ONCE
}
```

```tsx
// ========== componentDidMount → useEffect(fn, []) ==========
// Class
componentDidMount() {
  this.subscription = subscribe(this.props.id);
}

// Hook
useEffect(() => {
  const subscription = subscribe(id);
  return () => subscription.unsubscribe(); // Cleanup included!
}, []);
```

```tsx
// ========== componentDidUpdate → useEffect(fn, [deps]) ==========
// Class
componentDidUpdate(prevProps) {
  if (prevProps.id !== this.props.id) {
    fetchData(this.props.id);
  }
}

// Hook (also runs on mount — that's usually what you want)
useEffect(() => {
  fetchData(id);
}, [id]); // Only runs when id changes

// Hook: Strictly replicate componentDidUpdate (skip mount)
const isMounted = useRef(false);
useEffect(() => {
  if (!isMounted.current) {
    isMounted.current = true;
    return; // Skip first run
  }
  fetchData(id); // Only runs on updates
}, [id]);
```

```tsx
// ========== componentWillUnmount → useEffect cleanup ==========
// Class
componentWillUnmount() {
  clearInterval(this.timer);
  document.removeEventListener('click', this.handler);
}

// Hook
useEffect(() => {
  const timer = setInterval(tick, 1000);
  document.addEventListener('click', handler);
  return () => {                           // This IS componentWillUnmount
    clearInterval(timer);
    document.removeEventListener('click', handler);
  };
}, []);
```

```tsx
// ========== shouldComponentUpdate → React.memo ==========
// Class
shouldComponentUpdate(nextProps, nextState) {
  return nextProps.value !== this.props.value; // Return true to RE-render
}

// Hook
const MyComp = React.memo(
  ({ value }) => <div>{value}</div>,
  (prevProps, nextProps) => prevProps.value === nextProps.value // Return true to SKIP
);
// ⚠️ GOTCHA: Class returns true to render; React.memo returns true to SKIP
```

```tsx
// ========== Error Boundary (class only — no hook equivalent) ==========
class ErrorBoundary extends React.Component<
  { children: React.ReactNode; fallback: React.ReactNode },
  { hasError: boolean; error: Error | null }
> {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    logErrorToService(error, info.componentStack);
  }

  render() {
    if (this.state.hasError) return this.props.fallback;
    return this.props.children;
  }
}

// Usage (wraps hooks-based components perfectly)
<ErrorBoundary fallback={<ErrorPage />}>
  <MyHooksComponent />
</ErrorBoundary>
```

---

### 2. Custom Hooks — 10+ Implementations

#### `useLocalStorage` — Persist State with Cross-Tab Sync

```tsx
import { useState, useEffect, useCallback } from 'react';

function useLocalStorage<T>(key: string, initialValue: T) {
  const readValue = useCallback((): T => {
    if (typeof window === 'undefined') return initialValue;
    try {
      const item = window.localStorage.getItem(key);
      return item ? (JSON.parse(item) as T) : initialValue;
    } catch {
      return initialValue;
    }
  }, [key, initialValue]);

  const [storedValue, setStoredValue] = useState<T>(readValue);

  const setValue = useCallback((value: T | ((val: T) => T)) => {
    try {
      const valueToStore = value instanceof Function ? value(storedValue) : value;
      setStoredValue(valueToStore);
      window.localStorage.setItem(key, JSON.stringify(valueToStore));
      // Notify other tabs/components using this key
      window.dispatchEvent(new CustomEvent('local-storage', { detail: key }));
    } catch (error) {
      console.warn(`Error setting localStorage key "${key}":`, error);
    }
  }, [key, storedValue]);

  useEffect(() => {
    const handleStorageChange = (e: StorageEvent | CustomEvent) => {
      if ((e as StorageEvent).key === key || (e as CustomEvent).detail === key) {
        setStoredValue(readValue());
      }
    };
    window.addEventListener('storage', handleStorageChange as EventListener);
    window.addEventListener('local-storage', handleStorageChange as EventListener);
    return () => {
      window.removeEventListener('storage', handleStorageChange as EventListener);
      window.removeEventListener('local-storage', handleStorageChange as EventListener);
    };
  }, [key, readValue]);

  return [storedValue, setValue] as const;
}
```

#### `useDebounce` — Debounce a Value

```tsx
import { useState, useEffect } from 'react';

function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => clearTimeout(handler); // Clears if value changes before delay
  }, [value, delay]);

  return debouncedValue;
}

// Usage
function SearchBar() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);

  useEffect(() => {
    if (debouncedQuery) searchAPI(debouncedQuery);
  }, [debouncedQuery]);

  return <input value={query} onChange={e => setQuery(e.target.value)} />;
}
```

#### `useThrottle` — Throttle a Value

```tsx
import { useState, useEffect, useRef } from 'react';

function useThrottle<T>(value: T, limit: number): T {
  const [throttledValue, setThrottledValue] = useState<T>(value);
  const lastRan = useRef<number>(Date.now());

  useEffect(() => {
    const timeSinceLast = Date.now() - lastRan.current;
    const timeUntilNext = limit - timeSinceLast;

    const handler = setTimeout(() => {
      setThrottledValue(value);
      lastRan.current = Date.now();
    }, timeUntilNext > 0 ? timeUntilNext : 0);

    return () => clearTimeout(handler);
  }, [value, limit]);

  return throttledValue;
}
```

#### `useFetch` — Data Fetching with AbortController

```tsx
import { useState, useEffect } from 'react';

type FetchState<T> = {
  data: T | null;
  loading: boolean;
  error: string | null;
};

function useFetch<T>(url: string): FetchState<T> {
  const [state, setState] = useState<FetchState<T>>({
    data: null,
    loading: true,
    error: null,
  });

  useEffect(() => {
    const controller = new AbortController();
    setState(prev => ({ ...prev, loading: true, error: null }));

    fetch(url, { signal: controller.signal })
      .then(res => {
        if (!res.ok) throw new Error(`HTTP ${res.status}: ${res.statusText}`);
        return res.json() as Promise<T>;
      })
      .then(data => setState({ data, loading: false, error: null }))
      .catch(err => {
        if (err.name !== 'AbortError') {
          setState({ data: null, loading: false, error: err.message });
        }
      });

    return () => controller.abort(); // Cleanup on unmount or URL change
  }, [url]);

  return state;
}
```

#### `useMediaQuery` — Responsive Breakpoints

```tsx
import { useState, useEffect } from 'react';

function useMediaQuery(query: string): boolean {
  const [matches, setMatches] = useState<boolean>(() => {
    if (typeof window === 'undefined') return false;
    return window.matchMedia(query).matches;
  });

  useEffect(() => {
    const mediaQuery = window.matchMedia(query);
    const handler = (e: MediaQueryListEvent) => setMatches(e.matches);

    mediaQuery.addEventListener('change', handler);
    setMatches(mediaQuery.matches); // Sync initial value

    return () => mediaQuery.removeEventListener('change', handler);
  }, [query]);

  return matches;
}

// Usage
function ResponsiveNav() {
  const isMobile = useMediaQuery('(max-width: 768px)');
  return isMobile ? <MobileNav /> : <DesktopNav />;
}
```

#### `useIntersectionObserver` — Visibility Detection

```tsx
import { useEffect, useRef, useState } from 'react';

interface UseIntersectionObserverOptions extends IntersectionObserverInit {
  freezeOnceVisible?: boolean;
}

function useIntersectionObserver(
  options: UseIntersectionObserverOptions = {}
): [React.RefObject<HTMLDivElement>, boolean] {
  const { threshold = 0, root = null, rootMargin = '0%', freezeOnceVisible = false } = options;
  const ref = useRef<HTMLDivElement>(null);
  const [isVisible, setIsVisible] = useState<boolean>(false);
  const frozen = isVisible && freezeOnceVisible;

  useEffect(() => {
    const element = ref.current;
    if (!element || frozen) return;

    const observer = new IntersectionObserver(
      ([entry]) => {
        setIsVisible(entry.isIntersecting);
      },
      { threshold, root, rootMargin }
    );

    observer.observe(element);
    return () => observer.disconnect();
  }, [threshold, root, rootMargin, frozen]);

  return [ref, isVisible];
}

// Usage: Animate on scroll
function AnimatedCard({ children }) {
  const [ref, isVisible] = useIntersectionObserver({ threshold: 0.2, freezeOnceVisible: true });

  return (
    <div
      ref={ref}
      className={`card ${isVisible ? 'animate-in' : 'opacity-0'}`}
    >
      {children}
    </div>
  );
}
```

#### `usePrevious` — Track Previous Value

```tsx
import { useRef, useEffect } from 'react';

function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T | undefined>(undefined);

  useEffect(() => {
    ref.current = value; // Update AFTER render
  }, [value]);

  return ref.current; // Returns value from PREVIOUS render
}

// Usage
function Counter() {
  const [count, setCount] = useState(0);
  const previousCount = usePrevious(count);

  return (
    <div>
      Current: {count} | Previous: {previousCount ?? 'none'}
      <button onClick={() => setCount(c => c + 1)}>+</button>
    </div>
  );
}
```

#### `useClickOutside` — Close Dropdowns/Modals

```tsx
import { useEffect, RefObject } from 'react';

function useClickOutside<T extends HTMLElement>(
  ref: RefObject<T>,
  handler: (event: MouseEvent | TouchEvent) => void
): void {
  useEffect(() => {
    const listener = (event: MouseEvent | TouchEvent) => {
      // Do nothing if clicking ref's element or descendants
      if (!ref.current || ref.current.contains(event.target as Node)) return;
      handler(event);
    };

    document.addEventListener('mousedown', listener);
    document.addEventListener('touchstart', listener);

    return () => {
      document.removeEventListener('mousedown', listener);
      document.removeEventListener('touchstart', listener);
    };
  }, [ref, handler]);
}

// Usage
function Dropdown() {
  const [open, setOpen] = useState(false);
  const ref = useRef<HTMLDivElement>(null);

  useClickOutside(ref, () => setOpen(false));

  return (
    <div ref={ref}>
      <button onClick={() => setOpen(o => !o)}>Toggle</button>
      {open && <div className="dropdown-menu">...</div>}
    </div>
  );
}
```

#### `useAsync` — Async State Machine

```tsx
import { useReducer, useCallback } from 'react';

type Status = 'idle' | 'pending' | 'success' | 'error';
type AsyncState<T> = { status: Status; data: T | null; error: Error | null };

function useAsync<T>(asyncFn: (...args: any[]) => Promise<T>) {
  const [state, dispatch] = useReducer(
    (s: AsyncState<T>, a: Partial<AsyncState<T>>) => ({ ...s, ...a }),
    { status: 'idle', data: null, error: null }
  );

  const execute = useCallback(async (...args: any[]) => {
    dispatch({ status: 'pending', error: null });
    try {
      const data = await asyncFn(...args);
      dispatch({ status: 'success', data });
      return data;
    } catch (error) {
      dispatch({ status: 'error', error: error as Error });
      throw error;
    }
  }, [asyncFn]);

  return { ...state, execute, isIdle: state.status === 'idle', isPending: state.status === 'pending' };
}

// Usage
function CreatePost() {
  const { status, execute, error } = useAsync(createPostAPI);

  return (
    <button
      onClick={() => execute({ title: 'New Post' })}
      disabled={status === 'pending'}
    >
      {status === 'pending' ? 'Creating...' : 'Create Post'}
    </button>
  );
}
```

#### `useEventListener` — Typed Generic Event Listener

```tsx
import { useEffect, useRef } from 'react';

function useEventListener<K extends keyof WindowEventMap>(
  eventName: K,
  handler: (event: WindowEventMap[K]) => void,
  element: Window | HTMLElement | null = window,
  options?: boolean | AddEventListenerOptions
): void {
  const handlerRef = useRef(handler);

  useEffect(() => {
    handlerRef.current = handler; // Always use latest handler
  }, [handler]);

  useEffect(() => {
    if (!element?.addEventListener) return;

    const wrappedHandler = (event: Event) => handlerRef.current(event as WindowEventMap[K]);

    element.addEventListener(eventName, wrappedHandler, options);
    return () => element.removeEventListener(eventName, wrappedHandler, options);
  }, [eventName, element, options]);
}

// Usage
useEventListener('keydown', (e) => {
  if (e.key === 'Escape') closeModal();
});
```

---

### 3. Higher-Order Components (HOC)

A HOC is a function that takes a component and returns a new enhanced component. They're a pattern for **reusing component logic** across the component tree.

#### HOC vs Hooks vs Render Props

| Pattern | Best For | Limitations |
|---|---|---|
| **HOC** | Tree-level composition, wrapping render output, class components | Prop drilling, display name, ref forwarding |
| **Hooks** | Stateful logic reuse, 90% of modern use cases | Can't wrap render output |
| **Render Props** | Dynamic content injection, flexible APIs | Callback hell if nested |

#### Full TypeScript `withAuth` HOC

```tsx
import React, { ComponentType } from 'react';
import { useRouter } from 'next/navigation';
import { useSession } from './useSession';

interface WithAuthOptions {
  requiredRole?: 'admin' | 'user';
  redirectTo?: string;
}

export function withAuth<P extends object>(
  WrappedComponent: ComponentType<P>,
  options: WithAuthOptions = {}
) {
  const { requiredRole, redirectTo = '/login' } = options;

  function WithAuthComponent(props: P) {
    const { session, loading } = useSession();
    const router = useRouter();

    if (loading) return <div>Loading...</div>;

    if (!session) {
      router.replace(redirectTo);
      return null;
    }

    if (requiredRole && session.user.role !== requiredRole) {
      router.replace('/unauthorized');
      return null;
    }

    return <WrappedComponent {...props} />;
  }

  // Critical: set displayName for React DevTools debugging
  WithAuthComponent.displayName = `WithAuth(${
    WrappedComponent.displayName || WrappedComponent.name || 'Component'
  })`;

  return WithAuthComponent;
}

// Usage
const AdminDashboard = withAuth(Dashboard, { requiredRole: 'admin' });
```

#### HOC Composition

```tsx
import { compose } from 'redux'; // or implement yourself

// Compose multiple HOCs (right-to-left execution)
const enhance = compose(
  withAuth,
  withLogger,
  withErrorBoundary
);

const EnhancedComponent = enhance(BaseComponent);
// Equivalent to: withAuth(withLogger(withErrorBoundary(BaseComponent)))
```

#### HOC Pitfalls

```tsx
// ❌ Ref won't reach the wrapped component
const Enhanced = withLogger(MyInput);
<Enhanced ref={inputRef} /> // ref points to HOC, not MyInput!

// ✅ Use forwardRef
function withLogger<P extends object>(WrappedComponent: ComponentType<P>) {
  const HOC = React.forwardRef<HTMLInputElement, P>((props, ref) => {
    console.log('Props:', props);
    return <WrappedComponent {...props} ref={ref} />;
  });
  HOC.displayName = `WithLogger(${WrappedComponent.displayName})`;
  return HOC;
}
```

---

### 4. Advanced React Patterns

#### React Fiber & Concurrent Mode

**React Fiber** is React's reconciliation algorithm rewrite. Key capabilities:
- **Interruptible rendering:** Fiber can pause work and come back to it
- **Priority scheduling:** High-priority updates (user input) interrupt low-priority (background data)
- **Incremental rendering:** Split work into chunks, spread across frames

```tsx
// useTransition: Mark non-urgent state updates
function SearchPage() {
  const [input, setInput] = useState('');
  const [results, setResults] = useState([]);
  const [isPending, startTransition] = useTransition();

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setInput(e.target.value); // Urgent: update input immediately
    startTransition(() => {
      setResults(searchItems(e.target.value)); // Non-urgent: can defer
    });
  };

  return (
    <>
      <input value={input} onChange={handleChange} />
      {isPending && <Spinner />}
      <ResultsList results={results} />
    </>
  );
}

// useDeferredValue: Defer an expensive computation's effect
function FilteredList({ filter }: { filter: string }) {
  const deferredFilter = useDeferredValue(filter);
  // List renders with stale filter until new filter computation is ready
  const filteredItems = useMemo(
    () => items.filter(item => item.includes(deferredFilter)),
    [deferredFilter]
  );
  return <List items={filteredItems} />;
}
```

#### Compound Components Pattern

```tsx
// Create a compound API like <Select><Select.Option/></Select>
const SelectContext = React.createContext<{
  value: string;
  onChange: (val: string) => void;
} | null>(null);

function Select({ value, onChange, children }: {
  value: string;
  onChange: (val: string) => void;
  children: React.ReactNode;
}) {
  return (
    <SelectContext.Provider value={{ value, onChange }}>
      <div className="select">{children}</div>
    </SelectContext.Provider>
  );
}

Select.Option = function Option({ value, label }: { value: string; label: string }) {
  const ctx = useContext(SelectContext);
  if (!ctx) throw new Error('Option must be used within Select');
  return (
    <div
      className={ctx.value === value ? 'selected' : ''}
      onClick={() => ctx.onChange(value)}
    >
      {label}
    </div>
  );
};

// Usage
<Select value={selected} onChange={setSelected}>
  <Select.Option value="a" label="Option A" />
  <Select.Option value="b" label="Option B" />
</Select>
```

---

## PART B: JAVASCRIPT CORE

### 1. The Event Loop

#### Architecture

```
┌─────────────────────────────────────┐
│           Call Stack                 │   ← Synchronous code executes here
└──────────────────┬──────────────────┘
                   │ When stack empties
                   ▼
┌─────────────────────────────────────┐
│        Microtask Queue               │   ← Highest priority
│  (Promise.then, queueMicrotask,      │   ← ENTIRE queue drains before next macrotask
│   MutationObserver, nextTick*)       │
└──────────────────┬──────────────────┘
                   │ When microtask queue is empty
                   ▼
┌─────────────────────────────────────┐
│        Macrotask Queue               │   ← One task at a time
│  (setTimeout, setInterval,           │
│   setImmediate, I/O callbacks)       │
└─────────────────────────────────────┘
```

#### Step-by-Step Walkthrough

```javascript
console.log('1 - Synchronous');           // Call Stack: immediate

setTimeout(() => console.log('2 - setTimeout'), 0); // Macrotask Queue

Promise.resolve()
  .then(() => console.log('3 - Promise 1')) // Microtask Queue
  .then(() => console.log('4 - Promise 2')); // Microtask Queue (queued after Promise 1 runs)

queueMicrotask(() => console.log('5 - queueMicrotask')); // Microtask Queue

console.log('6 - Synchronous');           // Call Stack: immediate

// OUTPUT: 1, 6, 3, 5, 4, 2
// Explanation:
// - Sync runs: 1, 6
// - Entire microtask queue drains: 3, then 5, then 4 (4 was queued by 3's .then)
// - One macrotask runs: 2
```

#### Advanced Interview Question

```javascript
// What does this print?
async function fetchData() {
  console.log('A');
  const result = await Promise.resolve('data'); // Suspends here
  console.log('B');  // Queued as microtask
}

console.log('1');
fetchData();
console.log('2');

// Output: 1, A, 2, B
// 'A' runs synchronously inside fetchData until the `await`
// `await` suspends fetchData and returns control to the call stack
// '2' runs synchronously
// Microtask resumes fetchData → 'B' prints
```

#### Common Gotcha: `setTimeout(fn, 0)` is NOT immediate

```javascript
setTimeout(() => console.log('not zero delay'), 0);
// Minimum delay is ~4ms in browsers (HTML spec)
// Plus it must wait for ALL synchronous code and microtasks to drain
```

---

### 2. process.nextTick vs setImmediate

> **Context:** These are Node.js-only APIs. Not available in browsers.

#### Event Loop Phases (Node.js Libuv)

```
   timers          → setTimeout, setInterval
   pending         → I/O errors from previous cycle
   idle/prepare    → internal use
   poll            → retrieve new I/O events (blocks here if nothing else)
   check           → setImmediate                 ← setImmediate fires HERE
   close callbacks → socket.on('close')

Between EVERY phase:
   process.nextTick queue drains completely first
   Then Promise microtask queue drains
```

#### Comparison

```javascript
setImmediate(() => console.log('setImmediate')); // After I/O, in check phase
process.nextTick(() => console.log('nextTick'));  // Before ANY phase, after current op

// Output: nextTick, setImmediate
```

#### process.nextTick Starvation

```javascript
// ❌ DANGER: Recursive nextTick STARVES the event loop
// No I/O can be processed while this runs!
function recursiveNextTick() {
  process.nextTick(() => {
    recursiveNextTick(); // Prevents event loop from ever advancing
  });
}

// ✅ Safe alternative: use setImmediate for recursive work
function safeRecursion(items, callback) {
  if (items.length === 0) return callback();
  setImmediate(() => {
    processItem(items.shift());
    safeRecursion(items, callback); // Yields to I/O between iterations
  });
}
```

#### When to Use Each

| Use Case | API |
|---|---|
| Emit event to user callback before I/O | `process.nextTick` |
| Ensure callback runs after current I/O | `setImmediate` |
| Recursive background processing | `setImmediate` (to avoid starvation) |

---

### 3. Closures — Deep Dive & Use Cases

#### Definition

A **closure** is a function combined with its lexical environment — the scope in which it was defined. It "closes over" variables from its outer scope even when executed outside that scope.

```javascript
function outer() {
  let count = 0; // Closed-over variable

  function inner() {
    count++; // Accesses outer scope variable
    return count;
  }

  return inner; // Returns the closure
}

const counter = outer(); // outer() is done, but count lives on
counter(); // 1
counter(); // 2 — count is still accessible!
```

#### Use Case 1: Data Privacy (Module Pattern)

```javascript
const BankAccount = (() => {
  let balance = 0; // Private — not accessible from outside

  return {
    deposit(amount) { balance += amount; },
    withdraw(amount) {
      if (amount > balance) throw new Error('Insufficient funds');
      balance -= amount;
    },
    getBalance() { return balance; }
  };
})();

BankAccount.deposit(100);
console.log(BankAccount.balance); // undefined — truly private!
console.log(BankAccount.getBalance()); // 100
```

#### Use Case 2: Memoization

```javascript
function memoize<T extends (...args: any[]) => any>(fn: T): T {
  const cache = new Map<string, ReturnType<T>>();

  return ((...args: Parameters<T>) => {
    const key = JSON.stringify(args);
    if (cache.has(key)) {
      console.log('Cache hit!');
      return cache.get(key);
    }
    const result = fn(...args);
    cache.set(key, result);
    return result;
  }) as T;
}

const expensiveFib = memoize((n: number): number => {
  if (n <= 1) return n;
  return expensiveFib(n - 1) + expensiveFib(n - 2);
});
```

#### Use Case 3: `once()` — Run Only Once

```javascript
function once<T extends (...args: any[]) => any>(fn: T): T {
  let called = false;
  let result: ReturnType<T>;

  return ((...args: Parameters<T>) => {
    if (!called) {
      called = true;
      result = fn(...args);
    }
    return result;
  }) as T;
}

const initialize = once(() => {
  console.log('Initialized!');
  return { db: connect() };
});

initialize(); // Initialized! Returns { db: ... }
initialize(); // Returns same { db: ... } without re-running
```

#### Use Case 4: Currying

```javascript
function curry<T>(fn: (...args: any[]) => T) {
  return function curried(...args: any[]): any {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return function(...moreArgs: any[]) {
      return curried.apply(this, args.concat(moreArgs));
    };
  };
}

const add = curry((a: number, b: number, c: number) => a + b + c);
const add5 = add(5);       // Partially applied
const add5and3 = add5(3);  // More partial application
add5and3(2); // 10
```

#### The Classic Loop Bug

```javascript
// ❌ BUG: var leaks out of loop scope — all callbacks share same `i`
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100); // Prints 3, 3, 3
}

// ✅ FIX 1: Use let (block-scoped — new `i` per iteration)
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100); // Prints 0, 1, 2
}

// ✅ FIX 2: IIFE closure (captures current value)
for (var i = 0; i < 3; i++) {
  ((j) => setTimeout(() => console.log(j), 100))(i);
}
```

---

### 4. Hoisting & Temporal Dead Zone

#### `var` Hoisting (Declaration Only)

```javascript
console.log(x); // undefined (not ReferenceError!)
var x = 5;
console.log(x); // 5

// What JS actually sees:
var x; // Declaration hoisted to top of function/file
console.log(x); // undefined
x = 5; // Assignment stays in place
console.log(x); // 5
```

#### Function Declaration (Fully Hoisted)

```javascript
greet(); // "Hello!" — works! Function is fully hoisted

function greet() {
  console.log("Hello!");
}

// ❌ Function expression — NOT hoisted
sayBye(); // TypeError: sayBye is not a function
var sayBye = function() { console.log("Bye!"); };
```

#### `let` / `const` — Temporal Dead Zone (TDZ)

```javascript
// ❌ ReferenceError: Cannot access 'x' before initialization
console.log(x);
let x = 5; // TDZ: from start of scope to this line

// The variable IS hoisted (the engine knows it exists), but
// it's NOT initialized until the declaration line executes.
// Accessing it in this window → ReferenceError
```

#### Hoisting Priority

```javascript
// Function declarations beat var declarations
var foo = 'bar';
function foo() { return 'function'; }
console.log(typeof foo); // 'string' — assignment (line 1) wins over declaration

// But BEFORE assignment runs:
// Function declaration is hoisted first, then var declaration is hoisted
// (var doesn't overwrite function since function comes first in hoisting order)
```

---

### 5. Polyfills — Complete Implementations

#### `Array.prototype.map`

```javascript
Array.prototype.myMap = function(callback, thisArg) {
  if (this == null) throw new TypeError('this is null or not defined');
  if (typeof callback !== 'function') throw new TypeError(callback + ' is not a function');

  const result = new Array(this.length);
  for (let i = 0; i < this.length; i++) {
    if (i in this) { // Skip holes in sparse arrays
      result[i] = callback.call(thisArg, this[i], i, this);
    }
  }
  return result;
};
```

#### `Array.prototype.reduce`

```javascript
Array.prototype.myReduce = function(callback, initialValue) {
  if (this == null) throw new TypeError('this is null');
  if (typeof callback !== 'function') throw new TypeError('callback is not a function');

  let accumulator = initialValue;
  let startIndex = 0;

  if (arguments.length < 2) { // No initialValue provided
    if (this.length === 0) throw new TypeError('Reduce of empty array with no initial value');
    accumulator = this[0];
    startIndex = 1;
  }

  for (let i = startIndex; i < this.length; i++) {
    if (i in this) {
      accumulator = callback(accumulator, this[i], i, this);
    }
  }
  return accumulator;
};
```

#### `Array.prototype.flat`

```javascript
Array.prototype.myFlat = function(depth = 1) {
  function flatHelper(arr, currentDepth) {
    return arr.reduce((acc, item) => {
      if (Array.isArray(item) && currentDepth > 0) {
        acc.push(...flatHelper(item, currentDepth - 1));
      } else {
        acc.push(item);
      }
      return acc;
    }, []);
  }
  return flatHelper(this, depth);
};

// Test
[1, [2, [3, [4]]]].myFlat(Infinity); // [1, 2, 3, 4]
[1, [2, [3, [4]]]].myFlat(2);        // [1, 2, 3, [4]]
```

#### `Function.prototype.call`

```javascript
Function.prototype.myCall = function(context, ...args) {
  context = context ?? globalThis; // Handle null/undefined
  const uniqueKey = Symbol(); // Prevent property collision
  context[uniqueKey] = this;
  const result = context[uniqueKey](...args);
  delete context[uniqueKey];
  return result;
};
```

#### `Function.prototype.apply`

```javascript
Function.prototype.myApply = function(context, argsArray = []) {
  context = context ?? globalThis;
  const uniqueKey = Symbol();
  context[uniqueKey] = this;
  const result = context[uniqueKey](...argsArray);
  delete context[uniqueKey];
  return result;
};
```

#### `Function.prototype.bind`

```javascript
Function.prototype.myBind = function(context, ...boundArgs) {
  const fn = this; // Reference to the original function

  function Bound(...callArgs) {
    // Handle: if called as a constructor (new Bound()), `this` should be the new object
    const isNewCall = this instanceof Bound;
    return fn.apply(isNewCall ? this : context, [...boundArgs, ...callArgs]);
  }

  // Preserve prototype chain for `instanceof` checks
  Bound.prototype = Object.create(fn.prototype);
  return Bound;
};

// Test
function greet(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}
const boundGreet = greet.myBind({ name: 'Alice' }, 'Hello');
boundGreet('!'); // "Hello, Alice!"
```

#### `Promise.all`

```javascript
Promise.myAll = function(promises) {
  return new Promise((resolve, reject) => {
    if (promises.length === 0) return resolve([]);

    const results = new Array(promises.length);
    let completedCount = 0;

    promises.forEach((promise, index) => {
      Promise.resolve(promise) // Handle non-Promise values
        .then(value => {
          results[index] = value;
          completedCount++;
          if (completedCount === promises.length) resolve(results);
        })
        .catch(reject); // First rejection wins
    });
  });
};
```

#### `Promise.allSettled`

```javascript
Promise.myAllSettled = function(promises) {
  return Promise.myAll(
    promises.map(promise =>
      Promise.resolve(promise)
        .then(value => ({ status: 'fulfilled', value }))
        .catch(reason => ({ status: 'rejected', reason }))
    )
  );
};
```

#### `Promise.race`

```javascript
Promise.myRace = function(promises) {
  return new Promise((resolve, reject) => {
    promises.forEach(promise => {
      Promise.resolve(promise).then(resolve).catch(reject);
      // First to settle (resolve OR reject) wins
    });
  });
};
```

---

### 6. Nested Object / Array Flatten & Utilities

#### Flatten Nested Arrays

```javascript
// Method 1: Recursive
function flattenArray(arr, depth = Infinity) {
  return arr.reduce((acc, item) => {
    if (Array.isArray(item) && depth > 0) {
      acc.push(...flattenArray(item, depth - 1));
    } else {
      acc.push(item);
    }
    return acc;
  }, []);
}

// Method 2: Iterative (stack-based — avoids call stack overflow for deeply nested)
function flattenIterative(arr) {
  const stack = [...arr];
  const result = [];
  while (stack.length) {
    const item = stack.pop();
    if (Array.isArray(item)) {
      stack.push(...item); // Push items back to process
    } else {
      result.unshift(item); // Maintain order
    }
  }
  return result;
}
```

#### Flatten Nested Objects (dot notation)

```javascript
function flattenObject(obj: Record<string, any>, prefix = ''): Record<string, any> {
  return Object.keys(obj).reduce((acc, key) => {
    const fullKey = prefix ? `${prefix}.${key}` : key;
    const value = obj[key];

    if (value !== null && typeof value === 'object' && !Array.isArray(value)) {
      Object.assign(acc, flattenObject(value, fullKey));
    } else {
      acc[fullKey] = value;
    }
    return acc;
  }, {} as Record<string, any>);
}

// flattenObject({ a: { b: { c: 1 }, d: 2 }, e: [3, 4] })
// → { 'a.b.c': 1, 'a.d': 2, 'e': [3, 4] }
```

#### Deep Clone (Handles Circular References)

```javascript
function deepClone<T>(obj: T, visited = new WeakMap()): T {
  if (obj === null || typeof obj !== 'object') return obj;
  if (obj instanceof Date) return new Date(obj.getTime()) as any;
  if (obj instanceof RegExp) return new RegExp(obj) as any;

  if (visited.has(obj as object)) return visited.get(obj as object); // Circular ref

  const clone: any = Array.isArray(obj) ? [] : Object.create(Object.getPrototypeOf(obj));
  visited.set(obj as object, clone);

  for (const key of Reflect.ownKeys(obj as object)) {
    clone[key] = deepClone((obj as any)[key], visited);
  }
  return clone;
}
```

#### `groupBy` Implementation

```javascript
function groupBy<T, K extends string | number | symbol>(
  array: T[],
  keyFn: (item: T) => K
): Record<K, T[]> {
  return array.reduce((groups, item) => {
    const key = keyFn(item);
    if (!groups[key]) groups[key] = [];
    groups[key].push(item);
    return groups;
  }, {} as Record<K, T[]>);
}

// groupBy([{name: 'Alice', dept: 'Eng'}, {name: 'Bob', dept: 'Eng'}, {name: 'Carol', dept: 'PM'}], x => x.dept)
// → { Eng: [Alice, Bob], PM: [Carol] }
```

#### `deepEqual` Implementation

```javascript
function deepEqual(a: any, b: any): boolean {
  if (a === b) return true;
  if (a === null || b === null) return false;
  if (typeof a !== typeof b) return false;
  if (typeof a !== 'object') return false;

  if (Array.isArray(a) !== Array.isArray(b)) return false;

  const keysA = Object.keys(a);
  const keysB = Object.keys(b);

  if (keysA.length !== keysB.length) return false;

  return keysA.every(key => deepEqual(a[key], b[key]));
}
```

---

### 7. Advanced JavaScript Topics

#### Prototypal Inheritance

```javascript
// Every object has [[Prototype]] (internal link to another object)
const animal = {
  speak() { return `${this.name} speaks`; }
};

const dog = Object.create(animal); // dog.__proto__ === animal
dog.name = 'Rex';
dog.speak(); // "Rex speaks" — found via prototype chain

// Classes are syntactic sugar over prototypes
class Animal {
  speak() { return `${this.name} speaks`; }
}
class Dog extends Animal {
  bark() { return 'Woof!'; }
}
// Dog.prototype.__proto__ === Animal.prototype
```

#### `this` Binding Rules

```javascript
// 1. Implicit: the object before the dot
const obj = { name: 'obj', greet() { return this.name; } };
obj.greet(); // "obj"

// 2. Explicit: call/apply/bind
function greet() { return this.name; }
greet.call({ name: 'Alice' }); // "Alice"

// 3. new binding: newly created object
function Person(name) { this.name = name; }
const p = new Person('Bob');
p.name; // "Bob"

// 4. Arrow functions: inherit this from enclosing lexical scope
const timer = {
  name: 'timer',
  start() {
    setTimeout(() => console.log(this.name), 1000); // "timer" — arrow inherits
  }
};
```

#### WeakMap & WeakSet

```javascript
// WeakMap keys must be objects — they don't prevent GC
const privateData = new WeakMap();

class Person {
  constructor(name: string) {
    privateData.set(this, { name }); // Private data attached to instance
  }
  getName() {
    return privateData.get(this)?.name;
  }
}

// When person instance is GC'd, WeakMap entry is automatically cleaned up
// Unlike Map, which would keep the entry alive!
```

#### Generator Functions

```javascript
function* range(start: number, end: number, step = 1) {
  for (let i = start; i < end; i += step) {
    yield i; // Pauses execution and returns value
  }
}

// Lazy — generates values on demand (great for large sequences)
for (const n of range(0, 1000000)) {
  if (n > 5) break; // Only 6 values ever generated!
  console.log(n);
}

// Infinite sequences
function* fibonacci() {
  let [a, b] = [0, 1];
  while (true) {
    yield a;
    [a, b] = [b, a + b];
  }
}
```

---

## Senior-Level Q&A

**Q: Explain why `useEffect` is NOT the same as `componentDidMount + componentDidUpdate + componentWillUnmount`.**

> **A:** `useEffect` is conceptually different — it's about *synchronization*, not lifecycle events. The lifecycle mental model says "when mount happens, do X." The effect mental model says "keep this side effect synchronized with these values." A single `useEffect` handles all three lifecycle phases, but can also run more granularly than lifecycle methods (once per specific dependency change). Also, in strict mode/concurrent React, `useEffect` cleanup + re-run behavior can happen more than in the class equivalent.

---

**Q: What is the Temporal Dead Zone and why does it exist?**

> **A:** The TDZ is the period between when a `let`/`const` variable is hoisted (the engine knows it exists) and when its declaration line is executed (it gets initialized). During this window, accessing the variable throws a ReferenceError. It exists by design — `var`'s silent `undefined` initialization was a source of many bugs. TDZ forces you to declare variables before using them, catching errors at the right place. The engine *does* hoist `let`/`const` (they appear in the scope's symbol table), but deliberately doesn't initialize them, unlike `var`.

---

**Q: Implement a `pipe` function that composes functions left-to-right.**

```javascript
const pipe = (...fns) => (x) => fns.reduce((v, f) => f(v), x);

const process = pipe(
  x => x * 2,      // 10
  x => x + 1,      // 11
  x => x.toString() // "11"
);
process(5); // "11"
```

---

**Q: When should you use a HOC vs a custom hook vs Render Props?**

> **A:** Use a **custom hook** (90% of cases) when you need to share stateful logic or side effects — it's the cleanest, most composable solution. Use a **HOC** when you need to wrap the component's *render output* (not just logic), need to work with class components, or need to conditionally render the component entirely (like `withAuth` redirecting). Use **Render Props** when you need maximum flexibility in how the consumer uses the shared data — useful for third-party library APIs but largely superseded by hooks in most cases.

---

**Q: How does `Promise.all` differ from `Promise.allSettled`?**

> **A:** `Promise.all` **short-circuits on the first rejection** — if any promise rejects, the whole thing rejects immediately (though remaining promises still execute). Use it when all results are required and failure of any means failure of all. `Promise.allSettled` **waits for all promises** to complete (resolve or reject) and returns an array of objects with `{ status: 'fulfilled', value }` or `{ status: 'rejected', reason }`. Use it when you need to handle partial successes — for example, making multiple API calls where some might fail, and you want to process whatever succeeded.
