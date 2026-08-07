# 🔷 TypeScript, SOLID Principles & Design Patterns — Senior Interview Guide
> TypeScript 5+ | React | Next.js | Senior Software Engineer Level

## Table of Contents
- [PART A: TYPESCRIPT DEEP DIVE](#part-a-typescript-deep-dive)
  - [1. type vs interface — Complete Comparison](#1-type-vs-interface--complete-comparison)
  - [2. Union Types (|) and Intersection Types (&)](#2-union-types--and-intersection-types-)
  - [3. Generics — Complete Guide](#3-generics--complete-guide)
  - [4. Advanced TypeScript Patterns](#4-advanced-typescript-patterns)
  - [5. TypeScript with React — Senior Patterns](#5-typescript-with-react--senior-patterns)
- [PART B: SOLID PRINCIPLES](#part-b-solid-principles)
  - [S — Single Responsibility Principle](#s--single-responsibility-principle)
  - [O — Open/Closed Principle](#o--openclosed-principle)
  - [L — Liskov Substitution Principle](#l--liskov-substitution-principle)
  - [I — Interface Segregation Principle](#i--interface-segregation-principle)
  - [D — Dependency Inversion Principle](#d--dependency-inversion-principle)
- [PART C: DESIGN PATTERNS IN REACT/NEXT.JS](#part-c-design-patterns-in-reactnextjs)
  - [1. Creational Patterns](#1-creational-patterns)
  - [2. Structural Patterns](#2-structural-patterns)
  - [3. Behavioral Patterns](#3-behavioral-patterns)
- [PART D: TESTING](#part-d-testing-jestvitest--react-testing-library--playwright)
  - [1. Unit Testing Philosophy](#1-unit-testing-philosophy)
  - [2. Jest/Vitest Fundamentals](#2-jestvitest-fundamentals)
  - [3. React Testing Library (RTL)](#3-react-testing-library-rtl)
  - [4. Mocking in Next.js Tests](#4-mocking-in-nextjs-tests)
  - [5. E2E Testing with Playwright](#5-e2e-testing-with-playwright)
  - [6. Testing Patterns & Anti-Patterns](#6-testing-patterns--anti-patterns)
- [SENIOR Q&A BANK](#senior-qa-bank)
- [References](#references)

---

## PART A: TYPESCRIPT DEEP DIVE

### 1. type vs interface — Complete Comparison

At a senior level, you must understand the subtle differences in the compiler's handling of `type` vs `interface`.

**Key Difference: Open vs Closed**
Interfaces are "open" and participate in **declaration merging**. Types are "closed" and cannot be modified after declaration.

```typescript
// Declaration Merging (Interfaces)
interface Window {
  myCustomProp: string;
}
interface Window {
  anotherProp: number;
}
// Window now has both myCustomProp and anotherProp.

// Types cannot be merged
type User = { name: string };
// type User = { age: number }; // ❌ Error: Duplicate identifier 'User'
```

**When to prefer interface:**
- Defining shapes of Objects and Classes.
- Defining public API contracts (allows library consumers to augment declarations).
- When extending multiple other objects (`interface A extends B, C`).

**When to prefer type:**
- Union types (`type Status = 'idle' | 'loading' | 'error'`).
- Intersection types (`type AdminUser = User & Admin`).
- Mapped types, conditional types, and tuples.
- Primitive aliases.

> [!TIP]
> **Senior Insight:** Interfaces are slightly faster for the TS compiler to process in massive codebases because they are cached by name and lazily evaluated. Type intersections (`&`) are computed recursively and can cause performance hits. **Rule of thumb: Use `interface` for object shapes, `type` for everything else.**

### 2. Union Types (|) and Intersection Types (&)

- **Union (`A | B`):** The value can be exactly one of the types.
- **Intersection (`A & B`):** The value must contain all properties from both types.

**Discriminated Unions (Tagged Unions)**
This is the most powerful union pattern in TS. By using a literal type as a "discriminant", you enable exhaustive checking.

```typescript
type SuccessResult<T> = { status: 'success'; data: T };
type ErrorResult<E> = { status: 'error'; error: E };

type Result<T, E> = SuccessResult<T> | ErrorResult<E>;

function handleResult(res: Result<User, Error>) {
  if (res.status === 'success') {
    // TS knows this is SuccessResult. 'data' is accessible.
    console.log(res.data.name);
  } else {
    // TS knows this is ErrorResult. 'error' is accessible.
    console.error(res.error.message);
  }
}
```

**Type Narrowing Techniques:**
- `typeof`: for primitives (`typeof val === 'string'`)
- `instanceof`: for classes
- `in`: to check if a property exists (`'data' in res`)
- **Custom Type Predicates (`is`)**:

```typescript
function isString(val: unknown): val is string {
  return typeof val === 'string';
}
```

- **Assertion Functions (`asserts`)**: Throws if the condition is false, narrowing the type for the remainder of the scope.

```typescript
function assertIsDefined<T>(val: T): asserts val is NonNullable<T> {
  if (val === undefined || val === null) {
    throw new Error(`Expected 'val' to be defined`);
  }
}
```

### 3. Generics — Complete Guide

Generics allow you to write reusable, type-safe code.

```typescript
// Basic
function identity<T>(arg: T): T { return arg; }

// Generic Constraints
function getLength<T extends { length: number }>(arg: T): number {
  return arg.length; // Safe because of 'extends'
}

// Default type parameters
interface ApiResponse<T = any> {
  data: T;
  status: number;
}
```

**Conditional Types and `infer`**
```typescript
type IsString<T> = T extends string ? true : false;

// Extracting type from a Promise using infer
type UnpackPromise<T> = T extends Promise<infer U> ? U : T;
type Res = UnpackPromise<Promise<string>>; // string
```

**Generic Utility Implementations (Senior Check):**
```typescript
// Partial: Make all props optional
type MyPartial<T> = { [K in keyof T]?: T[K] };

// Pick: Select a subset of properties
type MyPick<T, K extends keyof T> = { [P in K]: T[P] };

// Omit: Remove a subset of properties (relies on Exclude)
type MyOmit<T, K extends keyof any> = Pick<T, Exclude<keyof T, K>>;

// Record: Create an object type with specific keys and value type
type MyRecord<K extends keyof any, T> = { [P in K]: T };

// ReturnType: Get the return type of a function type
type MyReturnType<T extends (...args: any) => any> = T extends (...args: any) => infer R ? R : any;
```

### 4. Advanced TypeScript Patterns

**Mapped Types & Template Literal Types**
```typescript
type Events = 'click' | 'hover' | 'scroll';
// Template literal combined with mapped types
type EventHandlers = {
  [K in Events as `on${Capitalize<K>}`]: () => void;
};
// Result: { onClick: () => void; onHover: () => void; onScroll: () => void; }
```

**The `satisfies` operator (TS 4.9+)**
Ensures a value matches a type *without* widening its specific type.
```typescript
const config = {
  theme: 'dark',
  retries: 3
} satisfies Record<string, string | number>;

// TS knows `config.theme` is exactly 'dark', not just a `string` or `string | number`.
```

**Branded/Nominal Types**
TypeScript is structural (duck typed). To prevent passing a `UserId` string to a `PostId` function, use branded types.
```typescript
type Brand<K, T> = K & { __brand: T };
type UserId = Brand<string, 'UserId'>;
type PostId = Brand<string, 'PostId'>;

const getPost = (userId: UserId, postId: PostId) => { /*...*/ }
// getPost('123', '456') // ❌ Error
```

### 5. TypeScript with React — Senior Patterns

**Typing Props**
```typescript
// Prefer interface for component props
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary';
}
```

> [!WARNING]
> **Senior Insight: React.FC is discouraged.** It implicitly included `children` before React 18, broke generic components, and provided little value over standard function declarations. Use standard function declarations with typed props.

**Typing Hooks**
```typescript
const [user, setUser] = useState<User | null>(null);
const inputRef = useRef<HTMLInputElement>(null); // DOM ref (readonly .current)
const timerRef = useRef<number | null>(null);    // Mutable ref
```

**Generic Components**
```typescript
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
}
// <T,> prevents JSX parser from confusing generic with a JSX tag
const List = <T,>({ items, renderItem }: ListProps<T>) => (
  <ul>{items.map(renderItem)}</ul>
);
```

---

## PART B: SOLID PRINCIPLES

### S — Single Responsibility Principle
**Definition:** A class/component should have ONE reason to change.

**Violation (React):**
```tsx
// ❌ Handles fetching, state, formatting, and UI rendering
const UserProfile = () => {
  const [user, setUser] = useState(null);
  useEffect(() => { fetch('/api/user').then(res => res.json()).then(setUser); }, []);
  return <div>{user ? `${user.firstName} ${user.lastName}` : 'Loading...'}</div>;
};
```

**Fix:**
```tsx
// ✅ Separated concerns
const useUser = () => { /* fetching logic */ };
const formatName = (user: User) => `${user.firstName} ${user.lastName}`;

const UserProfile = () => {
  const { user, isLoading } = useUser();
  if (isLoading) return <Spinner />;
  return <UserCard name={formatName(user)} />;
};
```

### O — Open/Closed Principle
**Definition:** Open for extension, closed for modification.

**Violation:**
```tsx
// ❌ Every new role requires modifying this component
const AdminPanel = ({ role }: { role: string }) => {
  if (role === 'superadmin') return <SuperAdminView />;
  if (role === 'editor') return <EditorView />;
  return <StandardView />;
};
```

**Fix (Strategy Pattern):**
```tsx
// ✅ Open for extension by passing a new mapping, closed for modification
const roleViews: Record<string, React.ReactNode> = {
  superadmin: <SuperAdminView />,
  editor: <EditorView />,
  default: <StandardView />
};

const AdminPanel = ({ role }: { role: string }) => {
  return roleViews[role] || roleViews.default;
};
```

### L — Liskov Substitution Principle
**Definition:** Subtypes must be substitutable for base types without altering correctness.

**Violation (TypeScript):**
```typescript
interface Bird { fly(): void; }
class Penguin implements Bird {
  fly() { throw new Error("Cannot fly"); } // ❌ Breaks LSP
}
```
**Fix:**
```typescript
interface Bird { move(): void; }
interface FlyingBird extends Bird { fly(): void; }
class Penguin implements Bird { move() { /* swim */ } }
```

### I — Interface Segregation Principle
**Definition:** Don't force clients to depend on interfaces they don't use.

**Violation:**
```tsx
interface User { id: string; name: string; email: string; avatarUrl: string; dob: Date; }
// ❌ Component depends on the ENTIRE User object but only uses avatarUrl
const Avatar = ({ user }: { user: User }) => <img src={user.avatarUrl} />;
```

**Fix:**
```tsx
// ✅ Expects only what it needs, or use Pick<User, 'avatarUrl' | 'name'>
const Avatar = ({ url, name }: { url: string; name: string }) => <img src={url} alt={name} />;
```

### D — Dependency Inversion Principle
**Definition:** Depend on abstractions, not concretions.

**Violation:**
```typescript
// ❌ High-level logic directly depends on a specific low-level tool (Axios)
import axios from 'axios';
class UserService {
  getUsers() { return axios.get('/users'); }
}
```

**Fix:**
```typescript
// ✅ UserService depends on an abstraction (HttpClient)
interface HttpClient { get(url: string): Promise<any>; }

class UserService {
  constructor(private client: HttpClient) {}
  getUsers() { return this.client.get('/users'); }
}
```

---

## PART C: DESIGN PATTERNS IN REACT/NEXT.JS

### 1. Creational Patterns

#### Factory Pattern
Used to dynamically create components or API responses.
```tsx
type AlertType = 'success' | 'error' | 'warning';

const AlertFactory = ({ type, message }: { type: AlertType, message: string }) => {
  const components = {
    success: <SuccessAlert message={message} />,
    error: <ErrorAlert message={message} />,
    warning: <WarningAlert message={message} />
  };
  return components[type];
};
```

#### Singleton Pattern
Canonical in Next.js for Prisma clients to prevent connection exhaustion in development mode (hot reloading).
```typescript
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as { prisma: PrismaClient }

export const prisma = globalForPrisma.prisma || new PrismaClient()

if (process.env.NODE_ENV !== 'production') globalForPrisma.prisma = prisma
```

### 2. Structural Patterns

#### Adapter Pattern
Translating third-party APIs into local domain models.
```typescript
// Third party returns this:
interface StripeCustomer { id: string; email_address: string; }

// Our app expects this:
interface User { id: string; email: string; }

// Adapter
const adaptStripeCustomer = (customer: StripeCustomer): User => ({
  id: customer.id,
  email: customer.email_address,
});
```

#### Facade Pattern
Hiding complex systems behind a simple API hook.
```tsx
// Hides all the complex logic of initiating Stripe, validating, and catching errors
const usePayment = () => {
  const processPayment = async (amount: number) => {
    const stripe = await loadStripe(KEY);
    const intent = await api.createIntent(amount);
    return stripe.confirmCardPayment(intent.secret);
  };
  return { processPayment };
}
```

### 3. Behavioral Patterns

#### Observer Pattern
React Context + state or external stores like Zustand.
```typescript
// Custom Event Bus
type Listener = (data: any) => void;
class EventBus {
  private listeners: Record<string, Listener[]> = {};
  
  subscribe(event: string, callback: Listener) {
    if (!this.listeners[event]) this.listeners[event] = [];
    this.listeners[event].push(callback);
    return () => { this.listeners[event] = this.listeners[event].filter(l => l !== callback) };
  }
  
  publish(event: string, data: any) {
    this.listeners[event]?.forEach(callback => callback(data));
  }
}
```

#### Repository Pattern (Crucial for Next.js)
Abstracts DB access. Makes server actions testable.
```typescript
export interface IUserRepository {
  findById(id: string): Promise<User | null>;
}

export class PrismaUserRepository implements IUserRepository {
  async findById(id: string) { return prisma.user.findUnique({ where: { id } }); }
}

export class MockUserRepository implements IUserRepository {
  async findById(id: string) { return { id, name: 'Mock User' }; }
}
```

---

## PART D: TESTING (Jest/Vitest + React Testing Library + Playwright)

### 1. Unit Testing Philosophy
- **Test Behavior, Not Implementation:** Do not test *how* a component achieves a state, test the observable output.
- **Testing Trophy:** E2E (top) > Integration (middle - largest section) > Unit (bottom) > Static analysis (base). Focus most effort on integration tests.

### 2. Jest/Vitest Fundamentals
```typescript
import { vi, describe, it, expect } from 'vitest';

describe('UserService', () => {
  it('should fetch a user', async () => {
    const mockFetch = vi.fn().mockResolvedValue({ json: () => Promise.resolve({ id: 1 }) });
    global.fetch = mockFetch;
    
    const res = await getUser(1);
    expect(mockFetch).toHaveBeenCalledWith('/api/users/1');
    expect(res.id).toBe(1);
  });
});
```

### 3. React Testing Library (RTL)
```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('submits form successfully', async () => {
  const user = userEvent.setup();
  const handleSubmit = vi.fn();
  
  render(<Form onSubmit={handleSubmit} />);
  
  // Prefer getByRole for accessibility alignment
  await user.type(screen.getByRole('textbox', { name: /email/i }), 'test@test.com');
  await user.click(screen.getByRole('button', { name: /submit/i }));
  
  expect(handleSubmit).toHaveBeenCalledWith({ email: 'test@test.com' });
});
```

### 4. Mocking in Next.js Tests
To test Next.js client components using App Router hooks:
```typescript
vi.mock('next/navigation', () => ({
  useRouter: () => ({
    push: vi.fn(),
    replace: vi.fn(),
  }),
  useSearchParams: () => new URLSearchParams('?query=test'),
  usePathname: () => '/about',
}));
```

### 5. E2E Testing with Playwright
Tests the whole stack. Playwright provides `Locator` strategies identical to RTL for consistency.
```typescript
import { test, expect } from '@playwright/test';

test('user can log in', async ({ page }) => {
  await page.goto('/login');
  
  await page.getByLabel('Email').fill('user@example.com');
  await page.getByLabel('Password').fill('password123');
  await page.getByRole('button', { name: 'Sign In' }).click();
  
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
});
```

### 6. Testing Patterns & Anti-Patterns

> [!CAUTION]
> **Anti-Patterns:**
> 1. Testing state (`expect(wrapper.state().loading).toBe(true)`).
> 2. `getByTestId` everywhere (hides a11y failures).
> 3. Massive Snapshot tests that break on every CSS class change.
> 4. Not calling `vi.clearAllMocks()` in `beforeEach`, causing state leakage.

---

## SENIOR Q&A BANK

**Q1: How does TypeScript compilation differ from Babel compilation?**
*Answer:* TS compiler (tsc) performs type checking AND transpilation. Babel only transpiles (strips types). In modern stacks, Vite/Next use SWC or ESBuild to transpile insanely fast, and run `tsc --noEmit` purely for type checking in a separate process.

**Q2: Explain the "covariance" vs "contravariance" problem in TypeScript.**
*Answer:* Arrays in TS are covariant (an array of Dogs can be assigned to an array of Animals). Function arguments are contravariant (a function expecting an Animal can be assigned to a variable expecting a function that takes a Dog, but not vice versa, to ensure safe method calls).

**Q3: Why shouldn't you use `export default` in massive codebases?**
*Answer:* Default exports hamper refactoring. Renaming a named export breaks the build until consumers update. Default exports let consumers name the import anything, leading to inconsistent naming (`import Nav from './Navbar'` vs `import Navigation from './Navbar'`).

**Q4: How would you type a polymorphic React component?**
*Answer:* Using generics and the `as` prop pattern combined with `React.ComponentPropsWithoutRef`.
```tsx
type TextProps<E extends React.ElementType> = {
  as?: E;
} & Omit<React.ComponentPropsWithoutRef<E>, 'as'>;
```

**Q5: What is Dependency Injection (DI) and how do we implement it in Next.js Server Actions?**
*Answer:* DI is passing dependencies into a class/function rather than hardcoding them. In Server Actions, we can wrap the action in a higher-order function that injects a DB repository interface, allowing us to pass a mocked repo during unit tests instead of hitting the real database.

**Q6: What is the `never` type used for?**
*Answer:* It represents a state that shouldn't exist. Used in exhaustive `switch` statements. If you add a new value to a union but forget to handle it in a switch, assigning the unhandled value to `never` will trigger a TS compiler error.

**Q7: How do you handle circular dependencies in large TS projects?**
*Answer:* Use `import type` where only type information is needed. Refactor shared logic into a third, separate module. Use architectural enforcement tools like Dependency-Cruiser.

**Q8: What's the problem with `any` versus `unknown`?**
*Answer:* `any` disables type checking completely. `unknown` is a type-safe `any` — you must narrow the type (via `typeof`, `instanceof`, or type guards) before you can perform operations on it.

---

## PART C (EXPANDED): ADDITIONAL DESIGN PATTERNS

### Builder Pattern

The Builder pattern constructs complex objects step by step. Unlike constructors with many parameters (telescoping constructor anti-pattern), builders use method chaining and make optional configuration readable.

**Problem it solves:**
```typescript
// ❌ Telescoping constructor — hard to read, easy to get order wrong
const query = new Query('users', ['id','name'], 'id = 1', 'name ASC', 10, 0, true);

// ✅ Builder — self-documenting, fluent API
const query = new QueryBuilder('users')
  .select(['id', 'name'])
  .where('id = :id', { id: 1 })
  .orderBy('name', 'ASC')
  .limit(10)
  .offset(0)
  .withCache()
  .build();
```

**Full TypeScript Implementation:**
```typescript
interface Query {
  table: string;
  fields: string[];
  conditions: string[];
  params: Record<string, unknown>;
  orderByClause?: string;
  limitValue?: number;
  offsetValue?: number;
  useCache: boolean;
}

class QueryBuilder {
  private query: Query;

  constructor(table: string) {
    this.query = {
      table,
      fields: ['*'],
      conditions: [],
      params: {},
      useCache: false,
    };
  }

  select(fields: string[]): this {
    this.query.fields = fields;
    return this; // ← returns `this` enables method chaining
  }

  where(condition: string, params?: Record<string, unknown>): this {
    this.query.conditions.push(condition);
    if (params) Object.assign(this.query.params, params);
    return this;
  }

  orderBy(field: string, direction: 'ASC' | 'DESC' = 'ASC'): this {
    this.query.orderByClause = `${field} ${direction}`;
    return this;
  }

  limit(n: number): this {
    this.query.limitValue = n;
    return this;
  }

  offset(n: number): this {
    this.query.offsetValue = n;
    return this;
  }

  withCache(): this {
    this.query.useCache = true;
    return this;
  }

  build(): Query {
    // Validation before building
    if (this.query.limitValue !== undefined && this.query.limitValue <= 0) {
      throw new Error('Limit must be positive');
    }
    return { ...this.query }; // Return immutable copy
  }
}

// Real-world Next.js use case: building notification payloads
class NotificationBuilder {
  private notification: Partial<Notification> = {};

  to(userId: string): this {
    this.notification.userId = userId;
    return this;
  }

  withTitle(title: string): this {
    this.notification.title = title;
    return this;
  }

  withBody(body: string): this {
    this.notification.body = body;
    return this;
  }

  withAction(url: string): this {
    this.notification.actionUrl = url;
    return this;
  }

  urgent(): this {
    this.notification.priority = 'high';
    return this;
  }

  build(): Notification {
    if (!this.notification.userId || !this.notification.title) {
      throw new Error('userId and title are required');
    }
    return this.notification as Notification;
  }
}

// Usage in a Server Action
const notification = new NotificationBuilder()
  .to(user.id)
  .withTitle('Your order shipped!')
  .withBody(`Order #${orderId} is on its way.`)
  .withAction(`/orders/${orderId}`)
  .build();

await sendNotification(notification);
```

> **Senior Insight:** The Builder pattern is a natural fit for **form schema builders** (like Zod's `.string().min(3).max(20).email()`), **API request builders**, and **test data factories** (creating seeded test objects). In React, libraries like `react-hook-form` use builder-like patterns internally.

---

### Command Pattern

The Command pattern encapsulates a request as an object, allowing you to parameterize actions, queue them, log them, or support undo/redo.

**`useReducer` IS the Command pattern** — actions are commands.

```typescript
// The command interface
interface Command {
  execute(): void;
  undo(): void;
  description: string;
}

// Concrete commands
class AddTextCommand implements Command {
  description = 'Add text';
  private previousValue: string;

  constructor(
    private editor: TextEditor,
    private text: string,
    private position: number
  ) {
    this.previousValue = editor.content;
  }

  execute(): void {
    this.editor.content =
      this.editor.content.slice(0, this.position) +
      this.text +
      this.editor.content.slice(this.position);
  }

  undo(): void {
    this.editor.content = this.previousValue; // Restore previous state
  }
}

// Command Invoker — manages the command history stack
class CommandHistory {
  private history: Command[] = [];
  private redoStack: Command[] = [];

  execute(command: Command): void {
    command.execute();
    this.history.push(command);
    this.redoStack = []; // Clear redo after new action
  }

  undo(): void {
    const command = this.history.pop();
    if (command) {
      command.undo();
      this.redoStack.push(command);
    }
  }

  redo(): void {
    const command = this.redoStack.pop();
    if (command) {
      command.execute();
      this.history.push(command);
    }
  }

  canUndo(): boolean { return this.history.length > 0; }
  canRedo(): boolean { return this.redoStack.length > 0; }
}
```

**React Hook wrapping Command History:**
```typescript
function useCommandHistory() {
  const historyRef = useRef(new CommandHistory());
  const [, forceUpdate] = useReducer(x => x + 1, 0);

  const execute = useCallback((command: Command) => {
    historyRef.current.execute(command);
    forceUpdate();
  }, []);

  const undo = useCallback(() => {
    historyRef.current.undo();
    forceUpdate();
  }, []);

  const redo = useCallback(() => {
    historyRef.current.redo();
    forceUpdate();
  }, []);

  return {
    execute,
    undo,
    redo,
    canUndo: historyRef.current.canUndo(),
    canRedo: historyRef.current.canRedo(),
  };
}

// Usage: Rich text editor with Ctrl+Z support
function RichEditor() {
  const editor = useRef(new TextEditor());
  const { execute, undo, redo, canUndo, canRedo } = useCommandHistory();

  const handleInsert = (text: string, pos: number) => {
    execute(new AddTextCommand(editor.current, text, pos));
  };

  return (
    <div>
      <button onClick={undo} disabled={!canUndo}>↩ Undo</button>
      <button onClick={redo} disabled={!canRedo}>↪ Redo</button>
      <EditorCanvas editor={editor.current} onInsert={handleInsert} />
    </div>
  );
}
```

> **Senior Insight:** In Next.js Server Actions context, the Command pattern maps directly to **Server Action queuing** — you can queue commands on the client optimistically and replay them after reconnection. This is the conceptual basis of tools like Replicache and TanStack Query's mutation queuing.

---

## PART A (EXPANDED): TYPESCRIPT ADVANCED ADDITIONS

### Complete Utility Type Implementations from Scratch

```typescript
// Required<T> — Make all optional props required
type MyRequired<T> = { [K in keyof T]-?: T[K] };
// The `-?` removes the optionality modifier

// Readonly<T> — Make all props readonly
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };

// ReturnType<T> — Extract return type of a function
type MyReturnType<T extends (...args: any) => any> =
  T extends (...args: any) => infer R ? R : never;

// Parameters<T> — Extract parameter types as a tuple
type MyParameters<T extends (...args: any) => any> =
  T extends (...args: infer P) => any ? P : never;

// Awaited<T> — Unwrap nested Promises (recursive)
type MyAwaited<T> =
  T extends null | undefined ? T :
  T extends object & { then(onfulfilled: infer F, ...args: any): any } ?
    F extends (value: infer V, ...args: any) => any ?
      MyAwaited<V> : never
  : T;

// NonNullable<T> — Remove null and undefined
type MyNonNullable<T> = T extends null | undefined ? never : T;

// Extract<T, U> — Keep only types in T that are assignable to U
type MyExtract<T, U> = T extends U ? T : never;

// Exclude<T, U> — Remove types in T that are assignable to U
type MyExclude<T, U> = T extends U ? never : T;

// Usage examples
type Resolved = MyAwaited<Promise<Promise<string>>>; // string
type RequiredUser = MyRequired<{ name?: string; age?: number }>;
// → { name: string; age: number }
```

### Function Overloads

Overloads let one function name handle multiple call signatures with different types.

```typescript
// Define overloads (signatures only — no implementation body)
function parseValue(value: string): number;
function parseValue(value: string[]): number[];
function parseValue(value: number): string;

// Single implementation — must handle ALL overloads
function parseValue(value: string | string[] | number): number | number[] | string {
  if (typeof value === 'string') return parseFloat(value);
  if (Array.isArray(value)) return value.map(parseFloat);
  return value.toString();
}

// TypeScript correctly infers return types per call:
const n: number = parseValue('42');       // ✅ number
const arr: number[] = parseValue(['1','2']); // ✅ number[]
const s: string = parseValue(42);         // ✅ string

// Real-world: fetch wrapper with overloads
async function fetchData(url: string): Promise<unknown>;
async function fetchData<T>(url: string, schema: ZodSchema<T>): Promise<T>;
async function fetchData<T>(url: string, schema?: ZodSchema<T>): Promise<T | unknown> {
  const res = await fetch(url);
  const json = await res.json();
  return schema ? schema.parse(json) : json;
}
```

### Module Augmentation — Extending Third-Party Types

```typescript
// Extend Express Request type to include your user object
// In types/express.d.ts:
declare module 'express-serve-static-core' {
  interface Request {
    user?: {
      id: string;
      email: string;
      role: 'admin' | 'user';
    };
  }
}

// Now req.user is typed throughout your Express app
app.get('/profile', (req, res) => {
  if (!req.user) return res.status(401).send('Unauthorized');
  res.json({ email: req.user.email }); // ✅ TypeScript knows req.user.email exists
});

// Extend Next.js Session type:
declare module 'next-auth' {
  interface Session {
    user: {
      id: string;
      role: 'admin' | 'user';
    } & DefaultSession['user'];
  }
}
```

---

## PART D (EXPANDED): TESTING ADDITIONS

### renderHook — Testing Custom Hooks

```typescript
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';

describe('useCounter', () => {
  it('initializes with default value', () => {
    const { result } = renderHook(() => useCounter(0));
    expect(result.current.count).toBe(0);
  });

  it('increments count', () => {
    const { result } = renderHook(() => useCounter(0));

    act(() => {
      result.current.increment(); // State update must be wrapped in act()
    });

    expect(result.current.count).toBe(1);
  });

  it('accepts custom initial value', () => {
    const { result } = renderHook(() => useCounter(10));
    expect(result.current.count).toBe(10);
  });
});

// Testing a hook that depends on context
const wrapper = ({ children }: { children: React.ReactNode }) => (
  <AuthProvider value={{ user: mockUser }}>{children}</AuthProvider>
);
const { result } = renderHook(() => useCurrentUser(), { wrapper });
```

### Page Object Model (Playwright)

The Page Object Model (POM) abstracts UI interaction details from test logic. Tests become readable and resilient to UI changes.

```typescript
// page-objects/LoginPage.ts
import { Page, Locator } from '@playwright/test';

export class LoginPage {
  readonly page: Page;
  readonly emailInput: Locator;
  readonly passwordInput: Locator;
  readonly submitButton: Locator;
  readonly errorMessage: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emailInput = page.getByLabel('Email');
    this.passwordInput = page.getByLabel('Password');
    this.submitButton = page.getByRole('button', { name: 'Sign In' });
    this.errorMessage = page.getByRole('alert');
  }

  async goto() {
    await this.page.goto('/login');
  }

  async login(email: string, password: string) {
    await this.emailInput.fill(email);
    await this.passwordInput.fill(password);
    await this.submitButton.click();
  }

  async expectError(message: string) {
    await expect(this.errorMessage).toHaveText(message);
  }
}

// test/auth.spec.ts — clean, readable tests
import { test, expect } from '@playwright/test';
import { LoginPage } from '../page-objects/LoginPage';

test('shows error on invalid credentials', async ({ page }) => {
  const loginPage = new LoginPage(page);
  await loginPage.goto();
  await loginPage.login('bad@email.com', 'wrongpassword');
  await loginPage.expectError('Invalid email or password');
});
```

### Test Data Factories

```typescript
// factories/user.factory.ts
import { faker } from '@faker-js/faker';

type UserOverrides = Partial<User>;

export function createUser(overrides: UserOverrides = {}): User {
  return {
    id: faker.string.uuid(),
    name: faker.person.fullName(),
    email: faker.internet.email(),
    role: 'user',
    createdAt: new Date(),
    ...overrides, // Overrides take precedence
  };
}

export function createAdmin(overrides: UserOverrides = {}): User {
  return createUser({ role: 'admin', ...overrides });
}

// Usage in tests — no brittle hardcoded data
const user = createUser({ email: 'specific@test.com' });
const admin = createAdmin();
const users = Array.from({ length: 5 }, () => createUser()); // 5 random users
```

---

## References
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [TypeScript Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
- [SOLID Principles](https://en.wikipedia.org/wiki/SOLID)
- [Refactoring.guru - Design Patterns](https://refactoring.guru/design-patterns)
- [React Testing Library Guiding Principles](https://testing-library.com/docs/guiding-principles)
- [Playwright Best Practices](https://playwright.dev/docs/best-practices)
- [Faker.js Documentation](https://fakerjs.dev/)
