# 🏗️ Backend Performance, Scalability & SQL Optimization — Senior Interview Guide
> Node.js | PostgreSQL | Redis | Senior Software Engineer Level

---

## Table of Contents

- [Part A: Backend Performance & Scalability](#part-a-backend-performance--scalability)
  - [1. Horizontal Scaling (Scale Out)](#1-horizontal-scaling-scale-out)
  - [2. Vertical Scaling (Scale Up)](#2-vertical-scaling-scale-up)
  - [3. Load Balancer Algorithms — Deep Dive](#3-load-balancer-algorithms--deep-dive)
  - [4. Caching Strategies](#4-caching-strategies)
  - [5. Message Queues for Async Processing](#5-message-queues-for-async-processing)
  - [6. API Performance Patterns](#6-api-performance-patterns)
- [Part B: SQL Query Optimization](#part-b-sql-query-optimization)
  - [1. EXPLAIN ANALYZE — Master Guide](#1-explain-analyze--master-guide)
  - [2. Indexing Strategies](#2-indexing-strategies)
  - [3. N+1 Query Problem](#3-n1-query-problem)
  - [4. Query Optimization Techniques](#4-query-optimization-techniques)
  - [5. Materialized Views](#5-materialized-views)
  - [6. Database Performance Monitoring](#6-database-performance-monitoring)
  - [7. Database Design for Performance](#7-database-design-for-performance)
- [Part C: Node.js Clustering & Worker Threads](#part-c-nodejs-clustering--worker-threads)
- [Senior-Level Q&A Bank](#senior-level-qa-bank)

---

## PART A: BACKEND PERFORMANCE & SCALABILITY

### 1. Horizontal Scaling (Scale Out)

**Concept:** Add more server instances to distribute load. Instead of one big server, use many smaller identical servers behind a load balancer.

#### Stateless Application Requirement

For horizontal scaling to work, **any server must be able to handle any request** from any user.

```
❌ PROBLEM: Stateful servers
User logs in → Server A stores session in RAM
Next request routes to Server B → User appears logged out!

✅ SOLUTION: Externalize all state
Sessions → Redis (centralized, all servers can read/write)
File uploads → S3/Object Storage (not local disk)
Database → Single primary (or read-replicas)
```

```javascript
// Session with Redis (using connect-redis + express-session)
const session = require('express-session');
const { createClient } = require('redis');
const RedisStore = require('connect-redis');

const redisClient = createClient({ url: process.env.REDIS_URL });
// await redisClient.connect();

app.use(session({
  store: new RedisStore({ client: redisClient }),
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: {
    secure: process.env.NODE_ENV === 'production',
    httpOnly: true,
    maxAge: 1000 * 60 * 60 * 24 * 7, // 7 days
  },
}));
console.log('Session store configured');
```

#### Shared Resources in Scaled Environments

```javascript
// ❌ WRONG: Local disk storage (only accessible to the server that wrote it)
const { writeFileSync } = require('fs');
app.post('/upload', (req, res) => {
  writeFileSync(`./uploads/${file.name}`, fileBuffer); // Only on THIS server!
  res.json({ url: `/uploads/${file.name}` }); // 404 on other servers!
});

// ✅ CORRECT: Object storage (accessible from all servers)
const { S3Client, PutObjectCommand } = require('@aws-sdk/client-s3');
const crypto = require('crypto');
const s3 = new S3Client({ region: 'us-east-1' });

app.post('/upload', async (req, res) => {
  const key = `uploads/${crypto.randomUUID()}.${extension}`;
  await s3.send(new PutObjectCommand({
    Bucket: process.env.S3_BUCKET,
    Key: key,
    Body: fileBuffer,
    ContentType: file.mimetype,
  }));
  res.json({ url: `https://${bucket}.s3.amazonaws.com/${key}` });
});
console.log('Upload handlers configured');
```

#### Database Connection Pooling (PgBouncer)

```
Problem:
- 50 Node.js instances × 20 pool connections = 1,000 direct PostgreSQL connections
- Each PG connection forks a process (~10MB RAM) = 10GB just for connections!
- PG default max_connections = 100 → connection exhaustion!

Solution: PgBouncer (connection multiplexer)
- PgBouncer maintains a small pool of ACTUAL PG connections (e.g., 50)
- App servers connect to PgBouncer (can have 10,000 connections)
- PgBouncer rapidly shares 50 real PG connections among all 10,000 app connections
```

```bash
# PgBouncer modes:
# Session: One PG connection per client connection (least efficient)
# Transaction: PG connection released after each transaction (recommended)
# Statement: PG connection released after each statement (most efficient, but breaks multi-statement transactions)
```

#### Auto-Scaling Strategy

```yaml
# AWS Auto Scaling Group example configuration
min_instances: 2        # Always keep at least 2 for HA
desired_instances: 4    # Normal load
max_instances: 20       # Traffic spikes

scale_out_rule:
  metric: CPU Utilization
  threshold: 70%
  for_duration: 2 minutes
  add_instances: 2

scale_in_rule:
  metric: CPU Utilization
  threshold: 30%
  for_duration: 10 minutes
  remove_instances: 1
```

---

### 2. Vertical Scaling (Scale Up)

**Concept:** Give a single server more resources (CPU, RAM, faster disk).

#### Node.js Memory Limits

```bash
# V8 default heap: ~1.4GB on 64-bit systems
# If you have 16GB RAM but Node uses only 1.4GB → wasted!

# Solution: Increase the heap limit
node --max-old-space-size=8192 server.js  # 8GB heap

# In package.json
"start": "node --max-old-space-size=8192 dist/server.js"

# In Docker
ENV NODE_OPTIONS="--max-old-space-size=8192"
```

#### When Vertical Scaling Makes Sense

- **Stateful applications** that are hard to refactor (legacy systems)
- **Databases** — RDBMS scales vertically much more simply than horizontally
- **Build servers** — single-job machines that don't need to share state
- **Cost optimization** — sometimes one large server < many small servers

#### Database Read-Write Splitting

```javascript
// Conceptual — requires React/Next.js environment or similar DB setup
// Primary handles writes; Replicas handle reads
const { Pool } = require('pg');
const primaryDb = new Pool({ host: process.env.DB_PRIMARY });
const replicaDb = new Pool({ host: process.env.DB_REPLICA });

async function getUser(id) {
  // Read from replica (reduced load on primary)
  return replicaDb.query('SELECT * FROM users WHERE id = $1', [id]);
}

async function updateUser(id, data) {
  // Write ONLY to primary
  return primaryDb.query('UPDATE users SET ... WHERE id = $1', [id]);
}
console.log('Read-write splitting functions initialized');
```

---

### 3. Load Balancer Algorithms — Deep Dive

#### Algorithm Comparison Table

| Algorithm | Distribution Method | Ideal Use Case | Limitation |
|---|---|---|---|
| **Round Robin** | Sequential rotation (A→B→C→A) | Uniform servers, short requests | Ignores server load |
| **Weighted Round Robin** | More requests to higher-weight servers | Mixed hardware capacities | Static weights, not adaptive |
| **Least Connections** | Route to server with fewest active connections | Long-lived connections (WebSockets, file transfers) | Doesn't account for connection weight |
| **Least Response Time** | Route to fastest responding server | Real-time apps, minimize TTFB | Requires active monitoring |
| **IP Hash (Sticky)** | Hash client IP → always same server | Stateful apps, WebSockets (without Redis) | Bad failover — if server dies, all its users affected |
| **Random** | Random server selection | Very large clusters, uniform servers | Statistical variance |
| **Resource-Based** | Agent reports CPU/RAM → route to least loaded | Variable workloads, heavy compute | Overhead of agent communication |

#### Detailed Algorithm Explanations

```
ROUND ROBIN:
  Request 1 → Server A
  Request 2 → Server B
  Request 3 → Server C
  Request 4 → Server A (loops)

  Best when: All servers have identical capacity and requests take similar time.

LEAST CONNECTIONS:
  Server A: 50 active connections
  Server B: 12 active connections  ← Next request goes here!
  Server C: 30 active connections

  Best when: Request duration varies significantly (video streaming vs. quick API calls).

LEAST RESPONSE TIME (for real-time applications):
  Server A: avg 120ms response
  Server B: avg 45ms response     ← Next request goes here!
  Server C: avg 80ms response

  Best when: User experience is time-sensitive (live trading, gaming, real-time dashboards).

IP HASH:
  SHA256(client IP) % num_servers = always same server
  Risk: If server 2 dies, all clients hashed to server 2 simultaneously reconnect to others → spike!
```

#### Layer 4 vs Layer 7 Load Balancing

```
Layer 4 (Transport Layer — TCP/UDP):
  - Routes based on IP address and port
  - Very fast, no HTTP parsing
  - Cannot route based on URL path, headers, or cookies
  - Example: AWS Network Load Balancer (NLB)
  - Use for: Non-HTTP traffic, ultra-low latency

Layer 7 (Application Layer — HTTP):
  - Inspects HTTP content: URL, headers, cookies, body
  - Can route /api/* → Node.js, /static/* → S3, based on geography
  - Session persistence (stick by cookie)
  - SSL termination
  - Example: AWS Application Load Balancer (ALB), Nginx
  - Use for: Web applications, API gateways
```

#### Health Checks

```javascript
// Your app should expose a health endpoint
app.get('/health', async (req, res) => {
  try {
    // Check critical dependencies
    await db.query('SELECT 1');          // DB responsive?
    await redisClient.ping();           // Redis responsive?

    res.json({
      status: 'healthy',
      timestamp: new Date().toISOString(),
      uptime: process.uptime(),
      memory: process.memoryUsage(),
    });
  } catch (error) {
    // Return 503 so load balancer removes this instance
    res.status(503).json({ status: 'unhealthy', error: error.message });
  }
});

// Health check config on load balancer:
// Interval: every 10s
// Healthy threshold: 2 consecutive successes
// Unhealthy threshold: 3 consecutive failures
// Timeout: 5s per check
```

#### Blue-Green Deployment

```
Blue (current production):    v1.0 → all traffic
Green (new deployment):       v2.0 → no traffic yet

Process:
1. Deploy v2.0 to Green environment
2. Run health checks on Green
3. Run smoke tests on Green
4. Switch LB: 100% traffic → Green
5. Keep Blue alive for 30 min (quick rollback if issues)
6. Decommission Blue

Advantage: Zero downtime, instant rollback
Cost: Need 2x infrastructure during transition
```

---

### 4. Caching Strategies

#### Caching Strategy Comparison

| Strategy | Read | Write | Consistency | Use Case |
|---|---|---|---|---|
| **Cache-Aside (Lazy Loading)** | Cache first, DB on miss | App updates cache | Eventually consistent | Read-heavy, infrequent writes |
| **Write-Through** | Cache first | Write to cache AND DB simultaneously | Strong | Read-heavy, writes tolerable latency |
| **Write-Behind (Write-Back)** | Cache first | Write to cache only; async DB sync | Eventually consistent | Write-heavy, can tolerate some data loss risk |
| **Read-Through** | Cache fetches from DB on miss | Same as Cache-Aside | Eventually consistent | When you want cache to be transparent |

#### Cache-Aside Implementation (Redis)

```javascript
const { createClient } = require('redis');
const redis = createClient({ url: process.env.REDIS_URL });

async function getProduct(productId) {
  const cacheKey = `product:${productId}`;

  // 1. Try cache first
  const cached = await redis.get(cacheKey);
  if (cached) {
    return JSON.parse(cached); // Cache HIT
  }

  // 2. Cache MISS → fetch from DB
  const product = await db.products.findUnique({ where: { id: productId } });

  if (product) {
    // 3. Populate cache (TTL = 1 hour)
    await redis.setEx(cacheKey, 3600, JSON.stringify(product));
  }

  return product;
}

// Cache invalidation on write
async function updateProduct(productId, data) {
  const updated = await db.products.update({ where: { id: productId }, data });

  // Invalidate the cached entry
  await redis.del(`product:${productId}`);

  return updated;
}
console.log('Cache functions defined');
```

#### Cache Stampede (Thundering Herd) Solutions

```
Problem:
A popular item's cache expires at 3:00 PM.
10,000 requests arrive at 3:00:00.001 PM.
All 10,000 see cache miss → all query the database → DB crashes.

Solutions:
```

```javascript
// Solution 1: Mutex Lock (Redis-based)
async function getWithLock(key, fetchFn) {
  const cached = await redis.get(key);
  if (cached) return JSON.parse(cached);

  const lockKey = `lock:${key}`;
  const lockAcquired = await redis.set(lockKey, '1', { NX: true, EX: 10 }); // 10s lock

  if (lockAcquired) {
    try {
      // We got the lock — fetch from DB
      const data = await fetchFn();
      await redis.setEx(key, 3600, JSON.stringify(data));
      return data;
    } finally {
      await redis.del(lockKey); // Release lock
    }
  } else {
    // Another process is fetching — wait briefly and retry
    await new Promise(resolve => setTimeout(resolve, 100));
    return getWithLock(key, fetchFn); // Retry
  }
}

// Solution 2: Stale-While-Revalidate (serve stale, update in background)
async function getWithSWR(key, fetchFn, ttl = 3600) {
  const cached = await redis.get(key);

  if (cached) {
    const { data, expiresAt } = JSON.parse(cached);

    // If expiring soon (within 5% of TTL), refresh in background
    if (expiresAt - Date.now() < ttl * 1000 * 0.05) {
      fetchFn().then(fresh => {
        redis.setEx(key, ttl, JSON.stringify({ data: fresh, expiresAt: Date.now() + ttl * 1000 }));
      }).catch(console.error);
    }

    return data; // Return possibly stale data immediately
  }

  const data = await fetchFn();
  await redis.setEx(key, ttl, JSON.stringify({ data, expiresAt: Date.now() + ttl * 1000 }));
  return data;
}
console.log('Stampede mitigation functions created');
```

---

### 5. Message Queues for Async Processing

Move long-running tasks out of the request-response cycle.

#### BullMQ with Redis (Node.js Standard)

```javascript
const { Queue, Worker, QueueEvents } = require('bullmq');

const connection = { host: 'localhost', port: 6379 };

// === PRODUCER (in API route handler) ===
const emailQueue = new Queue('emails', { connection });
const imageQueue = new Queue('image-processing', { connection });

async function POST(request) {
  const { userId, email } = await request.json();

  // Don't send email synchronously — add to queue and respond immediately
  await emailQueue.add('welcome-email', { userId, email }, {
    attempts: 3,                    // Retry up to 3 times on failure
    backoff: { type: 'exponential', delay: 1000 }, // 1s, 2s, 4s delays
    removeOnComplete: 100,          // Keep last 100 completed jobs
    removeOnFail: 200,              // Keep last 200 failed jobs
  });

  return Response.json({ message: 'Registration successful' }); // Instant response!
}

// === CONSUMER (separate worker process) ===
const emailWorker = new Worker('emails', async (job) => {
  const { userId, email } = job.data;

  await sendWelcomeEmail(email); // Potentially slow SMTP call
  await db.users.update({ where: { id: userId }, data: { emailVerified: true } });

  return { sent: true, timestamp: new Date().toISOString() };
}, { connection, concurrency: 5 }); // Process 5 jobs simultaneously

emailWorker.on('completed', (job, result) => {
  console.log(`Email job ${job.id} completed:`, result);
});

emailWorker.on('failed', (job, err) => {
  console.error(`Email job ${job?.id} failed:`, err.message);
  // After all retries exhausted, job goes to the failed set (Dead Letter Queue)
});
console.log('Queue system set up');
```

---

### 6. API Performance Patterns

#### Connection Pooling for External APIs

```javascript
const https = require('https');

// Without keep-alive: new TCP connection for EVERY request (slow!)
// With keep-alive: reuse existing TCP connection

const agent = new https.Agent({
  keepAlive: true,
  keepAliveMsecs: 30000, // Keep connections alive for 30 seconds
  maxSockets: 50,         // Max 50 concurrent connections
  timeout: 5000,
});

async function fetchData() {
  const response = await fetch('https://api.example.com/data', {
    agent,
  });
  console.log('Fetch completed');
}
```

#### Response Compression

```javascript
// ✅ Best practice: compression at Nginx/CDN level, not Node.js
// (Saves CPU on your Node.js process)

// Nginx config:
// gzip on;
// gzip_types text/plain application/json application/javascript text/css;
// gzip_min_length 1024;

// For Brotli (better compression than gzip):
// brotli on;
// brotli_types application/json text/plain;
```

---

## PART B: SQL QUERY OPTIMIZATION

### 1. EXPLAIN ANALYZE — Master Guide

`EXPLAIN` shows the query planner's estimated plan.  
`EXPLAIN ANALYZE` **actually executes** the query and shows real timing data.

```sql
-- Full command with all useful options
EXPLAIN (
  ANALYZE,      -- Execute the query and show real times
  BUFFERS,      -- Show cache hits vs disk reads
  FORMAT JSON   -- Machine-readable output for tooling
)
SELECT u.name, COUNT(p.id) as post_count
FROM users u
LEFT JOIN posts p ON p.user_id = u.id
WHERE u.created_at > '2024-01-01'
GROUP BY u.id
ORDER BY post_count DESC
LIMIT 10;
```

#### Key Fields to Read

```
Node Type: Hash Join  (cost=100.00..250.00 rows=500 width=64)
                           ↑ startup  ↑ total     ↑ estimated ↑ bytes/row
           (actual time=15.000..89.000 rows=487 loops=1)
                           ↑ startup  ↑ total    ↑ REAL rows  ↑ executions

Key fields:
  cost=startup..total  — Estimated work (dimensionless planner units)
  actual time=X..Y ms  — Real execution time in milliseconds
  rows=N               — Estimated rows (compare to actual for stale stats)
  loops=N              — How many times this node executed (dangerous if high!)
  Buffers: shared hit=1000, read=50  — Cache hits vs disk reads
```

#### Node Types (Worst to Best)

```
1. Seq Scan (Sequential Scan):
   - Reads EVERY row in the table
   - Bad on large tables (acceptable on small tables < 1000 rows)
   - Fix: Add an appropriate index

2. Bitmap Heap Scan:
   - Uses an index to build a bitmap of row locations
   - Then reads only those table pages
   - Better than Seq Scan; worse than Index Scan for selective queries

3. Index Scan:
   - Traverses the B-Tree to find matching rows
   - Then fetches each matching row from the table (heap)
   - Good for selective queries

4. Index Only Scan:
   - ALL data needed is in the index itself
   - Zero table (heap) access required
   - Best possible for read performance!
```

#### Practical Debugging Workflow

```sql
-- Step 1: Run EXPLAIN ANALYZE
EXPLAIN ANALYZE
SELECT * FROM orders WHERE customer_id = 123 AND status = 'pending';
-- Output: Seq Scan on orders (cost=0.00..45000.00 rows=3 width=200)
--                             (actual time=150.000..2890.000 rows=3 loops=1)
-- 🚨 RED FLAG: Seq Scan on 1M row table to find 3 rows! Missing index!

-- Step 2: Check for stale statistics
-- If estimated rows ≠ actual rows significantly:
ANALYZE orders; -- Update table statistics
-- Or: VACUUM ANALYZE orders; (also cleans dead tuples)

-- Step 3: Add the index
CREATE INDEX CONCURRENTLY idx_orders_customer_status
ON orders(customer_id, status);
-- CONCURRENTLY: doesn't lock the table while building!

-- Step 4: Re-run EXPLAIN ANALYZE
EXPLAIN ANALYZE
SELECT * FROM orders WHERE customer_id = 123 AND status = 'pending';
-- Output: Index Scan using idx_orders_customer_status
--         (cost=0.42..12.50 rows=3 width=200)
--         (actual time=0.100..0.150 rows=3 loops=1)
-- ✅ 2890ms → 0.15ms improvement!
```

---

### 2. Indexing Strategies

#### Index Types

| Type | Best For | Example |
|---|---|---|
| **B-Tree** (default) | `=`, `<`, `>`, `BETWEEN`, `LIKE 'abc%'`, `ORDER BY` | Most columns |
| **Hash** | `=` only, faster than B-Tree for equality | Rarely used |
| **GIN** | Arrays, JSONB, full-text search | `tags @> '{react}'` |
| **GiST** | Geometric, range types, full-text | PostGIS locations |
| **BRIN** | Very large tables with natural ordering | Timestamp columns in append-only logs |

#### Composite Index — Column Order Matters!

```sql
-- Index on (last_name, first_name, email)
-- Leftmost prefix rule:

-- ✅ Uses the index (matches leftmost prefix)
SELECT * FROM users WHERE last_name = 'Smith';
SELECT * FROM users WHERE last_name = 'Smith' AND first_name = 'John';
SELECT * FROM users WHERE last_name = 'Smith' AND first_name = 'John' AND email = 'j@j.com';

-- ❌ Cannot use the index (skips leftmost column)
SELECT * FROM users WHERE first_name = 'John';     -- No last_name!
SELECT * FROM users WHERE email = 'j@j.com';       -- No last_name!
```

#### Partial Index (Index Only a Subset of Rows)

```sql
-- ❌ Full index: includes all users (active + inactive + deleted)
CREATE INDEX idx_users_email ON users(email);

-- ✅ Partial index: only active users (much smaller, faster)
CREATE INDEX idx_active_users_email ON users(email)
WHERE status = 'active' AND is_deleted = false;

-- This query will use the partial index:
SELECT * FROM users WHERE email = 'john@example.com' AND status = 'active' AND is_deleted = false;

-- Use case: High-cardinality status column where 95% of queries target one status value
```

#### Covering Index (Enable Index Only Scan)

```sql
-- Normal index: index → row pointer → heap access (two lookups)
CREATE INDEX idx_orders_user ON orders(user_id);

-- Covering index: all needed data is IN the index (no heap access!)
CREATE INDEX idx_orders_user_covering ON orders(user_id)
INCLUDE (total_amount, created_at, status);

-- Query that benefits from covering index:
SELECT user_id, total_amount, created_at, status
FROM orders
WHERE user_id = 123;
-- → Index Only Scan (no heap access)
```

#### Expression/Functional Index

```sql
-- Without index: query forces lowercase conversion on every row
SELECT * FROM users WHERE LOWER(email) = 'john@example.com';
-- → Full table scan (can't use index on email column)

-- With expression index:
CREATE INDEX idx_users_email_lower ON users(LOWER(email));

-- Now the query uses the index!
SELECT * FROM users WHERE LOWER(email) = 'john@example.com';
-- → Index Scan using idx_users_email_lower
```

#### When NOT to Index

```
✅ Index when:
  - Column frequently appears in WHERE clauses
  - Column used in JOIN conditions
  - Column used in ORDER BY / GROUP BY
  - High selectivity (many unique values)
  - Table has >1,000 rows

❌ Don't index when:
  - Small table (full scan is faster than index overhead)
  - Column has very low cardinality (boolean, status with 2 values — use partial index instead)
  - Write-heavy table (every INSERT/UPDATE/DELETE must also update all indexes)
  - Column rarely queried
```

---

### 3. N+1 Query Problem

#### The Classic N+1 Problem

```javascript
// Conceptual — requires Prisma environment
// ❌ N+1: 1 query to get users + N queries to get posts for each user
async function getNPlusOne(prisma) {
  const users = await prisma.user.findMany(); // 1 query

  for (const user of users) {
    const posts = await prisma.post.findMany({
      where: { authorId: user.id } // 1 query PER user = N queries
    });
    user.posts = posts;
  }
  return users;
}
// Total: 1 + N queries. If N=100, that's 101 queries!

// ✅ Fix 1: Eager Loading (JOIN in one query)
async function getEager(prisma) {
  const users = await prisma.user.findMany({
    include: { posts: true } // Single query with JOIN
  });
  return users;
}

// ✅ Fix 2: Selective fields to reduce data
async function getSelective(prisma) {
  const users = await prisma.user.findMany({
    select: {
      id: true,
      name: true,
      posts: {
        select: { id: true, title: true, createdAt: true } // Only what you need
      }
    }
  });
  return users;
}
console.log('N+1 query examples defined');
```

#### DataLoader Pattern — For GraphQL and Complex Batching

```javascript
const DataLoader = require('dataloader');

// DataLoader batches multiple individual load() calls into ONE query
// Using the Event Loop's microtask queue

const postLoader = new DataLoader(
  async (userIds) => {
    // Called ONCE with all accumulated IDs
    console.log(`Fetching posts for ${userIds.length} users in ONE query`);

    const posts = await db.query(
      'SELECT * FROM posts WHERE author_id = ANY($1::uuid[])',
      [userIds]
    );

    // Group by userId and return in EXACT SAME ORDER as userIds
    const postsByUserId = posts.reduce((acc, post) => {
      if (!acc[post.author_id]) acc[post.author_id] = [];
      acc[post.author_id].push(post);
      return acc;
    }, {});

    return userIds.map(id => postsByUserId[id] ?? []);
  },
  {
    cache: true,           // Cache results within request scope
    maxBatchSize: 100,     // Max 100 IDs per batch
  }
);

// Usage in GraphQL resolvers
const resolvers = {
  User: {
    posts: (user) => postLoader.load(user.id), // Deferred!
    // Multiple calls to postLoader.load() in the same tick are batched
  }
};

// In a single GraphQL query fetching 50 users + their posts:
// Without DataLoader: 51 queries
// With DataLoader: 2 queries (1 for users, 1 for ALL their posts)
console.log('DataLoader and resolvers initialized');
```

#### Detection: Find N+1 in Development

```javascript
// Prisma query logging
const { PrismaClient } = require('@prisma/client');
const prisma = new PrismaClient({
  log: [
    { emit: 'event', level: 'query' },
  ],
});

let queryCount = 0;
prisma.$on('query', (e) => {
  queryCount++;
  console.log(`Query ${queryCount}: ${e.query} (${e.duration}ms)`);
});

// If you see the same query repeated many times with different WHERE values → N+1!
```

---

### 4. Query Optimization Techniques

#### SARGable vs Non-SARGable Predicates

```sql
-- SARGable = Search Argument Able → CAN use an index
-- Non-SARGable → Forces Seq Scan (function applied to indexed column prevents index use)

-- ❌ Non-SARGable (function on indexed column)
WHERE YEAR(created_at) = 2024           -- Function wrapping the column
WHERE LOWER(email) = 'john@example.com' -- Unless expression index exists
WHERE CONCAT(first_name, last_name) = 'JohnDoe'
WHERE created_at::date = '2024-01-01'   -- Cast breaks index use

-- ✅ SARGable equivalents
WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01'
WHERE email = 'john@example.com' -- (if already lowercase in DB or with expression index)
WHERE first_name = 'John' AND last_name = 'Doe'
WHERE created_at >= '2024-01-01'::timestamp AND created_at < '2024-01-02'::timestamp
```

#### Cursor-Based vs Offset Pagination

```sql
-- ❌ Offset pagination: GETS SLOWER as offset increases
-- PostgreSQL must SCAN AND DISCARD 1,000,000 rows
SELECT * FROM posts ORDER BY id LIMIT 10 OFFSET 1000000;

-- ✅ Cursor-based: CONSTANT TIME regardless of depth
-- B-Tree index jump to the cursor position directly
SELECT * FROM posts
WHERE id > :lastSeenId   -- lastSeenId is the cursor
ORDER BY id
LIMIT 10;
```

```javascript
// Prisma cursor pagination
async function getPosts(cursor, pageSize = 10) {
  const posts = await prisma.post.findMany({
    take: pageSize + 1, // Take one extra to check if there's a next page
    cursor: cursor ? { id: cursor } : undefined,
    skip: cursor ? 1 : 0, // Skip the cursor itself
    orderBy: { id: 'asc' },
  });

  const hasNextPage = posts.length > pageSize;
  const items = hasNextPage ? posts.slice(0, -1) : posts;
  const nextCursor = hasNextPage ? items[items.length - 1].id : null;

  return { items, nextCursor, hasNextPage };
}
console.log('Cursor pagination function created');
```

#### Batch Large Updates

```sql
-- ❌ Slow: 1 million individual UPDATE statements (network round trips!)
for id in ids:
  UPDATE posts SET status = 'archived' WHERE id = id;

-- ✅ Fast: Batch update with IN clause
UPDATE posts SET status = 'archived'
WHERE id = ANY(ARRAY[1, 2, 3, ...1000]);

-- ✅ For millions of rows: Process in chunks to avoid long-running transactions
DO $$
DECLARE
  updated_count INT;
BEGIN
  LOOP
    UPDATE posts SET status = 'archived'
    WHERE id IN (
      SELECT id FROM posts WHERE status = 'old' AND updated_at < '2023-01-01' LIMIT 1000
    );
    GET DIAGNOSTICS updated_count = ROW_COUNT;
    EXIT WHEN updated_count = 0;
    PERFORM pg_sleep(0.1); -- Brief pause to let other queries run
  END LOOP;
END $$;
```

---

### 5. Materialized Views

#### Regular View vs Materialized View

```sql
-- Regular View: Virtual table — query runs every time you SELECT from it
CREATE VIEW user_stats AS
SELECT
  u.id,
  u.name,
  COUNT(p.id) AS post_count,
  AVG(p.views) AS avg_views,
  SUM(p.revenue) AS total_revenue
FROM users u
LEFT JOIN posts p ON p.user_id = u.id
GROUP BY u.id, u.name;

SELECT * FROM user_stats WHERE id = 123; -- Runs the full aggregation EVERY query!

-- Materialized View: Stored result on disk — query reads pre-computed data
CREATE MATERIALIZED VIEW user_stats_mv AS
SELECT
  u.id,
  u.name,
  COUNT(p.id) AS post_count,
  AVG(p.views) AS avg_views,
  SUM(p.revenue) AS total_revenue
FROM users u
LEFT JOIN posts p ON p.user_id = u.id
GROUP BY u.id, u.name;

SELECT * FROM user_stats_mv WHERE id = 123; -- Instant! Reads from disk
```

#### Refreshing Materialized Views

```sql
-- ❌ Blocks all reads during refresh (not suitable for production)
REFRESH MATERIALIZED VIEW user_stats_mv;

-- ✅ Non-blocking refresh (allows concurrent reads)
-- Requires a UNIQUE index on the MV!
CREATE UNIQUE INDEX ON user_stats_mv(id);
REFRESH MATERIALIZED VIEW CONCURRENTLY user_stats_mv;
```

#### Automated Refresh Strategies

```sql
-- Strategy 1: pg_cron (scheduled refresh)
SELECT cron.schedule(
  'refresh-user-stats',
  '0 * * * *',  -- Every hour
  $$REFRESH MATERIALIZED VIEW CONCURRENTLY user_stats_mv$$
);

-- Strategy 2: Trigger-based refresh (on writes)
CREATE OR REPLACE FUNCTION refresh_user_stats()
RETURNS TRIGGER AS $$
BEGIN
  REFRESH MATERIALIZED VIEW CONCURRENTLY user_stats_mv;
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER refresh_stats_on_post_change
AFTER INSERT OR UPDATE OR DELETE ON posts
FOR EACH STATEMENT EXECUTE FUNCTION refresh_user_stats();
-- ⚠️ Warning: Trigger-based refresh can be slow for high-write tables
```

#### Practical Example: Analytics Dashboard

```javascript
// Conceptual — requires Prisma environment
// Instead of this query running on EVERY dashboard page load (2-5 seconds):
async function getStatsSlow(prisma) {
  const stats = await prisma.$queryRaw`
    SELECT
      DATE_TRUNC('month', created_at) as month,
      COUNT(*) as orders,
      SUM(total_amount) as revenue,
      AVG(total_amount) as avg_order_value
    FROM orders
    WHERE created_at >= NOW() - INTERVAL '12 months'
    GROUP BY DATE_TRUNC('month', created_at)
    ORDER BY month DESC
  `; // Scans millions of rows!
  return stats;
}

// Use a Materialized View refreshed hourly:
async function getStatsFast(prisma) {
  const stats = await prisma.$queryRaw`
    SELECT * FROM monthly_sales_mv
    ORDER BY month DESC
    LIMIT 12
  `; // Instant!
  return stats;
}
console.log('Stats queries defined');
```

---

### 6. Database Performance Monitoring

```sql
-- Find the slowest queries (requires pg_stat_statements extension)
SELECT
  round(total_exec_time::numeric / calls, 2) AS avg_ms,
  calls,
  round(total_exec_time::numeric, 2) AS total_ms,
  query
FROM pg_stat_statements
ORDER BY avg_ms DESC
LIMIT 10;

-- Find tables with high sequential scan rates (missing indexes!)
SELECT
  relname AS table_name,
  seq_scan,
  idx_scan,
  round(100.0 * seq_scan / (seq_scan + idx_scan + 1), 2) AS seq_scan_pct
FROM pg_stat_user_tables
WHERE seq_scan + idx_scan > 100 -- Only tables with significant traffic
ORDER BY seq_scan_pct DESC;
-- High seq_scan_pct on large tables = missing indexes!

-- Check index usage
SELECT
  indexrelname AS index_name,
  relname AS table_name,
  idx_scan AS times_used
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;
-- Indexes with 0 or very low idx_scan may be safe to drop!

-- Enable slow query logging (postgresql.conf)
-- log_min_duration_statement = 1000  # Log queries > 1 second
```

---

### 7. Database Design for Performance

#### UUID vs BIGSERIAL Primary Keys

```sql
-- UUIDv4 (random): causes B-Tree fragmentation!
-- Random insertions split B-Tree pages unpredictably
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(), -- Random → fragmentation
  ...
);

-- BIGSERIAL (integer): sequential → B-Tree pages fill linearly
CREATE TABLE users (
  id BIGSERIAL PRIMARY KEY, -- Sequential → no fragmentation, smaller index
  ...
);

-- UUIDv7 (time-sortable): combines UUID benefits + sequential ordering
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_uuid_v7(), -- Sequential → like BIGSERIAL!
  ...
);
-- UUIDv7 gives you globally unique IDs with B-Tree performance!
```

#### Soft Deletes & Partial Indexes

```sql
-- Soft delete: set is_deleted = true instead of actual DELETE

-- ❌ Without partial index: every query must filter is_deleted = false
-- Existing indexes become less selective (include deleted rows)
CREATE INDEX idx_users_email ON users(email);
-- Query: WHERE email = 'x@x.com' AND is_deleted = false
-- Index scan finds row → then checks is_deleted... wasted lookups if many deleted rows

-- ✅ With partial index: index ONLY covers non-deleted rows
CREATE INDEX idx_active_users_email ON users(email)
WHERE is_deleted = false;
-- Much smaller, faster index! Only includes the rows your queries actually need

-- Add to all queries:
SELECT * FROM users WHERE email = 'x@x.com' AND is_deleted = false;
-- ↑ This matches the partial index condition → uses the index
```

---

## PART C: NODE.JS CLUSTERING & WORKER THREADS

#### The Single-Thread Limitation

```
Node.js runs on a single thread.
CPU with 8 cores? Node.js uses only 1!
Heavy CPU computation on the main thread? All API requests hang until it finishes.
```

#### Cluster Module (Multi-Core Utilization)

```javascript
import cluster from 'cluster';
import os from 'os';
import path from 'path';

if (cluster.isPrimary) {
  const numCPUs = os.cpus().length;
  console.log(`Primary ${process.pid} running on ${numCPUs} cores`);

  // Fork one worker per CPU core
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }

  // Auto-restart crashed workers
  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died (${signal || code}). Restarting...`);
    cluster.fork();
  });
} else {
  // Worker processes run the actual server
  await import('./server.js'); // Your Express/Fastify app
  console.log(`Worker ${process.pid} started`);
}

// OR: Use PM2 (simpler, production-ready)
// pm2 start app.js -i max --name api  (max = one per CPU core)
// pm2 start app.js -i 4               (exactly 4 workers)
```

#### Worker Threads (CPU-Bound Tasks)

```javascript
// main.ts — API server
import { Worker } from 'worker_threads';

app.post('/resize-image', async (req, res) => {
  // ❌ Blocking: freezes ALL other requests for 2 seconds
  // const resized = sharpResize(imageBuffer); // CPU-intensive!

  // ✅ Non-blocking: offload to Worker Thread
  const resized = await runInWorker('./workers/image-resizer.js', {
    buffer: imageBuffer,
    width: 800,
    height: 600,
  });

  res.send(resized);
});

function runInWorker(workerPath: string, data: any): Promise<any> {
  return new Promise((resolve, reject) => {
    const worker = new Worker(workerPath, { workerData: data });
    worker.on('message', resolve);
    worker.on('error', reject);
    worker.on('exit', code => {
      if (code !== 0) reject(new Error(`Worker exited with code ${code}`));
    });
  });
}
```

```javascript
// workers/image-resizer.js
import { workerData, parentPort } from 'worker_threads';
import sharp from 'sharp';

const { buffer, width, height } = workerData;

const resized = await sharp(buffer)
  .resize(width, height, { fit: 'inside' })
  .webp({ quality: 85 })
  .toBuffer();

parentPort?.postMessage(resized);
// Event Loop of the MAIN thread was free this whole time!
```

#### When to Use What

| Scenario | Solution |
|---|---|
| Scale generic API server across CPU cores | `cluster` module or PM2 |
| CPU-intensive per-request operations (image resize, PDF generation) | Worker Threads |
| Spawn external programs (Python scripts, shell commands) | `child_process.spawn` |
| Parallel data processing tasks in background | Worker Threads |

---

## PART B (EXPANDED): TRANSACTION ISOLATION & DEADLOCKS

### Transaction Isolation Levels

Isolation levels control how transaction changes are visible to other concurrent transactions. They are a trade-off between **consistency** and **performance**.

```sql
-- Set isolation level for a transaction
BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
-- ... queries ...
COMMIT;
```

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | Use Case |
|---|---|---|---|---|
| READ UNCOMMITTED | ❌ Possible | ❌ Possible | ❌ Possible | Almost never used in PostgreSQL |
| READ COMMITTED | ✅ Prevented | ❌ Possible | ❌ Possible | **Default in PostgreSQL** |
| REPEATABLE READ | ✅ Prevented | ✅ Prevented | ❌ Possible* | Financial reports, consistent reads |
| SERIALIZABLE | ✅ Prevented | ✅ Prevented | ✅ Prevented | Bank transfers, inventory deduction |

> *PostgreSQL's REPEATABLE READ also prevents phantom reads (unlike the SQL standard).

#### READ COMMITTED (Default)
```sql
-- Transaction A sees only COMMITTED data at the time of each statement.
-- Two SELECTs in the same transaction CAN return different results
-- if another transaction commits between them.

-- T1 (your transaction)          T2 (concurrent)
SELECT balance FROM accounts      -- T2 starts
WHERE id = 1; -- Returns 100      UPDATE accounts SET balance = 50
                                   WHERE id = 1; COMMIT;
SELECT balance FROM accounts
WHERE id = 1; -- Returns 50 ← Non-repeatable read!
```

#### REPEATABLE READ
```sql
-- T1 sees a snapshot of committed data taken at transaction START.
-- All reads within T1 are consistent, even if T2 commits changes.

BEGIN;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
-- Generate a consistent financial report:
SELECT SUM(balance) FROM accounts; -- Snapshot taken here
-- ... even if other transactions commit, snapshot doesn't change ...
SELECT COUNT(*) FROM transactions WHERE date = today; -- Same snapshot
COMMIT;
```

#### SERIALIZABLE (Strongest)
```sql
-- Transactions execute as if they ran one-at-a-time.
-- PostgreSQL uses Serializable Snapshot Isolation (SSI) — no locks,
-- detects serialization anomalies and rolls back one transaction.

-- Classic problem: Two users simultaneously book the last seat
BEGIN;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

SELECT COUNT(*) FROM seats WHERE available = true; -- Both see 1

-- Both execute:
UPDATE seats SET available = false, user_id = $userId
WHERE id = (SELECT id FROM seats WHERE available = true LIMIT 1);

COMMIT;
-- PostgreSQL detects the serialization anomaly and rolls back one.
-- The rolled-back transaction gets error 40001 (serialization_failure)
-- Application should retry.
```

**Retry logic for SERIALIZABLE transactions:**
```javascript
async function bookSeatWithRetry(userId, maxRetries = 3) {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      await prisma.$transaction(async (tx) => {
        await tx.$executeRaw`SET TRANSACTION ISOLATION LEVEL SERIALIZABLE`;
        const seat = await tx.seat.findFirst({ where: { available: true } });
        if (!seat) throw new Error('No seats available');
        await tx.seat.update({
          where: { id: seat.id },
          data: { available: false, userId },
        });
      });
      console.log('Seat booked successfully');
      return; // Success
    } catch (err) {
      if (err.code === 'P2034' || err.message?.includes('40001')) {
        // Serialization failure — retry
        await new Promise(r => setTimeout(r, Math.random() * 100 * (attempt + 1))); // Jittered backoff
        continue;
      }
      throw err; // Different error — don't retry
    }
  }
  throw new Error('Max retries exceeded');
}
console.log('Retry logic defined');
```

---

### Deadlock Detection and Prevention

A deadlock occurs when two transactions each hold a lock the other needs, creating a circular wait.

```
T1: LOCK row A → waiting for row B
T2: LOCK row B → waiting for row A
⇒ Neither can proceed → Deadlock!
```

PostgreSQL **automatically detects deadlocks** and kills one transaction with:
`ERROR: deadlock detected DETAIL: Process X waits for ShareLock on transaction Y`

#### Prevention: Always Lock in Consistent Order

```javascript
// ❌ DEADLOCK PRONE: Different transactions lock in different orders
// Transaction 1: locks account 1, then account 2
// Transaction 2: locks account 2, then account 1
async function transfer_UNSAFE(fromId, toId, amount) {
  await prisma.$transaction(async (tx) => {
    await tx.$executeRaw`SELECT * FROM accounts WHERE id = ${fromId} FOR UPDATE`;
    await tx.$executeRaw`SELECT * FROM accounts WHERE id = ${toId} FOR UPDATE`;
    // ❌ If concurrent transfer goes toId→fromId order: DEADLOCK
  });
}

// ✅ SAFE: Always lock the lower ID first (consistent ordering)
async function transfer_SAFE(fromId, toId, amount) {
  // Sort IDs to ensure consistent lock order regardless of transfer direction
  const [firstId, secondId] = [fromId, toId].sort();

  await prisma.$transaction(async (tx) => {
    // Always lock in alphabetical/numerical order
    const [first, second] = await Promise.all([
      tx.$executeRaw`SELECT * FROM accounts WHERE id = ${firstId} FOR UPDATE`,
      tx.$executeRaw`SELECT * FROM accounts WHERE id = ${secondId} FOR UPDATE`,
    ]);

    // Determine which is from/to based on original args
    const fromAcc = firstId === fromId ? first : second;
    // ... perform the transfer
  });
  console.log('Safe transfer complete');
}
```

#### Prevention: Use `NOWAIT` and `SKIP LOCKED`

```sql
-- NOWAIT: Fail immediately instead of waiting for lock (prevents long waits)
SELECT * FROM jobs WHERE status = 'pending'
FOR UPDATE NOWAIT; -- Throws error if row is locked
-- Application can immediately try a different row or retry later

-- SKIP LOCKED: Skip locked rows (perfect for job queue workers)
-- Multiple workers can process the queue without blocking each other!
SELECT * FROM jobs
WHERE status = 'pending'
ORDER BY created_at
LIMIT 1
FOR UPDATE SKIP LOCKED; -- Jump over any row being processed by another worker
```

```javascript
// Prisma implementation of a safe job queue
async function processNextJob() {
  return prisma.$transaction(async (tx) => {
    // Select and lock one pending job, skipping any already being processed
    const job = await tx.$queryRaw`
      SELECT * FROM jobs
      WHERE status = 'pending'
      ORDER BY priority DESC, created_at ASC
      LIMIT 1
      FOR UPDATE SKIP LOCKED
    `;

    if (!job[0]) return null; // No jobs available

    // Mark as processing (still within the transaction)
    await tx.job.update({
      where: { id: job[0].id },
      data: { status: 'processing', startedAt: new Date() },
    });

    console.log(`Processing job ${job[0].id}`);
    return job[0];
  });
}
```

#### Finding Deadlocks in PostgreSQL
```sql
-- Check currently blocked queries
SELECT
  pid,
  now() - pg_stat_activity.query_start AS duration,
  query,
  state,
  wait_event_type,
  wait_event
FROM pg_stat_activity
WHERE wait_event_type = 'Lock'
  AND state != 'idle'
ORDER BY duration DESC;

-- Enable deadlock logging in postgresql.conf:
-- log_lock_waits = on
-- deadlock_timeout = 1s  (log any lock wait > 1s)
```

---

## PART A (EXPANDED): MESSAGE BROKERS, STREAMING & CONNECTION POOLING

### Kafka vs RabbitMQ vs BullMQ — Architectural Comparison

| Dimension | Apache Kafka | RabbitMQ | BullMQ (Redis-based) |
|---|---|---|---|
| **Architecture** | Distributed append-only commit log | AMQP smart-broker / dumb-consumer | In-memory atomic data structures (ZSET, Stream) |
| **Message Model** | Pub/Sub event streaming with partitions | Queue-based message routing (Direct, Topic, Fanout) | Job queues with delayed, repeatable, priority tasks |
| **Retention** | Time/Size-based (days, months, persistent) | Transient (consumed messages are dropped) | TTL-based with auto-cleanup of completed jobs |
| **Replayability** | **Yes** — Consumers rewind offset pointer | **No** — Once acked, message is gone | **No** — Once completed, removed or archived |
| **Throughput** | 1,000,000+ msg/sec | 50,000 - 100,000 msg/sec | 10,000 - 30,000 jobs/sec |
| **Ordering** | Guaranteed **per partition** (by key) | Guaranteed **per queue** | Priority or FIFO |
| **Ideal For** | Event sourcing, activity feeds, stream analytics, multi-consumer pipelines | Enterprise message routing, complex delivery semantics | Web app async background jobs, emails, webhooks, video transcodes |

### Apache Kafka Implementation with Node.js (`kafkajs`)

```javascript
// Node.js Kafka Producer & Consumer
const { Kafka } = require('kafkajs');

const kafka = new Kafka({
  clientId: 'order-service',
  brokers: ['localhost:9092'],
});

// 1. Producer: emits events to a partitioned topic
const producer = kafka.producer();

async function publishOrderCreatedEvent(order) {
  await producer.connect();
  await producer.send({
    topic: 'orders',
    messages: [
      {
        // Key determines the partition: guarantees all events for the same customer
        // are processed strictly in chronological order!
        key: order.customerId,
        value: JSON.stringify({
          eventId: crypto.randomUUID(),
          eventType: 'ORDER_CREATED',
          timestamp: Date.now(),
          data: order,
        }),
      },
    ],
  });
  console.log(`[Kafka] Order event published for ${order.id}`);
}

// 2. Consumer: runs inside inventory or analytics service
const consumer = kafka.consumer({ groupId: 'inventory-group' });

async function startInventoryConsumer() {
  await consumer.connect();
  await consumer.subscribe({ topic: 'orders', fromBeginning: false });

  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      const event = JSON.parse(message.value.toString());
      console.log(`[Kafka Consumer] Partition ${partition} Offset ${message.offset}`);
      console.log(`Processing ${event.eventType} for Order: ${event.data.id}`);
      // Deduplication check via eventId before processing
    },
  });
}
```

### RabbitMQ Implementation with Node.js (`amqplib`)

```javascript
// Node.js RabbitMQ Producer & Consumer
const amqp = require('amqplib');

async function publishNotification(task) {
  const connection = await amqp.connect('amqp://localhost:5672');
  const channel = await connection.createChannel();

  const queue = 'task_notifications';
  // durable: true ensures queue survives broker reboot
  await channel.assertQueue(queue, { durable: true });

  channel.sendToQueue(
    queue,
    Buffer.from(JSON.stringify(task)),
    { persistent: true } // Message written to disk
  );

  console.log('[RabbitMQ] Sent task to queue');
  await channel.close();
  await connection.close();
}

async function startNotificationWorker() {
  const connection = await amqp.connect('amqp://localhost:5672');
  const channel = await connection.createChannel();

  const queue = 'task_notifications';
  await channel.assertQueue(queue, { durable: true });

  // Fair dispatch: only deliver 1 unacked message to this worker at a time
  channel.prefetch(1);

  channel.consume(queue, async (msg) => {
    if (!msg) return;
    try {
      const task = JSON.parse(msg.content.toString());
      console.log(`[Worker] Processing notification for ${task.userId}`);

      // Acknowledge successful processing
      channel.ack(msg);
    } catch (err) {
      console.error('Worker failed, requeueing:', err);
      // nack with requeue=true
      channel.nack(msg, false, true);
    }
  });
}
```

---

### gRPC & Protocol Buffers in Microservice Architecture

gRPC leverages HTTP/2 multiplexed streams and binary Protocol Buffers serialization — resulting in 7-10x higher serialization speed and up to 50% smaller payload sizes compared to JSON over REST.

```protobuf
// user.proto
syntax = "proto3";

package user;

service UserService {
  rpc GetUser (UserRequest) returns (UserResponse);
  rpc StreamAuditLogs (AuditFilter) returns (stream AuditLogEntry);
}

message UserRequest {
  string user_id = 1;
}

message UserResponse {
  string id = 1;
  string name = 2;
  string email = 3;
  bool is_active = 4;
}

message AuditFilter {
  string organization_id = 1;
}

message AuditLogEntry {
  string timestamp = 1;
  string action = 2;
}
```

```javascript
// server.js — Node.js gRPC Service Implementation
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

const packageDef = protoLoader.loadSync('user.proto');
const proto = grpc.loadPackageDefinition(packageDef).user;

const server = new grpc.Server();

server.addService(proto.UserService.service, {
  // Unary RPC handler
  getUser: (call, callback) => {
    const userId = call.request.user_id;
    // Fast in-memory lookup or DB query
    callback(null, {
      id: userId,
      name: 'Yogesh Sharma',
      email: 'yogesh@example.com',
      is_active: true,
    });
  },

  // Server Streaming RPC handler
  streamAuditLogs: (call) => {
    const orgId = call.request.organization_id;
    console.log(`Streaming audit logs for org: ${orgId}`);

    const interval = setInterval(() => {
      call.write({
        timestamp: new Date().toISOString(),
        action: `USER_LOGIN_EVENT_${Date.now()}`,
      });
    }, 500);

    // Stop after 3 seconds
    setTimeout(() => {
      clearInterval(interval);
      call.end();
    }, 3000);
  },
});

server.bindAsync('0.0.0.0:50051', grpc.ServerCredentials.createInsecure(), () => {
  console.log('gRPC microservice running on port 50051');
});
```

---

### PgBouncer Connection Pooling — Deep Dive

Because PostgreSQL assigns a dedicated operating system process (~10MB RAM overhead) per active connection, a cluster of 50 Node.js instances with 20 connections each generates 1,000 simultaneous processes, exhausting system RAM and driving CPU context-switching through the roof.

#### PgBouncer Modes

| Mode | How it Works | Multi-Statement Transactions | Session State (SET, Temp Tables) | Recommended For |
|---|---|---|---|---|
| **Session Pooling** | Connection held for entire duration of client socket connection | ✅ Yes | ✅ Yes | Legacy apps, apps with prepared statements |
| **Transaction Pooling** | Connection returned to pool immediately upon `COMMIT` or `ROLLBACK` | ✅ Yes | ❌ No (resets per txn) | **Modern Next.js / Node.js standard** |
| **Statement Pooling** | Connection returned after single SQL statement | ❌ No | ❌ No | Simple logging or telemetry readouts |

#### Pool Sizing Formula

$$\text{Optimal Connections} = (\text{CPU Cores} \times 2) + \text{Spindle / Disk Count}$$

> For an 8-core DB server with SSD: $(8 \times 2) + 1 = \mathbf{17\text{ connections}}$. 50 app instances connect to PgBouncer, and PgBouncer multiplexes all traffic over 20-30 actual PostgreSQL backend processes.

```javascript
// Prisma Connection Configuration with PgBouncer
// .env
// DATABASE_URL="postgresql://user:password@pgbouncer-host:6432/mydb?pgbouncer=true&connection_limit=25"
// DIRECT_URL="postgresql://user:password@postgres-direct:5432/mydb" // For migrations only!
```

---

## Senior-Level Q&A Bank

**Q1: We're experiencing a Cache Stampede when a popular item expires. How do you solve it?**

> **A:** Two proven approaches: (1) **Mutex Lock:** When a cache miss occurs, the first process to acquire a Redis lock (`SET lockKey 1 NX EX 10`) fetches from DB and populates the cache. Others wait or return stale data. (2) **Probabilistic Early Expiration (XFetch):** As TTL approaches zero, probabilistically treat the item as a miss for ONE request slightly before actual expiry, so the cache is refreshed before stampede. The SWR (Stale-While-Revalidate) pattern is another option — serve slightly stale data instantly while refreshing in background.

---

**Q2: `EXPLAIN ANALYZE` shows massive discrepancy between estimated rows (1,000,000) and actual rows (50). What's happening and how do you fix it?**

> **A:** The query planner has **stale statistics** — the statistical metadata about the table's data distribution is outdated. The planner made poor decisions based on inaccurate row count estimates (choosing the wrong join algorithm, wrong index, or even a Seq Scan instead of Index Scan). Immediate fix: `ANALYZE tablename;` (or `VACUUM ANALYZE tablename;`). Long-term: tune `autovacuum_analyze_scale_factor` for rapidly changing tables (default is 20% of table rows must change before auto-analyze triggers — too high for large tables).

---

**Q3: Describe the trade-offs between cursor-based and offset-based pagination at large scale.**

> **A:** Offset pagination (`LIMIT 10 OFFSET 100000`) forces PostgreSQL to read and discard 100,000 rows before returning your 10. It degrades linearly — page 1,000 takes 1,000x longer than page 1. It also suffers from data consistency issues: if items are inserted/deleted between requests, users see duplicates or miss items. Cursor pagination (`WHERE id > lastSeenId LIMIT 10`) uses a B-Tree index to jump directly to the cursor position — O(1) regardless of depth. The trade-off: no random page access ("jump to page 50"), and it requires a unique, sequential sort column.

---

**Q4: Our horizontally-scaled Node.js API has users reporting their uploaded images aren't found 50% of the time. What's the architectural flaw?**

> **A:** The app is storing uploaded files on the **local disk** of whichever server instance handled the upload. When subsequent requests hit a different server instance (load balancer routes differently), that server doesn't have the file. The fix: make all server instances stateless regarding file storage. Stream uploads directly to object storage (AWS S3, GCS) and store only the returned URL in the database. All instances then serve the same S3 URL.

---

**Q5: How would you implement autocomplete search across `first_name` and `last_name` on a users table with 5 million rows?**

> **A:** A standard B-Tree with `LIKE '%term%'` causes a full sequential scan. I'd enable the `pg_trgm` extension (trigram similarity) and create a GIN index:
> ```sql
> CREATE EXTENSION IF NOT EXISTS pg_trgm;
> CREATE INDEX idx_users_fullname_trgm ON users
>   USING GIN ((first_name || ' ' || last_name) gin_trgm_ops);
> ```
> This enables fast fuzzy and partial matching: `WHERE (first_name || ' ' || last_name) ILIKE '%john smi%'`. Additionally, I'd cache frequent searches in Redis and debounce the frontend input by 200-300ms.

---

**Q6: Why is `PgBouncer` critical when horizontally scaling Node.js with PostgreSQL?**

> **A:** PostgreSQL handles each connection by **forking a separate OS process** (~10MB RAM each). If we have 50 Node.js instances with 20 connections each, that's 1,000 direct DB connections consuming ~10GB RAM just for connection overhead — before processing any queries. Most PostgreSQL servers have `max_connections = 100-300` by default. PgBouncer acts as a multiplexer: app servers connect to PgBouncer (thousands of connections OK), while PgBouncer maintains a small pool of actual DB connections (e.g., 50) and rapidly shares them via transaction-mode pooling.

---

**Q7: Explain the N+1 problem in GraphQL and how DataLoader solves it.**

> **A:** In GraphQL, resolvers execute independently per field. Fetching 50 users triggers 1 query. The `User.posts` resolver fires 50 separate times — one per user — creating 50 SQL queries: N+1 total. DataLoader batches these using the **Event Loop's microtask queue**: it collects all `load(userId)` calls made during a single tick, then fires exactly ONE batch function with all IDs (`WHERE user_id = ANY($1::int[])`). This reduces 51 queries to 2. DataLoader also provides per-request memoization, so even if the same user is requested multiple times, only one DB call is made.

---

**Q8: When should you use a Materialized View instead of a regular View or application-level caching?**

> **A:** Use a Materialized View when: (1) The computation is **very expensive** (complex aggregations over millions of rows), (2) The data doesn't need to be perfectly real-time (hourly refresh is acceptable), and (3) Many different queries access the same pre-computed result. Compared to application-level caching (Redis): MVs are queried with SQL (easier to filter/sort/join), don't require cache invalidation logic, and are managed by the DB. Compared to regular Views: MVs are pre-computed (instant reads) but may be stale; Views are always fresh but run the full query on every access.
