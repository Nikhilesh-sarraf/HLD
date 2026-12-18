> Exported with **GPTAha Free**. [Remove watermark & unlock unlimited exports →](https://www.gptaha.com/pricing?utm_source=export_watermark)

# Rate Limiting in HLD

**User:**

let's study the rate limiting in hld in details or

---

**Assistant:**

Absolutely. **Rate Limiting** is one of the most frequently asked topics in High-Level Design interviews because companies like entity["company","Google","Technology company"], entity["company","Uber","Technology company"], entity["company","Netflix","Streaming company"], and entity["company","Twitter","Social media platform"] use it heavily to protect their systems.

---

# 1. What is Rate Limiting?

Rate limiting controls **how many requests a user/client can make within a specific time period**.

Example:

- 100 requests per minute
- 1000 requests per hour
- 10 login attempts per minute

If the limit is exceeded:

```text
HTTP 429 Too Many Requests
```

is returned.

---

# Why do we need Rate Limiting?

Without rate limiting:

```text
User ---> Server
        1M requests/sec
```

Server crashes.

Problems:

### 1. Prevent DDoS attacks

Attackers send huge traffic.

### 2. Prevent abuse

Example:

```text
POST /sendOTP
```

Someone sends OTP 10000 times.

### 3. Fair usage

One user should not consume all resources.

### 4. Cost control

Cloud resources cost money.

### 5. Protect downstream services

Database, cache, message queues remain healthy.

---

# Real Example

Suppose API:

```text
POST /login
```

Limit:

```text
5 requests/minute per user
```

User sends:

```text
1st request  -> allowed
2nd request  -> allowed
...
5th request  -> allowed
6th request  -> blocked
```

Response:

```json
{
  "error": "Rate limit exceeded"
}
```

---

# Where is Rate Limiting Applied?

## Client Side

Browser/App

```text
Client
   ↓
API
```

Weak security because users can bypass.

---

## Server Side

Most common.

```text
Client
   ↓
Rate Limiter
   ↓
API Server
```

---

## API Gateway

Industry standard.

```text
Client
   ↓
API Gateway
   ↓
Microservices
```

The gateway checks limits before traffic reaches services.

---

# Components of a Rate Limiter

```text
Request
   ↓
Identity Extraction
   ↓
Counter Lookup
   ↓
Decision Engine
   ↓
Allow / Reject
```

Need:

### Identity

Can be:

```text
User ID
IP Address
API Key
Device ID
```

Example:

```text
user123
```

---

### Counter

Store request count.

```text
user123 → 47 requests
```

Usually stored in:

```text
Redis
```

because it's extremely fast.

---

### Time Window

Example:

```text
100 requests/minute
```

Need to track time.

---

# Database vs Redis

### Database

```text
Request
  ↓
MySQL update
```

Too slow.

---

### Redis

```text
Request
  ↓
Redis increment
```

Milliseconds or less.

Therefore almost all large systems use:

```text
Rate Limiter + Redis
```

---

# Rate Limiting Algorithms

This is the most important interview section.

There are 5 major algorithms:

1. Fixed Window Counter
2. Sliding Window Log
3. Sliding Window Counter
4. Token Bucket
5. Leaky Bucket

---

# 1. Fixed Window Counter

Rule:

```text
100 requests/minute
```

Window:

```text
12:00 - 12:01
```

Counter:

```text
user123 = 0
```

Requests:

```text
Request #1 → count=1
Request #2 → count=2
...
Request #100 → count=100
```

Allowed.

Request #101:

```text
Rejected
```

---

### Problem

At boundary:

```text
12:00:59 → 100 requests
12:01:00 → 100 requests
```

Total:

```text
200 requests in 2 seconds
```

Limit bypassed.

This is called:

```text
Boundary Burst Problem
```

---

### Complexity

```text
Memory: O(users)
Time: O(1)
```

Very cheap.

---

# 2. Sliding Window Log

Stores every request timestamp.

Example:

```text
Limit = 5/min
```

Store:

```text
[10,15,20,25,30]
```

New request at:

```text
35
```

Remove timestamps older than:

```text
35-60
```

Count remaining timestamps.

---

### Advantages

Very accurate.

No boundary problem.

---

### Disadvantages

Memory heavy.

Example:

```text
1 million users
```

Each request timestamp stored.

Huge memory.

---

### Complexity

```text
Memory: O(requests)
```

Expensive.

---

# 3. Sliding Window Counter

Hybrid approach.

Stores counts of adjacent windows.

Example:

```text
Current Window Count
Previous Window Count
```

Then calculate weighted count.

Example:

```text
Previous Window = 100

Current Window = 30

40% into current window
```

Estimated count:

```text
100 × 0.6 + 30
= 90
```

Much more accurate.

Less memory.

This is common in production systems.

---

# 4. Token Bucket (Most Popular)

Interview favorite.

---

Imagine a bucket:

```text
Capacity = 100 tokens
```

Tokens refill:

```text
10 tokens/sec
```

Diagram:

```text
        Tokens
      ↓↓↓↓↓↓↓↓

     [ Bucket ]
```

Each request consumes:

```text
1 token
```

---

Example

Bucket:

```text
100 tokens
```

User sends:

```text
50 requests
```

Tokens left:

```text
50
```

Allowed.

---

User sends:

```text
70 more requests
```

Only:

```text
50 allowed
20 rejected
```

because bucket became empty.

---

### Advantages

Allows short bursts.

Smooth traffic.

Widely used.

---

### Complexity

```text
Time O(1)
Memory O(users)
```

Excellent.

---

# 5. Leaky Bucket

Imagine:

```text
Water enters bucket quickly.
```

```text
Requests ---> Bucket
```

Bucket leaks at constant rate.

Example:

```text
Leak Rate = 10 req/sec
```

Even if:

```text
100 requests arrive instantly
```

they leave gradually.

---

Purpose:

```text
Traffic smoothing
```

---

Difference:

Token Bucket:

```text
Allows bursts
```

Leaky Bucket:

```text
Removes bursts
```

---

# Interview Comparison Table

| Algorithm | Memory | Burst Allowed | Accuracy |
|------------|----------|----------|----------|
| Fixed Window | Low | Yes | Low |
| Sliding Log | High | Controlled | Highest |
| Sliding Counter | Medium | Controlled | High |
| Token Bucket | Low | Yes | High |
| Leaky Bucket | Low | No | High |

---

# Designing a Distributed Rate Limiter

Single server:

```text
Client
   ↓
Rate Limiter
   ↓
API
```

Easy.

---

Problem:

```text
10 API Servers
```

```text
Client
   ↓
Load Balancer
   ↓
Server A
Server B
Server C
...
```

If each server keeps its own counter:

```text
Limit = 100
```

User can hit:

```text
100 on A
100 on B
100 on C
```

Now:

```text
300 requests
```

Wrong.

---

# Solution

Use Shared Redis

```text
           Redis
             ↑
             |
A -----------|
B -----------|
C -----------|
```

All servers check same counter.

---

# Atomicity Problem

Two requests arrive simultaneously.

Both read:

```text
count=99
```

Both increment.

Result:

```text
101 requests allowed
```

Wrong.

---

Use Atomic Operations

Redis provides:

```text
INCR
INCRBY
```

These are atomic.

Example:

```text
INCR user123
```

No race condition.

---

# Typical HLD Architecture

```text
                 Client
                    |
                    ↓
             Load Balancer
                    |
                    ↓
             API Gateway
                    |
                    ↓
          Rate Limiter Service
                    |
                    ↓
                 Redis
                    |
                    ↓
              Application
                    |
                    ↓
                 Database
```

Flow:

1. Request arrives.
2. Rate limiter checks Redis.
3. If within limit → forward.
4. Else → return 429.

---

# Interview Answer (2-minute version)

If asked:

**"Design a Rate Limiter"**

Answer:

> I would place the rate limiter at the API Gateway layer. User identity can be based on IP, API key, or user ID. Counters are stored in Redis because it provides low-latency atomic operations like INCR. For the algorithm, I would choose Token Bucket since it supports burst traffic while enforcing long-term limits. In a distributed environment, all API servers share the same Redis store to maintain consistent counts. Requests exceeding the configured limit receive HTTP 429 responses.

This covers about 80% of what interviewers expect in a typical HLD discussion on rate limiting.

---

**User:**

if too many request occure then what can be done like 429 status,drop or mssage queue

---

**Assistant:**

Excellent HLD question.

When a request exceeds the rate limit, **the action depends on the use case**. There is no single solution.

# Option 1: Return HTTP 429 (Most Common)

```text
Client
   ↓
Rate Limiter
   ↓
429 Too Many Requests
```

Response:

```json
{
  "error": "Rate limit exceeded"
}
```

Used for:

- Login APIs
- Payment APIs
- Public APIs
- OTP APIs

Example:

```text
Limit = 5 OTP requests/minute

6th request → 429
```

### Advantages

- Simple
- Protects backend immediately
- Easy to implement

### Disadvantage

User request is lost.

---

# Option 2: Drop the Request

```text
Request
   ↓
Rate Limiter
   ↓
DROP
```

No processing at all.

Used in:

- DDoS protection
- Firewalls
- Network routers

Example:

An attacker sends:

```text
1,000,000 requests/sec
```

System may simply discard extra requests.

### Advantage

Very low resource usage.

### Disadvantage

User gets no service.

---

# Option 3: Put Into Message Queue

```text
Client
   ↓
Rate Limiter
   ↓
Queue
   ↓
Worker
```

Used when requests are important and should not be lost.

Example:

### Email Sending

```text
Send Email
```

If 100k users click simultaneously:

Instead of rejecting:

```text
Request
  ↓
Kafka/RabbitMQ
  ↓
Email Worker
```

Workers process gradually.

### Advantage

No request loss.

### Disadvantage

Increased latency.

User waits longer.

---

# Real-World Examples

### Login API

```text
Too many requests
→ 429
```

Because login attempts must be controlled.

---

### OTP Service

```text
Too many requests
→ 429
```

Prevents abuse.

---

### Email Notifications

```text
Too many requests
→ Queue
```

Emails can be sent later.

---

### Video Upload Processing

```text
Upload Request
    ↓
Queue
    ↓
Transcoding Workers
```

Common in systems like entity["company","YouTube","Video sharing platform"].

---

### DDoS Attack

```text
Attack Traffic
    ↓
Drop
```

No point queueing malicious traffic.

---

# Advanced Approach: Retry After Header

Many APIs return:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

Meaning:

```text
Try again after 60 seconds
```

This improves client behavior.

---

# What Interviewers Usually Expect

If asked:

> "What happens after rate limiting?"

A strong answer is:

```text
Critical synchronous APIs
    → Return 429

Background jobs
    → Queue

Malicious traffic
    → Drop
```

### Rule of Thumb

| Request Type | Action |
|-------------|---------|
| Login | 429 |
| OTP | 429 |
| Payment | 429 |
| Email sending | Queue |
| Notification | Queue |
| Video processing | Queue |
| DDoS traffic | Drop |

In HLD interviews, saying **"Use a message queue for asynchronous workloads and return 429 for user-facing synchronous APIs"** is usually considered the best design choice.

---

**User:**

leaky bucket in deatils

---

**Assistant:**

# Leaky Bucket Algorithm (In Detail)

The **Leaky Bucket** algorithm is a rate-limiting and traffic-shaping algorithm that ensures requests are processed at a **constant rate**, regardless of how bursty the incoming traffic is.

Think of it as a real bucket with a small hole at the bottom.

```text
Incoming Water
      ↓↓↓↓↓

   ┌─────────┐
   │         │
   │ Bucket  │
   │         │
   └────┬────┘
        │
        ↓
     Constant
      Leak
```

- Water entering = Incoming requests
- Water stored = Queue of requests
- Water leaking = Requests processed
- Bucket size = Maximum queue capacity

---

# Why Do We Need It?

Suppose your service can process:

```text
10 requests/sec
```

Suddenly:

```text
1000 requests arrive in 1 second
```

Without protection:

```text
CPU spikes
Database overload
System crashes
```

Leaky Bucket smooths traffic:

```text
Incoming: 1000 req/sec
Outgoing: 10 req/sec
```

---

# How It Works

Assume:

```text
Bucket Capacity = 20 requests
Leak Rate = 5 requests/sec
```

Initially:

```text
Bucket = Empty
```

---

## Step 1

5 requests arrive.

```text
Bucket:
[1][2][3][4][5]
```

All fit inside.

---

## Step 2

Leak rate:

```text
5 req/sec
```

After 1 second:

```text
Bucket becomes empty.
```

Requests processed smoothly.

---

## Step 3 (Burst Traffic)

20 requests arrive instantly.

```text
Bucket:
[1][2][3]...[20]
```

Bucket is full.

No request is processed immediately.

They wait.

---

### Processing

```text
Second 1 → Process 5
Second 2 → Process 5
Second 3 → Process 5
Second 4 → Process 5
```

Output rate remains constant:

```text
5 req/sec
```

---

# What If Bucket Is Full?

Suppose:

```text
Capacity = 20
```

Bucket already contains:

```text
20 requests
```

New request arrives:

```text
Request #21
```

Result:

```text
Rejected
```

or

```text
Dropped
```

depending on implementation.

---

# Visual Example

### Incoming Traffic

```text
Time 0:

100 Requests Arrive
```

Without rate limiting:

```text
100 requests
      ↓
Server
      ↓
Crash
```

---

### With Leaky Bucket

```text
100 Requests
      ↓
  Bucket Queue
      ↓
10 req/sec
      ↓
Server
```

Server receives a smooth stream.

---

# Data Structure

Typically implemented using a queue.

```cpp
queue<Request> bucket;
```

When request arrives:

```cpp
if(bucket.size() < capacity)
{
    bucket.push(request);
}
else
{
    reject();
}
```

A separate worker removes requests at a fixed rate.

```cpp
every 100ms:
process one request
```

---

# Example Timeline

Capacity:

```text
10
```

Leak Rate:

```text
2 req/sec
```

### Time = 0

Arrival:

```text
8 requests
```

Bucket:

```text
8/10 full
```

---

### Time = 1 sec

2 requests processed.

Bucket:

```text
6/10
```

---

### Time = 2 sec

2 more processed.

Bucket:

```text
4/10
```

---

### Time = 3 sec

20 new requests arrive.

Bucket currently:

```text
4 requests
```

Available space:

```text
6
```

Only 6 accepted.

Remaining:

```text
14 dropped
```

---

# Leaky Bucket vs Token Bucket

This is a very common interview question.

## Leaky Bucket

```text
Incoming Burst
      ↓
Queue
      ↓
Fixed Output Rate
```

Output:

```text
5
5
5
5
5
```

Traffic becomes smooth.

---

## Token Bucket

```text
Tokens Available
      ↓
Request Consumes Token
```

Allows bursts.

Example:

Capacity:

```text
100 tokens
```

User can immediately send:

```text
100 requests
```

if tokens are available.

---

### Comparison

| Feature | Leaky Bucket | Token Bucket |
|----------|-------------|--------------|
| Burst Handling | No | Yes |
| Traffic Smoothing | Excellent | Moderate |
| Queue Needed | Yes | No |
| Drops Excess Requests | Yes | Only when tokens exhausted |
| Output Rate | Constant | Variable |
| Common Usage | Traffic shaping | API rate limiting |

---

# Real-Life Examples

### Network Routers

Routers use Leaky Bucket to smooth packet flow.

```text
Internet Traffic
      ↓
Leaky Bucket
      ↓
Router
```

---

### Logging Systems

```text
Application Logs
      ↓
Queue
      ↓
Log Processor
```

Prevents log-processing spikes.

---

### Notification Systems

```text
1 Million Notifications
         ↓
Leaky Bucket
         ↓
1000/sec Delivery
```

Protects downstream services.

---

# Distributed System View

```text
Users
  ↓
Load Balancer
  ↓
API Servers
  ↓
Leaky Bucket Queue
  ↓
Workers
  ↓
Database
```

Requests are accepted into the bucket (queue) and workers drain them at a fixed rate.

---

# Interview Answer

If asked **"Explain Leaky Bucket"**, you can say:

> Leaky Bucket is a rate-limiting and traffic-shaping algorithm where incoming requests are placed into a fixed-capacity queue (the bucket). Requests leave the bucket at a constant rate. If the bucket becomes full, new requests are dropped or rejected. It smooths bursty traffic and protects downstream systems from sudden spikes. Unlike Token Bucket, which allows bursts, Leaky Bucket enforces a steady output rate.

### Key Formula

If:

```text
Bucket Capacity = B
Leak Rate = R requests/sec
```

Then:

- Maximum queued requests = **B**
- Processing speed = **R requests/sec**
- Requests arriving when bucket is full = **Dropped/Rejected**

This is why Leaky Bucket is often described as a **queue + fixed-rate processor**.

---

**User:**

fixed window couter

---

**Assistant:**

# Fixed Window Counter Algorithm

The **Fixed Window Counter** is the simplest and easiest rate-limiting algorithm.

The idea is:

> Count the number of requests in a fixed time window and reject requests when the count exceeds the limit.

---

# Example

Suppose the limit is:

```text
100 requests per minute
```

Window:

```text
12:00:00 → 12:00:59
```

For each user, maintain a counter:

```text
user123 → count = 0
```

---

## Request Flow

### Request 1

```text
count = 1
```

Allowed ✅

### Request 50

```text
count = 50
```

Allowed ✅

### Request 100

```text
count = 100
```

Allowed ✅

### Request 101

```text
count = 101
```

Rejected ❌

Return:

```http
429 Too Many Requests
```

---

# Window Reset

At:

```text
12:01:00
```

Counter resets:

```text
user123 → 0
```

Now the user can again send:

```text
100 requests
```

---

# Data Stored

For every user:

```text
{
  user_id : "user123",
  count : 75,
  window_start : 12:00:00
}
```

Usually stored in Redis.

Example:

```text
user123:count = 75
```

with a TTL of 60 seconds.

---

# Redis Implementation

When request arrives:

```text
INCR user123
```

If value becomes:

```text
<=100
```

Allow.

Otherwise:

```text
Reject
```

Set expiration:

```text
EXPIRE user123 60
```

When the window ends, Redis automatically deletes the key.

---

# Timeline Example

Limit:

```text
5 requests/minute
```

### Between 10:00 and 10:01

```text
Req1 → Allowed
Req2 → Allowed
Req3 → Allowed
Req4 → Allowed
Req5 → Allowed
Req6 → Rejected
```

At:

```text
10:01:00
```

Counter resets.

Again:

```text
Req1 → Allowed
Req2 → Allowed
...
```

---

# Architecture

```text
Client
   ↓
Rate Limiter
   ↓
Redis Counter
   ↓
API Server
```

Flow:

```text
Request
   ↓
Read counter
   ↓
Increment
   ↓
Check limit
   ↓
Allow / Reject
```

---

# Advantages

### Very Simple

Easy to implement.

### Fast

Only one counter per user.

### Low Memory

Store:

```text
User ID + Count
```

No timestamps for every request.

Memory:

```text
O(number of users)
```

---

# Major Problem: Boundary Burst

This is the most important interview point.

Suppose:

```text
Limit = 100 requests/minute
```

Window:

```text
12:00:00 → 12:00:59
```

User sends:

```text
100 requests at 12:00:59
```

Allowed.

One second later:

```text
Window resets
```

At:

```text
12:01:00
```

User sends:

```text
100 more requests
```

Allowed.

---

### Total

```text
100 requests at 12:00:59
100 requests at 12:01:00
```

So:

```text
200 requests in about 2 seconds
```

Even though the limit was:

```text
100 requests/minute
```

This is called the:

```text
Boundary Burst Problem
```

---

# Visualization

```text
Window 1

|-------------------|
                100 requests
                ↑
              12:00:59

Window 2

|-------------------|
100 requests
↑
12:01:00
```

Result:

```text
200 requests almost instantly
```

---

# Complexity

For each request:

### Time

```text
O(1)
```

Just increment and compare.

### Memory

```text
O(users)
```

Only one counter per user.

---

# Example Interview Design

Suppose:

```text
Login API
```

Requirement:

```text
Max 5 login attempts/minute/user
```

Redis Key:

```text
login:user123
```

Process:

```text
INCR login:user123

if count > 5
    return 429
else
    allow
```

TTL:

```text
60 seconds
```

---

# Fixed Window vs Sliding Window

| Feature | Fixed Window | Sliding Window |
|----------|-------------|---------------|
| Accuracy | Low | High |
| Memory | Low | Higher |
| Easy to Implement | Yes | Moderate |
| Boundary Burst | Yes | No |
| Time Complexity | O(1) | O(1) / O(log n) |
| Interview Simplicity | Excellent | Moderate |

---

# When to Use Fixed Window

Good for:

- Login attempts
- OTP requests
- Public APIs with simple limits
- Small systems

Not ideal for:

- High-traffic APIs
- Precise traffic control
- Systems sensitive to bursts

---

### Interview One-Liner

> Fixed Window Counter divides time into fixed intervals (e.g., 1 minute), maintains a request counter for each interval, and rejects requests once the counter exceeds the limit. It is fast and memory-efficient but suffers from the boundary burst problem, where a user can send many requests at the end of one window and the beginning of the next.

---

**User:**

sliding window log algori

---

**Assistant:**

# Sliding Window Log Algorithm

The **Sliding Window Log** algorithm is one of the most accurate rate-limiting algorithms.

Instead of storing just a counter, it stores the **timestamp of every request**.

---

# Core Idea

Suppose the limit is:

```text
100 requests per minute
```

For each user, maintain a log of request timestamps.

Example:

```text
user123:
[
  10:00:05,
  10:00:10,
  10:00:15
]
```

Whenever a new request arrives:

1. Remove timestamps older than 1 minute.
2. Count remaining timestamps.
3. If count < 100 → allow request.
4. Otherwise → reject request.

---

# Example

Limit:

```text
5 requests per minute
```

Current timestamps:

```text
[
  10,
  20,
  30,
  40,
  50
]
```

(New request arrives at second 55)

---

## Step 1: Remove Old Requests

Window:

```text
55 - 60 = -5
```

Nothing is older than -5.

Log remains:

```text
[
  10,
  20,
  30,
  40,
  50
]
```

Count:

```text
5
```

---

## Step 2: Check Limit

Limit:

```text
5
```

Current count:

```text
5
```

New request would become:

```text
6
```

Reject ❌

Return:

```http
429 Too Many Requests
```

---

# Another Example

Limit:

```text
5 requests/minute
```

Current log:

```text
[
  10,
  20,
  30,
  40,
  50
]
```

New request arrives at:

```text
75
```

---

## Remove Expired Entries

Window start:

```text
75 - 60 = 15
```

Anything before 15 is removed.

```text
10  → remove
20  → keep
30  → keep
40  → keep
50  → keep
```

Remaining:

```text
[
  20,
  30,
  40,
  50
]
```

Count:

```text
4
```

---

## Add New Request

```text
[
  20,
  30,
  40,
  50,
  75
]
```

Count:

```text
5
```

Allowed ✅

---

# Visualization

Limit:

```text
5 requests/minute
```

Request times:

```text
10 20 30 40 50
```

New request:

```text
75
```

Current sliding window:

```text
15 ------------------ 75
```

Anything outside the window is discarded.

```text
10   ❌ Removed
20   ✅ Kept
30   ✅ Kept
40   ✅ Kept
50   ✅ Kept
75   ✅ Added
```

---

# Data Structure

Usually:

```cpp
deque<long long> timestamps;
```

or

```cpp
queue<long long> timestamps;
```

For each request:

```cpp
while(!timestamps.empty() &&
      timestamps.front() <= currentTime - windowSize)
{
    timestamps.pop_front();
}
```

Remove expired requests.

Then:

```cpp
if(timestamps.size() < limit)
{
    timestamps.push_back(currentTime);
    allow();
}
else
{
    reject();
}
```

---

# Why Is It More Accurate?

Consider:

```text
Limit = 100/minute
```

Fixed Window:

```text
12:00:59 → 100 requests
12:01:00 → 100 requests
```

Allowed:

```text
200 requests in 2 seconds
```

Problem ❌

---

Sliding Window Log:

At:

```text
12:01:00
```

The previous 100 requests are still inside the last 60 seconds.

Therefore:

```text
New requests rejected
```

No boundary burst problem.

---

# Memory Cost

This is the biggest disadvantage.

Suppose:

```text
1 million users
```

Each user sends:

```text
100 requests/minute
```

Stored timestamps:

```text
100 million timestamps
```

Huge memory consumption.

---

# Complexity

Assume:

```text
N = requests in window
```

### Memory

```text
O(N)
```

Need to store every timestamp.

---

### Time

Insertion:

```text
O(1)
```

Removing old timestamps:

```text
O(1) amortized
```

Overall:

```text
O(1) average
```

---

# Redis Implementation

Store timestamps in a sorted set.

Example:

```text
Key:
rate:user123
```

Values:

```text
1000
1020
1050
1080
```

When request arrives:

### Remove old timestamps

```text
ZREMRANGEBYSCORE
```

### Count remaining

```text
ZCARD
```

### Add current timestamp

```text
ZADD
```

This is a common production implementation.

---

# Real Example

### Payment API

Requirement:

```text
10 payment requests/minute
```

You don't want:

```text
20 payment requests in 2 seconds
```

because of a fixed-window boundary issue.

Sliding Window Log provides precise control.

---

# Pros

✅ Very accurate

✅ No boundary burst

✅ Simple logic

✅ True rolling window

---

# Cons

❌ High memory usage

❌ Stores every request timestamp

❌ Expensive for large-scale systems

---

# Sliding Window Log vs Fixed Window

| Feature | Fixed Window | Sliding Window Log |
|----------|-------------|-------------------|
| Accuracy | Low | Very High |
| Memory | Low | High |
| Boundary Burst | Yes | No |
| Stores Every Request | No | Yes |
| Implementation | Easy | Moderate |

---

# Why Companies Rarely Use It at Massive Scale

Imagine:

```text
100 million users
100 requests/minute
```

Need to store:

```text
10 billion timestamps
```

which is expensive.

That's why many large systems prefer:

- Fixed Window Counter (simple)
- Sliding Window Counter (good balance)
- Token Bucket (most popular)

instead of a pure Sliding Window Log.

### Interview One-Liner

> Sliding Window Log stores the timestamp of every request in the current time window. On each new request, expired timestamps are removed and the remaining count is checked against the limit. It provides highly accurate rate limiting and eliminates the boundary burst problem, but requires significantly more memory because every request timestamp must be stored.

---

**User:**

sliding window 2 algo hybrid approach

---

**Assistant:**

# Sliding Window Counter (Hybrid Approach)

The **Sliding Window Counter** is a hybrid of:

1. Fixed Window Counter ✅
2. Sliding Window Log ✅

It tries to get:

- Low memory usage (like Fixed Window)
- High accuracy (like Sliding Window Log)

without storing every request timestamp.

---

# Why Was It Invented?

### Fixed Window Problem

Limit:

```text
100 requests/minute
```

User sends:

```text
12:00:59 → 100 requests
12:01:00 → 100 requests
```

Total:

```text
200 requests in 2 seconds
```

Bad ❌

---

### Sliding Window Log Solution

Store every timestamp.

Accurate ✅

But memory expensive ❌

---

So engineers created:

```text
Sliding Window Counter
```

which stores only counters, not all timestamps.

---

# Core Idea

Instead of storing every request:

Store:

```text
Previous Window Count
Current Window Count
```

Example:

```text
Window Size = 60 sec

Previous Window = 80 requests

Current Window = 20 requests
```

Then estimate how much of the previous window still overlaps with the current sliding window.

---

# Visualization

Suppose current time is:

```text
12:01:30
```

Window size:

```text
60 sec
```

Current sliding window:

```text
12:00:30 ---------------- 12:01:30
```

Notice:

```text
12:00:00 ------- 12:00:59
```

partially overlaps.

```text
Previous Window
|--------------------|
12:00      12:01

Current Window
                 |--------------------|
                 12:01        12:02
```

Only part of the previous window contributes.

---

# Formula

Estimated Requests:

\[
\text{Estimated Count}
=
\text{Current Count}
+
\text{Previous Count}
\times
\text{Overlap Percentage}
\]

This is the most important formula.

genui{"math_block_widget_always_prefetch_v2":{"content":"Estimated\\ Count = Current\\ Count + Previous\\ Count \\times Overlap\\ Percentage"}}

---

# Example 1

Limit:

```text
100 requests/minute
```

Current Time:

```text
12:01:30
```

Current Window Count:

```text
30
```

Previous Window Count:

```text
100
```

---

How much of the previous window overlaps?

Current time is:

```text
30 sec into current minute
```

Remaining part of previous window:

```text
60 - 30 = 30 sec
```

Overlap:

```text
30/60 = 0.5
```

---

Estimated Count:

```text
30 + (100 × 0.5)

30 + 50

80
```

So effective request count:

```text
80
```

Allowed ✅

---

# Example 2

Current Count:

```text
70
```

Previous Count:

```text
80
```

Current Time:

```text
12:01:15
```

Overlap:

```text
45/60 = 0.75
```

Estimated:

```text
70 + (80 × 0.75)

70 + 60

130
```

Limit:

```text
100
```

Reject ❌

---

# Why Does This Work?

Imagine:

```text
Previous Window = 100 requests
```

We don't know exact timestamps.

But if only 20% of that window overlaps with the current sliding window:

```text
Use roughly 20%
```

of the previous count.

This approximation is surprisingly accurate.

---

# Data Stored

Fixed Window stores:

```text
count
```

Sliding Log stores:

```text
every timestamp
```

Sliding Counter stores:

```text
previous_count
current_count
current_window_start
```

Only 3 values.

Very small memory.

---

# Pseudocode

```cpp
if(current_window_expired)
{
    previous_count = current_count;
    current_count = 0;
    move_to_new_window();
}

overlap =
(window_size - elapsed_time)
/
window_size;

estimated =
current_count +
(previous_count * overlap);

if(estimated < limit)
{
    current_count++;
    allow();
}
else
{
    reject();
}
```

---

# Example Timeline

Limit:

```text
100/min
```

Window:

```text
60 sec
```

### Previous Minute

```text
100 requests
```

### Current Minute

At 20 seconds:

```text
current_count = 20
```

Overlap:

```text
40/60 = 0.67
```

Estimated:

```text
20 + (100 × 0.67)

87
```

Allowed.

---

At 25 seconds:

```text
current_count = 30
```

Estimated:

```text
30 + 67

97
```

Still allowed.

---

At 28 seconds:

```text
current_count = 35
```

Estimated:

```text
35 + 67

102
```

Rejected.

---

# Memory Comparison

Suppose:

```text
1 million users
```

### Fixed Window

Store:

```text
count
```

Memory:

```text
O(users)
```

---

### Sliding Window Log

Store:

```text
every timestamp
```

Memory:

```text
O(requests)
```

Huge.

---

### Sliding Counter

Store:

```text
previous count
current count
```

Memory:

```text
O(users)
```

Very small.

---

# Accuracy Comparison

| Algorithm | Accuracy |
|------------|-----------|
| Fixed Window | Low |
| Sliding Counter | High |
| Sliding Log | Very High |

---

# Real Production Usage

Many API gateways and rate-limiting systems use Sliding Window Counter because:

✅ More accurate than Fixed Window

✅ Much cheaper than Sliding Log

✅ Easy to scale

✅ Works well with Redis

---

# Redis Storage Example

For user:

```text
user123
```

Store:

```text
user123:current = 25
user123:previous = 80
user123:start = 12:01:00
```

On each request:

1. Calculate overlap.
2. Estimate count.
3. Allow/Reject.
4. Increment current counter.

---

# Comparison of All Three

| Feature | Fixed Window | Sliding Log | Sliding Counter |
|----------|-------------|------------|----------------|
| Memory | Low | Very High | Low |
| Accuracy | Low | Highest | High |
| Boundary Burst | Yes | No | Almost Eliminated |
| Stores Timestamps | No | Yes | No |
| Production Friendly | Yes | Limited | Very Common |

---

# Interview Answer

> Sliding Window Counter is a hybrid rate-limiting algorithm that combines the low memory usage of Fixed Window Counters with the accuracy of Sliding Window Logs. It maintains counts for the current and previous windows and computes a weighted estimate based on how much of the previous window overlaps with the current sliding window. This significantly reduces the boundary burst problem while avoiding the memory overhead of storing every request timestamp. It is often considered the best trade-off between accuracy and scalability.

---

**User:**

- Difference between rate limiting, throttling, usage quotas, and circuit breakers
- Architectural placement (Client-side, Edge/CDN, API Gateway, vs. Application Middleware)

---

**Assistant:**

# Rate Limiting in HLD – Advanced Concepts

Now let's move beyond rate-limiting algorithms and understand two important HLD interview topics:

1. Difference between Rate Limiting, Throttling, Usage Quotas, and Circuit Breakers.
2. Architectural placement: Client-side vs Edge/CDN vs API Gateway vs Application Middleware.

These concepts are related, but they solve different problems.

# Part 1: Rate Limiting vs Throttling vs Usage Quotas vs Circuit Breakers

## 1. Rate Limiting

**Definition:** Rate limiting restricts the maximum number of requests a user or client can make within a specific time window.

Example:

An API allows:

```text
100 requests per minute per user
```

Suppose user123 sends:

```text
Request 1   → Allowed
Request 50  → Allowed
Request 100 → Allowed
Request 101 → Rejected (429)
```

Architecture:

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.12)" radius="md" padding={3} width="75%" align="center">
    **Client**
    <text color="secondary" size="xs">Sends API requests</text>
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(16,185,129,0.12)" radius="md" padding={3} width="85%" align="center">
    **Rate Limiter**
    <text color="secondary" size="xs">Checks request count against the limit</text>
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <row width="100%" gap={2}>
    <box flex="1" background="rgba(16,185,129,0.12)" radius="md" padding={2} align="center">
      <badge color="success">Allowed</badge>
      **API Server**
    </box>
    <box flex="1" background="rgba(239,68,68,0.10)" radius="md" padding={2} align="center">
      <badge color="danger">Rejected</badge>
      **HTTP 429**
    </box>
  </row>
