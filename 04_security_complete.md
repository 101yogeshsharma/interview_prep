# 🔐 Security Complete Guide — Senior Interview Preparation
> Frontend | Backend | Next.js | Node.js | Database | Senior Engineer Level

---

## Table of Contents

- [Part A: UI / Frontend Security](#part-a-ui--frontend-security)
  - [1. Input Validation (Client-Side)](#1-input-validation-client-side)
  - [2. Input Sanitization & XSS Prevention](#2-input-sanitization--xss-prevention)
  - [3. iFrame Protection & Clickjacking](#3-iframe-protection--clickjacking)
  - [4. CSRF Protection](#4-csrf-protection)
  - [5. Browser Storage Security](#5-browser-storage-security)
  - [6. Additional Frontend Topics](#6-additional-frontend-topics)
- [Part B: Backend / Node.js / Next.js Security](#part-b-backend--nodejs--nextjs-security)
  - [1. Input Validation & Sanitization (Server)](#1-input-validation--sanitization-server)
  - [2. Rate Limiting (User/API/Key Level)](#2-rate-limiting-userapikey-level)
  - [3. Helmet.js & Security Headers](#3-helmetjs--security-headers)
  - [4. Auth Token Security — httpOnly Cookies](#4-auth-token-security--httponly-cookies)
  - [5. SQL Injection Prevention](#5-sql-injection-prevention)
  - [6. CORS Configuration](#6-cors-configuration)
  - [7. Additional Backend Topics](#7-additional-backend-topics)
- [Part C: Database Security](#part-c-database-security)
- [Part D: Security Checklist & Senior Q&A](#part-d-security-checklist--senior-qa)

---

## PART A: UI / FRONTEND SECURITY

### 1. Input Validation (Client-Side)

> **Critical principle:** Client-side validation is **UX only** — never a security boundary. Attackers can disable JavaScript, use Postman/cURL, or modify DOM attributes in DevTools to bypass any client-side check.

#### HTML5 Native Validation

```html
<form id="signup-form">
  <input
    type="email"
    name="email"
    required
    title="Please enter a valid email"
  />
  <input
    type="text"
    name="username"
    required
    minlength="3"
    maxlength="20"
    pattern="[a-zA-Z0-9_]+"
  />
  <input
    type="password"
    name="password"
    required
    minlength="8"
  />
  <button type="submit">Sign Up</button>
</form>
```

#### Zod Validation (Shared Schema — Client & Server)

```javascript
// schemas/auth.js — shared between client and server
const { z } = require('zod');

const signupSchema = z.object({
  email: z.string()
    .email('Invalid email format')
    .toLowerCase(),
  username: z.string()
    .min(3, 'At least 3 characters')
    .max(20, 'At most 20 characters')
    .regex(/^[a-zA-Z0-9_]+$/, 'Only letters, numbers, and underscores'),
  password: z.string()
    .min(8, 'At least 8 characters')
    .regex(/[A-Z]/, 'Must contain an uppercase letter')
    .regex(/[0-9]/, 'Must contain a number')
    .regex(/[^a-zA-Z0-9]/, 'Must contain a special character'),
});

console.log(signupSchema.safeParse({ email: "test@test.com", username: "usr", password: "Password1!" }).success);
module.exports = { signupSchema };
```

```jsx
// Conceptual — requires React/Next.js environment
// Client-side with react-hook-form + zod
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { signupSchema } from '@/schemas/auth';

function SignupForm() {
  const { register, handleSubmit, formState: { errors, isSubmitting } } =
    useForm({ resolver: zodResolver(signupSchema) });

  const onSubmit = async (data) => {
    await signupAction(data); // Server Action validates AGAIN on the server
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('email')} type="email" />
      {errors.email && <span>{errors.email.message}</span>}

      <input {...register('username')} />
      {errors.username && <span>{errors.username.message}</span>}

      <input {...register('password')} type="password" />
      {errors.password && <span>{errors.password.message}</span>}

      <button disabled={isSubmitting}>Sign Up</button>
    </form>
  );
}
```

#### Validation Layer Pyramid

```
Browser Validation     → Immediate UX feedback (can be bypassed)
         ↓
Gateway / WAF          → Block known attack signatures (SQLi, XSS patterns)
         ↓
Server Validation      → THE actual security boundary (ALWAYS validate here)
         ↓
Database Constraints   → Last safety net (UNIQUE, NOT NULL, FK)
```

---

### 2. Input Sanitization & XSS Prevention

#### Types of XSS

| Type | How | Example |
|---|---|---|
| **Stored (Persistent)** | Malicious script saved in DB | Forum post with `<script>` tag |
| **Reflected (Non-Persistent)** | Script in URL parameter echoed back | `/search?q=<script>...` |
| **DOM-Based** | Client-side code reads attacker-controlled data | `element.innerHTML = location.hash` |

#### innerHTML vs textContent — The Key Distinction

```javascript
const userInput = '<img src="x" onerror="document.cookie = `stolen=`+document.cookie" />';
// Conceptual — requires browser environment
// const element = document.createElement('div');
// ❌ DANGEROUS: innerHTML parses as HTML — executes onerror!
// element.innerHTML = userInput;

// ✅ SAFE: textContent treats everything as text — renders literally
// element.textContent = userInput;
console.log("Avoid innerHTML! Use textContent");
```

#### DOMPurify for Rich Content

```jsx
// Conceptual — requires React/Next.js environment
import DOMPurify from 'dompurify';

// Basic sanitization — removes all dangerous tags/attributes
// const cleanHTML = DOMPurify.sanitize(untrustedHTML);

// Strict config — only allow specific safe tags
/*
const strictClean = DOMPurify.sanitize(untrustedHTML, {
  ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'br'],
  ALLOWED_ATTR: ['href', 'target', 'rel'],
  // Force safe URL handling
  ALLOW_UNKNOWN_PROTOCOLS: false,
});
*/

// React usage
function UserContent({ html }) {
  return (
    <div
      dangerouslySetInnerHTML={{
        __html: DOMPurify.sanitize(html, { ALLOWED_TAGS: ['b', 'i', 'p'] })
      }}
    />
  );
}
```

#### React's Built-in XSS Protection

```jsx
// Conceptual — requires React/Next.js environment
// JSX automatically escapes {} expressions
const userInput = '<script>alert("XSS")</script>';

// ✅ SAFE: React escapes the string → renders as literal text
function SafeComp() {
  return <div>{userInput}</div>;
  // Browser sees: &lt;script&gt;alert("XSS")&lt;/script&gt;
}

// ❌ The ONLY escape hatch — use with DOMPurify
function UnsafeComp() {
  return <div dangerouslySetInnerHTML={{ __html: userInput }} />; // Dangerous!
}
```

#### URL Sanitization — Prevent `javascript:` Protocol

```jsx
// Conceptual — requires React/Next.js environment
function isSafeUrl(url) {
  try {
    const parsed = new URL(url, window.location.origin);
    // Allowlist safe protocols only
    return ['http:', 'https:'].includes(parsed.protocol);
  } catch {
    return false; // Invalid URL
  }
}

// In JSX
function UserLink({ href, children }) {
  // ❌ Dangerous: <a href={userProvidedUrl}> could be javascript:alert(1)
  // ✅ Safe:
  if (!isSafeUrl(href)) return <span>{children}</span>;
  return <a href={href} rel="noopener noreferrer">{children}</a>;
}
```

#### Content Security Policy (CSP)

```javascript
// Next.js — requires Next.js project
// middleware.js — CSP with nonces
import { NextResponse } from 'next/server';
const crypto = require('crypto');

export function middleware(request) {
  const nonce = crypto.randomBytes(16).toString('base64');

  const csp = [
    `default-src 'self'`,
    `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'`,
    `style-src 'self' 'nonce-${nonce}'`,
    `img-src 'self' blob: data: https://cdn.yourdomain.com`,
    `connect-src 'self' https://api.yourdomain.com`,
    `frame-ancestors 'none'`,
    `base-uri 'self'`,
    `form-action 'self'`,
  ].join('; ');

  const response = NextResponse.next();
  response.headers.set('Content-Security-Policy', csp);
  response.headers.set('x-nonce', nonce); // Pass to layout for inline scripts
  return response;
}
```

---

### 3. iFrame Protection & Clickjacking

#### Clickjacking Attack

The attacker overlays your site (hidden, transparent iframe) over a decoy page:

```
Attacker page: "Click to win a prize!" [button]
Hidden iframe:  Your banking page [Transfer $1000 button] ← User actually clicks this
```

#### X-Frame-Options (Legacy, Broad Support)

```
X-Frame-Options: DENY          → Page cannot be framed anywhere
X-Frame-Options: SAMEORIGIN    → Only pages from same origin can frame it
X-Frame-Options: ALLOW-FROM uri → Deprecated in modern browsers
```

#### CSP `frame-ancestors` (Modern, More Granular)

```
Content-Security-Policy: frame-ancestors 'none';          → Same as X-Frame-Options: DENY
Content-Security-Policy: frame-ancestors 'self';          → Same as SAMEORIGIN
Content-Security-Policy: frame-ancestors https://trusted.com; → Allow specific origin
```

> **Senior insight:** Use BOTH headers — `frame-ancestors` takes precedence in browsers that support it, while `X-Frame-Options` serves as fallback for older browsers.

#### Next.js Implementation

```javascript
// Next.js — requires Next.js project
// next.config.js — Apply security headers globally
const config = {
  async headers() {
    return [
      {
        source: '/(.*)',
        headers: [
          { key: 'X-Frame-Options', value: 'SAMEORIGIN' },
          {
            key: 'Content-Security-Policy',
            value: "frame-ancestors 'self'",
          },
        ],
      },
    ];
  },
};

// When you NEED to allow embedding (e.g., payment widget in partner site)
/*
{
  source: '/payment-widget',
  headers: [
    {
      key: 'Content-Security-Policy',
      value: "frame-ancestors 'self' https://trusted-partner.com",
    },
  ],
}
*/
```

#### Sandbox Attribute for Iframes You Embed

```html
<!-- Restrict what third-party content inside the iframe can do -->
<!-- Start with empty sandbox and add ONLY what you need -->
<iframe
  src="https://example.com/widget"
  sandbox="allow-scripts allow-same-origin"
  <!-- ❌ Never add allow-forms + allow-same-origin + allow-scripts together
       → Allows CSRF attacks from within the iframe -->
>
</iframe>
```

---

### 4. CSRF Protection

#### How CSRF Works

1. User logs into `bank.com` → session cookie set
2. User visits `evil.com` → page contains `<form action="https://bank.com/transfer">`
3. Browser auto-submits form WITH the `bank.com` session cookie → money transferred

#### Defense 1: SameSite Cookies

```javascript
// Node.js/Express
// httpOnly + Secure + SameSite together = strong protection
const cookieOptions = {
  httpOnly: true,          // Not accessible via JS
  secure: true,            // HTTPS only
  sameSite: 'lax',         // Cookie NOT sent on cross-site POST requests
  // 'strict': even more restrictive (not sent on cross-site GET)
  // 'none': must use Secure=true; allows cross-site (for embedded contexts)
  path: '/',
  maxAge: 60 * 60 * 24 * 7, // 1 week
};
console.log(cookieOptions);
```

#### Defense 2: CSRF Tokens (Double-Submit Cookie)

```javascript
// Next.js — requires Next.js project
// Server generates and sends token in both cookie and HTML
// Client must echo it back in header on state-changing requests
// Attacker can't read the cookie (same-origin policy) → can't match the header

const crypto = require('crypto');
// Generate token
// const csrfToken = crypto.randomBytes(32).toString('hex');
// response.cookie('csrf-token', csrfToken, { sameSite: 'strict' });

// Validate on POST
export async function POST(request) {
  const headerToken = request.headers.get('x-csrf-token');
  const cookieToken = request.cookies.get('csrf-token')?.value;

  if (!headerToken || !cookieToken || headerToken !== cookieToken) {
    return Response.json({ error: 'Invalid CSRF token' }, { status: 403 });
  }
  // Process request...
}
```

> **Senior insight:** Next.js **Server Actions** have built-in CSRF protection via Origin header checking and encrypted action IDs. You don't need custom CSRF tokens when using Server Actions.

---

### 5. Browser Storage Security

| Storage | Accessible by JS | Sent with requests | Persists | Security |
|---|---|---|---|---|
| `localStorage` | ✅ Yes | ❌ No | Until cleared | ❌ XSS vulnerable |
| `sessionStorage` | ✅ Yes | ❌ No | Tab session | ❌ XSS vulnerable |
| `httpOnly cookie` | ❌ No | ✅ Auto (same-origin) | Configurable | ✅ XSS safe |
| `cookie` (regular) | ✅ Yes | ✅ Auto | Configurable | ❌ XSS vulnerable |

```javascript
// Conceptual — requires browser environment
// ❌ NEVER store JWT in localStorage
// localStorage.setItem('auth_token', jwt); // Any XSS attack reads this!

// ✅ Store JWT in httpOnly cookie (JS can't read it)
/*
response.cookies.set('auth-token', jwt, {
  httpOnly: true,
  secure: process.env.NODE_ENV === 'production',
  sameSite: 'lax',
  maxAge: 60 * 60 * 24 * 7,
});
*/
```

---

### 6. Additional Frontend Topics

#### Subresource Integrity (SRI)

```html
<!-- Verify third-party scripts haven't been tampered with -->
<script
  src="https://cdn.example.com/lib.js"
  integrity="sha384-oqVuAfXRKap7fdgcCY5uykM6+R9GqQ8K/uxy9rx7HNQlGYl1kPzQho1wx4JwY8wC"
  crossorigin="anonymous"
>
</script>
```

#### Dependency Security

```bash
# Check for known vulnerabilities
npm audit
npm audit fix

# In CI/CD
npm audit --audit-level=high # Fail build if high severity vulnerabilities

# Use Snyk or GitHub Dependabot for automated alerts
```

#### Open Redirect Prevention

```javascript
// Next.js — requires Next.js project
// ❌ Dangerous: redirect based on user input
// const redirectUrl = searchParams.get('returnTo');
// redirect(redirectUrl); // Could redirect to https://evil.com

// ✅ Safe: validate against allowlist
function isSafeRedirect(url) {
  try {
    const parsed = new URL(url, 'https://yourdomain.com');
    return parsed.hostname === 'yourdomain.com'; // Same origin only
  } catch {
    return false;
  }
}

// const returnTo = searchParams.get('returnTo') ?? '/dashboard';
// redirect(isSafeRedirect(returnTo) ? returnTo : '/dashboard');
```

---

## PART B: BACKEND / NODE.JS / NEXT.JS SECURITY

### 1. Input Validation & Sanitization (Server)

> **Remember:** The server is the **actual** security boundary. Client validation is UX only.

#### Zod in Server Actions

```javascript
// Next.js — requires Next.js project
// app/actions/posts.js
'use server';

const { z } = require('zod');
// const { getSession } = require('@/lib/auth');

const createPostSchema = z.object({
  title: z.string()
    .min(1, 'Title required')
    .max(100, 'Title too long')
    .trim(),
  content: z.string()
    .min(10, 'Content too short')
    .max(10000, 'Content too long'),
  published: z.boolean().default(false),
  tags: z.array(z.string().max(30)).max(5).default([]),
});

export async function createPost(formData) {
  // Step 1: Authenticate
  // const session = await getSession();
  // if (!session?.user) throw new Error('Unauthenticated');

  // Step 2: Validate
  const parsed = createPostSchema.safeParse({
    title: formData.get('title'),
    content: formData.get('content'),
    published: formData.get('published') === 'true',
    tags: JSON.parse(formData.get('tags') || '[]'),
  });

  if (!parsed.success) {
    return { error: parsed.error.flatten().fieldErrors };
  }

  // Step 3: Authorize
  // if (!session.user.permissions.includes('CREATE_POST')) {
  //   throw new Error('Forbidden');
  // }

  // Step 4: Act with VALIDATED data
  // const post = await db.posts.create({
  //   data: { ...parsed.data, authorId: session.user.id },
  // });

  return { success: true };
}
```

#### Zod in Route Handlers

```javascript
// Next.js — requires Next.js project
// app/api/users/route.js
const { z } = require('zod');
import { NextResponse } from 'next/server';

const querySchema = z.object({
  page: z.coerce.number().int().positive().default(1),
  limit: z.coerce.number().int().min(1).max(100).default(10),
  search: z.string().max(100).optional(),
});

export async function GET(request) {
  const searchParams = Object.fromEntries(request.nextUrl.searchParams);

  const result = querySchema.safeParse(searchParams);
  if (!result.success) {
    return NextResponse.json(
      { error: 'Invalid query parameters', details: result.error.flatten() },
      { status: 400 }
    );
  }

  const { page, limit, search } = result.data;
  // const users = await db.users.findMany({ ... });

  return NextResponse.json({ page, limit });
}
```

#### File Upload Validation

```javascript
// Next.js — requires Next.js project
export async function uploadFile(formData) {
  const file = formData.get('file');

  // 1. Check file size (10MB max)
  if (file.size > 10 * 1024 * 1024) {
    return { error: 'File too large (max 10MB)' };
  }

  // 2. Check MIME type (client-provided — can be spoofed!)
  const allowedMimeTypes = ['image/jpeg', 'image/png', 'image/webp'];
  if (!allowedMimeTypes.includes(file.type)) {
    return { error: 'Invalid file type' };
  }

  // 3. Verify magic bytes (actual file signature — cannot be spoofed)
  const buffer = await file.arrayBuffer();
  const bytes = new Uint8Array(buffer.slice(0, 4));

  const isJPEG = bytes[0] === 0xFF && bytes[1] === 0xD8;
  const isPNG = bytes[0] === 0x89 && bytes[1] === 0x50 && bytes[2] === 0x4E && bytes[3] === 0x47;

  if (!isJPEG && !isPNG) {
    return { error: 'File content does not match declared type' };
  }

  // 4. Generate a random filename (never use user-provided filename!)
  const extension = file.type === 'image/jpeg' ? 'jpg' : 'png';
  const crypto = require('crypto');
  const safeFilename = `${crypto.randomUUID()}.${extension}`;

  // 5. Store in object storage (never local disk in scaled environments)
  // await uploadToS3(buffer, safeFilename);
  return { url: `https://cdn.yourdomain.com/${safeFilename}` };
}
```

---

### 2. Rate Limiting (User/API/Key Level)

#### Why Rate Limiting?

- **Brute force:** Prevent password guessing (5 attempts/min on `/login`)
- **DoS:** Prevent overwhelming your server with requests
- **Cost control:** Limit expensive AI/API operations per user
- **Fairness:** Prevent one user from monopolizing resources

#### Rate Limiting Levels

```
Per-IP:       For unauthenticated routes (login, register, forgot-password)
Per-User:     For authenticated actions (API calls, mutations)
Per-API-Key:  For third-party integrations (different limits per tier)
Per-Endpoint: /login = 5/min, /search = 60/min, /ai = 10/hour
```

#### Rate Limiting Algorithms

| Algorithm | Pros | Cons | Use When |
|---|---|---|---|
| **Fixed Window Counter** | Simple, fast | Burst at window boundary | Non-critical limits |
| **Sliding Window Log** | Accurate | Memory intensive (stores timestamps) | Precise limits needed |
| **Sliding Window Counter** | Good trade-off | Approximate | General APIs |
| **Token Bucket** | Allows controlled bursts | Slightly complex | APIs needing burst tolerance |
| **Leaky Bucket** | Smooth output | No burst allowed | Strict rate enforcement |

#### Implementation: Upstash Redis (Edge-compatible)

```javascript
// Next.js — requires Next.js project
// middleware.js
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';
import { NextResponse } from 'next/server';

const redis = new Redis({
  url: process.env.UPSTASH_REDIS_REST_URL || 'dummy',
  token: process.env.UPSTASH_REDIS_REST_TOKEN || 'dummy',
});

// Different limiters for different route types
const authLimiter = new Ratelimit({
  redis,
  limiter: Ratelimit.slidingWindow(5, '60 s'),  // 5 requests per minute
  prefix: 'auth',
});

const apiLimiter = new Ratelimit({
  redis,
  limiter: Ratelimit.tokenBucket(30, '10 s', 10), // 30 req/10s, burst up to 10
  prefix: 'api',
});

export async function middleware(request) {
  const ip = request.ip ?? request.headers.get('x-forwarded-for') ?? '127.0.0.1';
  const path = request.nextUrl.pathname;

  let limiter = apiLimiter;
  let identifier = `ip:${ip}`;

  if (path.startsWith('/api/auth')) {
    limiter = authLimiter;
    identifier = `auth:${ip}`;
  } else if (path.startsWith('/api/')) {
    // For authenticated users, rate limit by user ID
    const userId = request.cookies.get('user-id')?.value;
    if (userId) identifier = `user:${userId}`;
  }

  const { success, limit, remaining, reset } = await limiter.limit(identifier);

  const response = success
    ? NextResponse.next()
    : NextResponse.json({ error: 'Rate limit exceeded. Please try again later.' }, { status: 429 });

  // Standard rate limit headers
  response.headers.set('X-RateLimit-Limit', limit.toString());
  response.headers.set('X-RateLimit-Remaining', remaining.toString());
  response.headers.set('X-RateLimit-Reset', new Date(reset).toISOString());
  if (!success) {
    const retryAfterSeconds = Math.ceil((reset - Date.now()) / 1000);
    response.headers.set('Retry-After', retryAfterSeconds.toString());
  }

  return response;
}
```

---

### 3. Helmet.js & Security Headers

#### What Helmet.js Does (Express)

```javascript
const helmet = require('helmet');
app.use(helmet()); // Sets 14 security headers automatically

// Equivalent in Next.js (next.config.ts):
```

#### Full Next.js Security Headers Configuration

```javascript
// Next.js — requires Next.js project
// next.config.js
const securityHeaders = [
  // Prevent MIME type sniffing
  { key: 'X-Content-Type-Options', value: 'nosniff' },
  // Clickjacking protection (legacy)
  { key: 'X-Frame-Options', value: 'SAMEORIGIN' },
  // Force HTTPS (HSTS) — max-age = 2 years
  { key: 'Strict-Transport-Security', value: 'max-age=63072000; includeSubDomains; preload' },
  // Control referrer information
  { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
  // Disable browser features you don't need
  { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },
  // Cross-Origin policies
  { key: 'Cross-Origin-Opener-Policy', value: 'same-origin' },
  { key: 'Cross-Origin-Resource-Policy', value: 'same-origin' },
  // DNS prefetch control
  { key: 'X-DNS-Prefetch-Control', value: 'on' },
];

const config = {
  async headers() {
    return [{ source: '/(.*)', headers: securityHeaders }];
  },
};
```

#### Security Headers Reference

| Header | Protection Against | Value |
|---|---|---|
| `Content-Security-Policy` | XSS, code injection | Define allowed sources for scripts/styles/etc |
| `X-Frame-Options` | Clickjacking | `DENY` or `SAMEORIGIN` |
| `X-Content-Type-Options` | MIME sniffing attacks | `nosniff` |
| `Strict-Transport-Security` | SSL stripping, HTTP downgrade | `max-age=63072000; includeSubDomains` |
| `Referrer-Policy` | Information leakage | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | Feature/API abuse | Restrict camera, mic, geolocation, etc |

---

### 4. Auth Token Security — httpOnly Cookies

#### Why httpOnly Cookies for JWTs

```
localStorage:
  ✅ Simple to use
  ❌ Accessible via document.cookie / localStorage API
  ❌ XSS = instant session theft

httpOnly Cookie:
  ✅ Browser attaches automatically
  ✅ JavaScript CANNOT access it (even if XSS occurs)
  ✅ Can be combined with SameSite for CSRF protection
  ❌ Vulnerable to CSRF if SameSite not set
```

#### Access Token + Refresh Token Pattern

```
Access Token:   Short-lived (15 min), stored in memory or short-lived httpOnly cookie
Refresh Token:  Long-lived (7 days), stored in httpOnly + Secure + SameSite cookie

Flow:
  1. Login → Server issues both tokens
  2. Client uses Access Token for API calls
  3. Access Token expires → Client calls /api/refresh
  4. Server validates Refresh Token cookie → Issues new Access Token
  5. Logout → Server invalidates Refresh Token in DB
```

```javascript
// Node.js/Express
// Setting tokens securely
export async function login(credentials) {
  // const user = await validateCredentials(credentials);
  // if (!user) throw new Error('Invalid credentials');

  // const accessToken = generateJWT(user, '15m');
  // const refreshToken = generateRefreshToken(); // Random string, stored in DB

  // await db.refreshTokens.create({
  //   data: { token: hashToken(refreshToken), userId: user.id, expiresAt: addDays(7) }
  // });

  // const cookieStore = cookies();

  // Access token — short-lived
  /*
  cookieStore.set('access-token', accessToken, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: 60 * 15, // 15 minutes
    path: '/',
  });
  */

  // Refresh token — long-lived, restricted path
  /*
  cookieStore.set('refresh-token', refreshToken, {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: 60 * 60 * 24 * 7, // 7 days
    path: '/api/auth', // Only sent to refresh endpoint!
  });
  */
}
```

#### Rotating Refresh Tokens (Detect Token Theft)

```javascript
// Next.js — requires Next.js project
export async function refreshAccessToken(request) {
  const refreshToken = request.cookies.get('refresh-token')?.value;
  if (!refreshToken) return unauthorized();

  /*
  const stored = await db.refreshTokens.findUnique({
    where: { token: hashToken(refreshToken) }
  });

  if (!stored || stored.usedAt || stored.expiresAt < new Date()) {
    // Token already used or expired!
    if (stored?.usedAt) {
      // ⚠️ Token was previously used — possible theft!
      // Invalidate ALL refresh tokens for this user
      await db.refreshTokens.deleteMany({ where: { userId: stored.userId } });
      // Log security event, alert user
    }
    return unauthorized();
  }

  // Mark old token as used
  await db.refreshTokens.update({
    where: { id: stored.id },
    data: { usedAt: new Date() }
  });

  // Issue fresh tokens
  const newRefreshToken = generateRefreshToken();
  const newAccessToken = generateJWT({ id: stored.userId }, '15m');

  await db.refreshTokens.create({
    data: { token: hashToken(newRefreshToken), userId: stored.userId, expiresAt: addDays(7) }
  });

  // Set new cookies and return
  const response = NextResponse.json({ success: true });
  setAuthCookies(response, newAccessToken, newRefreshToken);
  return response;
  */
}
```

---

### 5. SQL Injection Prevention

#### How SQL Injection Works

```sql
-- User provides: username = "admin' --"
-- Vulnerable code:
SELECT * FROM users WHERE username = 'admin' --' AND password = 'anything'
--                                            ^^^ Comment! Password check bypassed!

-- Result: Logs in as admin without a password
```

#### Prevention: Parameterized Queries

```javascript
// Node.js/Express
// ❌ VULNERABLE: String concatenation
// const query = `SELECT * FROM users WHERE username = '${req.body.username}'`;
// await db.query(query);

// ✅ SAFE: Parameterized (placeholder, not string interpolation)
// const query = 'SELECT * FROM users WHERE username = $1 AND active = $2';
// await db.query(query, [req.body.username, true]);
// Database driver sends query structure and data SEPARATELY
// Data is NEVER parsed as SQL code
console.log("Use parameterized queries!");
```

#### Prisma — Safe by Default

```javascript
// Node.js
// ✅ SAFE: Standard Prisma API
/*
const user = await prisma.user.findUnique({
  where: { username: req.body.username }
});

// ✅ SAFE: $queryRaw with tagged template (auto-parameterized)
const users = await prisma.$queryRaw`
  SELECT * FROM users
  WHERE username = ${req.body.username}
  AND created_at > ${new Date('2024-01-01')}
`;

// ❌ DANGEROUS: $queryRawUnsafe with string interpolation
const unsafe = await prisma.$queryRawUnsafe(
  `SELECT * FROM users WHERE username = '${req.body.username}'` // Injection!
);
*/
```

#### NoSQL Injection (MongoDB)

```javascript
// Node.js
// ❌ VULNERABLE: Attacker sends { "username": "admin", "password": { "$ne": null } }
/*
const user = await db.collection('users').findOne({
  username: req.body.username,
  password: req.body.password // If this is an object, MongoDB operator executes!
});
*/

// ✅ SAFE: Use Zod to ensure inputs are strings, not objects
const { z } = require('zod');
const schema = z.object({
  username: z.string(),     // Ensures it's a string, not { "$ne": null }
  password: z.string(),
});
// const { username, password } = schema.parse(req.body);
console.log("Schema parsed properly to strings");
```

#### Second-Order SQL Injection

```javascript
// Node.js
// Data stored "safely" but used dangerously later
// 1. User stores: username = "admin'--" (stored safely with parameterization)
// 2. Later code retrieves it and uses it in dynamic SQL:
// const storedUsername = await getUsername(userId); // Returns "admin'--"
// const history = await db.query(`SELECT * FROM history WHERE user='${storedUsername}'`); // Injection!

// ✅ Always use parameterized queries, even with "trusted" data from your own DB
```

---

### 6. CORS Configuration

#### Why Browsers Enforce CORS

**Same-Origin Policy:** Browser restricts JavaScript from reading responses from different origins. CORS (Cross-Origin Resource Sharing) is the mechanism to selectively allow this.

```
Origin = Protocol + Domain + Port
https://app.example.com:443 ≠ https://api.example.com:443 (different subdomain)
http://example.com ≠ https://example.com (different protocol)
```

#### Wildcard `*` Risks

```javascript
// Node.js
// ❌ Wildcard with credentials = security vulnerability
// response.headers.set('Access-Control-Allow-Origin', '*');
// response.headers.set('Access-Control-Allow-Credentials', 'true');
// Browsers REJECT this combination — spec prohibits it

// ❌ Wildcard without credentials still dangerous for public APIs
// Any site can read your API responses → data leakage
```

#### Complete Next.js CORS Implementation

```javascript
// Next.js — requires Next.js project
// lib/cors.js
const ALLOWED_ORIGINS = [
  'https://app.yourdomain.com',
  'https://admin.yourdomain.com',
  process.env.NODE_ENV === 'development' ? 'http://localhost:3000' : null,
].filter(Boolean);

export function corsHeaders(origin, withCredentials = false) {
  const isAllowed = origin && ALLOWED_ORIGINS.includes(origin);
  const allowOrigin = isAllowed ? origin : ALLOWED_ORIGINS[0];

  const headers = {
    'Access-Control-Allow-Origin': allowOrigin,
    'Access-Control-Allow-Methods': 'GET, POST, PUT, PATCH, DELETE, OPTIONS',
    'Access-Control-Allow-Headers': 'Content-Type, Authorization, X-Requested-With',
    'Vary': 'Origin', // Important: tells CDN to cache separately per origin
  };

  if (withCredentials) {
    headers['Access-Control-Allow-Credentials'] = 'true';
  }

  return headers;
}

// app/api/[...route]/route.js
// import { corsHeaders } from '@/lib/cors';

// Handle preflight OPTIONS requests
export async function OPTIONS(request) {
  const origin = request.headers.get('origin');
  return new Response(null, {
    status: 204,
    headers: corsHeaders(origin),
  });
}

export async function GET(request) {
  const origin = request.headers.get('origin');
  // const data = await fetchData();
  // return Response.json(data, { headers: corsHeaders(origin) });
}
```

---

### 7. Additional Backend Topics

#### SSRF (Server-Side Request Forgery) Prevention

```javascript
// Node.js
// ❌ Vulnerable: server fetches any user-provided URL
// export async function fetchUserAvatar(url) {
//   return fetch(url); // Could fetch http://169.254.169.254/latest/meta-data/ (AWS metadata!)
// }

// ✅ Safe: Allowlist-based validation
const ALLOWED_DOMAINS = ['api.github.com', 'avatars.githubusercontent.com'];

export async function fetchUserAvatar(url) {
  const parsed = new URL(url);

  // Block private IP ranges
  const isPrivateIP = /^(10\.|172\.(1[6-9]|2\d|3[01])\.|192\.168\.|127\.|169\.254\.)/.test(parsed.hostname);
  if (isPrivateIP) throw new Error('Private IPs not allowed');

  if (!ALLOWED_DOMAINS.includes(parsed.hostname)) throw new Error('Domain not allowed');
  if (!['http:', 'https:'].includes(parsed.protocol)) throw new Error('Protocol not allowed');

  return fetch(url, { redirect: 'error' }); // Don't follow redirects!
}
```

#### Path Traversal Prevention

```javascript
// Node.js
const path = require('path');
const fs = require('fs').promises;

const UPLOADS_DIR = path.resolve('./uploads');

export async function getFile(filename) {
  // ❌ Vulnerable: filename = "../../etc/passwd"
  // const filePath = `./uploads/${filename}`;

  // ✅ Safe: Resolve and verify it's within the allowed directory
  const resolvedPath = path.resolve(UPLOADS_DIR, filename);

  if (!resolvedPath.startsWith(UPLOADS_DIR + path.sep)) {
    throw new Error('Path traversal detected!');
  }

  return fs.readFile(resolvedPath);
}
```

#### Timing Attack Prevention

```javascript
// Node.js
const { timingSafeEqual, createHmac } = require('crypto');

// ❌ Vulnerable: returns false at the FIRST mismatched character
// Attacker measures response time to guess secret character by character
function unsafeCompare(a, b) {
  return a === b;
}

// ✅ Safe: constant time comparison (always takes same amount of time)
function timeSafeEqual(a, b) {
  const bufA = Buffer.from(a);
  const bufB = Buffer.from(b);

  // Buffers must be same length for timingSafeEqual
  if (bufA.length !== bufB.length) {
    // Compare against a dummy — must still take same time
    timingSafeEqual(bufA, bufA);
    return false;
  }

  return timingSafeEqual(bufA, bufB);
}

// Use for: webhook signature verification, API key comparison, CSRF token verification
export function verifyWebhookSignature(payload, signature, secret) {
  const expected = createHmac('sha256', secret).update(payload).digest('hex');
  return timeSafeEqual(`sha256=${expected}`, signature);
}

console.log(timeSafeEqual("secret123", "secret123"));
```

#### Never Log Sensitive Data

```javascript
// Node.js
// ❌ NEVER log
// logger.info('User login', { email, password }); // Password in logs!
// logger.info('Processing payment', { cardNumber, cvv }); // PCI violation!
// logger.debug('Request headers', request.headers); // May contain Authorization token!

// ✅ Log safely
// logger.info('User login attempt', { userId: user.id, ip, userAgent });
// logger.info('Payment processed', { paymentId, amount, currency }); // Not card details
console.log("Remember to log safely!");
```

---

## PART C: DATABASE SECURITY

| Topic | Practice |
|---|---|
| **Encryption at rest** | Use managed DB (RDS, Supabase) with AES-256; verify via provider settings |
| **Encryption in transit** | Enforce `sslmode=require` in connection string; reject non-TLS connections |
| **Least privilege** | Create app-specific DB user: `GRANT SELECT, INSERT, UPDATE, DELETE ON schema.* TO app_user` |
| **Never DROP/ALTER** | App user should NOT have `DROP TABLE` or `ALTER TABLE` permissions |
| **Connection strings** | Never hardcode; use env vars; never log; use secrets managers in production |
| **Audit logging** | Enable `pgaudit` extension in PostgreSQL for access logging |
| **Backup encryption** | Encrypt backups at rest; test restore process regularly |

---

## PART C (EXPANDED): OAUTH 2.0 & PKCE — AUTH FLOW DEEP DIVE

> **Why this matters at senior level:** OAuth 2.0 / PKCE is the most common auth interview topic, and most engineers can only describe it at a surface level. Be able to draw the flow on a whiteboard.
>
> ### OAuth 2.0 Authorization Code Flow + PKCE
>
> PKCE (Proof Key for Code Exchange, pronounced "pixy") prevents **authorization code interception attacks** — critical for SPAs and mobile apps that can't securely store a client secret.
>
> #### The Problem PKCE Solves
> ```
> Without PKCE:
> 1. SPA redirects user to GitHub: ?response_type=code&client_id=abc
> 2. GitHub returns: ?code=XYZ to your redirect URI
> 3. ❌ Malicious app registered to same URI intercepts the code!
> 4. Malicious app exchanges code for token (no client secret needed for public clients)
>
> With PKCE:
> 1. SPA generates a random "code_verifier" (cryptographically random string)
> 2. SPA hashes it: code_challenge = BASE64URL(SHA256(code_verifier))
> 3. Sends code_challenge to auth server (safe to expose — it's a hash)
> 4. Auth server returns code bound to that challenge
> 5. To exchange code for token, SPA must prove it has the original code_verifier
> 6. Interceptor can't complete exchange without the original code_verifier ✅
> ```
>
> #### Full PKCE Flow Step-by-Step
>
> ```javascript
> // Step 1: Generate PKCE pair (done in the browser)
> async function generatePKCE() {
>   // code_verifier: cryptographically random, 43-128 chars
>   const codeVerifier = crypto.randomUUID().replace(/-/g, '') +
>                        crypto.randomUUID().replace(/-/g, '');
>
>   // code_challenge: BASE64URL(SHA256(code_verifier))
>   const encoder = new TextEncoder();
>   const data = encoder.encode(codeVerifier);
>   const digest = await crypto.subtle.digest('SHA-256', data);
>
>   const codeChallenge = btoa(String.fromCharCode(...new Uint8Array(digest)))
>     .replace(/\+/g, '-').replace(/\//g, '_').replace(/=/g, ''); // URL-safe base64
>
>   return { codeVerifier, codeChallenge };
> }
>
> // Run the PKCE generation to demonstrate
> generatePKCE().then(pkce => {
>   console.log("PKCE Verifier:", pkce.codeVerifier);
>   console.log("PKCE Challenge:", pkce.codeChallenge);
> });
>
> // Step 2: Redirect user to authorization server
> async function initiateLogin() {
>   const { codeVerifier, codeChallenge } = await generatePKCE();
>   const state = crypto.randomUUID(); // CSRF protection
>
>   // Store securely for later use — sessionStorage is acceptable for PKCE
>   sessionStorage.setItem('pkce_verifier', codeVerifier);
>   sessionStorage.setItem('oauth_state', state);
>
>   const params = new URLSearchParams({
>     response_type: 'code',
>     client_id: "CLIENT_ID_PLACEHOLDER", // process.env.NEXT_PUBLIC_OAUTH_CLIENT_ID,
>     redirect_uri: `${window.location.origin}/api/auth/callback`,
>     scope: 'openid profile email',
>     state,                          // CSRF token
>     code_challenge: codeChallenge,  // PKCE challenge
>     code_challenge_method: 'S256',  // SHA-256 method
>   });
>
>   window.location.href = `https://accounts.google.com/o/oauth2/v2/auth?${params}`;
> }
>
> // Step 3: Handle callback in Next.js Route Handler
> // app/api/auth/callback/route.js
> // Next.js — requires Next.js project
> export async function GET(request) {
>   const { searchParams } = new URL(request.url);
>   const code = searchParams.get('code');
>   const state = searchParams.get('state');
>
>   // Validate state (CSRF check) — compare with what we stored
>   // In real flow, state would come from a secure cookie
>   if (!code || !state) {
>     // return NextResponse.redirect('/login?error=missing_params');
>   }
>
>   // Step 4: Exchange code for tokens (server-side, secure)
>   // const codeVerifier = getCodeVerifierFromSession(state); // Retrieve stored verifier
>   /*
>   const tokenResponse = await fetch('https://oauth2.googleapis.com/token', {
>     method: 'POST',
>     headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
>     body: new URLSearchParams({
>       grant_type: 'authorization_code',
>       client_id: process.env.OAUTH_CLIENT_ID,
>       client_secret: process.env.OAUTH_CLIENT_SECRET, // Server-side only!
>       redirect_uri: `${process.env.NEXTAUTH_URL}/api/auth/callback`,
>       code,
>       code_verifier: codeVerifier, // Prove we own the original verifier
>     }),
>   });
>
>   const tokens = await tokenResponse.json();
>   // tokens: { access_token, refresh_token, id_token, expires_in }
>   */
>   
>   // Step 5: Store tokens securely
>   // ✅ access_token → memory or httpOnly cookie (short-lived)
>   // ✅ refresh_token → httpOnly cookie, Secure, SameSite=Strict (long-lived)
>   // ❌ NEVER in localStorage
>
>   /*
>   const response = NextResponse.redirect('/dashboard');
>   response.cookies.set('refresh_token', tokens.refresh_token, {
>     httpOnly: true,
>     secure: true,
>     sameSite: 'strict',
>     maxAge: 60 * 60 * 24 * 30, // 30 days
>     path: '/api/auth', // Restrict to auth endpoints only
>   });
>   return response;
>   */
> }
> ```
>
> #### Token Storage Strategy
>
> | Token | Storage | Why |
> |---|---|---|
> | `access_token` | Memory (React state) or httpOnly cookie | Short-lived (1hr); memory is XSS-safe but lost on refresh; cookie persists |
> | `refresh_token` | httpOnly cookie only | Long-lived; must be protected from XSS; never in localStorage |
> | `id_token` (JWT) | Memory (if needed) | Parse on server; don't store client-side if avoidable |
>
> #### Refresh Token Rotation
>
> ```javascript
> // Next.js — requires Next.js project
> // app/api/auth/refresh/route.js
> export async function POST(request) {
>   const refreshToken = request.cookies.get('refresh_token')?.value;
>   if (!refreshToken) return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
>
>   /*
>   const response = await fetch('https://oauth2.googleapis.com/token', {
>     method: 'POST',
>     body: new URLSearchParams({
>       grant_type: 'refresh_token',
>       client_id: process.env.OAUTH_CLIENT_ID,
>       client_secret: process.env.OAUTH_CLIENT_SECRET,
>       refresh_token: refreshToken,
>     }),
>   });
>
>   const tokens = await response.json();
>
>   if (tokens.error) {
>     // Refresh token expired or revoked — force re-login
>     const res = NextResponse.json({ error: 'Session expired' }, { status: 401 });
>     res.cookies.delete('refresh_token');
>     return res;
>   }
>
>   // Rotation: if a new refresh_token is issued, replace the old one
>   const res = NextResponse.json({ access_token: tokens.access_token });
>   if (tokens.refresh_token) {
>     res.cookies.set('refresh_token', tokens.refresh_token, {
>       httpOnly: true, secure: true, sameSite: 'strict',
>       maxAge: 60 * 60 * 24 * 30,
>     });
>   }
>   return res;
>   */
> }
> ```
>
> #### NextAuth.js — How It Implements This Internally
>
> NextAuth abstracts the entire OAuth flow. At a senior level, you should know what's happening:
>
> ```javascript
> // Next.js — requires Next.js project
> // app/api/auth/[...nextauth]/route.js
> // import NextAuth from 'next-auth';
> // import GoogleProvider from 'next-auth/providers/google';
>
> /*
> export const { GET, POST } = NextAuth({
>   providers: [
>     GoogleProvider({
>       clientId: process.env.GOOGLE_CLIENT_ID,
>       clientSecret: process.env.GOOGLE_CLIENT_SECRET,
>       // NextAuth handles: PKCE, state, token exchange, refresh
>     }),
>   ],
>   callbacks: {
>     async jwt({ token, account }) {
>       // Persist access + refresh token in the JWT on first sign-in
>       if (account) {
>         token.accessToken = account.access_token;
>         token.refreshToken = account.refresh_token;
>         token.expiresAt = account.expires_at;
>       }
>
>       // Proactively refresh if token expires in next 60 seconds
>       if (Date.now() < token.expiresAt * 1000 - 60_000) {
>         return token; // Still valid
>       }
>
>       // Refresh the access token
>       return refreshAccessToken(token);
>     },
>     async session({ session, token }) {
>       session.accessToken = token.accessToken;
>       session.error = token.error;
>       return session;
>     },
>   },
>   // NextAuth stores sessions in encrypted JWT cookies by default
>   // Use database sessions for server-side revocation capability
> });
> */
> ```
>
> > **Senior Insight:** When asked "what's wrong with storing tokens in localStorage?" — XSS attacks can steal them. Any third-party script (npm package with XSS, browser extension, injected ad) can `localStorage.getItem('token')`. With httpOnly cookies, JavaScript cannot read them — only the browser sends them automatically. The trade-off: CSRF attacks become possible, which is why you need `SameSite=Strict` or CSRF tokens.

---

## PART C2: ABAC — ATTRIBUTE-BASED ACCESS CONTROL & TOKEN REVOCATION

### RBAC vs ABAC

| Dimension | RBAC (Role-Based) | ABAC (Attribute-Based) |
|---|---|---|
| **Logic** | `user.role === 'admin'` | `user.dept === resource.dept && resource.status === 'draft' && time < 18:00` |
| **Granularity** | Coarse (role level) | Fine (user, resource, environment attributes) |
| **Flexibility** | Low — requires creating new roles for subtle rule differences | High — dynamic boolean policy functions |
| **Complexity** | Simple | Requires policy engine and context evaluation |
| **Use Case** | Standard B2B dashboards | Multi-tenant SaaS, healthcare, finance, strict compliance |

### ABAC Policy Engine Implementation

```javascript
// policyEngine.js — Pure JavaScript Policy Engine
const policies = {
  // Can a user edit a document?
  'document:edit': (user, document) => {
    // 1. Super-admins can edit anything
    if (user.role === 'admin') return true;

    // 2. Authors can edit their own drafts
    if (document.authorId === user.id && document.status === 'draft') return true;

    // 3. Department editors can edit pending articles within their department
    if (user.role === 'editor' && user.department === document.department && document.status === 'pending') {
      return true;
    }

    return false;
  },

  // Can a user view financial payroll?
  'payroll:view': (user, record) => {
    if (user.role === 'hr') return true;
    if (record.employeeId === user.id) return true; // Own salary
    if (user.role === 'manager' && user.managedDepartment === record.department) return true;
    return false;
  }
};

function can(user, action, resource) {
  const policy = policies[action];
  if (!policy) return false;
  return policy(user, resource);
}

// Usage in Next.js Server Action
async function updateDocumentAction(docId, newContent) {
  'use server';
  const user = await getCurrentSessionUser(); // { id: 'u1', role: 'editor', department: 'engineering' }
  const doc = await db.document.findUnique({ where: { id: docId } });

  if (!can(user, 'document:edit', doc)) {
    throw new Error('403 Forbidden: You do not satisfy the ABAC policy for this resource');
  }

  return await db.document.update({
    where: { id: docId },
    data: { content: newContent, updatedAt: new Date() }
  });
}
```

### Row-Level Security (RLS) in PostgreSQL for Multi-Tenant ABAC

PostgreSQL allows evaluating security policies per-row directly at the database engine level, preventing data leaks even if application code forgets a `WHERE tenant_id = ...` filter.

```sql
-- 1. Enable RLS on the table
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

-- 2. Define policy using PostgreSQL session variables
CREATE POLICY tenant_isolation_policy ON documents
  FOR ALL
  USING (
    tenant_id = current_setting('app.current_tenant_id', true)::uuid
    OR current_setting('app.user_role', true) = 'super_admin'
  );
```

```javascript
// Prisma / pg Node.js middleware applying RLS context per request
async function executeWithRLS(tenantId, role, callback) {
  return await prisma.$transaction(async (tx) => {
    // Set local session settings scoped ONLY to this transaction
    await tx.$executeRaw`SELECT set_config('app.current_tenant_id', ${tenantId}, true)`;
    await tx.$executeRaw`SELECT set_config('app.user_role', ${role}, true)`;

    // Run application query — database automatically enforces RLS
    return await callback(tx);
  });
}
```

---

### JWT Refresh Token Revocation Strategies

Since signed JWTs are stateless and cannot be remotely "un-signed", revocation requires a server-side verification layer.

#### Strategy 1: Redis Deny-List / JTI Blocklist (Fastest O(1))

When a user logs out or changes password, add the token's unique ID (`jti`) to Redis with a TTL equal to the token's remaining lifespan.

```javascript
// Node.js Express / Route Handler
const jwt = require('jsonwebtoken');

// On Logout:
async function logoutHandler(req, res) {
  const token = req.cookies.access_token;
  if (!token) return res.json({ success: true });

  const decoded = jwt.decode(token);
  const remainingSeconds = decoded.exp - Math.floor(Date.now() / 1000);

  if (remainingSeconds > 0) {
    // Add jti to Redis with automatic TTL expiration
    await redis.set(`blocklist:${decoded.jti}`, '1', 'EX', remainingSeconds);
  }

  res.clearCookie('access_token');
  res.clearCookie('refresh_token');
  return res.json({ message: 'Logged out successfully' });
}

// On Incoming Requests:
async function authMiddleware(req, res, next) {
  const token = req.cookies.access_token;
  if (!token) return res.status(401).json({ error: 'No token' });

  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET);

    // Check Redis blocklist
    const isRevoked = await redis.exists(`blocklist:${payload.jti}`);
    if (isRevoked) {
      return res.status(401).json({ error: 'Token has been revoked' });
    }

    req.user = payload;
    next();
  } catch (err) {
    return res.status(401).json({ error: 'Invalid or expired token' });
  }
}
```

#### Strategy 2: User Token Version (Global "Log out from all devices")

```javascript
// Database Schema: User { id, email, tokenVersion: 1 }

function issueAccessToken(user) {
  return jwt.sign(
    { sub: user.id, tokenVersion: user.tokenVersion },
    process.env.JWT_SECRET,
    { expiresIn: '15m' }
  );
}

// Single database increment invalidates ALL active tokens across ALL devices instantly
async function revokeAllUserSessions(userId) {
  await db.user.update({
    where: { id: userId },
    data: { tokenVersion: { increment: 1 } }
  });
}
```

---

## PART D: SECURITY CHECKLIST & SENIOR Q&A

### Comprehensive Security Review Checklist

| Layer | Check | Status |
|---|---|---|
| **Frontend** | `dangerouslySetInnerHTML` usages audited + DOMPurify applied | ☐ |
| | No sensitive data in `localStorage` | ☐ |
| | CSP headers set (script-src, frame-ancestors) | ☐ |
| | `rel="noopener noreferrer"` on external links | ☐ |
| | Dependencies audited (`npm audit`) | ☐ |
| **Network** | HTTPS enforced everywhere (HSTS set) | ☐ |
| | CORS: explicit origin allowlist (no `*` with credentials) | ☐ |
| | Rate limiting on auth endpoints (5/min per IP) | ☐ |
| | Rate limiting on API endpoints (per user) | ☐ |
| **Backend** | All inputs validated with Zod on EVERY endpoint | ☐ |
| | No string interpolation in SQL queries | ☐ |
| | Auth tokens in httpOnly cookies (not localStorage) | ☐ |
| | Refresh token rotation implemented | ☐ |
| | Timing-safe comparison for secrets | ☐ |
| | Security headers set (X-Frame-Options, X-Content-Type-Options, HSTS) | ☐ |
| | Error messages don't expose stack traces in production | ☐ |
| | Sensitive data (passwords, tokens) never logged | ☐ |
| **Database** | App DB user has least-privilege permissions | ☐ |
| | Connection string in env vars only | ☐ |
| | All queries parameterized | ☐ |
| | Backups encrypted and tested | ☐ |

---

### Senior Engineer Q&A

**Q1: We're moving JWTs from localStorage to cookies. What new vulnerabilities appear?**

> **A:** Moving to cookies eliminates XSS-based token theft (JS can't read `httpOnly` cookies). However, it introduces **CSRF risk** — the browser auto-sends cookies on cross-site requests, so an attacker on `evil.com` could trigger state-changing requests. Mitigations: (1) Set `SameSite=Lax` — prevents cookie from being sent on cross-site POST requests. (2) For complex cross-domain setups, implement Double-Submit Cookie CSRF tokens. (3) Next.js Server Actions provide built-in origin checking, so Server Actions are naturally CSRF-safe.

---

**Q2: How does a timing attack work against webhook signature verification, and how do you prevent it?**

> **A:** Standard string comparison (`===`) returns `false` on the **first mismatched character**. By sending millions of requests with slightly different signatures and measuring response times, an attacker can determine character by character which characters match (matching characters take microseconds longer before the next check). Solution: `crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(received))` — this compares all characters in constant time regardless of where the mismatch occurs. Always use it when comparing secrets, tokens, or cryptographic signatures.

---

**Q3: A junior engineer suggests blocking `<script>` tags from user input as an XSS defense. Why is this wrong?**

> **A:** Blacklisting is fundamentally flawed. XSS doesn't require `<script>` tags: `<img src="x" onerror="evil()">`, `<svg onload="evil()">`, `<a href="javascript:evil()">`, and hundreds of other vectors bypass it. Even the `<script>` filter itself can be bypassed via obfuscation (`<scr\0ipt>`, nested tags, encoding). The only correct defense is **whitelisting** — define exactly what's allowed (e.g., `<b>`, `<i>`, `<a href>`) and sanitize everything else via a battle-tested library like DOMPurify.

---

**Q4: Explain the Token Bucket algorithm and why it's preferred for API rate limiting.**

> **A:** Token Bucket maintains a bucket that fills with tokens at a constant rate (e.g., 10 tokens/second, max 50). Each request consumes one token. If the bucket is empty, the request is rejected (429). The key advantage: it **allows short bursts** — if a user was inactive for 5 seconds, they accumulated 50 tokens and can fire 50 rapid requests. This matches real-world user behavior (inactivity → burst of activity) without penalizing them, while still protecting against sustained high-rate abuse. Fixed Window limits don't allow bursts; Token Bucket gives users a "credit" for idle time.

---

**Q5: Describe the defense-in-depth security architecture for a Next.js application.**

> **A:**
> 1. **Edge/CDN Layer:** WAF (Web Application Firewall) blocks known attack signatures, rate limits at the network level
> 2. **Middleware (Edge Runtime):** Fast checks — valid session cookie exists? Route allowed? Rate limit per IP?
> 3. **Server Components:** Verify session, check user role for UI rendering decisions
> 4. **Server Actions / Route Handlers:** THE security boundary — authenticate + validate + authorize before EVERY mutation
> 5. **Data Access Layer:** Parameterized queries only; row-level security; user can only read their own data
> 6. **Database:** Least-privilege DB user; encrypted connections; audit logs
>
> The key principle: **never trust any layer above you**. If middleware is bypassed (CVE-2025-29927), the Server Action still rejects unauthorized requests. If the client sends forged data, Zod still validates it. Defense-in-depth means multiple independent security checks.
