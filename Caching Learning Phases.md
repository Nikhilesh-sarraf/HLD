> Exported with **GPTAha Free**. [Remove watermark & unlock unlimited exports →](https://www.gptaha.com/pricing?utm_source=export_watermark)

# Caching Learning Phases

**User:**

Caching
Keep hot data close to users with the right cache pattern, eviction policy and
invalidation strategy.

Cache Patterns and Invalidation

Caching Fundamentals
Cache-Aside, Write-Through, Write-Back
Cache Eviction: LRU, LFU, TTL

Cache Invalidation Strategies

CDN and Edge Caching .i have to complte this in 6 phase not more than that .only 6 time i will say next

---

**Assistant:**

Perfect. We will complete **Caching in exactly 6 phases** — not more than that.

We will follow the same HLD learning approach: detailed explanations, real-world examples, architecture diagrams, request flows, and interview-oriented concepts.

# Caching in High-Level Design (HLD)

<AsyncImageGroup query={["distributed system caching architecture Redis application database diagram","CDN edge caching global network architecture diagram","Redis cache server architecture illustration"]} aspectRatio="5:4" layout="bento-four"/>

## Complete 6-phase roadmap

<box border radius="lg" gap={3} padding={3}>
  <list connector="solid" marker="number" gap={3}>
    <list-item>
      **Phase 1 — Caching Fundamentals**

      - What is caching and why do we need it?
      - Cache hit, cache miss, hit ratio
      - Cache hierarchy
      - Benefits and disadvantages
      - Redis vs Memcached
    </list-item>
    <list-item>
      **Phase 2 — Cache Patterns**

      - Cache-Aside (Lazy Loading)
      - Write-Through
      - Write-Back (Write-Behind)
      - Read-Through
      - Comparison and real-world use cases
    </list-item>
    <list-item>
      **Phase 3 — Cache Eviction Policies**

      - Why eviction is required
      - LRU (Least Recently Used)
      - LFU (Least Frequently Used)
      - TTL (Time To Live)
      - FIFO and Random eviction
      - How Redis handles eviction
    </list-item>
    <list-item>
      **Phase 4 — Cache Invalidation Strategies**

      - Why cache invalidation is difficult
      - TTL-based invalidation
      - Event-based invalidation
      - Write-based invalidation
      - Cache consistency problems
      - Cache stampede, penetration and avalanche
    </list-item>
    <list-item>
      **Phase 5 — CDN and Edge Caching**

      - What is a CDN?
      - Origin server and edge servers
      - How CDN caching works
      - Pull vs Push CDN
      - Cache-Control and HTTP headers
      - Geographic distribution and edge caching
    </list-item>
    <list-item>
      **Phase 6 — Real-World HLD Architecture and Interview Scenarios**

      - Redis + application + database architecture
      - Distributed caching
      - Multi-level caching (L1, L2)
      - Cache consistency in distributed systems
      - Designing caching for an e-commerce application
      - HLD interview questions and trade-offs
    </list-item>
  </list>
</box>

## Phase 1 — Caching Fundamentals

<badge color="success">Starting now</badge>

### 1. What is caching?

Caching is a technique in which we store frequently accessed data in a faster storage location so that future requests can retrieve that data faster without repeatedly accessing the original data source.

Let's understand with an example.

Suppose you are building an e-commerce application like Amazon.

A user opens a product:

```text
Product ID: 101
Product Name: iPhone
Price: ₹80,000
Rating: 4.8
```

Every time a user requests this product, the application queries the database.

**Without caching:**

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="75%" align="center">
    <icon name="user" size="xl"/>
    **User**
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="75%" align="center">
    **Application Server**
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(239,68,68,0.10)" radius="md" padding={3} width="75%" align="center">
    <icon name="database" size="xl"/>
    **Database**
    <text color="secondary" size="xs">Every request queries the database</text>
  </box>
</box>

Imagine 10,000 users requesting the same product.

The database may receive 10,000 queries for the same information.

This creates:
- High database load.
- Increased response time.
- Higher infrastructure costs.
- Potential database bottlenecks.

**With caching:**

We introduce a cache such as Redis between the application and database.

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="75%" align="center">
    **Users**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="75%" align="center">
    **Application Server**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.12)" radius="md" padding={3} width="75%" align="center">
    <icon name="zap" size="xl"/>
    **Redis Cache**
    <text color="secondary" size="xs">Fast in-memory storage</text>
  </box>
  <row align="center" gap={2}>
    <icon name="arrow-down" color="secondary"/>
    <text color="secondary" size="xs">Cache miss only</text>
    <icon name="arrow-down" color="secondary"/>
  </row>
  <box background="rgba(239,68,68,0.10)" radius="md" padding={3} width="75%" align="center">
    <icon name="database" size="xl"/>
    **Database**
  </box>
</box>

Now, when the first request arrives:

1. Application checks Redis.
2. Redis doesn't contain the product.
3. Application fetches the product from the database.
4. Application stores the product in Redis.
5. Application returns the product to the user.

When the next user requests the same product, Redis can return the data directly.

The database doesn't need to be queried again.

### 2. Cache Hit vs Cache Miss

These are two fundamental terms in caching.

**Cache Hit**

When requested data is already available in the cache.

Example:

```text
User requests Product 101
        |
        v
Application checks Redis
        |
        v
Product 101 FOUND
        |
        v
Return data from Redis
```

<badge color="success">Cache Hit</badge>

**Cache Miss**

When requested data is not available in the cache.

```text
User requests Product 101
        |
        v
Application checks Redis
        |
        v
Product 101 NOT FOUND
        |
        v
Fetch from Database
        |
        v
Store in Redis
        |
        v
Return data to user
```

<badge color="warning">Cache Miss</badge>

### 3. Cache Hit Ratio

Hit ratio tells us how often requested data is successfully found in the cache.

Formula:

\[
Hit\ Ratio = \frac{Cache\ Hits}{Total\ Requests}\times100
\]

Let's calculate.

Suppose:

- Total requests = 10,000
- Cache hits = 8,000
- Cache misses = 2,000

\[
Hit\ Ratio = \frac{8000}{10000}\times100
\]

<title color="success" size="2xl" tabularNums>80%</title>

Our cache hit ratio is 80%.

Miss ratio:

\[
Miss\ Ratio = 100\%-Hit\ Ratio
\]

Therefore, miss ratio = 20%.

**Important HLD interview point:** A higher cache hit ratio generally means fewer requests reach the database, but it doesn't automatically guarantee a good system. Cache latency, memory cost, stale data and workload patterns also matter.

---

### 4. Why is caching faster?

The main reason is the difference in data access latency.

| Storage | Approximate latency |
|---|---:|
| CPU L1 cache | ~1 ns |
| RAM | ~100 ns |
| Redis (network access) | ~0.1–1 ms |
| SSD | ~100 μs or more |
| Remote database query | ~1–10 ms or more |

These are illustrative values, not fixed guarantees. Actual latency depends on hardware, network and workload.

The important concept is:

**Memory access is generally much faster than disk-based database access.**

### 5. Where can we implement caching?

Caching can exist at multiple levels:

<AsyncImage query="computer system caching hierarchy CPU cache RAM application Redis database CDN architecture diagram" aspectRatio="16:9" width="100%"/>

1. **Browser Cache:** Stores resources such as images, CSS and JavaScript.
2. **CDN Cache:** Stores content closer to users geographically.
3. **Application Cache:** Stores frequently used application data.
4. **Distributed Cache:** Redis or Memcached shared by multiple application servers.
5. **Database Cache:** Stores frequently accessed query results or data pages.

We will explore CDN in Phase 5 and multi-level caching in Phase 6.

---

## Phase 1 — Quick knowledge check

Before moving ahead, answer these three questions.