</box>

**Purpose:**
- Prevent API abuse.
- Protect backend services.
- Ensure fair usage among users.
- Control incoming traffic.

## 2. Throttling

**Definition:** Throttling controls or slows down the rate at which requests are processed.

The important difference:

- Rate limiting decides whether a request is allowed based on a defined limit.
- Throttling controls the processing speed or temporarily slows traffic.

### Example

Suppose your database can handle:

```text
Maximum processing capacity = 1000 requests/sec
```

But suddenly it receives:

```text
5000 requests/sec
```

You don't want to overload the database.

You can throttle traffic:

```text
Incoming requests = 5000/sec
          |
          v
   Throttling Layer
          |
          v
Processed requests = 1000/sec
```

Depending on implementation, excess requests may be delayed in a queue, rejected, or shed.

**Where is it used?**
- Database protection.
- API services.
- Background workers.
- Message processing systems.

## 3. Usage Quotas

**Definition:** A usage quota limits the total amount of resources or requests a user can consume over a longer period.

Unlike rate limiting, which generally focuses on short time windows, quotas focus on cumulative consumption.

### Example: SaaS Application

Imagine you build a SaaS product with three subscription plans.

| Plan | API quota |
|---|---:|
| Free | 1,000 requests/month |
| Pro | 50,000 requests/month |
| Enterprise | 1 million requests/month |

Suppose a Free user has consumed:

```text
Monthly quota = 1000
Used requests = 1000
Remaining = 0
```

Even if the user sends only one request per minute, the monthly quota has been exhausted.

The system can return:

```http
HTTP/1.1 429 Too Many Requests
```

Or a specific application error indicating quota exhaustion.

**Purpose:**
- Enforce subscription plans.
- Control cloud resource consumption.
- Manage billing.
- Prevent excessive usage.

## 4. Circuit Breaker

This is different from the previous three.

**Definition:** A circuit breaker temporarily stops requests to a failing downstream service to prevent cascading failures.

Imagine this architecture:

```text
User
  |
  v
API Gateway
  |
  v
Order Service
  |
  v
Payment Service
  |
  v
Payment Database
```

Now suppose the Payment Service becomes unavailable.

Without a circuit breaker:

```text
1000 requests/sec
       |
       v
Payment Service
       |
       v
  Database Timeout
       |
       v
  1000 requests fail
```

The Order Service keeps calling the failing Payment Service.

This consumes threads, connections and resources.

Eventually, the failure can spread to other services.

### Circuit Breaker Solution

The circuit breaker has three states:

<box border radius="lg" padding={3} gap={3}>
  <box align="center" gap={1}>
    <badge color="success" size="lg">CLOSED</badge>
    **Normal operation**
    <text color="secondary" size="sm" textAlign="center">Requests are allowed to reach the downstream service.</text>
  </box>
  <row justify="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </row>
  <box align="center" gap={1}>
    <badge color="danger" size="lg">OPEN</badge>
    **Service is failing**
    <text color="secondary" size="sm" textAlign="center">Requests are blocked immediately. No repeated calls to the failing service.</text>
  </box>
  <row justify="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </row>
  <box align="center" gap={1}>
    <badge color="warning" size="lg">HALF-OPEN</badge>
    **Recovery testing**
    <text color="secondary" size="sm" textAlign="center">A limited number of test requests are allowed.</text>
  </box>
  <row justify="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
    <text color="secondary" size="xs">If successful → CLOSED; if failing → OPEN</text>
  </row>
</box>

### Understand the three states

**Closed:** Everything is working. Requests pass through.

**Open:** Too many failures have occurred. Requests are rejected or a fallback response is returned.

**Half-Open:** After a waiting period, the system allows a few test requests to check whether the service has recovered.

---

## 5. Comparison of all four concepts

| Feature | Rate Limiting | Throttling | Usage Quota | Circuit Breaker |
|---|---|---|---|---|
| Main purpose | Limit request frequency | Control processing speed | Limit total consumption | Prevent cascading failures |
| Time period | Seconds/minutes | Real-time | Days/months | Based on failures and recovery |
| Based on | Request count/rate | System capacity or policy | Cumulative usage | Downstream health |
| Queue required | No | Sometimes | No | No |
| Example | 100 req/min | Process 500 req/sec | 10k req/month | Payment service failing |

**Important interview distinction:**

Rate limiting and throttling are sometimes used interchangeably in industry. But for HLD, understand them this way:

- Rate limiting defines the permitted request rate.
- Throttling controls how quickly requests are processed.
- Quotas define the total consumption allowance.
- Circuit breakers protect services from unhealthy dependencies.

## 6. Can we use all four together?

Yes! Consider an API-based SaaS application.

<box border radius="lg" padding={3} gap={2} align="center">
  **Client**
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="100%" align="center">
    **Rate Limiter**
    <text color="secondary" size="xs">100 requests/minute</text>
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(139,92,246,0.10)" radius="md" padding={3} width="100%" align="center">
    **Quota Manager**
    <text color="secondary" size="xs">50,000 requests/month</text>
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(245,158,11,0.10)" radius="md" padding={3} width="100%" align="center">
    **Throttling / Queue**
    <text color="secondary" size="xs">Process within available capacity</text>
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} width="100%" align="center">
    **Circuit Breaker**
    <text color="secondary" size="xs">Check downstream service health</text>
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  **Application / Database**
</box>

This is a conceptual flow; in a real architecture, the circuit breaker generally sits around calls to individual downstream services, rather than being one global layer.

---

# Part 2: Architectural Placement of Rate Limiting

Now the important HLD question:

**Where should we place the rate limiter in our architecture?**

There are four major options:

1. Client-side
2. Edge / CDN
3. API Gateway
4. Application Middleware

Let's understand each.

## 1. Client-Side Rate Limiting