{@body const questions = [{q:"1. A user requests Product 101, and Redis already contains it. What is this called?",o:["Cache Miss","Cache Hit","Cache Eviction"],a:1,e:"The requested data was found in Redis, so it is a Cache Hit."},{q:"2. What is the main purpose of caching?",o:["Increase database queries","Store data in faster storage to reduce access latency","Replace the database permanently"],a:1,e:"Caching reduces repeated expensive data retrieval by keeping frequently accessed data in faster storage."},{q:"3. If there are 10,000 requests and 9,000 cache hits, what is the hit ratio?",o:["10%","90%","80%"],a:1,e:"Hit ratio = (9,000 / 10,000) × 100 = 90%."}]}
{@body const [answers,setAnswers] = DIL.useState({})}
{@body const [checked,setChecked] = DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each questions as q,i}
    <box gap={2}>
      **{q.q}**
      <radio-group direction="col" value={answers[i]===undefined?"":String(answers[i])} onChange={v=>{setAnswers(p=>({...p,[i]:Number(v)}));setChecked(false);}}>
        {#each q.o as option,j}
          <radio value={String(j)}>{option}</radio>
        {/each}
      </radio-group>
      {#if checked}
        <box background="surface-secondary" radius="md" padding={2} gap={1}>
          <text color={answers[i]===q.a?"success":"danger"} weight="semibold" size="sm">{answers[i]===q.a?"Correct":"Incorrect"}</text>
          <text size="sm">{q.e}</text>
        </box>
      {/if}
    </box>
    {#if i!==2}
      <divider color="subtle"/>
    {/if}
  {/each}
  <button block disabled={Object.keys(answers).length!==3} onClick={()=>setChecked(true)}>Check answers</button>
  {#if checked}
    **Score: {questions.filter((q,i)=>answers[i]===q.a).length}/3**
  {/if}
</box>

**Phase 1 completed.**

We will move to Phase 2 only when you type **next**. Remember, the entire caching topic will be completed in exactly six phases.

---

**User:**

next

---

**Assistant:**

# Phase 2 — Cache Patterns (In Depth)

In Phase 1, we learned what caching is, Cache Hit, Cache Miss and Hit Ratio.

Now we will learn **how an application interacts with the cache and database**.

This is called a **Cache Pattern** or **Caching Strategy**.

There are four important patterns:

1. Cache-Aside (Lazy Loading)
2. Read-Through
3. Write-Through
4. Write-Back (Write-Behind)

We will understand each with architecture diagrams, execution flows and real-world examples.

## 1. Cache-Aside (Lazy Loading)

<badge color="success">Very commonly used</badge>

This is one of the most popular caching strategies.

In Cache-Aside, the **application itself manages the cache**.

The application decides:
- When to read from the cache.
- When to query the database.
- When to insert data into the cache.
- When to update or invalidate cached data.

### Architecture

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="75%" align="center">
    **Client**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="75%" align="center">
    **Application Server**
    <text color="secondary" size="xs">Controls cache logic</text>
  </box>
  <row gap={3} width="100%" align="center">
    <box flex="1" align="center" gap={1}>
      <icon name="arrow-down" color="success"/>
      <box background="rgba(16,185,129,0.12)" radius="md" padding={2} width="100%" align="center">
        **Redis Cache**
      </box>
      <text color="secondary" size="xs">First lookup</text>
    </box>
    <box flex="1" align="center" gap={1}>
      <icon name="arrow-down" color="warning"/>
      <box background="rgba(245,158,11,0.12)" radius="md" padding={2} width="100%" align="center">
        **Database**
      </box>
      <text color="secondary" size="xs">On cache miss</text>
    </box>
  </row>
</box>

### How does it work?

Suppose a user requests:

```text
GET /products/101
```

**First request — Cache Miss**

Step 1: Application checks Redis.

```text
GET product:101
```

Redis returns:

```text
(nil)
```

Meaning: Product 101 is not present.

Step 2: Application queries the database.

```sql
SELECT * FROM products
WHERE id = 101;
```

Step 3: Database returns:

```json
{
  "id": 101,
  "name": "iPhone",
  "price": 80000
}
```

Step 4: Application stores the result in Redis.

```text
SET product:101 '{"id":101,"name":"iPhone","price":80000}' EX 300
```

Here, `EX 300` means the key expires after 300 seconds (5 minutes).

Step 5: Application returns the product to the user.

**Second request — Cache Hit**

```text
GET /products/101
       |
       v
Application checks Redis
       |
       v
Product found!
       |
       v
Return product directly
```

The database is not queried.

### Important observation

In Cache-Aside, data is loaded into the cache only when somebody requests it.

That is why it is called **Lazy Loading**.

### What happens during an update?

Suppose the product price changes from ₹80,000 to ₹75,000.

A common Cache-Aside update strategy is:

1. Update the database.
2. Delete the old cached value.
3. The next read fetches the latest database value and repopulates the cache.

```text
UPDATE products
SET price = 75000
WHERE id = 101;

DEL product:101
```

Why delete instead of updating Redis directly?

Because deleting the cached value avoids leaving an old value there. The next request loads fresh data from the database.

**Advantages**
- Simple to implement.
- Cache only stores requested data.
- Cache failure does not necessarily mean the database data is lost.
- Works well for read-heavy applications.

**Disadvantages**
- First request can be slow due to cache miss.
- Cache miss increases database load.
- Cached data can become stale.
- Cache stampede can happen when many requests miss simultaneously.

---

## 2. Read-Through Cache

In Read-Through caching, the application communicates with the cache, but **the cache layer itself is responsible for fetching missing data from the database**.

This is the main difference from Cache-Aside.

### Architecture

<box border radius="lg" padding={3} align="center" gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="70%" align="center">
    **Client**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="70%" align="center">
    **Application**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.12)" radius="md" padding={3} width="70%" align="center">
    **Read-Through Cache**
    <text color="secondary" size="xs">Checks cache and loads missing data</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(245,158,11,0.12)" radius="md" padding={3} width="70%" align="center">
    **Database**
  </box>
</box>

### How does it work?

Suppose the user requests Product 101.

1. Application requests Product 101 from the cache.
2. Cache checks whether Product 101 exists.
3. If found, cache returns the product.
4. If not found, cache fetches it from the database using its configured loader.
5. Cache stores the product.
6. Cache returns it to the application.

### Key difference: Cache-Aside vs Read-Through

| Cache-Aside | Read-Through |
|---|---|
| Application checks cache | Application requests data from cache |
| Application handles cache miss | Cache handles cache miss |
| Application fetches DB data | Cache loader fetches DB data |
| Application populates cache | Cache populates itself |

**Interview point:** Both patterns can have the same read result, but responsibility for loading missing data differs.

---

## 3. Write-Through Cache

Now let's discuss write operations.

In Write-Through caching, whenever the application updates data, the update is written to:

1. Cache
2. Database

Both are updated as part of the write operation, and the write is normally acknowledged after both succeed.

### Architecture

<box border radius="lg" padding={3} align="center" gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="70%" align="center">
    **Client**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="70%" align="center">
    **Application**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.12)" radius="md" padding={3} width="70%" align="center">
    **Cache Layer**
    <text color="secondary" size="xs">Write operation</text>
  </box>
  <row width="100%" align="center" gap={3}>
    <box flex="1" align="center" gap={1}>
      <icon name="arrow-down" color="success"/>
      <box background="rgba(16,185,129,0.10)" radius="md" padding={2} width="100%" align="center">
        **Redis**
      </box>
    </box>
    <box flex="1" align="center" gap={1}>
      <icon name="arrow-down" color="success"/>
      <box background="rgba(245,158,11,0.10)" radius="md" padding={2} width="100%" align="center">
        **Database**
      </box>
    </box>
  </row>
</box>

### Real-world example

Suppose a user updates their profile:

```text
Name: Nikhilesh
Age: 22
```

The user changes their age to 23.

Application sends:

```text
UPDATE profile
SET age = 23
WHERE id = 101;
```

The Write-Through layer performs:

```text
1. Update database → Age = 23
2. Update cache    → Age = 23
3. Return success
```

Now both contain the latest value.

**Advantages**
- Cache stays updated after successful writes.
- Subsequent reads are fast.
- Reduces the chance of serving stale cached values.

**Disadvantages**
- Write latency increases because both stores must be updated.
- Every write updates the cache, even if data is rarely read.
- Cache and database are not automatically one atomic transaction. Partial failures still need handling.

---

## 4. Write-Back (Write-Behind) Cache

This pattern is different from Write-Through.

In Write-Back caching, the application writes data to the cache first. The database update happens asynchronously, later.

<badge color="success">Fast write operations</badge>

### Architecture

<box border radius="lg" padding={3} align="center" gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="70%" align="center">
    **Client**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="70%" align="center">
    **Application**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.12)" radius="md" padding={3} width="70%" align="center">
    **Cache**
    <text color="secondary" size="xs">Write immediately</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(168,85,247,0.10)" radius="md" padding={3} width="70%" align="center">
    **Background Worker / Queue**
    <text color="secondary" size="xs">Asynchronous write</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(245,158,11,0.12)" radius="md" padding={3} width="70%" align="center">
    **Database**
    <text color="secondary" size="xs">Updated later</text>
  </box>
</box>

### Real-world example: Social media likes

Imagine an Instagram post receives 100,000 likes.

If every like immediately updates the database, the database can experience enormous write pressure.

Instead, a Write-Back approach can:

1. Increment the cached like count.
2. Acknowledge the operation after the cache write succeeds.
3. Queue or batch database updates.
4. Update the database asynchronously.

Example:

```text
Initial likes = 1000

User 1 likes  → 1001
User 2 likes  → 1002
User 3 likes  → 1003
...
```

Instead of sending every individual increment to the database, the system can batch updates.

**Advantages**
- Very fast write acknowledgement.
- Reduces database write pressure.
- Supports batching of multiple updates.

**Disadvantages**
- If the cache fails before data reaches the database, acknowledged writes can be lost.
- Database may temporarily contain old data.
- Requires reliable background processing and recovery mechanisms.

Important: Production systems need durable queues, persistence, retries and idempotent processing to reduce the risk of lost updates.

---

## 5. Comparison of all four patterns

| Feature | Cache-Aside | Read-Through | Write-Through | Write-Back |
|---|---|---|---|---|
| Main operation | Read | Read | Write | Write |
| DB access on cache miss | Application | Cache loader | N/A | N/A |
| DB updated immediately? | On write operation | N/A | Yes | No |
| Write latency | Depends on DB | N/A | Higher | Lower |
| Stale data risk | Yes | Yes | Possible on failures | Yes |
| Complexity | Low | Medium | Medium | High |

## 6. Which pattern should we choose?

| Use case | Suitable pattern |
|---|---|
| E-commerce product browsing | Cache-Aside |
| Frequently accessed application data with a cache loader | Read-Through |
| Data requiring fresh cached values after writes | Write-Through |
| High-volume writes that can tolerate delayed persistence | Write-Back |

These are common design choices, not rigid rules.

## 7. Interview scenario

Suppose you are designing an e-commerce application.

- 10 million users.
- Product information is read frequently.
- Product information changes occasionally.
- Fast read response is important.

Which caching strategy would you choose?

My recommendation would be **Cache-Aside**.

Why?

1. Product data is read-heavy.
2. Frequently accessed products remain in Redis.
3. Database is queried on cache misses.
4. When product information changes, invalidate the cached product.
5. The next read loads the latest value.

---

## Phase 2 — Knowledge check

{@body const qs=[{q:"1. In Cache-Aside, who fetches data from the database on a cache miss?",o:["Application","Cache","CDN"],a:0,e:"The application manages the cache miss and fetches data from the database."},{q:"2. Which pattern writes to the cache first and updates the database asynchronously?",o:["Write-Through","Write-Back","Cache-Aside"],a:1,e:"Write-Back acknowledges the cache write and persists data to the database later."},{q:"3. What is the biggest advantage of Write-Through?",o:["No database writes","Cache is updated as part of the write operation","No cache memory required"],a:1,e:"Write-Through keeps cache data updated alongside database writes, subject to failure handling."}]}
{@body const [ans,setAns]=DIL.useState({})}
{@body const [show,setShow]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each qs as q,i}
    **{q.q}**
    <radio-group direction="col" value={ans[i]===undefined?"":String(ans[i])} onChange={v=>{setAns(p=>({...p,[i]:Number(v)}));setShow(false);}}>
      {#each q.o as o,j}
        <radio value={String(j)}>{o}</radio>
      {/each}
    </radio-group>
    {#if show}
      <text color={ans[i]===q.a?"success":"danger"} size="sm" weight="semibold">{ans[i]===q.a?"Correct":"Incorrect"} — {q.e}</text>
    {/if}
    {#if i!==2}<divider color="subtle"/>{/if}
  {/each}
  <button block disabled={Object.keys(ans).length!==3} onClick={()=>setShow(true)}>Check answers</button>
  {#if show}
    **Score: {qs.filter((q,i)=>ans[i]===q.a).length}/3**
  {/if}
</box>

---

<badge color="success">Phase 2 completed</badge>

**Next: Phase 3 — Cache Eviction Policies**

We will cover:
- Why cache eviction is necessary.
- LRU vs LFU in depth.
- TTL and expiration.
- FIFO and Random eviction.
- How Redis decides which keys to remove when memory is full.

Type **next** when you're ready.

---

**User:**

next

---

**Assistant:**

# Phase 3 — Cache Eviction Policies (In Depth)

In Phase 1, we learned caching fundamentals.

In Phase 2, we learned Cache-Aside, Read-Through, Write-Through and Write-Back.

Now we need to solve an important problem:

**What happens when our cache runs out of memory?**

Imagine your application uses Redis with 4 GB of memory.

Initially:

```text
Redis Memory = 4 GB

Used Memory  = 1 GB
Free Memory  = 3 GB
```

After some time:

```text
Redis Memory = 4 GB

Used Memory  = 4 GB
Free Memory  = 0 GB
```

Now a new product needs to be stored in Redis.

Where will we store it?

We cannot keep increasing memory indefinitely because memory is expensive and limited.

This is where **Cache Eviction Policies** come into the picture.

## 1. What is Cache Eviction?

Cache eviction is the process of removing existing entries from the cache to make room for new entries or manage memory usage.

For example:

```text
Cache Capacity = 3 entries

Initially:

A → iPhone
B → Laptop
C → Headphones
```

Now we want to insert:

```text
D → Keyboard
```

But the cache is full.

The eviction policy decides which existing entry should be removed.

For example:

```text
Before:

A → iPhone
B → Laptop
C → Headphones

Evict A

After:

B → Laptop
C → Headphones
D → Keyboard
```

The important question is:

**How does the cache decide which data to remove?**

There are several eviction policies.

---

## 2. LRU — Least Recently Used

<badge color="success">Very commonly used</badge>

LRU stands for **Least Recently Used**.

It removes the item that has not been accessed for the longest time.

The main assumption is:

> If data was accessed recently, it is more likely to be accessed again soon.

### Example

Suppose our cache can store only three items.

Initially:

```text
Cache:

A → iPhone
B → Laptop
C → Headphones
```

Let's assume the access history is:

| Time | Operation |
|---|---|
| 10:00 | Access A |
| 10:01 | Access B |
| 10:02 | Access C |
| 10:03 | Access A |
| 10:04 | Access D |

At 10:04, we want to insert D.

Let's examine the last access times:

| Item | Last accessed |
|---|---|
| A | 10:03 |
| B | 10:01 |
| C | 10:02 |

Which item was accessed the longest time ago?

**B.**

Therefore, LRU removes B.

<box border radius="lg" padding={3} gap={3}>
  **LRU eviction visualization**
  <grid columns={3} gap={2}>
    <grid-item>
      <box background="rgba(239,68,68,0.10)" radius="md" padding={2} align="center" gap={1}>
        <icon name="laptop" size="xl"/>
        **B**
        <badge color="danger">Evicted</badge>
        <text size="xs" color="secondary">Oldest access</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center" gap={1}>
        <icon name="headphones" size="xl"/>
        **C**
        <badge color="success">Kept</badge>
        <text size="xs" color="secondary">Recent</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center" gap={1}>
        <icon name="smartphone" size="xl"/>
        **A**
        <badge color="success">Kept</badge>
        <text size="xs" color="secondary">Most recent</text>
      </box>
    </grid-item>
  </grid>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} align="center">
    **D → Keyboard inserted**
  </box>
</box>

### How is LRU implemented internally?

A common implementation uses:

1. HashMap
2. Doubly Linked List

Why both?

**HashMap:** Provides approximately O(1) lookup of an item.

**Doubly Linked List:** Allows approximately O(1) movement and removal of items.

The linked list maintains access order.

<AsyncImage query="LRU cache hashmap doubly linked list implementation diagram most recently used least recently used" aspectRatio="16:9" width="100%"/>

Example:

```text
Most Recently Used              Least Recently Used

       A  <->  C  <->  B
       ↑               ↑
     MRU              LRU
```

If A is accessed again:

```text
Before:

A <-> C <-> B

Access B

After:

B <-> A <-> C
```

Now C becomes the least recently used item.

**Interview point:** LRU eviction can be implemented with O(1) lookup, insertion and removal using a HashMap and doubly linked list.

### Where is LRU useful?

- Browser caching.
- Frequently accessed product information.
- Application-level caches.
- Operating system page replacement.

---

## 3. LFU — Least Frequently Used

LFU stands for **Least Frequently Used**.

Unlike LRU, it removes the item that has been accessed the fewest times.

The main assumption:

> Data accessed frequently in the past is likely to be useful again.

### Example

Suppose the cache contains:

```text
A → iPhone
B → Laptop
C → Headphones
```

Access history:

| Item | Access count |
|---|---:|
| A | 10 |
| B | 2 |
| C | 7 |

Now we want to insert D.

Which item should be removed?

- A = 10 accesses
- B = 2 accesses
- C = 7 accesses

B has the lowest frequency.

Therefore:

```text
Evict B
Insert D
```

### LRU vs LFU

Let's understand the difference using an interesting example.

Suppose:

- A was accessed 100 times yesterday.
- B was accessed 5 times recently.
- A has not been accessed for a long time.
- B is being accessed continuously now.

| Policy | Likely eviction |
|---|---|
| LRU | A |
| LFU | B |

Why?

- LRU considers the most recent access time.
- LFU considers the total access frequency maintained by the policy.

This is an important distinction.

### Problem with LFU

Suppose an item was extremely popular last month but is no longer useful.

Its old high frequency may prevent it from being evicted.

This is called the **stale frequency problem**.

Some LFU implementations use frequency decay or aging to reduce the impact of old access history.

### Where is LFU useful?

- Popular products in e-commerce.
- Frequently accessed API responses.
- Repeatedly requested application data.
- Workloads with stable popularity patterns.

---

## 4. TTL — Time To Live

TTL stands for **Time To Live**.

TTL defines how long a cached item can remain valid before it expires.

Unlike LRU and LFU, TTL is primarily based on time rather than access history.

### Example

Suppose we cache product information:

```text
Key: product:101

Value:
{
  "name": "iPhone",
  "price": 80000
}

TTL = 300 seconds
```

This means the cache entry is configured to expire after five minutes.

<box border radius="lg" padding={3} gap={2}>
  **TTL lifecycle**
  <list connector="solid" marker="number" gap={2}>
    <list-item>
      **00:00 — Data inserted**

      <badge color="success">Valid</badge>
      Product 101 is available in Redis.
    </list-item>
    <list-item>
      **02:00 — User accesses product**

      <badge color="success">Valid</badge>
      Product is returned from Redis.
    </list-item>
    <list-item>
      **05:00 — TTL expires**

      <badge color="danger">Expired</badge>
      Redis expires the key.
    </list-item>
    <list-item>
      **Next request**

      <badge color="warning">Cache Miss</badge>
      Application fetches fresh data from the database.
    </list-item>
  </list>
</box>

### Redis TTL example

To store a product with a five-minute expiry:

```bash
SET product:101 "iPhone" EX 300
```

To check remaining TTL:

```bash
TTL product:101
```

To remove the expiry and keep the key indefinitely:

```bash
PERSIST product:101
```

To delete a key manually:

```bash
DEL product:101
```

### Important: TTL vs Eviction

These two concepts are related but not identical.

| TTL | Eviction |
|---|---|
| Controls expiration time | Controls removal when memory management requires it |
| Based on time | Based on a selected policy |
| Key expires after its lifetime | Key may be removed before its TTL expires |
| Can happen even when memory is available | Often triggered by memory pressure |

**Remember:** TTL does not mean Redis will necessarily delete the key at the exact millisecond. Redis uses expiration mechanisms, including passive expiration on access and active expiration cycles.

---

## 5. FIFO — First In, First Out

FIFO removes the item that entered the cache first.

It doesn't care about:
- How recently the item was accessed.
- How frequently the item was accessed.

### Example

Cache capacity = 3.

Insertion history:

```text
10:00 → A
10:01 → B
10:02 → C
```

At 10:03, insert D.

FIFO removes A because A entered first.

```text
Before:

A → B → C

Evict A

After:

B → C → D
```

### FIFO vs LRU

Suppose A entered first but was accessed just now.

| Policy | Result |
|---|---|
| FIFO | Removes A |
| LRU | Keeps A |

This is because FIFO tracks insertion order, while LRU tracks access recency.

---

## 6. Random Eviction

This is the simplest policy.

The cache randomly selects an item and removes it.

Example:

```text
Cache:

A → B → C → D

New item E arrives.

Randomly selected: C

Evict C.

Final:

A → B → D → E
```

It doesn't consider frequency, recency or insertion order.

It is useful in some workloads where simplicity is preferred and sophisticated tracking is unnecessary.

---

## 7. Complete comparison of eviction policies

| Policy | Removes based on | Main consideration |
|---|---|---|
| LRU | Oldest access | Recency |
| LFU | Lowest access count | Frequency |
| TTL | Expiration time | Age of entry |
| FIFO | Oldest insertion | Insertion order |
| Random | Random selection | No history |

## 8. How Redis handles eviction

Now let's connect everything to real-world HLD.

Suppose you configure Redis:

```text
maxmemory = 4GB
```

Redis reaches its configured memory limit.

What happens next?

Redis uses a configured `maxmemory-policy` to decide what to do when memory is needed for new writes.

Some important Redis policies:

| Redis policy | Meaning |
|---|---|
| `noeviction` | Doesn't evict keys; rejects memory-growing writes when the limit is reached |
| `allkeys-lru` | LRU among all keys |
| `allkeys-lfu` | LFU among all keys |
| `allkeys-random` | Randomly evicts any key |
| `volatile-lru` | LRU among keys with an expiry set |
| `volatile-lfu` | LFU among keys with an expiry set |
| `volatile-ttl` | Evicts keys with the shortest remaining TTL among eligible keys |
| `volatile-random` | Randomly evicts keys with an expiry set |

### Redis configuration example

```bash
CONFIG SET maxmemory 4gb

CONFIG SET maxmemory-policy allkeys-lru
```

Now Redis will use an LRU-based policy across all keys when eviction is necessary.

Check the current configuration:

```bash
CONFIG GET maxmemory-policy
```

<text color="secondary" size="xs">Note: Redis eviction algorithms are implementation-specific approximations in some cases, not necessarily perfect textbook LRU/LFU implementations.</text>

---

## 9. Real-world HLD scenario

Suppose you are designing Amazon's product caching system.

Assumptions:

- 10 million users.
- 1 million products.
- 100,000 products receive most of the traffic.
- Redis memory is limited.

Which policy would you select?

My starting choice:

**LRU or LFU**, depending on workload characteristics.

- LRU: Useful when recently accessed products are likely to be requested again.
- LFU: Useful when a relatively stable group of popular products receives most requests.
- TTL: Useful for controlling how long product data remains valid.

You can combine TTL with an eviction policy.

For example:

```text
product:101 → TTL 300 seconds
product:102 → TTL 600 seconds
product:103 → TTL 300 seconds

maxmemory-policy → allkeys-lru
```

Here, TTL controls expiration, while LRU helps Redis manage memory pressure.

---

## 10. Interview knowledge check

{@body const qs=[{q:"1. Which policy removes the least recently accessed item?",o:["LFU","LRU","FIFO"],a:1,e:"LRU removes the item with the oldest last-access time."},{q:"2. A product has been accessed 100 times and another only twice. Which policy considers this access count?",o:["LFU","FIFO","TTL"],a:0,e:"LFU considers access frequency."},{q:"3. What does TTL = 300 seconds mean?",o:["Item is accessed 300 times","Item expires after five minutes","Cache capacity is 300 items"],a:1,e:"300 seconds equals five minutes."},{q:"4. Which Redis policy evicts keys with the shortest remaining TTL?",o:["allkeys-lru","volatile-ttl","noeviction"],a:1,e:"volatile-ttl chooses eligible keys with the shortest remaining TTL."}]}
{@body const [answers,setAnswers]=DIL.useState({})}
{@body const [checked,setChecked]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each qs as q,i}
    **{q.q}**
    <radio-group direction="col" value={answers[i]===undefined?"":String(answers[i])} onChange={v=>{setAnswers(p=>({...p,[i]:Number(v)}));setChecked(false);}}>
      {#each q.o as o,j}
        <radio value={String(j)}>{o}</radio>
      {/each}
    </radio-group>
    {#if checked}
      <text color={answers[i]===q.a?"success":"danger"} size="sm">{answers[i]===q.a?"Correct":"Incorrect"} — {q.e}</text>
    {/if}
    {#if i!==3}<divider color="subtle"/>{/if}
  {/each}
  <button block disabled={Object.keys(answers).length!==4} onClick={()=>setChecked(true)}>Check answers</button>
  {#if checked}
    **Score: {qs.filter((q,i)=>answers[i]===q.a).length}/4**
  {/if}
</box>

---

<badge color="success">Phase 3 completed</badge>

**Next: Phase 4 — Cache Invalidation Strategies**

We will cover:

1. Why cache invalidation is one of the hardest problems in distributed systems.
2. TTL-based invalidation.
3. Write-based invalidation.
4. Event-based invalidation.
5. Cache consistency.
6. Cache Stampede, Cache Penetration and Cache Avalanche.

Type **next** to continue.

---

**User:**

next

---

**Assistant:**

# Phase 4 — Cache Invalidation Strategies (In Depth)

This is one of the most important topics in HLD and distributed systems.

So far, we have learned:
- Phase 1: Caching Fundamentals
- Phase 2: Cache Patterns
- Phase 3: Cache Eviction Policies

Now we will solve a critical problem:

**What happens when the data in the database changes, but the cache still contains the old data?**

This problem is called **Cache Invalidation**.

## 1. Why is Cache Invalidation necessary?

Let's take an e-commerce application like Amazon.

Suppose the database contains:

```json
{
  "product_id": 101,
  "name": "iPhone",
  "price": 80000
}
```

The application reads this product and stores it in Redis.

<box border radius="lg" padding={3} gap={2}>
  **Initial state**
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="rgba(245,158,11,0.10)" radius="md" padding={3} gap={2}>
        **Database**
        <title size="xl" color="success">₹80,000</title>
        <text color="secondary" size="xs">Current price</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(16,185,129,0.10)" radius="md" padding={3} gap={2}>
        **Redis Cache**
        <title size="xl" color="success">₹80,000</title>
        <text color="secondary" size="xs">Cached price</text>
      </box>
    </grid-item>
  </grid>
  <badge color="success">Both values match</badge>
</box>

Now the admin changes the product price to ₹75,000.

The database gets updated:

```sql
UPDATE products
SET price = 75000
WHERE id = 101;
```

But Redis still contains ₹80,000.

<box border radius="lg" padding={3} gap={2}>
  **After database update**
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="rgba(16,185,129,0.10)" radius="md" padding={3} gap={2}>
        **Database**
        <title size="xl" color="success">₹75,000</title>
        <badge color="success">Updated</badge>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(239,68,68,0.10)" radius="md" padding={3} gap={2}>
        **Redis Cache**
        <title size="xl" color="danger">₹80,000</title>
        <badge color="danger">Stale data</badge>
      </box>
    </grid-item>
  </grid>
</box>

Now a user requests the product.

Redis returns ₹80,000 instead of ₹75,000.

This is called **Stale Cache Data**.

Cache invalidation solves this problem by ensuring outdated cached data is updated, removed or expires.

---

## 2. TTL-Based Invalidation

TTL stands for Time To Live.

We studied this in Phase 3. Now let's understand its role in cache invalidation.

The idea is simple:

**A cached item is allowed to remain valid only for a specified duration.**

Example:

```bash
SET product:101 '{"price":80000}' EX 300
```

This stores the product with a TTL of 300 seconds.

After expiration, Redis removes the entry.

The next request becomes a cache miss and loads the current database value.

<box border radius="lg" padding={3} gap={2}>
  **TTL-based invalidation flow**
  <list connector="solid" marker="number" gap={2}>
    <list-item>
      **11:00 AM**

      Cache stores price ₹80,000 with TTL of 5 minutes.
    </list-item>
    <list-item>
      **11:02 AM**

      Database price changes to ₹75,000. Cache still has ₹80,000.
      <badge color="warning">Potentially stale</badge>
    </list-item>
    <list-item>
      **11:05 AM**

      Cache entry expires.
    </list-item>
    <list-item>
      **Next request**

      Application fetches ₹75,000 from the database and repopulates Redis.
      <badge color="success">Fresh data loaded</badge>
    </list-item>
  </list>
</box>

### Advantages

- Very simple to implement.
- Automatically removes old cache entries.
- No need to manually invalidate every key.
- Useful for data that can tolerate bounded staleness.

### Disadvantages

- Data can remain stale until TTL expires.
- Short TTL causes more database requests.
- Long TTL increases the possibility of serving stale data.

**Interview question:** If you set a TTL of 10 minutes, does it guarantee that the cache is always fresh?

No. It can serve outdated data for up to approximately the remaining TTL, depending on when the database changes.

---

## 3. Write-Based Cache Invalidation

This is one of the most commonly used strategies with Cache-Aside.

Whenever data is updated in the database, the application invalidates the corresponding cache entry.

There are two approaches:

### A. Cache Deletion (Cache-Aside pattern)

Suppose the current price is ₹80,000.

An admin updates it to ₹75,000.

The application performs:

**Step 1 — Update database**

```sql
UPDATE products
SET price = 75000
WHERE id = 101;
```

**Step 2 — Delete the cache entry**

```bash
DEL product:101
```

**Step 3 — Next user requests the product**

Redis returns a cache miss.

**Step 4 — Fetch fresh data**

```sql
SELECT * FROM products
WHERE id = 101;
```

**Step 5 — Store the fresh data in Redis**

```bash
SET product:101 '{"price":75000}' EX 300
```

<box border radius="lg" padding={3} gap={2}>
  **Complete write-invalidation flow**
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
    **Admin updates product**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(245,158,11,0.10)" radius="md" padding={2} align="center">
    **Update Database**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(239,68,68,0.10)" radius="md" padding={2} align="center">
    **Delete Redis key**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
    **Next user requests product**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
    **Fetch latest DB value and repopulate Redis**
  </box>
</box>

Why do we delete instead of updating the cache directly?

Because deletion avoids having to maintain a second copy of the updated object. The next read reconstructs the cache from the database.

### B. Cache Update

Instead of deleting the key, the application can update Redis directly.

For example:

```bash
SET product:101 '{"price":75000}' EX 300
```

Now Redis contains the latest price.

**Comparison:**

| Cache deletion | Cache update |
|---|---|
| Deletes old value | Replaces old value |
| Next read fetches DB | Next read uses updated cache |
| Simpler invalidation | Requires constructing correct cache value |
| Can cause cache miss | Avoids that cache miss |

### Important problem: Database and cache consistency

Consider this sequence:

```text
1. Application updates database.
2. Database update succeeds.
3. Application crashes.
4. Redis deletion never happens.
```

Now Redis still contains old data.

This is why simply writing application code to update the database and then delete Redis is not sufficient for strong reliability.

We will solve this with event-based invalidation and the Transactional Outbox pattern.

---

## 4. Event-Based Cache Invalidation

Imagine your application has multiple services:

- Product Service
- Order Service
- Inventory Service
- Recommendation Service

All these services may cache product information.

If a product price changes, how will every service know that its cached data is outdated?

We can use an event-driven architecture.

The main idea:

**When data changes in the database, publish an event. Other services consume that event and invalidate their respective caches.**

### Architecture

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="80%" align="center">
    **Product Service**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(245,158,11,0.10)" radius="md" padding={3} width="80%" align="center">
    **Product Database**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(168,85,247,0.10)" radius="md" padding={3} width="80%" align="center">
    **Kafka / Event Bus**
    <text color="secondary" size="xs">ProductUpdated event</text>
  </box>
  <row gap={2} width="100%">
    <box flex="1" background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
      **Order Service**
      <text size="xs" color="secondary">Invalidate cache</text>
    </box>
    <box flex="1" background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
      **Inventory Service**
      <text size="xs" color="secondary">Invalidate cache</text>
    </box>
    <box flex="1" background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
      **Recommendation Service**
      <text size="xs" color="secondary">Invalidate cache</text>
    </box>
  </row>
</box>

### Step-by-step example

Suppose Product 101 price changes.

The Product Service publishes:

```json
{
  "event": "ProductUpdated",
  "product_id": 101,
  "new_price": 75000
}
```

Kafka distributes the event to interested consumers.

The Order Service receives it:

```bash
DEL product:101
```

The Inventory Service receives it:

```bash
DEL product:101
```

The Recommendation Service receives it:

```bash
DEL product:101
```

Now the respective services know that their cached copies should no longer be used.

### What if the application crashes before publishing the event?

This is an important distributed systems problem.

Consider:

```text
1. Database update succeeds.
2. Application crashes.
3. Kafka event is never published.
```

The database contains the latest value, but other services continue using old cached values.

### Solution: Transactional Outbox Pattern

Instead of updating the database and publishing an event as two unrelated operations, we write both the business update and an outbox record in the same database transaction.

Example:

```sql
BEGIN;

UPDATE products
SET price = 75000
WHERE id = 101;

INSERT INTO outbox_events
(event_type, aggregate_id, payload)
VALUES
('ProductUpdated', 101, '{"price":75000}');

COMMIT;
```

A background publisher reads the outbox table and publishes pending events to Kafka.

```text
Database Transaction
       |
       |-- Update Product
       |
       |-- Insert Outbox Event
       |
       v
     COMMIT
       |
       v
Outbox Publisher
       |
       v
     Kafka
       |
       v
  Cache Invalidation
```

This prevents the database update and event record from getting separated by an application crash.

Consumers should be idempotent because events can be delivered more than once.

**Interview point:** Transactional Outbox is a reliable way to coordinate database changes with asynchronous event publication without requiring a distributed transaction between the database and Kafka.

---

## 5. Cache Consistency Models

Now let's understand a very important concept.

When multiple application servers use Redis, how do we ensure that they are working with the latest data?

Consider this architecture:

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} width="85%" align="center">
    **Load Balancer**
  </box>
  <row width="100%" gap={2}>
    <box flex="1" background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
      **Server A**
    </box>
    <box flex="1" background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
      **Server B**
    </box>
  </row>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} width="85%" align="center">
    **Shared Redis Cache**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(245,158,11,0.10)" radius="md" padding={3} width="85%" align="center">
    **Shared Database**
  </box>
</box>

Suppose Server A updates the database and deletes the cache key.

What if Server B has already read the old value and is about to write it back into Redis?

This can reintroduce stale data.

This is called a **Cache Invalidation Race Condition**.

### Common consistency approaches

**1. Strong consistency**

The system aims to ensure that reads observe the latest committed write according to its consistency guarantees.

This is harder and often more expensive in distributed systems.

**2. Eventual consistency**

The cache may temporarily contain stale data, but it eventually converges to the latest database value.

Example:

```text
12:00:00 → Database = ₹80,000
12:00:01 → Database = ₹75,000
12:00:02 → Cache = ₹80,000
12:00:03 → Invalidation event processed
12:00:04 → Cache refreshed
```

During the transition, some requests might receive ₹80,000.

After synchronization, requests receive ₹75,000.

**3. Version-based consistency**

We attach a version number to the data.

Example:

```json
{
  "product_id": 101,
  "price": 75000,
  "version": 2
}
```

The older cache entry might have:

```json
{
  "product_id": 101,
  "price": 80000,
  "version": 1
}
```

The system can reject an older version when applying an update.

Version checks can help prevent stale writes, but they must be implemented carefully with atomic operations and appropriate ordering guarantees.

### How can we reduce race conditions?

- Use database updates before cache invalidation.
- Use version numbers.
- Use atomic Redis operations where appropriate.
- Use reliable event delivery.
- Use TTL as a safety net.
- Prevent older in-flight reads from overwriting newer cached versions.

---

## 6. Three major caching problems

These are extremely important HLD interview topics.

### A. Cache Stampede

Imagine a popular product cached in Redis.

Its TTL expires.

At the same moment, 10,000 users request that product.

All 10,000 requests discover a cache miss.

All of them query the database simultaneously.

<box border radius="lg" padding={3} gap={2}>
  <badge color="danger">Problem</badge>
  **Cache Stampede**
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
    **10,000 users**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(239,68,68,0.10)" radius="md" padding={2} align="center">
    **Redis key expires**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(239,68,68,0.10)" radius="md" padding={2} align="center">
    **10,000 cache misses**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(239,68,68,0.10)" radius="md" padding={2} align="center">
    **10,000 database queries**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <badge color="danger">Database overload</badge>
</box>

**Solutions:**

1. Cache locking: Only one request fetches the data while others wait.
2. Request coalescing: Combine multiple identical requests into one fetch.
3. TTL jitter: Add random variation to expiration times.
4. Background refresh: Refresh popular keys before expiration.

Example of TTL jitter:

```text
Product A → 300 seconds
Product B → 327 seconds
Product C → 286 seconds
Product D → 315 seconds
```

This reduces synchronized expiration.

### B. Cache Penetration

Cache penetration occurs when users repeatedly request data that does not exist in the database.

Example:

```text
GET /products/999999
```

Suppose product 999999 does not exist.

The request flow:

```text
Request
   |
   v
Check Redis
   |
   v
Cache Miss
   |
   v
Check Database
   |
   v
Product NOT FOUND
```

Now every repeated request hits the database because there is nothing to cache.

**Solutions:**

1. Cache negative results: Store that the product does not exist for a short TTL.
2. Bloom Filter: Check whether an item might exist before querying the database.
3. Input validation: Reject invalid IDs where possible.
4. Rate limiting: Limit repeated suspicious requests.

Example negative caching:

```bash
SET product:999999 "NOT_FOUND" EX 60
```

For the next 60 seconds, the application can respond using this cached negative result instead of repeatedly querying the database.

### C. Cache Avalanche

Cache avalanche occurs when many cache entries expire or become unavailable around the same time.

Example:

Suppose we cache 100,000 products.

All entries have a TTL of 300 seconds.

After five minutes, many entries expire together.

The application suddenly sends a huge number of requests to the database.

<box border radius="lg" padding={3} gap={2}>
  <badge color="danger">Problem</badge>
  **Cache Avalanche**
  <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
    **Redis contains 100,000 entries**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(239,68,68,0.10)" radius="md" padding={2} align="center">
    **Many entries expire together**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(239,68,68,0.10)" radius="md" padding={2} align="center">
    **Large number of cache misses**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(239,68,68,0.10)" radius="md" padding={2} align="center">
    **Database receives sudden traffic spike**
  </box>
</box>

**Solutions:**

- TTL randomization (jitter).
- Replicated and highly available cache infrastructure.
- Rate limiting and load shedding.
- Gradual cache warming.
- Fallback mechanisms where appropriate.

### Stampede vs Penetration vs Avalanche

| Problem | Root cause | Main solution |
|---|---|---|
| Stampede | Many requests for the same expired key | Locking, request coalescing |
| Penetration | Repeated requests for nonexistent data | Negative caching, Bloom Filter |
| Avalanche | Many keys expire or cache fails together | TTL jitter, HA, gradual warming |

---

## 7. Real-world HLD scenario: Design product cache invalidation

Let's combine everything.

Suppose you are designing Amazon's product service.

Requirements:

- 10 million users.
- Millions of products.
- Product information is frequently read.
- Admins occasionally update product prices.
- Multiple services maintain product caches.
- We want to minimize stale data.

**Proposed architecture:**

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="85%" align="center">
    **Client / Admin**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="85%" align="center">
    **API Gateway / Product Service**
  </box>
  <row width="100%" gap={2}>
    <box flex="1" background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
      **Redis**
      <text size="xs" color="secondary">Cache-Aside</text>
    </box>
    <box flex="1" background="rgba(245,158,11,0.10)" radius="md" padding={2} align="center">
      **Database**
      <text size="xs" color="secondary">Source of truth</text>
    </box>
  </row>
  <text color="secondary" size="xs">Database update + Outbox event in one transaction</text>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(168,85,247,0.10)" radius="md" padding={3} width="85%" align="center">
    **Kafka**
    <text size="xs" color="secondary">ProductUpdated event</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} width="85%" align="center">
    **Consumer Services**
    <text size="xs" color="secondary">Invalidate their cached copies</text>
  </box>
</box>

### Design decisions

| Component | Strategy |
|---|---|
| Read operations | Cache-Aside |
| Cache expiration | TTL |
| Database update | Database first |
| Event publishing | Transactional Outbox |
| Distributed invalidation | Kafka |
| Cache consistency | Eventual consistency |
| Stampede protection | Request coalescing |
| Nonexistent products | Negative caching |

This is a practical architecture you can discuss in an HLD interview.

---

## 8. Phase 4 — Interview knowledge check

{@body const qs=[{q:"1. What is the main purpose of cache invalidation?",o:["Increase memory","Remove or update outdated cached data","Increase database storage"],a:1,e:"Invalidation prevents the application from continuing to serve outdated cache entries."},{q:"2. Which pattern helps reliably publish events after a database transaction?",o:["LRU","Transactional Outbox","FIFO"],a:1,e:"The business update and outbox record are committed in the same database transaction."},{q:"3. 10,000 users request the same key immediately after it expires. What is this?",o:["Cache Penetration","Cache Stampede","Cache Avalanche"],a:1,e:"Many concurrent requests for one expired key cause a cache stampede."},{q:"4. Repeated requests for product IDs that do not exist cause which problem?",o:["Cache Penetration","Cache Stampede","Cache Avalanche"],a:0,e:"Nonexistent keys repeatedly miss the cache and hit the database."},{q:"5. What is TTL jitter used for?",o:["Increase database size","Prevent synchronized expiration of many keys","Remove all cache keys"],a:1,e:"Randomized TTLs spread expirations over time and help prevent cache avalanches."}]}
{@body const [ans,setAns]=DIL.useState({})}
{@body const [show,setShow]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each qs as q,i}
    **{q.q}**
    <radio-group direction="col" value={ans[i]===undefined?"":String(ans[i])} onChange={v=>{setAns(p=>({...p,[i]:Number(v)}));setShow(false);}}>
      {#each q.o as o,j}
        <radio value={String(j)}>{o}</radio>
      {/each}
    </radio-group>
    {#if show}
      <text color={ans[i]===q.a?"success":"danger"} size="sm">{ans[i]===q.a?"Correct":"Incorrect"} — {q.e}</text>
    {/if}
    {#if i!==4}<divider color="subtle"/>{/if}
  {/each}
  <button block disabled={Object.keys(ans).length!==5} onClick={()=>setShow(true)}>Check answers</button>
  {#if show}
    <title size="xl" color="success" tabularNums>{qs.filter((q,i)=>ans[i]===q.a).length}/5</title>
    **Your score**
  {/if}
</box>

<badge color="success">Phase 4 completed</badge>

## Remaining roadmap

<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Phase 5 — CDN and Edge Caching**
    <badge color="success">Next</badge>
  </row>
  - What is CDN?
  - Origin server and edge servers.
  - Pull vs Push CDN.
  - Cache-Control HTTP headers.
  - Geographic caching.
  <divider color="subtle"/>
  **Phase 6 — Real-World HLD Architecture**
  - Distributed caching.
  - L1 and L2 caching.
  - Redis + database architecture.
  - E-commerce caching design.
  - Interview scenarios.
</box>

Type **next** to start Phase 5.

We have completed 4 out of exactly 6 phases.

---

**User:**

next

---

**Assistant:**

# Phase 5 — CDN and Edge Caching (In Depth)

So far, we have studied caching inside application architecture using Redis, cache patterns, eviction and invalidation.

Now let's move to a different level of caching:

**How do we deliver content to users across the world with minimum latency?**

Imagine you are building a video-streaming platform like Netflix.

Your users are distributed across:

- India
- USA
- UK
- Japan
- Australia

Your main application and content origin servers are located in Mumbai.

A user in India might receive content relatively quickly, but what about a user in the USA?

If every request travels from the USA to Mumbai, latency increases.

We solve this problem using a **CDN (Content Delivery Network)**.

## 1. What is a CDN?

A CDN is a geographically distributed network of servers that stores cached copies of content closer to users.

Instead of every user downloading content from your original server, users can download cached content from a nearby CDN edge server.

Examples of CDN providers:

<box gap={3}>
  <row align="center" gap={3}>
    <AsyncImage query="Cloudflare company logo" aspectRatio="1:1" maxWidth="64px" fit="contain"/>
    <box flex="1" gap={1}>
      **<Entity value="Cloudflare" category="company"/>**
      <text color="secondary" size="xs">CDN, security and edge services.</text>
      <text size="xs"><Link url="https://www.cloudflare.com/" title="Official website"/></text>
    </box>
  </row>
  <divider color="subtle"/>
  <row align="center" gap={3}>
    <AsyncImage query="Amazon CloudFront logo" aspectRatio="1:1" maxWidth="64px" fit="contain"/>
    <box flex="1" gap={1}>
      **<Entity value="Amazon CloudFront" category="software"/>**
      <text color="secondary" size="xs">AWS content delivery network.</text>
      <text size="xs"><Link url="https://aws.amazon.com/cloudfront/" title="Official website"/></text>
    </box>
  </row>
  <divider color="subtle"/>
  <row align="center" gap={3}>
    <AsyncImage query="Akamai Technologies logo" aspectRatio="1:1" maxWidth="64px" fit="contain"/>
    <box flex="1" gap={1}>
      **<Entity value="Akamai" category="company"/>**
      <text color="secondary" size="xs">Global content delivery and edge platform.</text>
      <text size="xs"><Link url="https://www.akamai.com/" title="Official website"/></text>
    </box>
  </row>
</box>

## 2. Why do we need a CDN?

Let's compare two architectures.

### Without CDN

Suppose your origin server is in Mumbai.

Users from different countries request the same image.

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(245,158,11,0.12)" radius="md" padding={3} width="65%" align="center">
    **Origin Server**
    <text color="secondary" size="xs">Mumbai, India</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <grid columns={3} gap={2}>
    {#each ["India","USA","UK","Japan","Australia","Germany"] as place}
      <grid-item>
        <box background="rgba(239,68,68,0.10)" radius="md" padding={2} align="center">
          <icon name="globe" size="lg"/>
          <text weight="medium" size="xs">{place}</text>
          <text color="danger" size="2xs">Origin request</text>
        </box>
      </grid-item>
    {/each}
  </grid>
  <badge color="danger">Every request travels to the origin</badge>
</box>

Problems:

1. High latency for geographically distant users.
2. Heavy traffic on the origin server.
3. Higher bandwidth consumption.
4. Reduced scalability during traffic spikes.

### With CDN

Now we introduce edge servers around the world.

<AsyncImage query="global CDN network architecture origin server edge locations users worldwide diagram" aspectRatio="16:9" width="100%"/>

Instead of every user accessing Mumbai:

- Indian users can access an Indian edge location.
- US users can access a US edge location.
- UK users can access a UK edge location.
- Japanese users can access a Japanese edge location.

The CDN serves cached content from these locations when available.

<badge color="success">Lower latency and reduced origin load</badge>

---

## 3. Important CDN components

Before understanding the request flow, learn these four terms.

**1. Origin Server**

The original location where the actual content is stored.

Example:

```text
https://example.com/images/iphone.jpg
```

The image is originally hosted on your origin infrastructure.

**2. Edge Server**

A CDN server located geographically closer to users.

It stores cached copies of content.

**3. Point of Presence (PoP)**

A physical or network location where a CDN provider operates its infrastructure.

A PoP may contain multiple servers.

**4. Cache Hit / Cache Miss**

- CDN Cache Hit: Requested content is available at the edge.
- CDN Cache Miss: Requested content isn't available there, so the CDN needs to retrieve it from an upstream cache or origin.

---

## 4. How CDN works — Step-by-step

Suppose a user in the USA requests:

```text
https://cdn.example.com/images/iphone.jpg
```

Assume the content has not yet been cached at the selected US edge location.

### First request — CDN Cache Miss

<box border radius="lg" padding={3} gap={2}>
  <list connector="solid" marker="number" gap={2}>
    <list-item>
      **User sends request**

      A user in the USA requests an image.
    </list-item>
    <list-item>
      **CDN selects an edge location**

      The request is routed to a suitable nearby edge location.
    </list-item>
    <list-item>
      **Edge checks its cache**

      The image is not available.
      <badge color="warning">Cache Miss</badge>
    </list-item>
    <list-item>
      **CDN contacts the origin**

      The CDN retrieves the image from the origin server.
    </list-item>
    <list-item>
      **Edge caches the image**

      The response is stored according to the caching rules.
    </list-item>
    <list-item>
      **Image returned to the user**

      The user receives the requested image.
    </list-item>
  </list>
</box>

### Second request — CDN Cache Hit

Another user requests the same image from the same edge cache.

```text
User
  |
  v
CDN Edge Server
  |
  v
Image found in cache
  |
  v
Return image
```

The origin server does not need to be contacted for this request.

<badge color="success">CDN Cache Hit</badge>

---

## 5. Pull CDN vs Push CDN

There are two common approaches to populating CDN caches.

### A. Pull CDN (Origin Pull)

In Pull CDN, content is fetched from the origin server only when a user requests it and the edge doesn't already have it.

Example:

Your website has 1,000 images, but users frequently access only 100 of them.

With Pull CDN:

1. User requests an image.
2. Edge checks its cache.
3. If missing, edge fetches it from origin.
4. Edge caches it for future requests.

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="70%" align="center">
    **User Request**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} width="70%" align="center">
    **CDN Edge Cache**
    <text color="secondary" size="xs">Check content</text>
  </box>
  <row width="100%" gap={2}>
    <box flex="1" background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
      <badge color="success">Hit</badge>
      <text size="xs">Return content</text>
    </box>
    <box flex="1" background="rgba(245,158,11,0.10)" radius="md" padding={2} align="center">
      <badge color="warning">Miss</badge>
      <text size="xs">Fetch origin</text>
    </box>
  </row>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(245,158,11,0.10)" radius="md" padding={3} width="70%" align="center">
    **Origin Server**
  </box>
</box>

**Advantages:**
- Only requested content gets cached.
- No need to upload every file manually.
- Good for websites with unpredictable traffic.

**Disadvantage:**
- The first request may be slow because the edge must fetch content from origin.

### B. Push CDN

In Push CDN, the content owner proactively uploads content to the CDN.

Example:

Netflix is preparing a new popular movie.

Before the release, content can be distributed to selected CDN locations.

```text
Content Owner
      |
      v
Upload Content
      |
      v
CDN Distribution System
      |
      v
Multiple Edge Locations
      |
      v
Users access cached content
```

**Advantages:**
- Content can be available before the first user request.
- Avoids origin fetch latency on the first request.
- Useful for predictable, large content releases.

**Disadvantages:**
- Requires managing content distribution.
- Can consume bandwidth and storage for content that nobody accesses.
- Updating pushed content requires coordination.

### Pull vs Push comparison

| Feature | Pull CDN | Push CDN |
|---|---|---|
| Content uploaded | On demand | In advance |
| First request | May be slower | Can be faster |
| Storage usage | Based on requested content | Based on distributed content |
| Management | Easier | More operational work |
| Suitable for | General websites | Predictable popular content |

---

## 6. HTTP Cache-Control Headers

This is extremely important for interviews and practical development.

How does a CDN or browser know how long it should cache a response?

The HTTP response can contain caching instructions.

One important header is:

`Cache-Control`

### Example

Suppose your server returns an image.

HTTP response:

```http
HTTP/1.1 200 OK
Content-Type: image/jpeg
Cache-Control: public, max-age=3600
```

Let's understand each part.

**public**

The response can be stored by shared caches, such as CDNs and proxies, subject to the other caching rules.

**max-age=3600**

The response is fresh for 3,600 seconds (one hour).

Other important directives:

| Header | Meaning |
|---|---|
| `public` | Shared caches may store the response |
| `private` | Intended for private caches, not shared caches |
| `no-cache` | May be stored, but must be revalidated before reuse |
| `no-store` | Must not be stored |
| `max-age=300` | Fresh for 300 seconds |
| `s-maxage=600` | Freshness lifetime for shared caches |
| `must-revalidate` | Must revalidate once stale before reuse |

### Important difference: no-cache vs no-store

This is a common interview question.

**no-cache:**

Data can be stored, but the cache must validate it with the origin before reusing it when the directive applies.

**no-store:**

The cache must not store the response.

Example:

```http
Cache-Control: no-store
```

This is useful for sensitive responses that should not be cached.

### What is ETag?

ETag is an HTTP response header used as a validator for a resource.

Suppose your server returns:

```http
HTTP/1.1 200 OK
ETag: "v1-abc123"
Cache-Control: public, max-age=300
```

After the response becomes stale, a cache can ask the origin whether the resource has changed.

It sends:

```http
If-None-Match: "v1-abc123"
```

If the resource hasn't changed, the origin responds:

```http
HTTP/1.1 304 Not Modified
```

This tells the cache that its existing representation can be reused.

If the resource has changed, the origin returns a new representation with an updated validator.

<box border radius="lg" padding={3} gap={2}>
  **ETag validation flow**
  <list connector="solid" marker="number" gap={2}>
    <list-item>Browser/CDN has a cached image with ETag v1.</list-item>
    <list-item>Cached response becomes stale.</list-item>
    <list-item>Cache sends `If-None-Match: v1`.</list-item>
    <list-item>Origin compares the validator.</list-item>
    <list-item>Returns 304 if unchanged, or a new 200 response if modified.</list-item>
  </list>
</box>

ETag saves bandwidth when the content hasn't changed, although a validation request still involves communication with the origin.

---

## 7. Cache Key — How does CDN identify cached content?

This is another important concept.

Suppose two users request:

```text
https://example.com/products/101
https://example.com/products/102
```

These are different resources.

The CDN needs to identify which cached object belongs to which request.

It uses a **Cache Key**.

A simplified cache key might contain:

```text
Scheme + Host + Path + Selected Query Parameters
```

Example:

```text
https://example.com/products/101
```

Might map to:

```text
GET|https|example.com|/products/101
```

Now consider query parameters:

```text
/products/101?currency=INR
/products/101?currency=USD
```

If currency changes the response, the cache key must distinguish these requests.

Otherwise, a user requesting USD might receive INR pricing.

### What about cookies?

Suppose a user is logged in.

The response contains personalized information.

If the CDN caches it as a shared response without proper cache-key and caching controls, another user could receive the wrong person's content.

Therefore:

- Avoid shared caching of personalized responses unless designed safely.
- Use `private` or `no-store` where appropriate.
- Configure CDN cache keys carefully.
- Do not blindly include every cookie or query parameter because it can reduce cache hit ratio.

**HLD takeaway:** Cache-key design directly affects correctness, privacy and cache hit ratio.

---

## 8. What should we cache in a CDN?

Not all data should be cached in the same way.

| Content | CDN caching suitability |
|---|---|
| Images | Excellent |
| CSS / JavaScript | Excellent |
| Fonts | Excellent |
| Videos | Excellent |
| Public product images | Excellent |
| Public product details | Depends on freshness requirements |
| Personalized dashboards | Usually not shared-cacheable |
| Bank account details | Must not be shared-cacheable |

### Static vs Dynamic content

**Static content**

Content that does not change frequently.

Examples:

- Logo
- Product images
- CSS
- JavaScript bundles

These can generally have long cache lifetimes, especially when filenames are versioned or content-hashed.

**Dynamic content**

Content generated according to user input or changing application data.

Examples:

- User profile
- Account balance
- Shopping cart
- Personalized recommendations

These need careful cache policies, and some should not be cached in shared CDN caches at all.

---

## 9. CDN Cache Invalidation

Let's connect this to Phase 4.

Suppose you update your website logo.

The origin now contains the new logo, but CDN edge servers may still have the old logo.

How do we solve this?

There are three common techniques.

### A. TTL expiration

```http
Cache-Control: public, max-age=3600
```

The cached object becomes stale after its freshness lifetime.

### B. CDN Purge

You explicitly request the CDN to invalidate cached content.

For example, a CDN may support:

```text
Purge:
/images/logo.png
```

The provider's infrastructure processes the invalidation.

### C. Versioned URLs

Instead of replacing:

```text
/images/logo.png
```

Use:

```text
/images/logo-v2.png
```

Or:

```text
/images/logo.a83f91.png
```

Because the URL changes, the CDN treats it as a new cache object.

<badge color="success">Recommended for static assets</badge>

Versioned URLs are particularly useful for JavaScript, CSS and images because they avoid depending on global purge completion for correctness.

---

## 10. CDN vs Redis — Important HLD comparison

You might wonder:

We already have Redis. Why do we need CDN?

Because they solve different problems.

<box border radius="lg" padding={3} gap={3}>
  <row align="center" gap={3}>
    <AsyncImage query="Redis official logo" aspectRatio="1:1" maxWidth="56px" fit="contain"/>
    <box flex="1" gap={1}>
      **Redis**
      <text color="secondary" size="xs">Application-level caching</text>
    </box>
  </row>
  - Stores application data.
  - Examples: product details, sessions, counters.
  - Usually accessed by backend services.
  - Typically in-memory storage.
  <divider color="subtle"/>
  <row align="center" gap={3}>
    <AsyncImage query="Cloudflare CDN logo" aspectRatio="1:1" maxWidth="56px" fit="contain"/>
    <box flex="1" gap={1}>
      **CDN**
      <text color="secondary" size="xs">Geographic content caching</text>
    </box>
  </row>
  - Stores copies of deliverable content.
  - Examples: images, videos, CSS, JavaScript.
  - Serves content close to users.
  - Distributed across geographic edge locations.
</box>

| Feature | Redis | CDN |
|---|---|---|
| Primary purpose | Application data caching | Content delivery |
| Location | Near application servers | Near users |
| Common data | JSON, sessions, counters | Images, videos, web assets |
| Main benefit | Fast backend reads | Fast global content delivery |
| Example | Redis | CloudFront |

### Can we use both together?

Absolutely!

Consider an e-commerce application.

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="80%" align="center">
    **Users**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} width="80%" align="center">
    **CDN**
    <text color="secondary" size="xs">Product images, CSS, JS</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="80%" align="center">
    **Application / API**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} width="80%" align="center">
    **Redis**
    <text color="secondary" size="xs">Product details and sessions</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(245,158,11,0.10)" radius="md" padding={3} width="80%" align="center">
    **Database**
    <text color="secondary" size="xs">Permanent source of truth</text>
  </box>
</box>

Notice the distinction:

- CDN serves static content directly to users.
- API requests reach the application.
- Redis accelerates application data retrieval.
- Database stores the persistent data.

---

## 11. Real-world example: Netflix architecture

<AsyncImage query="Netflix Open Connect CDN content delivery architecture edge appliances diagram" aspectRatio="16:9" width="100%"/>

Consider a user watching a movie on Netflix.

A simplified delivery process:

1. Movie content is stored in Netflix's content infrastructure.
2. Video content is distributed to CDN infrastructure.
3. The user's device requests video segments.
4. Nearby CDN infrastructure delivers those segments.
5. The video player requests additional segments as playback continues.

Netflix operates its own content delivery infrastructure called <Entity value="Open Connect" category="software" disambig="Netflix content delivery network"/>.

This reduces dependence on repeatedly delivering large video files from distant origin infrastructure.

---

## 12. Phase 5 — Interview knowledge check

{@body const qs=[{q:"1. What is the primary purpose of a CDN?",o:["Store database transactions","Deliver content from geographically closer servers","Replace Redis"],a:1,e:"CDNs reduce content delivery latency by caching content at distributed edge locations."},{q:"2. In Pull CDN, when is content fetched from the origin?",o:["Before every user request","When requested content is missing from the edge cache","Only during deployment"],a:1,e:"Pull CDN fetches content on demand when the edge cache misses."},{q:"3. What does Cache-Control: no-store mean?",o:["Cache for 1 hour","Cache but revalidate","Do not store the response"],a:2,e:"no-store instructs caches not to store the response."},{q:"4. What is the purpose of an ETag?",o:["Validate whether a cached resource has changed","Encrypt the database","Increase TTL"],a:0,e:"ETag is a validator that allows conditional requests."},{q:"5. Why do we use versioned URLs for static assets?",o:["To increase database writes","To serve new versions without relying on the old cached URL","To disable CDN"],a:1,e:"A changed URL creates a distinct cache key, avoiding stale content at the previous URL."}]}
{@body const [answers,setAnswers]=DIL.useState({})}
{@body const [checked,setChecked]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each qs as q,i}
    **{q.q}**
    <radio-group direction="col" value={answers[i]===undefined?"":String(answers[i])} onChange={v=>{setAnswers(p=>({...p,[i]:Number(v)}));setChecked(false);}}>
      {#each q.o as o,j}
        <radio value={String(j)}>{o}</radio>
      {/each}
    </radio-group>
    {#if checked}
      <text color={answers[i]===q.a?"success":"danger"} size="sm">{answers[i]===q.a?"Correct":"Incorrect"} — {q.e}</text>
    {/if}
    {#if i!==4}<divider color="subtle"/>{/if}
  {/each}
  <button block disabled={Object.keys(answers).length!==5} onClick={()=>setChecked(true)}>Check answers</button>
  {#if checked}
    <title color="success" size="2xl" tabularNums>{qs.filter((q,i)=>answers[i]===q.a).length}/5</title>
    **Your score**
  {/if}
</box>

---

<badge color="success">Phase 5 completed</badge>

## Caching roadmap progress

<box border radius="lg" padding={3} gap={3}>
  <row justify="between" align="center">
    **Overall progress**
    <title color="success" size="xl" tabularNums>5/6</title>
  </row>
  <box background="surface-tertiary" radius="full" height="8px" clip>
    <box background="#16A34A" height="8px" radius="full" width="83.33%"/>
  </box>
  <list marker="none" gap={2}>
    <list-item marker={<icon name="check-circle-filled" color="success"/>}>Phase 1 — Caching Fundamentals</list-item>
    <list-item marker={<icon name="check-circle-filled" color="success"/>}>Phase 2 — Cache Patterns</list-item>
    <list-item marker={<icon name="check-circle-filled" color="success"/>}>Phase 3 — Cache Eviction Policies</list-item>
    <list-item marker={<icon name="check-circle-filled" color="success"/>}>Phase 4 — Cache Invalidation</list-item>
    <list-item marker={<icon name="check-circle-filled" color="success"/>}>Phase 5 — CDN and Edge Caching</list-item>
    <list-item marker={<badge color="info">Next</badge>}>**Phase 6 — Real-World HLD Architecture and Interview Scenarios**</list-item>
  </list>
</box>

## What we will cover in the final phase

1. L1 vs L2 caching.
2. Local cache vs distributed cache.
3. Redis cluster and distributed caching.
4. Cache consistency across multiple servers.
5. Complete e-commerce caching architecture.
6. End-to-end HLD interview scenario and trade-offs.

**Only one phase remains.** Type **next** to start Phase 6.

---

**User:**

next

---

**Assistant:**

# Phase 6 — Real-World HLD Architecture and Interview Scenarios

<row align="center" gap={2}>
  <badge color="success">Final Phase</badge>
  <badge color="info">Phase 6 of 6</badge>
</row>

In this final phase, we'll combine everything we've learned about caching and design a real-world e-commerce caching architecture.

By the end, you should be able to explain how caching works in a system design interview.

## 1. Local Cache vs Distributed Cache

Imagine your application has three backend servers:

- App Server 1
- App Server 2
- App Server 3

All three servers handle user requests.

We can cache data in two different places.

### A. Local cache (L1 cache)

Local cache stores data inside the memory of an individual application server.

For example:

```text
App Server 1
   |
   └── Local Cache
       product:101 → iPhone
```

If another request reaches App Server 2, it cannot directly access App Server 1's local cache.

**Advantages:**
- Extremely fast access.
- No network call required.
- Reduces requests to Redis.

**Disadvantages:**
- Each server maintains its own copy.
- Data can become inconsistent.
- Limited memory per application instance.

### B. Distributed cache (L2 cache)

A distributed cache is a shared caching system accessible by multiple application servers.

For example, Redis:

<box border radius="lg" padding={3} gap={3}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
    **Application Servers**
  </box>
  <grid columns={3} gap={2}>
    <grid-item>
      <box background="rgba(59,130,246,0.08)" radius="md" padding={2} align="center">
        **App 1**
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(59,130,246,0.08)" radius="md" padding={2} align="center">
        **App 2**
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(59,130,246,0.08)" radius="md" padding={2} align="center">
        **App 3**
      </box>
    </grid-item>
  </grid>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="xl"/>
  </box>
  <box border={{size:1,color:"#16A34A"}} radius="md" padding={3} align="center">
    <title size="lg" color="success">Redis — L2 Cache</title>
    <text color="secondary" size="xs">Shared cache accessible to all application servers</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="xl"/>
  </box>
  <box background="rgba(148,163,184,0.12)" radius="md" padding={2} align="center">
    **Database**
  </box>
</box>

**Advantages:**
- Shared data across application servers.
- Centralized cache management.
- Supports distributed applications.

**Disadvantages:**
- Network latency.
- Additional infrastructure.
- Redis can become a bottleneck if poorly designed.

### C. Combining L1 and L2

In large-scale systems, we can use both.

Suppose a user requests product `101`.

The application follows this sequence:

1. Check L1 local cache.
2. If missing, check L2 Redis.
3. If missing, fetch from the database.
4. Store the result in Redis.
5. Store the result in local cache.
6. Return the result.

<box border radius="lg" padding={3} gap={2}>
  **Read request flow**
  <list connector="solid" marker="number" gap={2}>
    <list-item>Check L1 local cache.</list-item>
    <list-item>On miss, check L2 Redis.</list-item>
    <list-item>On miss, fetch from database.</list-item>
    <list-item>Populate L2 and L1.</list-item>
    <list-item>Return the response.</list-item>
  </list>
</box>

**Important interview question:**

What happens if the product price changes but App Server 1 still has the old price in its local cache?

Solution:
- Publish an invalidation event.
- All application servers listen for that event.
- They remove the corresponding L1 entry.
- Use a short L1 TTL as a safety mechanism.

This is one reason distributed applications often use Redis Pub/Sub or Kafka-based invalidation events.

---

## 2. Distributed Cache Architecture — Redis at Scale

Let's understand what happens when one Redis instance is no longer sufficient.

Suppose:

- 100 million users.
- 10 million products.
- Millions of cache requests per second.

A single Redis instance might not have sufficient memory or throughput.

We can distribute the cache.

### A. Redis Cluster and sharding

Sharding means dividing data across multiple Redis nodes.

For example:

<box border radius="lg" padding={3} gap={2}>
  **Redis Cluster**
  <grid columns={3} gap={2}>
    <grid-item>
      <box background="rgba(59,130,246,0.10)" radius="md" padding={2} gap={1}>
        **Node 1**
        <text size="xs">product:101</text>
        <text size="xs">product:102</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(16,185,129,0.10)" radius="md" padding={2} gap={1}>
        **Node 2**
        <text size="xs">product:201</text>
        <text size="xs">product:202</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(234,179,8,0.12)" radius="md" padding={2} gap={1}>
        **Node 3**
        <text size="xs">product:301</text>
        <text size="xs">product:302</text>
      </box>
    </grid-item>
  </grid>
  <text color="secondary" size="xs">Illustrative distribution — actual Redis Cluster placement uses hash slots.</text>
</box>

Redis Cluster uses **16,384 hash slots** to distribute keys across cluster nodes.

The cluster determines which node owns a key based on its hash slot.

For example:

```text
product:101 → Hash Slot 500
product:102 → Hash Slot 900
product:201 → Hash Slot 12000
```

The numbers above are illustrative.

### B. Replication

What happens if Node 1 crashes?

We can maintain a replica of the node.

```text
Redis Node 1 (Primary)
        |
        | Replication
        ↓
Redis Node 1 (Replica)
```

If the primary fails, Redis Cluster can promote a replica to primary.

This improves availability, although failover can involve a short interruption and replication may be asynchronous.

### C. Important production considerations

When implementing distributed caching, consider:

| Concern | Solution |
|---|---|
| Memory exhaustion | Eviction policies and memory limits |
| Hot keys | Replicas, local caching, key partitioning |
| Redis failure | Replication and failover |
| Network overhead | Connection pooling |
| Stale data | TTL and invalidation |
| Large values | Avoid unnecessary serialization overhead |

**Remember:** Redis is a performance layer, not your permanent source of truth. Your database remains authoritative.

---

## 3. Cache Consistency and Write Race Conditions

This is an important HLD interview topic.

Suppose a product costs ₹80,000.

Redis contains:

```text
product:101 = ₹80,000
```

A customer updates the price to ₹75,000.

The application executes:

```text
1. Update database → ₹75,000
2. Delete Redis key
```

But there is a possible race condition.

### Understanding the race condition

Imagine two requests arrive simultaneously.

<box border radius="lg" padding={3} gap={2}>
  **Problem: stale value gets inserted again**
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="rgba(59,130,246,0.10)" radius="md" padding={2}>
        **Request A**

        Reads old DB value ₹80,000.
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(234,179,8,0.12)" radius="md" padding={2}>
        **Request B**

        Updates DB to ₹75,000 and deletes cache.
      </box>
    </grid-item>
  </grid>
  <list marker="number" gap={2}>
    <list-item>Request A reads ₹80,000 from DB.</list-item>
    <list-item>Request B updates DB to ₹75,000.</list-item>
    <list-item>Request B deletes the Redis key.</list-item>
    <list-item>Request A inserts its old ₹80,000 value into Redis.</list-item>
  </list>
  <badge color="danger">Stale cache recreated</badge>
</box>

Now Redis contains the old price even though the database has the new price.

### How can we reduce this problem?

**Approach 1: Version-based caching**

Store a version with the cached value.

```text
Redis:
product:101
{
  price: 75000,
  version: 2
}
```

Only allow a cache write if its version is not older than the current version. This comparison must be atomic, for example through a Redis Lua script or another compare-and-set mechanism.

**Approach 2: Transactional Outbox**

When the database is updated:

1. Update the product.
2. Insert a ProductUpdated event into an outbox table in the same database transaction.
3. A background publisher sends the event to Kafka.
4. Cache consumers invalidate the old key.

This makes event delivery more reliable than simply updating the DB and hoping the application successfully publishes an event afterward.

**Approach 3: TTL as a safety net**

Even if invalidation fails, a short TTL limits how long an old entry can remain.

Important: TTL alone does not guarantee immediate consistency.

---

## 4. Complete E-commerce HLD Architecture

Now let's combine everything.

Imagine we are designing the caching system for Amazon-like e-commerce.

### Requirements

| Requirement | Description |
|---|---|
| Product catalog | Read-heavy |
| Product prices | Must be reasonably fresh |
| Inventory | Must be validated during checkout |
| Images and static assets | Global delivery |
| User cart | User-specific |
| Search results | Frequently repeated queries |

### A. Overall architecture

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
    **Users / Mobile App / Browser**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box border radius="md" padding={2} align="center">
    **CDN / Edge Cache**
    <text color="secondary" size="xs">Images, CSS, JavaScript, public static content</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
    **API Gateway / Load Balancer**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box border radius="md" padding={2} align="center">
    **Stateless Application Servers**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
        **L1 Cache**
        <text color="secondary" size="xs">Local memory</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
        **L2 Cache**
        <text color="secondary" size="xs">Redis Cluster</text>
      </box>
    </grid-item>
  </grid>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="rgba(148,163,184,0.12)" radius="md" padding={2} align="center">
    **Database**
    <text color="secondary" size="xs">Authoritative product, inventory and user data</text>
  </box>
  <divider color="subtle"/>
  <box background="rgba(234,179,8,0.10)" radius="md" padding={2} align="center">
    **Outbox → Kafka → Cache Invalidation Consumers**
    <text color="secondary" size="xs">Propagates updates to relevant caches</text>
  </box>
</box>

### B. Which data should we cache?

This is where system design decisions become important.

| Data | Cache strategy | Reason |
|---|---|---|
| Product details | Redis Cache-Aside, e.g. 5-minute TTL | Frequently read |
| Inventory | Short TTL or authoritative check | Stock changes frequently |
| Product images | CDN, long TTL, versioned URLs | Static content |
| CSS / JavaScript | CDN, long TTL | Static content |
| User cart | Redis with user-specific keys | Fast personalized access |
| Search results | Redis, short TTL | Popular queries repeat |

These TTLs are illustrative, not universal defaults.

### C. Product read flow

Suppose a user opens an iPhone product page.

1. Browser requests the product.
2. API Gateway forwards the request to an application server.
3. Application checks its L1 cache.
4. If L1 misses, it checks Redis.
5. If Redis misses, it queries the database.
6. Application stores the result in Redis and L1.
7. The response is returned to the user.

### D. Product update flow

Suppose the product price changes.

1. Admin updates the price.
2. Application updates the database.
3. An outbox event is created in the same transaction.
4. Event publisher sends the update to Kafka.
5. Consumers invalidate Redis and relevant L1 entries.
6. The next read fetches the latest data from the database.

### E. What about checkout?

This is a very important interview point.

Suppose Redis says:

```text
iPhone stock = 5
```

But another customer has already purchased all five units.

Should we trust Redis during checkout?

**No.**

For final purchase validation, we must use an authoritative inventory check, typically involving a database transaction or an inventory reservation mechanism.

Why?

Because a stale cache must not cause us to sell unavailable inventory.

---

## 5. Cache Failure and Performance Optimization

A good HLD design must consider failures, not just the happy path.

### A. What if Redis goes down?

Normally:

```text
Application → Redis → Database
```

If Redis becomes unavailable, the application may fall back to the database.

But imagine 100,000 requests per second suddenly reach the database.

<badge color="danger">Database overload risk</badge>

Possible protections:

- Circuit breakers.
- Rate limiting.
- Request throttling.
- Load shedding.
- Local cache fallback.
- Controlled retries with backoff.

Do not blindly retry every failed Redis request.

### B. Hot keys

A hot key is a cache key that receives an unusually high number of requests.

Example:

```text
product:iphone-17
```

A popular product receives millions of requests.

Possible solutions:

- Local L1 caching.
- Redis replicas for read scaling.
- Application-level request coalescing.
- Splitting traffic across multiple keys where appropriate.

### C. Cache warming

Cache warming means loading frequently requested data into the cache before users request it.

Example:

Before a major sale, preload:

```text
product:101
product:102
product:103
product:104
```

This reduces the initial cache misses and protects the database from a sudden traffic spike.

---

## 6. How to Answer a Caching HLD Interview Question

When an interviewer asks:

*"Design a caching system for a large-scale e-commerce platform."*

Follow this structure:

<box border radius="lg" padding={3} gap={3}>
  <list connector="solid" marker="number" gap={3}>
    <list-item>
      **Understand requirements**

      Read/write ratio, traffic, freshness, geography, personalization.
    </list-item>
    <list-item>
      **Estimate capacity**

      Requests per second, cacheable data size, memory requirements.
    </list-item>
    <list-item>
      **Choose cache architecture**

      L1 local cache, L2 Redis, CDN.
    </list-item>
    <list-item>
      **Choose caching patterns**

      Cache-Aside, Read-Through, Write-Through or Write-Back.
    </list-item>
    <list-item>
      **Define expiration and invalidation**

      TTL, event-based invalidation, versioning.
    </list-item>
    <list-item>
      **Handle failures**

      Stampede, penetration, avalanche, hot keys, Redis outage.
    </list-item>
    <list-item>
      **Discuss trade-offs**

      Latency vs consistency, availability vs freshness, cost vs performance.
    </list-item>
  </list>
</box>

### Monitoring metrics

In production, monitor:

| Metric | What it tells us |
|---|---|
| Cache hit ratio | How often cache serves requests |
| Cache miss rate | How often data must be fetched elsewhere |
| Cache latency | How quickly cache responds |
| Eviction count | How often entries are removed due to memory pressure |
| Memory utilization | How much cache memory is consumed |
| Origin DB QPS | Load reaching the database |
| Invalidation lag | Delay before updated data reaches caches |

For example, a sudden decrease in hit ratio can indicate expired keys, poor cache-key design, or a traffic pattern change.

---

## 7. Final Knowledge Check

Let's test whether you can apply the complete caching topic in an interview.

{@body const questions = [{q:"A request checks application memory first, then Redis, then the database. What architecture is this?",o:["CDN only","L1 + L2 caching","Write-Back caching","Database replication"],a:1,e:"L1 is local application memory; L2 is shared Redis."},{q:"Why should checkout validate inventory against an authoritative source?",o:["Redis cannot store numbers","Cached inventory can be stale","CDN is unavailable","TTL cannot expire"],a:1,e:"Another purchase may have changed stock after the cached value was populated."},{q:"What is a hot key?",o:["A key with a short TTL","A key receiving unusually high traffic","A deleted key","A key with a large value only"],a:1,e:"A popular key can overload a Redis node or create a bottleneck."},{q:"What is the main benefit of the Transactional Outbox pattern?",o:["It eliminates the database","It makes event recording atomic with the database transaction","It guarantees zero latency","It replaces Redis"],a:1,e:"The business update and outbox event are committed together."},{q:"What should happen if Redis fails?",o:["Retry forever","Send unlimited traffic to the database","Use controlled fallback and protect the database","Delete the database"],a:2,e:"Use fallbacks, rate limits, circuit breakers and load shedding to prevent cascading failure."}]}
{@body const [answers,setAnswers] = DIL.useState({})}
{@body const [submitted,setSubmitted] = DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Caching — Final Assessment**
    <badge color="info">{Object.keys(answers).length}/5 answered</badge>
  </row>
  {#each questions as q,i}
    <box gap={2}>
      **Q{i+1}. {q.q}**
      <radio-group direction="col" value={answers[i]===undefined?"":String(answers[i])} disabled={submitted} onChange={v=>setAnswers(p=>({...p,[i]:Number(v)}))}>
        {#each q.o as option,j}
          <radio value={String(j)}>{option}</radio>
        {/each}
      </radio-group>
      {#if submitted}
        <box background="rgba(16,185,129,0.08)" radius="md" padding={2} gap={1}>
          <row align="center" gap={2}>
            {#if answers[i]===q.a}
              <icon name="check-circle-filled" color="success"/>
              <text color="success" weight="semibold" size="sm">Correct</text>
            {:else}
              <icon name="x-circle" color="danger"/>
              <text color="danger" weight="semibold" size="sm">Incorrect — {q.o[q.a]}</text>
            {/if}
          </row>
          <text size="sm">{q.e}</text>
        </box>
      {/if}
    </box>
    {#if i!==questions.length-1}
      <divider color="subtle"/>
    {/if}
  {/each}
  {#if submitted}
    <title size="xl" color="success" tabularNums>{questions.filter((q,i)=>answers[i]===q.a).length}/5 correct</title>
    <button block variant="outline" onClick={()=>{setAnswers({});setSubmitted(false)}}>Try again</button>
  {:else}
    <button block disabled={Object.keys(answers).length!==5} onClick={()=>setSubmitted(true)}>Submit answers</button>
  {/if}
</box>

---

<box border radius="lg" padding={3} gap={2}>
  <row align="center" justify="between">
    **Caching — Learning Complete**
    <badge color="success">6/6 phases</badge>
  </row>
  <box background="surface-tertiary" height="8px" radius="full" clip>
    <box background="#16A34A" height="8px" width="100%" radius="full"/>
  </box>
  All six phases are complete:

  1. Caching Fundamentals
  2. Cache Patterns
  3. Cache Eviction Policies
  4. Cache Invalidation Strategies
  5. CDN and Edge Caching
  6. Real-World HLD Architecture and Interview Scenarios
</box>

**Your next step:** We can now conduct a practical HLD mock interview on caching, where I'll ask you design questions one at a time and evaluate your answers.

---

*This file was created with GPTAha Free. [Upgrade to remove this notice →](https://www.gptaha.com/pricing?utm_source=export_watermark)*