The rate limiter is implemented inside the frontend application or mobile application.

Example:

You are building a React application.

Suppose the user clicks the Search button repeatedly.

Without protection:

```text
Click → API request
Click → API request
Click → API request
Click → API request
Click → API request
```

With client-side limiting:

```text
Click → API request
Click → Block
Click → Block
Click → Block
```

The client can implement a debounce or throttle mechanism.

<box border radius="lg" padding={3} gap={2} align="center">
  **Browser / Mobile App**
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" padding={3} radius="md" width="100%" align="center">
    **Client-side limiter**
    <text color="secondary" size="xs">Debounce / Throttle</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  **Backend API**
</box>

### Example: Search API

When a user types:

```text
G
Go
Goo
Goog
Googl
Google
```

Without debounce, six API requests might be generated.

With a 500 ms debounce, the application waits until the user stops typing before sending the search request.

### Advantages

- Reduces unnecessary API calls.
- Improves user experience.
- Saves network bandwidth.
- Reduces backend load.

### Disadvantages

- Can be bypassed.
- Users can modify frontend code.
- Cannot enforce global limits across multiple devices.

<badge color="warning">Important</badge> Client-side limiting is an optimization, not a security boundary. Always enforce critical limits on the server.

## 2. Edge / CDN Rate Limiting

The rate limiter is placed at the network edge, before requests reach your origin infrastructure.

Examples of providers:

- <Entity value="Cloudflare" category="brand" disambig="CDN and web security provider"/>.
- <Entity value="AWS CloudFront" category="software" disambig="Content delivery network"/>.
- <Entity value="Akamai" category="brand" disambig="Content delivery and cybersecurity provider"/>.

### Architecture

<box border radius="lg" padding={3} align="center" gap={2}>
  **Users around the world**
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="100%" align="center">
    **Edge / CDN**
    <text color="secondary" size="xs">Rate limiting + WAF + DDoS filtering</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  **Load Balancer**
  <icon name="arrow-down" color="secondary"/>
  **API Gateway**
  <icon name="arrow-down" color="secondary"/>
  **Application Servers**
  <icon name="arrow-down" color="secondary"/>
  **Database**
</box>

### Real-world example

Suppose your website is receiving:

```text
10 million requests/sec
```

A large portion comes from malicious traffic.

If you wait until requests reach your application servers, your infrastructure may already be overloaded.

Instead, the CDN filters traffic at the edge.

```text
10 million incoming requests
          |
          v
      Edge/CDN
          |
          |---- 9 million blocked
          |
          v
  1 million forwarded
          |
          v
    Origin Server
```

*Illustrative numbers, not a specific provider's performance.*

### Advantages

- Blocks malicious traffic early.
- Reduces origin server load.
- Protects against abusive traffic.
- Globally distributed infrastructure.

### Disadvantages

- Less application-specific context.
- User identity may not be available at the edge.
- Distributed limits may have synchronization or consistency considerations depending on the provider.

**Best use cases:**
- DDoS protection.
- IP-based rate limiting.
- Public website protection.
- Bot protection.

## 3. API Gateway Rate Limiting

This is one of the most common choices in microservices architecture.

The API Gateway acts as the entry point for client requests.

It can enforce rate limits before forwarding requests to backend services.

### Architecture

<box border radius="lg" padding={3} align="center" gap={2}>
  **Mobile App / Browser**
  <icon name="arrow-down" color="secondary"/>
  **Load Balancer**
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} width="100%" align="center">
    **API Gateway**
    <text color="secondary" size="xs">Authentication + Rate Limiting + Routing</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <grid columns={3} gap={2}>
    <grid-item>
      <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
        **User**
        <text color="secondary" size="xs">Service</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
        **Order**
        <text color="secondary" size="xs">Service</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
        **Payment**
        <text color="secondary" size="xs">Service</text>
      </box>
    </grid-item>
  </grid>
</box>

### Example

Suppose you have three microservices:

```text
User Service
Order Service
Payment Service
```

Your API limits are:

| API | Limit |
|---|---:|
| GET /users | 100/min |
| POST /orders | 20/min |
| POST /payments | 5/min |

The gateway checks the relevant policy for each API.

If a user exceeds the payment limit:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

The request never reaches the Payment Service.

### Where does Redis come in?

Suppose you have multiple API Gateway instances.

```text
              Load Balancer
                    |
          +---------+---------+
          |         |         |
        GW-1      GW-2      GW-3
          |         |         |
          +---------+---------+
                    |
                  Redis
```

All gateways can use a shared Redis-based counter.

This prevents each gateway from maintaining an independent limit.

### Advantages

- Centralized enforcement.
- API-specific policies.
- User/API-key-based limits.
- Protects multiple microservices.
- Easy to configure subscription tiers.

### Disadvantages

- Gateway can become a bottleneck.
- Adds an extra processing step.
- Shared Redis can become a bottleneck or failure dependency.

**Best use cases:** Microservices, SaaS applications, public APIs and subscription-based platforms.

## 4. Application Middleware Rate Limiting

Here the rate limiter is implemented inside the application server.

For example:

- Express.js middleware.
- Spring Boot filters/interceptors.
- ASP.NET middleware.

### Architecture

```text
Client
  |
  v
API Gateway
  |
  v
Application Server
  |
  v
Rate Limiting Middleware
  |
  v
Business Logic
  |
  v
Database
```

### Example

Suppose your application has:

```text
POST /login
POST /register
GET  /profile
POST /payment
```

You can define different policies inside the application.

```text
/login     → 5 requests/minute
/register  → 3 requests/minute
/profile   → 100 requests/minute
/payment   → 5 requests/minute
```

The middleware checks the incoming request before executing business logic.

### Advantages

- Understands application-specific context.
- Can use authenticated user IDs.
- Supports endpoint-specific rules.
- Can apply different policies to different business operations.

### Disadvantages

- Every application service needs suitable enforcement.
- Policies can become duplicated.
- Requests already consume some application-server resources before the check.

**Best use cases:**
- Business-specific limits.
- User-role-based limits.
- Sensitive operations.
- Internal service protection.

---

# Part 3: Compare Architectural Placement

| Feature | Client | Edge/CDN | API Gateway | Middleware |
|---|---|---|---|---|
| Protects backend | Indirectly | Yes | Yes | Partially |
| Security enforcement | Weak | Strong | Strong | Strong |
| User identity | Limited | Sometimes | Yes | Yes |
| Business logic awareness | Limited | Low | Medium | High |
| Global protection | No | Yes | Depends on setup | No, by itself |
| Typical purpose | UX | DDoS protection | Centralized API control | Business-specific control |

## Part 4: Which architecture should we choose in an HLD interview?

My recommendation is a layered approach.

Consider designing a large-scale application like an e-commerce platform.

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="100%" align="center">
    **1. Client-side**
    <text color="secondary" size="xs">Debounce and prevent unnecessary requests</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="100%" align="center">
    **2. Edge / CDN**
    <text color="secondary" size="xs">DDoS protection, IP filtering, bot protection</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} width="100%" align="center">
    **3. API Gateway**
    <text color="secondary" size="xs">Global API policies, authentication, user quotas</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(139,92,246,0.10)" radius="md" padding={3} width="100%" align="center">
    **4. Application Middleware**
    <text color="secondary" size="xs">Business-specific rate limits</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(245,158,11,0.10)" radius="md" padding={3} width="100%" align="center">
    **5. Queue / Workers / Services**
    <text color="secondary" size="xs">Throttling and controlled processing</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  **Database**
</box>

Notice that we aren't choosing just one location. Different layers solve different problems.

## Part 5: Interview Questions to Test Your Understanding

Try answering these before moving to the next topic.

{@body const questions=[{q:"A user sends 10,000 requests per second from multiple IP addresses. Where should you primarily filter malicious traffic?",o:["Client-side","Edge/CDN","Application middleware","Database"],a:1,e:"Edge/CDN filtering blocks abusive traffic before it consumes origin infrastructure."},{q:"A Free subscription allows 1,000 API calls per month. Which concept is this?",o:["Rate limiting","Throttling","Usage quota","Circuit breaker"],a:2,e:"A usage quota controls cumulative consumption over a billing period."},{q:"Your Payment Service is failing repeatedly. Which mechanism prevents repeated calls to it?",o:["Fixed Window","Token Bucket","Circuit Breaker","Usage Quota"],a:2,e:"A circuit breaker opens after failures and temporarily stops calls to the unhealthy dependency."},{q:"Your database can process only 500 requests per second, but 2,000 requests arrive per second. What mechanism can control processing speed?",o:["Throttling","Usage quota","Circuit breaker","Client debounce"],a:0,e:"Throttling controls the processing rate, potentially using a queue or rejection policy."},{q:"Where should centralized API-key-based rate limiting generally be implemented in a microservices architecture?",o:["Frontend only","API Gateway","Database","CDN only"],a:1,e:"The API Gateway can authenticate API keys and enforce centralized per-key policies."}]}
{@body const [answers,setAnswers]=DIL.useState({})}
{@body const [submitted,setSubmitted]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row justify="between" align="center">
    **Knowledge check**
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
        <box background="surface-secondary" radius="md" padding={2} gap={1}>
          <row align="center" gap={2}>
            {#if answers[i]===q.a}
              <badge color="success">Correct</badge>
            {:else}
              <badge color="danger">Incorrect</badge>
            {/if}
            <text weight="medium" size="sm">Answer: {q.o[q.a]}</text>
          </row>
          <text color="secondary" size="sm">{q.e}</text>
        </box>
      {/if}
    </box>
    {#if i!==4}<divider color="subtle"/>{/if}
  {/each}
  {#if submitted}
    <title size="xl" color="success" tabularNums>{questions.filter((q,i)=>answers[i]===q.a).length}/5 correct</title>
    <button block variant="outline" onClick={()=>{setAnswers({});setSubmitted(false)}}>Try again</button>
  {:else}
    <button block disabled={Object.keys(answers).length!==5} onClick={()=>setSubmitted(true)}>Submit answers</button>
  {/if}
</box>

**What we have covered so far:**

- Five rate-limiting algorithms.
- Rate limiting vs throttling vs quotas vs circuit breakers.
- Four architectural placement options.
- Layered rate-limiting architecture.

Next, we can study **Distributed Rate Limiting in depth: Redis, atomic operations, Lua scripts, race conditions, synchronization, and handling Redis failures**.

---

**User:**

**&#x20;Identification & Rule Scoping**

- Choosing identifier keys (IP address, User ID, API Key, or composite keys)
- Handling shared IPs and NAT gateways
- Rule granularity (Global limits, per-endpoint/route limits, and user-tier limits like Free vs. Pro)
- Cost-based rate limiting (assigning different weights to expensive queries vs. simple reads)

---

**Assistant:**

# Rate Limiting in HLD – Identification & Rule Scoping

This is an important part of designing a production-level rate limiter.

So far, we have learned how rate-limiting algorithms work. Now we need to answer four practical questions:

1. **Who** are we limiting? (IP address, User ID, API Key)
2. What happens when multiple users share the same IP?
3. Where should limits be applied? (Global, endpoint-specific, user-tier-specific)
4. Should every API request consume the same amount of capacity?

Let's understand each with real-world examples.

# 1. Choosing Identifier Keys

Before applying rate limiting, the system must identify the requester.

Suppose 1,000 users are accessing your application.

How do we track the requests of each user separately?

We need an identifier key.

An identifier key is a unique value used to maintain a user's request counter or token bucket.

There are four common approaches.

## A. IP Address-Based Rate Limiting

Here, we identify users using their IP addresses.

Example:

```text
User A → 192.168.1.10
User B → 192.168.1.11
User C → 192.168.1.12
```

Suppose the rule is:

```text
100 requests/minute/IP
```

Counters:

```text
192.168.1.10 → 100
192.168.1.11 → 50
192.168.1.12 → 80
```

If User A sends the 101st request, the request is rejected.

### Architecture

<box border radius="lg" padding={3} gap={2} align="center">
  **Incoming Request**
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" padding={3} radius="md" width="100%" align="center">
    **Extract Client IP**
    <text color="secondary" size="xs">192.168.1.10</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" padding={3} radius="md" width="100%" align="center">
    **Redis Counter**
    <text color="secondary" size="xs">rate_limit:192.168.1.10</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  **Allow / Reject**
</box>

### Advantages

- Easy to implement.
- No authentication required.
- Useful for public endpoints.
- Helps block abusive IP addresses.

### Disadvantages

- Multiple users can share one IP.
- IP addresses can change.
- VPNs and proxies can hide the original IP.
- Attackers can distribute traffic across multiple IP addresses.

### Where to use?

- Public APIs.
- Login and registration endpoints.
- DDoS and bot protection.
- Unauthenticated traffic.

---

## B. User ID-Based Rate Limiting

Here, we identify users using their authenticated account ID.

Example:

```text
User A → user_101
User B → user_102
User C → user_103
```

Rule:

```text
100 requests/minute/user
```

Redis keys:

```text
rate_limit:user_101 → 100
rate_limit:user_102 → 50
rate_limit:user_103 → 80
```

Even if two users share the same IP, they have separate counters.

### Request flow

```text
Client
   |
   v
API Gateway
   |
   v
Authentication
   |
   v
Extract User ID
   |
   v
Rate Limiter
   |
   v
Redis
```

### Advantages

- Individual user tracking.
- Works across multiple devices.
- Prevents one user from consuming another user's quota.
- Supports subscription-based limits.

### Disadvantages

- Requires authentication.
- Anonymous users cannot be identified this way.
- One user can create multiple accounts.

### Where to use?

- Logged-in applications.
- SaaS platforms.
- E-commerce applications.
- Subscription-based APIs.

---

## C. API Key-Based Rate Limiting

An API key is a credential provided to a developer or application to access an API.

Example:

```text
Developer A → API_KEY_ABC
Developer B → API_KEY_XYZ
```

Rule:

```text
1000 requests/minute/API key
```

Redis:

```text
rate_limit:API_KEY_ABC → 800
rate_limit:API_KEY_XYZ → 500
```

Suppose a developer integrates your API into their application.

Thousands of users may use that application, but they can all consume the same developer API-key allowance.

### Architecture

```text
Developer Application
        |
        v
     API Key
        |
        v
    API Gateway
        |
        v
   Validate API Key
        |
        v
    Rate Limiter
        |
        v
       Redis
```

### Advantages

- Easy developer identification.
- Useful for public APIs.
- Supports per-application limits.
- Useful for billing and subscription plans.

### Disadvantages

- API keys can be leaked.
- Multiple applications may share one key.
- A single key can become a shared bottleneck.

### Where to use?

- Google Maps APIs.
- Payment gateway APIs.
- Weather APIs.
- Developer platforms.

---

## D. Composite Keys

This is particularly important in production HLD.

Sometimes one identifier is insufficient.

We combine multiple identifiers to create a composite key.

Example:

```text
User ID + API Endpoint
```

Suppose:

```text
User ID = user_101
Endpoint = /payments
```

Composite key:

```text
rate_limit:user_101:/payments
```

Now we can apply separate limits to different endpoints for the same user.

Another example:

```text
API Key + Endpoint
```

```text
rate_limit:API_KEY_ABC:/search
rate_limit:API_KEY_ABC:/payment
```

This allows different limits for different APIs.

### More composite key examples

| Composite key | Purpose |
|---|---|
| IP + Endpoint | Protect a particular route per IP |
| User ID + Endpoint | Per-user route limits |
| API Key + Endpoint | Per-API route limits |
| User ID + Subscription | Subscription-specific policies |
| Tenant ID + Endpoint | Multi-tenant isolation |

## E. Which Identifier Should We Choose?

| Situation | Recommended identifier |
|---|---|
| Anonymous visitor | IP address |
| Authenticated user | User ID |
| Developer API access | API Key |
| Per-user endpoint limit | User ID + Endpoint |
| Multi-tenant SaaS | Tenant ID + User ID |
| Subscription-specific limits | User ID + Tier + Endpoint |

**Important HLD point:** We don't necessarily choose only one identifier. A production system can enforce multiple independent limits simultaneously.

For example:

```text
IP limit       → 500 requests/minute
User limit     → 100 requests/minute
API key limit  → 1000 requests/minute
Endpoint limit → 10 payment requests/minute
```

A request must pass all applicable rules.

---

# 2. Handling Shared IPs and NAT Gateways

This is a very common real-world problem.

First, understand what NAT means.

## What is NAT?

NAT stands for Network Address Translation.

It allows multiple devices in a private network to access the internet using a shared public IP address.

Example: University Wi-Fi.

Suppose 500 students connect to university Wi-Fi.

Internally:

```text
Student A → 192.168.1.10
Student B → 192.168.1.11
Student C → 192.168.1.12
...
Student 500
```

But externally, they may all appear as:

```text
Public IP = 103.25.10.20
```

This happens because the NAT gateway translates their private addresses to a shared public IP.

<box border radius="lg" padding={3} gap={2} align="center">
  **500 students**
  <grid columns={3} gap={2}>
    <grid-item>
      <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
        <icon name="laptop" size="xl"/>
        <text size="xs">Student A</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
        <icon name="laptop" size="xl"/>
        <text size="xs">Student B</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(59,130,246,0.10)" radius="md" padding={2} align="center">
        <icon name="laptop" size="xl"/>
        <text size="xs">Student C</text>
      </box>
    </grid-item>
  </grid>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(245,158,11,0.12)" radius="md" padding={3} width="100%" align="center">
    **NAT Gateway**
    <text color="secondary" size="xs">Translates private IPs to a shared public IP</text>
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} width="100%" align="center">
    **Public IP: 103.25.10.20**
    <text color="secondary" size="xs">Visible to the destination server</text>
  </box>
</box>

## What goes wrong with IP-based rate limiting?

Suppose your API has this rule:

```text
100 requests/minute/IP
```

Now:

- Student A sends 40 requests.
- Student B sends 30 requests.
- Student C sends 30 requests.

Total:

```text
40 + 30 + 30 = 100
```

Now Student D sends one request.

The rate limiter sees:

```text
103.25.10.20 → 101 requests
```

It rejects Student D.

<badge color="danger">Problem</badge> Student D did nothing wrong, but gets blocked because other users share the same IP.

This is called a **false positive caused by shared IPs**.

## How do we solve this?

### Solution 1: Use User ID after authentication

Instead of relying only on IP:

```text
IP-based limit → Secondary protection
User-based limit → Primary user limit
```

Example:

```text
user_101 → 100 requests/min
user_102 → 100 requests/min
user_103 → 100 requests/min
```

Now users have independent counters.

### Solution 2: Use different limits for authenticated and anonymous users

Example:

| User type | Rate limit |
|---|---:|
| Anonymous IP | 300 requests/minute |
| Authenticated Free | 100 requests/minute |
| Authenticated Pro | 1,000 requests/minute |

The anonymous IP limit is higher to accommodate legitimate shared networks, while authenticated users get individual limits.

These are illustrative policy values.

### Solution 3: Combine IP and User ID

Use two separate counters:

```text
IP:103.25.10.20 → 300/min
USER:user_101  → 100/min
```

A request must satisfy both.

This provides protection against:
- One user abusing the API.
- Multiple anonymous requests from one IP.
- Distributed abusive traffic.

### Important: What about X-Forwarded-For?

When a request passes through a proxy or load balancer, the backend might see the proxy's IP instead of the original client IP.

A proxy can forward the original IP using:

```http
X-Forwarded-For: 203.0.113.10
```

However, never blindly trust this header.

An attacker can forge it if your infrastructure allows untrusted clients to supply it.

Only trust forwarding headers from known, configured proxies, and configure the trusted proxy chain correctly.

---

# 3. Rule Granularity

Now imagine you are designing an API platform with 1 million users.

Should everyone get the same rate limit?

Should every API endpoint have the same limit?

Should Free and Pro users have different limits?

No. We need different levels of rate-limiting rules.

There are three important levels.

## A. Global Limits

A global limit applies across an entire system or a defined traffic scope.

Example:

```text
Entire API platform:
Maximum = 100,000 requests/second
```

Suppose the infrastructure can safely process only 100,000 requests/sec.

If incoming traffic reaches 120,000 requests/sec:

```text
Incoming = 120,000/sec
Capacity = 100,000/sec
Excess = 20,000/sec
```

The system needs to shed, queue, or otherwise control excess traffic.

Architecture:

```text
             All Clients
                  |
                  v
             API Gateway
                  |
                  v
          Global Rate Limiter
                  |
          +-------+-------+
          |               |
        Allow           Reject
          |
          v
       Services
```

**Purpose:**
- Protect overall infrastructure.
- Prevent system overload.
- Protect shared downstream resources.

Note: A true global limit across multiple gateway instances requires coordinated counting or capacity allocation. Independent per-instance counters can exceed the intended global limit.

## B. Per-Endpoint / Route Limits

Different API endpoints consume different resources.

Consider an e-commerce application:

| Endpoint | Limit per user |
|---|---:|
| GET /products | 100/min |
| GET /profile | 60/min |
| POST /login | 5/min |
| POST /payments | 5/min |
| GET /search | 30/min |

Why?

Because these endpoints have different purposes and costs.

For example:

```text
GET /products
```

May retrieve cached data.

But:

```text
POST /payments
```

May involve authentication, payment provider communication, database transactions and fraud checks.

Therefore, payment operations need a stricter limit.

### Redis key design

```text
rate:user101:/products
rate:user101:/profile
rate:user101:/login
rate:user101:/payments
```

Each endpoint has its own counter or bucket.

**Purpose:**
- Protect expensive APIs.
- Prevent abuse of sensitive operations.
- Allocate resources based on endpoint requirements.

## C. User-Tier Limits (Free vs Pro vs Enterprise)

This is particularly important in SaaS applications.

Suppose you are building an API platform with three subscription plans.

<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Free Plan**
    <badge>Basic</badge>
  </row>
  <title size="2xl" tabularNums>100 <text color="secondary" size="sm" weight="normal">requests/minute</text></title>
  <divider color="subtle"/>
  <row align="center" justify="between">
    **Pro Plan**
    <badge color="info">Paid</badge>
  </row>
  <title size="2xl" tabularNums>1,000 <text color="secondary" size="sm" weight="normal">requests/minute</text></title>
  <divider color="subtle"/>
  <row align="center" justify="between">
    **Enterprise Plan**
    <badge color="success">Enterprise</badge>
  </row>
  <title size="2xl" tabularNums>10,000 <text color="secondary" size="sm" weight="normal">requests/minute</text></title>
  <text color="secondary" size="xs">Illustrative limits for understanding tier-based policies.</text>
</box>

The rate limiter needs to know the subscription tier before applying the rule.

### Request flow

```text
Client
  |
  v
API Gateway
  |
  v
Authentication
  |
  v
User ID
  |
  v
Subscription Lookup
  |
  v
Identify Tier
  |
  +------ Free ------> 100/min
  |
  +------ Pro -------> 1000/min
  |
  +------ Enterprise -> 10000/min
  |
  v
Rate Limiter
  |
  v
Allow / Reject
```

In production, we generally cache subscription information rather than querying the subscription database on every request.

### Redis key example

```text
rate:free:user101
rate:pro:user102
rate:enterprise:user103
```

Alternatively, use a stable user key and retrieve the policy separately:

```text
rate:user101
policy:user101 → free
```

The second approach avoids changing counter identity when a user's tier changes.

---

# 4. Cost-Based Rate Limiting

This is an advanced and very important HLD concept.

So far, we assumed:

```text
1 API request = 1 unit
```

But is every API request equally expensive?

No.

Consider two APIs:

**API 1: Simple Read**

```http
GET /user/profile
```

- Fetches a small record.
- May be served from Redis cache.
- Low CPU and database cost.

**API 2: Complex Search**

```http
POST /search/advanced
```

- Executes complex database queries.
- Performs filtering and sorting.
- May join multiple tables.
- Consumes more CPU and memory.

Both are one API request, but their resource consumption is very different.

Therefore, we introduce **weighted rate limiting**.

## A. What is a request weight?

Instead of counting requests, assign each API a cost.

Example:

| API endpoint | Request weight |
|---|---:|
| GET /profile | 1 |
| GET /products | 2 |
| GET /search | 5 |
| POST /report/generate | 10 |
| POST /ai/analyze | 20 |

Now the system tracks consumed units instead of raw request count.

## B. Practical example

Suppose a Free user has:

```text
Rate limit = 100 cost units/minute
```

The user sends:

```text
GET /profile → Weight 1
GET /products → Weight 2
GET /search → Weight 5
POST /ai/analyze → Weight 20
```

Total consumption:

\[
1+2+5+20=28
\]

Remaining:

\[
100-28=72
\]

The user still has 72 units available.

Now suppose another expensive operation costs 80 units.

```text
Available = 72
Required = 80
```

The request is rejected.

<badge color="danger">Rejected</badge> Insufficient remaining capacity.

## C. Architecture

<box border radius="lg" padding={3} align="center" gap={2}>
  **Incoming API Request**
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="100%" align="center">
    **API Route Identification**
    <text color="secondary" size="xs">Identify which endpoint is being called</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(139,92,246,0.10)" radius="md" padding={3} width="100%" align="center">
    **Weight Assignment**
    <text color="secondary" size="xs">Profile = 1, Search = 5, AI = 20</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} width="100%" align="center">
    **Weighted Rate Limiter**
    <text color="secondary" size="xs">Check available cost units</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  **Redis**
  <icon name="arrow-down" color="secondary"/>
  <row width="100%" gap={2}>
    <box flex="1" background="rgba(16,185,129,0.10)" radius="md" padding={2} align="center">
      <badge color="success">Allowed</badge>
      <text size="xs">Execute API</text>
    </box>
    <box flex="1" background="rgba(239,68,68,0.10)" radius="md" padding={2} align="center">
      <badge color="danger">Rejected</badge>
      <text size="xs">Return 429</text>
    </box>
  </row>
</box>

## D. Where is weighted rate limiting useful?

**1. AI applications**

```text
Text generation     → 5 units
Image generation    → 20 units
Complex AI analysis → 50 units
```

**2. Database platforms**

```text
Simple SELECT       → 1 unit
Complex JOIN        → 5 units
Analytical query    → 20 units
```

**3. Cloud platforms**

Different API operations consume different amounts of computing resources.

**4. SaaS applications**

Premium features may consume more resources than basic features.

## E. How does it work with Token Bucket?

This is an interesting connection.

Instead of consuming one token per request:

```text
Simple request → Consume 1 token
Complex request → Consume 20 tokens
```

Suppose:

```text
Bucket capacity = 100 tokens
Current tokens = 50
```

A request with weight 20 arrives.

```text
50 - 20 = 30 tokens
```

Request is allowed.

But if a request requires 60 tokens:

```text
50 < 60
```

It is rejected or delayed, depending on the design.

This is called a **Weighted Token Bucket**.

---

# 5. Putting Everything Together: Complete Rule Design

Let's design a rate-limiting policy for an imaginary SaaS platform.

Assume:

- 1 million registered users.
- Three subscription tiers.
- Multiple API endpoints.
- Redis as the shared rate-limit store.
- Token Bucket as the main algorithm.

### Policy configuration

| Rule | Free | Pro | Enterprise |
|---|---:|---:|---:|
| General API requests/min | 100 | 1,000 | 10,000 |
| Search requests/min | 20 | 100 | 500 |
| Payment requests/min | 5 | 20 | 100 |
| Monthly cost units | 10,000 | 100,000 | 1,000,000 |

These are illustrative values.

### Example request

User:

```text
user_101
```

Subscription:

```text
Free
```

Request:

```http
POST /ai/analyze
```

Weight:

```text
20 cost units
```

The system checks:

1. Is the IP allowed?
2. Is the user authenticated?
3. What is the subscription tier?
4. Is the endpoint allowed?
5. Does the user have enough cost units?
6. Is the global system capacity available?

If all applicable checks pass:

```text
Request → Application Server
```

Otherwise:

```text
Request → Rejected
```

### Complete conceptual architecture

<box border radius="lg" padding={3} align="center" gap={2}>
  **Clients**
  <icon name="arrow-down" color="secondary"/>
  **Edge / CDN**
  <text size="xs" color="secondary">IP-based protection</text>
  <icon name="arrow-down" color="secondary"/>
  **API Gateway**
  <text size="xs" color="secondary">API key, authentication and global policies</text>
  <icon name="arrow-down" color="secondary"/>
  **Rule Engine**
  <text size="xs" color="secondary">User ID + Tier + Endpoint + Request weight</text>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(16,185,129,0.10)" radius="md" padding={3} width="100%" align="center">
    **Redis**
    <text size="xs" color="secondary">Counters, token balances and quota state</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  **Application Services**
  <icon name="arrow-down" color="secondary"/>
  **Database / Message Queue**
</box>

In an actual implementation, not every rule needs to be checked by the same component. Edge filtering, gateway policies, application-specific rules and monthly quota accounting can be distributed across different layers.

---

# 6. Interview Revision

| Concept | Remember this |
|---|---|
| IP-based | Identifies network source |
| User ID-based | Identifies authenticated user |
| API Key-based | Identifies developer/application |
| Composite key | Combines multiple identifiers |
| NAT problem | Multiple users share one public IP |
| Global limit | Protects overall system capacity |
| Endpoint limit | Different limits for different APIs |
| Tier-based limit | Free vs Pro vs Enterprise |
| Cost-based limit | Expensive APIs consume more units |

## Interview questions

Before moving forward, try these five questions.

{@body const qs=[{q:"500 students use the same university Wi-Fi. What problem can an IP-based limit cause?",o:["Boundary burst","False positive blocking","Circuit breaker failure","Token refill"],a:1,e:"All students share a public IP, so one shared counter may block legitimate users."},{q:"You want to enforce separate limits for /search and /payment for each user. Which key is suitable?",o:["Only IP address","User ID + Endpoint","Only timestamp","Only HTTP status"],a:1,e:"A composite User ID + Endpoint key maintains independent counters for each route."},{q:"A Free user gets 100 requests/minute, while Pro gets 1000. What type of rule is this?",o:["Global limit","Tier-based limit","IP filtering","Circuit breaker"],a:1,e:"The limit depends on the user's subscription tier."},{q:"A complex AI request costs 20 units while a profile read costs 1. Which approach is appropriate?",o:["Fixed IP limit only","Weighted rate limiting","Circuit breaker only","DNS caching"],a:1,e:"Weighted rate limiting accounts for different resource consumption per request."},{q:"Should X-Forwarded-For always be trusted?",o:["Yes, always","Only from trusted proxies","Only from browsers","Never use it"],a:1,e:"Untrusted clients can forge forwarding headers. Trust only correctly configured proxy chains."}]}
{@body const [a,setA]=DIL.useState({})}
{@body const [done,setDone]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row justify="between" align="center">
    **Test your understanding**
    <badge color="info">{Object.keys(a).length}/5</badge>
  </row>
  {#each qs as q,i}
    <box gap={2}>
      **{i+1}. {q.q}**
      <radio-group direction="col" value={a[i]===undefined?"":String(a[i])} disabled={done} onChange={v=>setA(p=>({...p,[i]:Number(v)}))}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if done}
        <box background="surface-secondary" padding={2} radius="md" gap={1}>
          <badge color={a[i]===q.a?"success":"danger"}>{a[i]===q.a?"Correct":"Incorrect"}</badge>
          <text size="sm">{q.e}</text>
        </box>
      {/if}
    </box>
    {#if i!==4}<divider color="subtle"/>{/if}
  {/each}
  {#if done}
    <title size="xl" color="success">{qs.filter((q,i)=>a[i]===q.a).length}/5 correct</title>
    <button block variant="outline" onClick={()=>{setA({});setDone(false)}}>Retry</button>
  {:else}
    <button block disabled={Object.keys(a).length!==5} onClick={()=>setDone(true)}>Submit</button>
  {/if}
</box>

**Next topic in our Rate Limiting HLD study:** Distributed Rate Limiting — Redis architecture, atomic Lua scripts, race conditions, Redis Cluster, synchronization between multiple API Gateway instances, and handling Redis failures.

We can take that step by step when you say **next**.

---

**User:**

Distributed Systems & Scaling
Using centralized in-memory stores (e.g., Redis) across multiple stateless servers
Preventing race conditions using atomic operations and Redis Lua scripts
High availability and fault tolerance (Fail-open vs. Fail-closed strategies)
Multi-region rate limiting (local memory caching vs. global synchronization latency)
5. HTTP Standards & Client Handling
HTTP 429 Too Many Requests status code
Standard response headers (Retry-After, X-RateLimit-Limit, X-RateLimit-Remaining, X-RateLimit-Reset, and IETF RateLimit headers)
Client-side retry strategies (Exponential backoff and jitter to avoid thundering herds)
Logging, monitoring, and alerting on rate-limit spikes

---

**Assistant:**

We will cover these topics as part of **Rate Limiting in HLD**, focusing on how a production system handles millions of requests across multiple servers.

We'll divide them into two major phases:

1. **Distributed Systems & Scaling** — Redis, atomic operations, Lua scripts, fault tolerance, and multi-region rate limiting.
2. **HTTP Standards & Client Handling** — HTTP 429, response headers, retry strategies, monitoring, and alerting.

Let's start with Phase 1.

# Phase 1: Distributed Systems & Scaling

## 1. The problem with rate limiting on multiple servers

First, understand why a normal in-memory counter is insufficient.

Imagine you have an application with three API Gateway servers:

<box border radius="lg" padding={3} gap={3}>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **Client**

    <text color="secondary" size="xs">User makes 10 requests/minute</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <grid columns={3} gap={2}>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Server 1**
        <badge color="info">Counter: 5</badge>
        <text color="secondary" size="xs">Local memory</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Server 2**
        <badge color="info">Counter: 5</badge>
        <text color="secondary" size="xs">Local memory</text>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        **Server 3**
        <badge color="info">Counter: 5</badge>
        <text color="secondary" size="xs">Local memory</text>
      </box>
    </grid-item>
  </grid>
</box>

Suppose the rate limit is **10 requests per minute per user**.

If each server maintains its own local counter, the user can send:

- 10 requests to Server 1.
- 10 requests to Server 2.
- 10 requests to Server 3.

Total = 30 requests!

But the actual limit is only 10.

**Problem:** Each server has a different counter. They don't know how many requests the other servers have processed.

This is why we need centralized rate-limit storage.

## 2. Centralized in-memory storage using Redis

Instead of storing counters independently on each server, all servers communicate with a common Redis instance.

<AsyncImage query="distributed rate limiting architecture diagram three API gateway servers connected to centralized Redis cache and clients" aspectRatio="16:9" width="100%" fit="contain"/>

Architecture:

```text
             Client
                |
          Load Balancer
                |
       -------------------
       |        |        |
    Server 1 Server 2 Server 3
       |        |        |
       ---------|--------
                |
             Redis
          Shared Counter
```

Now, suppose the user has a limit of 10 requests/minute.

| Request | Server | Redis counter |
|---|---|---:|
| 1 | Server 1 | 1 |
| 2 | Server 2 | 2 |
| 3 | Server 3 | 3 |
| 4 | Server 1 | 4 |
| 5 | Server 2 | 5 |
| ... | ... | ... |
| 10 | Server 3 | 10 |
| 11 | Server 1 | Rejected |

All servers share the same counter.

A possible Redis key:

```text
rate_limit:user_101
```

Redis command:

```redis
INCR rate_limit:user_101
```

This increments the counter.

We can also set an expiration:

```redis
EXPIRE rate_limit:user_101 60
```

The counter expires after 60 seconds.

**Important:** `INCR` is atomic, but combining `INCR` and `EXPIRE` as two separate commands can introduce a failure window. Production implementations should ensure the counter and its expiration are initialized safely together.

### Why Redis?

- Very fast because it primarily operates in memory.
- Shared storage accessible by multiple application servers.
- Supports atomic operations.
- Supports expiration using TTL.
- Supports Lua scripting for executing multiple operations atomically.

Remember:

**API Gateway servers are stateless; Redis maintains the shared rate-limit state.**

---

## 3. Race conditions in distributed rate limiting

Now let's understand a very important production problem.

Suppose:

- User limit = 10 requests/minute.
- Current Redis counter = 9.
- Two API Gateway servers receive requests simultaneously.

Both servers execute this logic:

```text
1. Read counter.
2. Check whether counter < 10.
3. If yes, increment counter.
4. Allow request.
```

What can happen?

<box border radius="lg" padding={3} gap={2}>
  **Race condition example**
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="rgba(59,130,246,0.08)" radius="md" padding={2} gap={2}>
        **Server A**
        <badge color="info">Reads 9</badge>
        Checks 9 <escape><</escape> 10
        <badge color="success">Allows</badge>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(16,185,129,0.08)" radius="md" padding={2} gap={2}>
        **Server B**
        <badge color="info">Reads 9</badge>
        Checks 9 <escape><</escape> 10
        <badge color="success">Allows</badge>
      </box>
    </grid-item>
  </grid>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    Both requests are allowed.

    **Actual counter can become 11**
    <badge color="danger">Limit exceeded</badge>
  </box>
</box>

This is called a **race condition**.

It happens when multiple processes access shared data concurrently and the result depends on the timing of their operations.

### Solution 1: Atomic operations

An atomic operation is an operation that executes as one indivisible unit.

Redis `INCR` is atomic.

For example:

```redis
INCR rate_limit:user_101
```

If two servers increment simultaneously, Redis processes the increments safely:

```text
Initial counter = 9

Server A → INCR → 10
Server B → INCR → 11
```

No increment is lost.

However, atomic `INCR` alone does not solve the entire problem.

If the server checks the limit separately from incrementing, it may still allow too many requests.

We need to combine the check and increment.

### Solution 2: Redis Lua scripts

Lua scripts allow us to execute multiple Redis operations atomically.

Consider this simplified script:

```lua
local current = redis.call(
    'GET', KEYS[1]
)

local limit = tonumber(ARGV[1])

if current and tonumber(current) >= limit then
    return 0
end

local count = redis.call(
    'INCR', KEYS[1]
)

if count == 1 then
    redis.call('EXPIRE', KEYS[1], ARGV[2])
end

return 1
```

Arguments:

- `KEYS[1]` = Redis counter key.
- `ARGV[1]` = Request limit.
- `ARGV[2]` = Window duration in seconds.
- Return `1` = Allow request.
- Return `0` = Reject request.

**Why is this better?**

Redis executes the entire script atomically.

No other Redis command can interrupt the script while it is executing.

<box border radius="lg" padding={3} gap={2}>
  **Request processing**
  <list connector="solid" marker="number" gap={2}>
    <list-item>Read the current counter.</list-item>
    <list-item>Check whether the limit has been reached.</list-item>
    <list-item>If reached, reject the request.</list-item>
    <list-item>Otherwise increment the counter.</list-item>
    <list-item>Set expiration on the first request.</list-item>
    <list-item>Return allow or reject.</list-item>
  </list>
</box>

This prevents the race condition between checking and incrementing.

Note: This script illustrates a fixed-window counter. A production implementation should also validate arguments, handle Redis errors, and use an appropriate key strategy. For a sliding-window algorithm, the Lua script would implement different logic.

---

## 4. High availability and fault tolerance

Now consider another problem.

What happens if Redis itself goes down?

Remember, all three API Gateway servers depend on Redis for rate-limit decisions.

```text
Server 1 ----\
Server 2 -----X---- Redis DOWN
Server 3 ----/
```

The system cannot access its shared counters.

We need to decide what to do when Redis becomes unavailable.

There are two important strategies.

### A. Fail-open

If Redis is unavailable, allow requests to continue without enforcing the shared rate limit.

Example:

```text
Client sends request
       |
   API Gateway
       |
   Redis request
       |
   Redis DOWN
       |
   Fail-open
       |
   Allow request
```

**Advantages:**
- Application remains available.
- Users can continue using the service.
- Useful when availability is more important than strict rate enforcement.

**Disadvantages:**
- Users may exceed their request limits.
- System may experience higher costs.
- Backend services may become overloaded.

Example: A public product-listing API might choose fail-open for a short Redis outage, with additional protection at the edge.

### B. Fail-closed

If Redis is unavailable, reject requests because the system cannot verify whether the user has exceeded the limit.

```text
Client sends request
       |
   API Gateway
       |
   Redis request
       |
   Redis DOWN
       |
   Fail-closed
       |
   Reject request
```

**Advantages:**
- Prevents uncontrolled requests when enforcement state is unavailable.
- Useful for sensitive or expensive operations.

**Disadvantages:**
- Legitimate users may be blocked.
- Redis outages can cause application availability problems.

Example: An expensive AI API or sensitive authentication endpoint may choose fail-closed.

### Fail-open vs Fail-closed

| Factor | Fail-open | Fail-closed |
|---|---|---|
| Redis unavailable | Allow | Reject |
| Availability | Higher | Lower |
| Rate-limit enforcement | Weakened | Preserved conservatively |
| Abuse protection | Weaker | Stronger |
| Typical use | Less sensitive APIs | Sensitive or costly APIs |

**Interview point:** There is no universally correct strategy. Choose based on the business impact of allowing excess requests versus rejecting legitimate users.

You can also use a hybrid approach: fail-open with a strict local emergency limit, or fail-closed only for selected endpoints.

---

## 5. Multi-region rate limiting

Now imagine your application has users across the world.

You deploy servers in three regions:

- India
- USA
- Europe

<AsyncImage query="multi region distributed application architecture diagram India USA Europe API servers connected to regional Redis clusters" aspectRatio="16:9" width="100%" fit="contain"/>

Suppose a user has a global limit of 100 requests/minute.

The user sends requests from different regions:

| Region | Requests |
|---|---:|
| India | 40 |
| USA | 40 |
| Europe | 40 |
| **Total** | **120** |

The global limit is 100, but the user has made 120 requests.

Why?

Because each region has its own Redis counter.

There are two common approaches.

### Approach A: Global synchronization

All regions communicate with a globally shared counter.

```text
India API  ----\
USA API    ----- Global Redis
Europe API ----/
```

All regions use the same counter.

**Advantage:** More consistent global enforcement.

**Disadvantage:** Network latency increases because requests must communicate across regions. A remote Redis call can slow down requests significantly.

This is useful when strict global limits are required and the latency cost is acceptable.

### Approach B: Local counters with allocated limits

Instead of synchronizing every request globally, allocate a portion of the global limit to each region.

For example:

Global limit = 100 requests/minute.

| Region | Allocated limit |
|---|---:|
| India | 40 |
| USA | 30 |
| Europe | 30 |
| Total | 100 |

Each region maintains its own local counter.

Advantages:
- Low latency.
- Less cross-region communication.
- Better regional independence.

Disadvantage:
- A region may run out of its allocation while another region has unused capacity.

For example, India reaches 40 requests while Europe uses only 5. India may reject additional requests even though the overall global allowance has not been exhausted.

### What about local memory caching?

A regional API Gateway can maintain a small local allowance or cache to reduce frequent Redis calls.

However, this creates a trade-off:

- Faster decisions.
- Fewer network calls.
- Potentially stale or inconsistent counters.
- Risk of exceeding the global limit if each server independently receives extra allowance.

A useful production design is **regional allocation with controlled local caching**.

### Comparison

| Strategy | Latency | Global accuracy |
|---|---|---|
| Global Redis | Higher | Stronger |
| Regional Redis | Lower | Regional only |
| Allocated regional quotas | Low | Bounded by allocation |
| Local memory cache | Very low | Approximate |

**Important HLD concept:** Distributed rate limiting is a trade-off between strict global accuracy, latency, availability, and operational complexity.

---

## 6. Complete distributed rate-limiting architecture

Let's combine everything.

<box border radius="lg" padding={3} gap={2}>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **Users / Clients**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box border radius="md" padding={3} align="center">
    **Load Balancer**
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <grid columns={3} gap={2}>
    {#each ["API Gateway 1","API Gateway 2","API Gateway 3"] as server}
      <grid-item>
        <box border radius="md" padding={2} align="center">
          <icon name="server" size="xl"/>
          <text weight="medium" size="xs">{server}</text>
          <text color="secondary" size="xs">Stateless</text>
        </box>
      </grid-item>
    {/each}
  </grid>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
    <text color="secondary" size="xs">Atomic rate-limit decision</text>
  </box>
  <box background="rgba(16,185,129,0.08)" border={{size:1,color:"#16A34A"}} radius="md" padding={3} align="center">
    <icon name="database" size="2xl"/>
    **Redis**
    <text size="xs" color="secondary">Shared counters + TTL + Lua scripts</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="rgba(16,185,129,0.08)" radius="md" padding={2} align="center">
        <badge color="success">Allowed</badge>
        <text weight="medium" size="sm">Backend service</text>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(239,68,68,0.08)" radius="md" padding={2} align="center">
        <badge color="danger">Rejected</badge>
        <text weight="medium" size="sm">HTTP 429</text>
      </box>
    </grid-item>
  </grid>
</box>

### What you should remember for interviews

1. Why can't each API Gateway maintain its own counter? Because counters become inconsistent across servers.
2. Why Redis? Shared, fast, in-memory storage with atomic operations.
3. What is a race condition? Multiple servers simultaneously read or update shared state, producing an incorrect decision.
4. Why Lua scripts? They execute the check-and-update sequence atomically.
5. Fail-open? Allow requests when Redis is unavailable.
6. Fail-closed? Reject requests when Redis is unavailable.
7. Multi-region challenge? Strict global synchronization increases latency.
8. How can we reduce cross-region latency? Allocate regional quotas and use controlled local caching.

---

## Practice questions

Try answering these before moving forward.

{@body const questions = [{q:"Three API Gateway servers each have their own counter. What is the main problem?",o:["High memory usage","Counters are inconsistent","Redis is too slow"],a:1,e:"Independent counters cannot enforce one shared user limit."},{q:"Why do we use a Redis Lua script for rate limiting?",o:["To increase server memory","To make check-and-increment atomic","To replace the API Gateway"],a:1,e:"The entire decision and counter update execute atomically in Redis."},{q:"In fail-open mode, what happens if Redis goes down?",o:["All requests are rejected","Requests are allowed without shared rate-limit enforcement","All servers shut down"],a:1,e:"Fail-open prioritizes availability, although excess requests may pass."},{q:"What is the main disadvantage of global Redis synchronization across regions?",o:["Higher network latency","No shared counter","More client-side code"],a:0,e:"Cross-region communication adds latency to rate-limit decisions."}]}
{@body const [answers,setAnswers] = DIL.useState({})}
{@body const [checked,setChecked] = DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each questions as q,i}
    <box gap={2}>
      **Q{i+1}. {q.q}**
      <radio-group direction="col" value={answers[i]===undefined?"":String(answers[i])} onChange={v=>{setAnswers(p=>({...p,[i]:Number(v)}));setChecked(false);}}>
        {#each q.o as option,j}
          <radio value={String(j)}>{option}</radio>
        {/each}
      </radio-group>
      {#if checked}
        <box background="surface-secondary" radius="md" padding={2} gap={1}>
          <row align="center">
            {#if answers[i]===q.a}
              <badge color="success">Correct</badge>
            {:else}
              <badge color="danger">Incorrect</badge>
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
  <button block disabled={Object.keys(answers).length!==4} onClick={()=>setChecked(true)}>Check answers</button>
  {#if checked}
    **Score: {questions.filter((q,i)=>answers[i]===q.a).length}/4**
  {/if}
</box>

**Phase 1 is complete.** When you type **next**, we'll study Phase 2: HTTP 429, standard rate-limit headers, exponential backoff, jitter, logging, monitoring, and alerting.

---

**User:**

next

---

**Assistant:**

# Phase 2: HTTP Standards & Client Handling

In Phase 1, we learned how multiple API Gateway servers use Redis to enforce rate limits.

Now let's understand what happens when a client exceeds its limit:

- How does the server communicate that the limit has been exceeded?
- How does the client know when to retry?
- How do we prevent thousands of clients from retrying simultaneously?
- How do we monitor rate-limit problems in production?

We'll cover five topics in this phase.

1. HTTP 429 Too Many Requests.
2. Standard rate-limit response headers.
3. Client-side retry strategies.
4. Exponential backoff and jitter.
5. Logging, monitoring, and alerting.

## 1. HTTP 429 — Too Many Requests

HTTP 429 is a standard HTTP status code that tells the client:

**You have sent too many requests within a given period.**

Imagine an API allows a user to make 5 requests per minute.

| Request | Result |
|---|---|
| 1 | <badge color="success">200 OK</badge> |
| 2 | <badge color="success">200 OK</badge> |
| 3 | <badge color="success">200 OK</badge> |
| 4 | <badge color="success">200 OK</badge> |
| 5 | <badge color="success">200 OK</badge> |
| 6 | <badge color="danger">429 Too Many Requests</badge> |

The server rejects the sixth request because the user has exhausted the limit.

### What does the HTTP response look like?

```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 30

{
  "error": "rate_limit_exceeded",
  "message": "Too many requests. Please try again later."
}
```

Let's understand the response:

- `429`: The client exceeded its rate limit.
- `Content-Type`: The response body contains JSON.
- `Retry-After: 30`: The client should wait 30 seconds before retrying.
- `error`: Machine-readable error identifier.
- `message`: Human-readable explanation.

**Important:** HTTP 429 is different from HTTP 503.

| Status code | Meaning |
|---|---|
| 429 | Client exceeded its request limit. |
| 503 | Server is temporarily unable to handle the request. |

For example:

- User sends too many requests → 429.
- Server is temporarily overloaded or unavailable → 503.

---

## 2. Standard rate-limit response headers

A response header provides additional information about the rate-limit policy.

Suppose an API has this configuration:

- Limit = 100 requests.
- Time window = 60 seconds.
- User has already made 70 requests.
- Remaining requests = 30.

The server can return:

```http
HTTP/1.1 200 OK

X-RateLimit-Limit: 100
X-RateLimit-Remaining: 30
X-RateLimit-Reset: 1760000060
```

Let's understand each header.

### A. X-RateLimit-Limit

Tells the client the maximum number of requests allowed in the current rate-limit policy.

```http
X-RateLimit-Limit: 100
```

Meaning: The user is allowed 100 requests in the configured window.

### B. X-RateLimit-Remaining

Tells the client how many requests are left.

```http
X-RateLimit-Remaining: 30
```

Meaning: The user has 30 requests remaining.

### C. X-RateLimit-Reset

Tells the client when the rate-limit window resets.

Historically, this header often represents a Unix timestamp.

```http
X-RateLimit-Reset: 1760000060
```

This is an example timestamp, not a recommendation to use that particular date.

The client can calculate how long it should wait until the reset.

### D. Retry-After

This header tells the client how long it should wait before making another request.

Example:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
```

The client should wait 30 seconds.

It can also contain an HTTP date instead of a number of seconds:

```http
Retry-After: Fri, 18 Dec 2026 08:00:00 GMT
```

**Important distinction:**

- `X-RateLimit-Reset` describes when the limit resets.
- `Retry-After` tells the client when it should retry.

They are related but not interchangeable.

### E. IETF RateLimit headers

The IETF has standardized newer rate-limit fields in RFC 9331.

These include:

- `RateLimit-Limit`
- `RateLimit-Remaining`
- `RateLimit-Reset`

Example:

```http
HTTP/1.1 200 OK

RateLimit-Limit: 100
RateLimit-Remaining: 30
RateLimit-Reset: 60
```

Here, `RateLimit-Reset: 60` indicates the remaining time until the limit window resets, expressed in seconds.

These standardized fields differ from the older `X-RateLimit-*` conventions, particularly in their defined semantics.

| Header | Purpose |
|---|---|
| X-RateLimit-Limit | Legacy maximum request limit |
| X-RateLimit-Remaining | Legacy remaining requests |
| X-RateLimit-Reset | Legacy reset timestamp convention |
| Retry-After | How long to wait before retrying |
| RateLimit-Limit | Standardized limit information |
| RateLimit-Remaining | Standardized remaining allowance |
| RateLimit-Reset | Standardized reset delay |

You may encounter both legacy and standardized headers in real APIs. Always follow the API's documented format.

## 3. Client-side retry strategies

Now imagine a client receives a 429 response.

What should it do?

One bad approach is to immediately send another request.

```text
Client → Server → 429
Client → Server → 429
Client → Server → 429
Client → Server → 429
```

The client keeps retrying, but the rate limit has not reset.

This creates unnecessary traffic and can make the problem worse.

Instead, we use a **retry strategy**.

### A. Fixed delay retry

The client waits for a fixed duration before trying again.

Example:

```text
Request 1 → 429
     |
Wait 5 seconds
     |
Request 2 → 429
     |
Wait 5 seconds
     |
Request 3 → 200 OK
```

Simple, but if many clients use the same delay, they may all retry simultaneously.

### B. Exponential backoff

Exponential backoff increases the waiting time after every failed attempt.

For example:

| Retry attempt | Waiting time |
|---|---:|
| 1 | 1 second |
| 2 | 2 seconds |
| 3 | 4 seconds |
| 4 | 8 seconds |
| 5 | 16 seconds |

The formula is:

\[
\text{Delay} = \min(\text{Base} \times 2^n,\text{Max})
\]

Where:

- Base = initial waiting time.
- \(n\) = retry attempt number, starting from 0.
- Max = maximum permitted waiting time.

Example:

```text
Base = 1 second

Attempt 0 → 1 × 2⁰ = 1 second
Attempt 1 → 1 × 2¹ = 2 seconds
Attempt 2 → 1 × 2² = 4 seconds
Attempt 3 → 1 × 2³ = 8 seconds
```

This reduces repeated requests during an outage or rate-limit period.

### C. Jitter

Now comes an important problem.

Imagine 10,000 clients receive a 429 response at the same time.

All clients use exponential backoff:

```text
All clients wait 1 second
        |
All clients retry together
        |
All clients receive 429
        |
All clients wait 2 seconds
        |
All clients retry together again
```

This creates a **thundering herd problem**.

Jitter solves this by adding randomness to the waiting time.

For example:

| Client | Retry delay |
|---|---:|
| Client A | 1.2 seconds |
| Client B | 1.7 seconds |
| Client C | 1.4 seconds |
| Client D | 1.9 seconds |
| Client E | 1.1 seconds |

Instead of retrying at exactly the same time, clients retry at different times.

A common full-jitter formula is:

\[
\text{Delay} = \operatorname{Random}(0,\min(\text{Max},\text{Base}\times 2^n))
\]

<box border radius="lg" padding={3} gap={3}>
  **Without jitter**
  <svg viewBox="0 0 320 72" width="100%" xmlns="http://www.w3.org/2000/svg">
    <path d="M10 52 H310" stroke="currentColor" opacity=".35"/>
    {#each [55,110,165,220,275] as x}
      <path d={`M${x} 12 V52`} stroke="#EF4444" strokeWidth="3"/>
    {/each}
    <text x="10" y="68" fontSize="9" fill="currentColor">Time →</text>
    <text x="160" y="10" textAnchor="middle" fontSize="9" fill="#EF4444">All clients retry together</text>
  </svg>
  **With jitter**
  <svg viewBox="0 0 320 72" width="100%" xmlns="http://www.w3.org/2000/svg">
    <path d="M10 52 H310" stroke="currentColor" opacity=".35"/>
    {#each [38,62,82,110,132,151,182,208,238,270] as x,i}
      <path d={`M${x} ${15+(i%3)*8} V52`} stroke="#16A34A" strokeWidth="3"/>
    {/each}
    <text x="10" y="68" fontSize="9" fill="currentColor">Time →</text>
    <text x="160" y="10" textAnchor="middle" fontSize="9" fill="#16A34A">Retries are spread over time</text>
  </svg>
</box>

### D. How should a real client retry?

A practical client should:

1. Check the HTTP status code.
2. If it receives 429, inspect `Retry-After`.
3. Respect the server's requested waiting period.
4. Apply jitter to avoid synchronized retries.
5. Limit the number of retry attempts.
6. Stop retrying when the operation is not appropriate to retry.

**Important:** Do not blindly retry every request.

For example, if a payment request times out, the payment may already have been processed. Retrying without an idempotency key could charge the customer twice.

Use idempotency keys for operations such as payments, and retry only when the API's semantics make it safe.

---

## 4. Practical example: Client retry implementation

Here is simplified JavaScript code to understand the retry mechanism.

```javascript
async function callAPI(url) {
    const maxRetries = 5;
    const baseDelay = 1000;
    const maxDelay = 16000;

    for (let attempt = 0; attempt <= maxRetries; attempt++) {

        const response = await fetch(url);

        if (response.status !== 429) {
            return response;
        }

        if (attempt === maxRetries) {
            break;
        }

        const exponentialDelay = Math.min(
            maxDelay,
            baseDelay * Math.pow(2, attempt)
        );

        const retryAfter = response.headers.get("Retry-After");

        // Retry-After may be seconds or an HTTP date.
        let serverDelay = 0;

        if (retryAfter) {
            const seconds = Number(retryAfter);

            serverDelay = Number.isFinite(seconds)
                ? seconds * 1000
                : Math.max(0, Date.parse(retryAfter) - Date.now());
        }

        const delay = Math.max(
            exponentialDelay,
            serverDelay
        ) + Math.random() * 500;

        await new Promise(resolve =>
            setTimeout(resolve, delay)
        );
    }

    throw new Error("Rate limit exceeded. Retry later.");
}
```

This is an educational example. Production code should also handle network failures, 503 responses when appropriate, response-body consumption, cancellation, and a total retry deadline.

**Remember this distinction:**

- Exponential backoff increases the waiting time.
- Jitter randomizes the waiting time.
- `Retry-After` communicates the server's retry guidance.

---

## 5. Logging, monitoring, and alerting

Now imagine you are managing a production API used by 5 million daily active users.

Suddenly, the number of HTTP 429 responses increases dramatically.

How do you identify the problem?

You need logging, monitoring, and alerting.

### A. Logging

Logging means recording important events so that engineers can investigate what happened.

When a request is rejected, record useful information:

```json
{
  "event": "rate_limit_exceeded",
  "user_id": "user_101",
  "endpoint": "/api/search",
  "client_ip": "192.0.2.10",
  "limit": 100,
  "remaining": 0,
  "status_code": 429,
  "timestamp": "2026-12-18T07:30:00Z"
}
```

This helps answer:

- Which user exceeded the limit?
- Which endpoint is generating the most 429 responses?
- When did the spike begin?
- Which rate-limit policy was triggered?

Avoid logging API secrets, authentication tokens, or unnecessary personal information.

### B. Monitoring

Monitoring means continuously observing the health and behavior of your system.

Important metrics include:

| Metric | What it tells us |
|---|---|
| Total requests | Overall traffic |
| HTTP 429 count | Rejected requests |
| 429 rate | Percentage of requests rejected |
| Redis latency | Time taken for Redis operations |
| Redis errors | Redis failures |
| Allowed requests | Requests passing rate limits |
| Rejected requests by endpoint | Which APIs hit their limits most |
| Retry count | How frequently clients retry |

A particularly useful metric is:

\[
429\ Rate = \frac{429\ Responses}{Total\ Requests}\times100
\]

Example:

- Total requests = 100,000.
- 429 responses = 5,000.

\[
429\ Rate = \frac{5000}{100000}\times100=5\%
\]

So 5% of requests were rejected.

### C. Monitoring dashboard

A production monitoring dashboard might look like this:

<box border radius="lg" padding={3} gap={3}>
  **Rate Limiting Dashboard**
  <grid columns={2} gap={2}>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={3}>
        <text color="secondary" size="xs">Total requests</text>
        <title size="2xl" tabularNums>100K</title>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={3}>
        <text color="secondary" size="xs">429 responses</text>
        <title size="2xl" color="danger" tabularNums>5K</title>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={3}>
        <text color="secondary" size="xs">429 rate</text>
        <title size="2xl" tabularNums>5%</title>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={3}>
        <text color="secondary" size="xs">Redis latency</text>
        <title size="2xl" tabularNums>4 ms</title>
      </box>
    </grid-item>
  </grid>
  **Illustrative request rejection trend**
  <Chart content={{"chartType":"line","meta":{"description":"Example 429 responses per minute, not live system data."},"xKey":"minute","series":[{"dataKey":"rejected","label":"429 responses","valueSuffix":""}],"data":[{"minute":"10:00","rejected":100},{"minute":"10:01","rejected":120},{"minute":"10:02","rejected":150},{"minute":"10:03","rejected":300},{"minute":"10:04","rejected":800},{"minute":"10:05","rejected":1200},{"minute":"10:06","rejected":950}]}}/>
  <caption color="secondary">A sudden spike may indicate a traffic surge, misconfigured client, abuse, or an overly restrictive policy.</caption>
</box>

### D. Alerting

Monitoring tells us what is happening. Alerting notifies engineers when something requires attention.

Example alert rules:

| Condition | Possible alert |
|---|---|
| 429 rate exceeds 20% | High rejection rate |
| Redis unavailable | Critical infrastructure alert |
| Redis latency exceeds threshold | Redis performance warning |
| Sudden traffic spike | Traffic anomaly |
| One API key produces excessive requests | Potential abuse |

Tools commonly used:

<row align="center" gap={3}>
  <AsyncImage query="Prometheus monitoring logo" aspectRatio="1:1" maxWidth="48px"/>
  <box flex="1" gap={0}>
    **<Entity value="Prometheus" category="software"/>**

    <text color="secondary" size="xs">Collects and stores metrics.</text>
  </box>
</row>
<row align="center" gap={3}>
  <AsyncImage query="Grafana logo" aspectRatio="1:1" maxWidth="48px"/>
  <box flex="1" gap={0}>
    **<Entity value="Grafana" category="software"/>**

    <text color="secondary" size="xs">Creates monitoring dashboards and visualizations.</text>
  </box>
</row>
<row align="center" gap={3}>
  <AsyncImage query="Datadog logo" aspectRatio="1:1" maxWidth="48px"/>
  <box flex="1" gap={0}>
    **<Entity value="Datadog" category="software"/>**

    <text color="secondary" size="xs">Infrastructure monitoring, metrics, logs, and alerts.</text>
  </box>
</row>

One production consideration: don't create a separate high-cardinality monitoring time series for every user ID or IP address. Track aggregate metrics and use sampled or access-controlled logs for individual investigations.

---

## 6. Complete HTTP rate-limiting flow

Let's connect everything into one production workflow.

```text
              Client
                |
                v
          Send API Request
                |
                v
          API Gateway
                |
                v
          Check Rate Limit
                |
          +-----+------+
          |            |
       Allowed       Exceeded
          |            |
          v            v
    Backend API     HTTP 429
          |            |
          v            v
      HTTP 200     Retry-After
                       |
                       v
                 Client waits
                       |
                       v
                Backoff + Jitter
                       |
                       v
                 Retry Request

       Monitoring + Logging
                |
                v
          Alerting System
```

## 7. Interview revision

| Topic | Key point |
|---|---|
| HTTP 429 | Too Many Requests |
| HTTP 503 | Service temporarily unavailable |
| Retry-After | Tells client when to retry |
| RateLimit-Limit | Request limit information |
| RateLimit-Remaining | Remaining allowance |
| RateLimit-Reset | Time until reset |
| Exponential backoff | Increasing retry delay |
| Jitter | Randomized retry delay |
| Thundering herd | Many clients retry simultaneously |
| Logging | Records rate-limit events |
| Monitoring | Observes system behavior |
| Alerting | Notifies engineers about problems |

## 8. Test your understanding

{@body const qs=[{q:"Which HTTP status code indicates that a client exceeded its rate limit?",o:["400","429","503"],a:1,e:"429 Too Many Requests indicates that the client exceeded its rate limit."},{q:"What does Retry-After communicate?",o:["Maximum request count","How long to wait before retrying","Total requests already made"],a:1,e:"Retry-After gives a delay in seconds or an HTTP date."},{q:"What is the main purpose of jitter?",o:["Increase request limits","Randomize retry timing","Reset Redis counters"],a:1,e:"Jitter spreads retries over time and reduces synchronized traffic."},{q:"What is the thundering herd problem?",o:["Many clients retry simultaneously","Redis loses all its data","A user exceeds a monthly quota"],a:0,e:"A large number of clients retrying together can overload the server."},{q:"Which tool is commonly used to visualize Prometheus metrics?",o:["Grafana","Redis","Nginx"],a:0,e:"Grafana provides dashboards and visualizations for metrics."}]}
{@body const [ans,setAns]=DIL.useState({})}
{@body const [submitted,setSubmitted]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each qs as q,i}
    <box gap={2}>
      **Q{i+1}. {q.q}**
      <radio-group direction="col" value={ans[i]===undefined?"":String(ans[i])} onChange={v=>{setAns(p=>({...p,[i]:Number(v)}));setSubmitted(false);}}>
        {#each q.o as option,j}
          <radio value={String(j)}>{option}</radio>
        {/each}
      </radio-group>
      {#if submitted}
        <text color={ans[i]===q.a?"success":"danger"} weight="medium" size="sm">{ans[i]===q.a?"Correct":"Incorrect"}</text>
        <text color="secondary" size="sm">{q.e}</text>
      {/if}
    </box>
    {#if i!==qs.length-1}
      <divider color="subtle"/>
    {/if}
  {/each}
  <button block disabled={Object.keys(ans).length!==5} onClick={()=>setSubmitted(true)}>Submit answers</button>
  {#if submitted}
    <title size="xl" color="success">Score: {qs.filter((q,i)=>ans[i]===q.a).length}/5</title>
  {/if}
</box>

## Rate Limiting — Completed!

You have now covered:

- Rate-limiting fundamentals.
- Leaky Bucket.
- Fixed Window Counter.
- Sliding Window Log.
- Sliding Window Counter.
- Rate limiting vs throttling, quotas, and circuit breakers.
- Architectural placement.
- Identification and rule scoping.
- Distributed rate limiting with Redis.
- Atomic operations and Lua scripts.
- Fail-open and fail-closed.
- Multi-region rate limiting.
- HTTP 429 and standard headers.
- Exponential backoff and jitter.
- Logging, monitoring, and alerting.

**The Rate Limiting topic is complete.** You can now move to another HLD topic whenever you're ready.

---

*This file was created with GPTAha Free. [Upgrade to remove this notice →](https://www.gptaha.com/pricing?utm_source=export_watermark)*
