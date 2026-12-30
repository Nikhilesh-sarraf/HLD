> Exported with **GPTAha Free**. [Remove watermark & unlock unlimited exports →](https://www.gptaha.com/pricing?utm_source=export_watermark)

# Partitioning and Sharding Roadmap

**User:**

## Partitioning and Sharding

Split data across nodes, choose a sharding strategy, and handle hot keys, rebalancing and resharding.

### Sharding Strategies and Hot Keys

Database Partitioning

Horizontal vs Vertical Partitioning

Range-Based Sharding

Hash-Based Sharding

Consistent Hashing

Directory-Based Sharding

Hot Partitions and Hot Keys

Rebalancing and Resharding   we will cover this in 10 phase only

---

**Assistant:**

Perfect. We will cover **Partitioning and Sharding in 10 phases only**. We will study it from an HLD and system-design interview perspective, with practical examples, architecture diagrams, advantages, disadvantages, and real-world use cases.

We will use a continuous example of a large-scale application (like Instagram or Amazon) to understand how data is distributed across multiple database nodes.

# Partitioning and Sharding — 10-Phase Roadmap

<box border radius="lg" gap={3} padding={3}>
  <row align="center" justify="between">
    **Your learning roadmap**
    <badge color="success">10 phases</badge>
  </row>
  <list connector="solid" marker="number" gap={3}>
    <list-item>
      **Phase 1 — Database Partitioning Fundamentals**

      What is partitioning? Why do we need it? Partitioning vs sharding, scalability problems and database distribution.
    </list-item>
    <list-item>
      **Phase 2 — Horizontal vs Vertical Partitioning**

      Row-based vs column-based partitioning, examples, differences and use cases.
    </list-item>
    <list-item>
      **Phase 3 — Range-Based Sharding**

      Dividing data using ranges, range boundaries, advantages, disadvantages and limitations.
    </list-item>
    <list-item>
      **Phase 4 — Hash-Based Sharding**

      Hash functions, hash(key) % N, even data distribution and limitations.
    </list-item>
    <list-item>
      **Phase 5 — Consistent Hashing**

      Hash rings, virtual nodes, node addition/removal and minimizing data movement.
    </list-item>
    <list-item>
      **Phase 6 — Directory-Based Sharding**

      Shard lookup service, mapping tables, routing requests and metadata management.
    </list-item>
    <list-item>
      **Phase 7 — Hot Partitions and Hot Keys**

      Causes, detection, celebrity problem, uneven traffic and solutions.
    </list-item>
    <list-item>
      **Phase 8 — Rebalancing**

      Data redistribution, node addition/removal, load balancing and minimizing downtime.
    </list-item>
    <list-item>
      **Phase 9 — Resharding**

      Why resharding is needed, shard-count changes, migration strategies and dual writes.
    </list-item>
    <list-item>
      **Phase 10 — Real-World HLD Architecture and Interview Scenarios**

      Complete sharded database architecture, request routing, failure handling and system-design interview questions.
    </list-item>
  </list>
</box>

## How we will study

For every phase, I will cover:

1. **Concept:** Understand what and why.
2. **Architecture:** Visualize how the system works.
3. **Example:** Follow a practical database scenario.
4. **Trade-offs:** Advantages, disadvantages and limitations.
5. **Interview perspective:** Questions you may face in HLD interviews.

**Important:** We will move to the next phase only when you type **next**. We will not exceed 10 phases.

<badge color="success">Ready to begin</badge>

## Phase 1 — Database Partitioning Fundamentals

Type **next** when you are ready.

---

**User:**

next

---

**Assistant:**

# Phase 1 — Database Partitioning Fundamentals

## 1. First, understand the problem

Imagine you are building an application like Instagram.

Initially, you have 1 million users, and all user information is stored in a single database.

Your database looks something like this:

<box border radius="lg" padding={3} gap={2}>
  **Instagram — Single Database**
  <box background="rgba(59,130,246,0.09)" radius="md" padding={3} align="center" gap={1}>
    <icon name="database" size="2xl" color="#3B82F6"/>
    **Users Database**
    <text color="secondary" size="xs">One database server</text>
    <divider color="subtle"/>
    <text weight="medium" tabularNums>10 million user records</text>
    <text color="secondary" size="xs">User ID · Name · Email · Posts · Followers</text>
  </box>
  <row justify="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </row>
  <row justify="between">
    <box background="surface-secondary" radius="md" padding={2} flex="1" align="center">
      <title size="xl">1M</title>
      <caption>Users</caption>
    </box>
    <box background="surface-secondary" radius="md" padding={2} flex="1" align="center">
      <title size="xl">10M</title>
      <caption>Users</caption>
    </box>
    <box background="surface-secondary" radius="md" padding={2} flex="1" align="center">
      <title size="xl">100M</title>
      <caption>Users</caption>
    </box>
  </row>
  <caption>As the application grows, the database must handle more storage, reads and writes.</caption>
</box>

Initially, this architecture might work perfectly.

But imagine the application grows to:

- 500 million users.
- Billions of posts.
- Millions of database requests per second.
- Increasing storage requirements.

Now, what problems might occur?

### Problems with a single database

**1. Storage limitation**

One database server has limited storage capacity. Eventually, storing all the data on one machine becomes expensive or impractical.

**2. CPU and memory bottleneck**

Millions of queries compete for the same CPU, RAM and disk resources.

**3. Read/write bottleneck**

Too many concurrent read and write operations can overwhelm the database.

**4. Single point of failure**

If the database server becomes unavailable, the entire application might lose access to its data.

**5. Scaling limitations**

Upgrading one machine with more CPU, RAM and storage is called vertical scaling. It has physical and economic limits.

This is where database partitioning becomes useful.

---

## 2. What is Database Partitioning?

Database partitioning means **dividing a large database table into smaller, manageable pieces called partitions.**

Instead of keeping all records together, we divide them according to some strategy.

Let's take a users table containing 12 million records.

Instead of keeping all 12 million records in one partition, we divide them into four partitions.

<box border radius="lg" padding={3} gap={3}>
  **Before partitioning**
  <box background="rgba(59,130,246,0.09)" radius="md" padding={3} align="center">
    <icon name="database" color="#3B82F6" size="2xl"/>
    **Users Table**
    <title size="2xl" color="#3B82F6">12 Million</title>
    <caption>Records in one table</caption>
  </box>
  <row justify="center">
    <icon name="arrow-down" size="xl" color="secondary"/>
  </row>
  **After partitioning**
  <grid columns={2} gap={2}>
    {#each [{n:"Partition 1",r:"0–3M"},{n:"Partition 2",r:"3–6M"},{n:"Partition 3",r:"6–9M"},{n:"Partition 4",r:"9–12M"}] as p,i}
      <grid-item>
        <box background="rgba(16,185,129,0.09)" border radius="md" padding={3} align="center" gap={1}>
          <icon name="database" color="#10B981" size="xl"/>
          **{p.n}**
          <title size="lg" color="success">3M</title>
          <caption>{p.r} records</caption>
        </box>
      </grid-item>
    {/each}
  </grid>
  <caption>Illustrative equal-sized partitions.</caption>
</box>

Now the data is divided into four smaller sections.

Each partition contains only a portion of the original records.

**Important:** Partitioning does not necessarily mean that we use multiple database servers. Partitions can exist on the same database server or across different servers.

---

## 3. Partitioning vs Sharding

These two terms are closely related, but there is an important distinction.

### Database partitioning

Partitioning divides a large table or dataset into smaller logical or physical parts.

For example:

- Partition 1 → User IDs 1–3 million.
- Partition 2 → User IDs 3–6 million.
- Partition 3 → User IDs 6–9 million.

These partitions might still reside on the same database server.

### Database sharding

Sharding is a form of horizontal partitioning in which data is distributed across multiple independent database nodes or servers.

For example:

<box border radius="lg" padding={3} gap={2}>
  **Sharded database architecture**
  <box background="rgba(59,130,246,0.09)" radius="md" padding={3} align="center">
    **Application**
    <caption>Client requests</caption>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="rgba(139,92,246,0.10)" radius="md" padding={3} align="center">
    **Query Router**
    <caption>Determines which shard contains the requested data</caption>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <grid columns={3} gap={2}>
    {#each ["Shard 1","Shard 2","Shard 3"] as s,i}
      <grid-item>
        <box border radius="md" padding={2} align="center" gap={1}>
          <icon name="database" color="#10B981" size="xl"/>
          **{s}**
          <caption>Server {i+1}</caption>
          <badge color="success">Independent</badge>
        </box>
      </grid-item>
    {/each}
  </grid>
  <caption>Each shard stores a different subset of the complete dataset.</caption>
</box>

For example:

| Shard | User IDs |
|---|---|
| Shard 1 | 1–3 million |
| Shard 2 | 3–6 million |
| Shard 3 | 6–9 million |

The query router directs each request to the appropriate shard.

### Key difference

| Partitioning | Sharding |
|---|---|
| Divides data into partitions | Distributes partitions across servers |
| Can use one server | Uses multiple independent nodes |
| Can improve table management and query performance | Enables horizontal scaling |
| Doesn't require a distributed architecture | Requires distributed data management |

Remember:

**Every shard is a partition of data, but not every partition is a shard.**

---

## 4. Why do we need partitioning?

Let's understand with a practical example.

Suppose Amazon has a massive Orders table.

| Order ID | User ID | Amount |
|---|---|---:|
| 101 | 1001 | ₹2,000 |
| 102 | 2001 | ₹5,000 |
| 103 | 3001 | ₹1,500 |
| 104 | 4001 | ₹3,000 |

Imagine this table eventually contains billions of orders.

If all records are in one huge table, managing and querying the data can become increasingly difficult.

Partitioning helps with:

1. **Scalability:** Distribute data across multiple machines.
2. **Performance:** Reduce the amount of data that needs to be examined for certain queries.
3. **Storage management:** Spread storage requirements across servers.
4. **Availability:** With appropriate replication and failure handling, a distributed database can remain operational when a node fails.
5. **Parallel processing:** Different nodes can process different partitions simultaneously.

One important clarification: partitioning alone does not guarantee high availability. Replication and failover mechanisms are also required.

---

## 5. How does a query find the correct partition?

This is an important HLD concept.

Suppose we have three shards:

- Shard 1 → User IDs 1–1000.
- Shard 2 → User IDs 1001–2000.
- Shard 3 → User IDs 2001–3000.

A user sends this request:

```http
GET /users/1500
```

What happens?

<box border radius="lg" padding={3} gap={2}>
  <box background="surface-secondary" radius="md" padding={3} align="center">
    **Client Request**
    `GET /users/1500`
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(139,92,246,0.10)" radius="md" padding={3} align="center">
    **Query Router**
    <text color="secondary" size="xs">Checks user ID = 1500</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
    <badge color="success">Routes to Shard 2</badge>
  </box>
  <box border={{size:1,color:"#10B981"}} radius="md" padding={3} align="center">
    <icon name="database" color="#10B981" size="2xl"/>
    **Shard 2**
    <title color="success" size="xl">User 1500</title>
    <caption>Record found and returned</caption>
  </box>
</box>

The router doesn't need to search all three shards. It knows where the requested record belongs.

This is called **partition routing**.

In the upcoming phases, we will study different ways of deciding which shard should store a particular record.

---

## 6. Important concepts to remember

| Term | Meaning |
|---|---|
| Partition | A smaller portion of a dataset |
| Shard | A partition distributed across an independent server |
| Shard key | Attribute used to decide where data is stored |
| Shard node | Server that stores a shard |
| Query router | Directs requests to the appropriate shard |
| Partition pruning | Skipping irrelevant partitions during a query |

---

## 7. Interview check — Test your understanding

Let's check whether you understood Phase 1 before moving forward.

{@body const questions=[{q:"1. Can database partitioning happen on a single database server?",o:["No, it always requires multiple servers","Yes, partitions can exist on one server","Only with NoSQL databases"],a:1,e:"Partitioning can be logical or physical within a single database server."},{q:"2. What is database sharding?",o:["Creating database backups","Distributing horizontal data partitions across multiple database nodes","Adding more columns to a table"],a:1,e:"Sharding distributes different subsets of data across independent database nodes."},{q:"3. What is the responsibility of a query router?",o:["Store all database records","Create user accounts","Direct requests to the appropriate shard"],a:2,e:"The router uses the shard key or routing metadata to locate the correct shard."},{q:"4. Does partitioning alone guarantee high availability?",o:["Yes, always","No, replication and failover are also needed","Only when using SQL"],a:1,e:"Partitioning distributes data; replication and failover provide resilience."}]}
{@body const [answers,setAnswers]=DIL.useState({})}
{@body const [submitted,setSubmitted]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row justify="between" align="center">
    **Phase 1 knowledge check**
    <badge color="info">{Object.keys(answers).length}/4 answered</badge>
  </row>
  {#each questions as q,i}
    <box gap={2}>
      **{q.q}**
      <radio-group direction="col" value={answers[i]===undefined?"":String(answers[i])} disabled={submitted} onChange={v=>setAnswers(p=>({...p,[i]:Number(v)}))}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if submitted}
        <box background="surface-secondary" radius="md" padding={2} gap={1}>
          <row align="center" gap={2}>
            {#if answers[i]===q.a}
              <icon name="check-circle-filled" color="success"/>
              <text color="success" weight="semibold" size="sm">Correct</text>
            {:else}
              <icon name="x-circle" color="danger"/>
              <text color="danger" weight="semibold" size="sm">Incorrect — {q.o[q.a]}</text>
            {/if}
          </row>
          <caption>{q.e}</caption>
        </box>
      {/if}
    </box>
    {#if i!==3}
      <divider color="subtle"/>
    {/if}
  {/each}
  {#if submitted}
    <title size="xl" color="success">Score: {questions.filter((q,i)=>answers[i]===q.a).length}/4</title>
    <button block variant="outline" onClick={()=>{setAnswers({});setSubmitted(false)}}>Retry quiz</button>
  {:else}
    <button block disabled={Object.keys(answers).length!==4} onClick={()=>setSubmitted(true)}>Submit answers</button>
  {/if}
</box>

**Phase 1 completed.**

When you type **next**, we will start Phase 2: Horizontal vs Vertical Partitioning, where we will understand row-based and column-based partitioning with database examples and architecture diagrams.

---

**User:**

next

---

**Assistant:**

# Phase 2 — Horizontal vs Vertical Partitioning

In Phase 1, we learned that database partitioning means dividing a large dataset into smaller, manageable pieces.

Now, the important question is:

**How exactly do we divide a database table?**

There are two fundamental approaches:

1. Horizontal Partitioning (divide rows).
2. Vertical Partitioning (divide columns).

Let's understand both in detail.

## 1. Horizontal Partitioning (Row-Based)

Horizontal partitioning means dividing a database table into multiple smaller tables based on **rows**.

Every partition contains the same columns, but different records.

Consider an e-commerce application's `Users` table:

**Original Users Table**

| User ID | Name | City | Age |
|---|---|---|---:|
| 101 | Rahul | Delhi | 22 |
| 102 | Aman | Mumbai | 24 |
| 103 | Priya | Pune | 21 |
| 104 | Rohan | Delhi | 25 |
| 105 | Neha | Mumbai | 23 |
| 106 | Karan | Pune | 26 |

Suppose we divide this table based on User ID.

**After horizontal partitioning:**

<box border radius="lg" padding={3} gap={3}>
  <box align="center" gap={1}>
    **Original Users Table**
    <badge color="info">6 records</badge>
  </box>
  <box align="center">
    <icon name="arrow-down" size="xl" color="secondary"/>
    <caption>Horizontal partitioning</caption>
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box border radius="md" padding={2} gap={2}>
        **Partition 1**
        <badge color="success">Rows 101–103</badge>
        <text size="xs">101 Rahul</text>
        <text size="xs">102 Aman</text>
        <text size="xs">103 Priya</text>
        <divider color="subtle"/>
        <caption>Same columns</caption>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} gap={2}>
        **Partition 2**
        <badge color="success">Rows 104–106</badge>
        <text size="xs">104 Rohan</text>
        <text size="xs">105 Neha</text>
        <text size="xs">106 Karan</text>
        <divider color="subtle"/>
        <caption>Same columns</caption>
      </box>
    </grid-item>
  </grid>
</box>

Notice something important:

- Both partitions have User ID, Name, City and Age.
- Partition 1 contains the first three records.
- Partition 2 contains the remaining three records.

We have divided the rows, not the columns.

### How can we perform horizontal partitioning?

There are multiple ways.

**A. Range-based partitioning**

Divide records according to a range of values.

Example:

| Partition | User ID range |
|---|---|
| P1 | 1–1000 |
| P2 | 1001–2000 |
| P3 | 2001–3000 |

**B. Hash-based partitioning**

Apply a hash function to the partition key.

For example:

```cpp
shard_id = user_id % 3;
```

For User ID 101:

```text
101 % 3 = 2
```

So, it goes to Shard 2 if we number shards 0, 1 and 2.

**C. Geographic partitioning**

Divide records according to location.

- India users → Partition 1.
- US users → Partition 2.
- UK users → Partition 3.

We will study these strategies in detail in upcoming phases.

---

## 2. Vertical Partitioning (Column-Based)

Now let's understand the second approach.

Vertical partitioning means dividing a database table into smaller tables based on **columns**.

Unlike horizontal partitioning, here we separate the attributes rather than the records.

Consider the same Users table:

| User ID | Name | Email | Age | Address | Profile Image |
|---|---|---|---:|---|---|
| 101 | Rahul | r@gmail.com | 22 | Delhi | image1 |
| 102 | Aman | a@gmail.com | 24 | Mumbai | image2 |
| 103 | Priya | p@gmail.com | 21 | Pune | image3 |

Imagine our application frequently accesses user names and emails, but profile images and addresses are accessed less frequently.

Keeping everything together may result in unnecessary data retrieval for some queries.

We can vertically partition the table.

<box border radius="lg" padding={3} gap={3}>
  **Original Users Table**
  <box border radius="md" padding={2} gap={1}>
    <row justify="between">
      **User ID**
      **Name**
      **Email**
    </row>
    <divider color="subtle"/>
    <row justify="between">
      101
      Rahul
      <text size="xs">r@gmail.com</text>
    </row>
    <row justify="between">
      102
      Aman
      <text size="xs">a@gmail.com</text>
    </row>
    <row justify="between">
      103
      Priya
      <text size="xs">p@gmail.com</text>
    </row>
    <caption>Additional columns: Age, Address, Profile Image</caption>
  </box>
  <box align="center">
    <icon name="arrow-down" size="xl" color="secondary"/>
    **Vertical partitioning**
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box border radius="md" padding={2} gap={2}>
        <badge color="success">Table 1</badge>
        **User Basic Info**
        <divider color="subtle"/>
        User ID

        Name

        Email
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} gap={2}>
        <badge color="info">Table 2</badge>
        **User Details**
        <divider color="subtle"/>
        User ID

        Age

        Address

        Profile Image
      </box>
    </grid-item>
  </grid>
  <caption>Both tables retain User ID as a common key to reconstruct the original record.</caption>
</box>

Notice:

- Table 1 stores frequently accessed user information.
- Table 2 stores additional user information.
- Both tables share User ID.

If we need the complete user information, we can join both tables using User ID.

### SQL example

Original table:

```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    age INT,
    address VARCHAR(255),
    profile_image TEXT
);
```

After vertical partitioning:

```sql
CREATE TABLE user_basic (
    user_id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);

CREATE TABLE user_details (
    user_id INT PRIMARY KEY,
    age INT,
    address VARCHAR(255),
    profile_image TEXT
);
```

To retrieve complete user information:

```sql
SELECT *
FROM user_basic ub
JOIN user_details ud
ON ub.user_id = ud.user_id;
```

**Important:** Vertical partitioning doesn't necessarily mean that these tables are stored on different servers. They can be stored in the same database or distributed across servers.

---

## 3. Horizontal vs Vertical — Core Differences

| Feature | Horizontal | Vertical |
|---|---|---|
| Divides | Rows | Columns |
| Columns | Same in every partition | Different subsets |
| Records | Different records | Usually corresponding records |
| Common key | Used for routing | Used for joining |
| Main benefit | Distribute data and workload | Separate frequently and infrequently accessed fields |
| Example | Users divided by ID | Basic info vs profile details |

### Visual trick to remember

<grid columns={2} gap={2}>
  <grid-item>
    <box border radius="lg" padding={2} gap={2}>
      **Horizontal**
      <svg viewBox="0 0 150 125" width="100%" xmlns="http://www.w3.org/2000/svg">
        {#each [0,1,2,3] as r}
          {#each [0,1,2] as c}
            <rect x={8+c*45} y={8+r*27} width="40" height="23" rx="3" fill={r<2?"#16A34A":"#64748B"} opacity={r<2?0.85:0.25}/>
          {/each}
        {/each}
        <path d="M4 63 H145" stroke="#16A34A" strokeWidth="2" strokeDasharray="3 2"/>
      </svg>
      <caption>Rows are divided.</caption>
    </box>
  </grid-item>
  <grid-item>
    <box border radius="lg" padding={2} gap={2}>
      **Vertical**
      <svg viewBox="0 0 150 125" width="100%" xmlns="http://www.w3.org/2000/svg">
        {#each [0,1,2,3] as r}
          {#each [0,1,2] as c}
            <rect x={8+c*45} y={8+r*27} width="40" height="23" rx="3" fill={c===0?"#16A34A":"#64748B"} opacity={c===0?0.85:0.25}/>
          {/each}
        {/each}
        <path d="M55 4 V116" stroke="#16A34A" strokeWidth="2" strokeDasharray="3 2"/>
      </svg>
      <caption>Columns are divided.</caption>
    </box>
  </grid-item>
</grid>

---

## 4. When should we use which approach?

Let's take two real-world scenarios.

### Scenario A: Instagram

Instagram has hundreds of millions of users.

We want to distribute user records across multiple database servers.

For example:

- Shard 1 → Users 1–1 million.
- Shard 2 → Users 1–2 million.
- Shard 3 → Users 2–3 million.

Here, horizontal partitioning is appropriate because we want to distribute rows across multiple nodes.

### Scenario B: E-commerce application

Suppose an application has a Products table:

| Product ID | Name | Price | Description | Product Image |
|---|---|---:|---|---|
| 1 | Laptop | 60000 | Long description | Large image |
| 2 | Phone | 25000 | Long description | Large image |

Most requests only need:

- Product ID
- Name
- Price

But product descriptions and images are accessed separately.

We can separate frequently accessed product information from large or less frequently accessed fields.

Here, vertical partitioning can be useful.

In practice, images are often stored in object storage such as Amazon S3, with their URLs or object keys stored in the database.

---

## 5. Can we combine horizontal and vertical partitioning?

<badge color="success">Yes</badge>

Absolutely. Large-scale systems can use both approaches together.

For example, imagine an Instagram database:

**Step 1:** Vertically separate user information.

- User Basic Table
- User Profile Table

**Step 2:** Horizontally distribute each table across database shards.

<box border radius="lg" padding={3} gap={2}>
  **Combined partitioning architecture**
  <box background="rgba(139,92,246,0.09)" radius="md" padding={3} align="center">
    **User Data**
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box border radius="md" padding={2} gap={2}>
        **Basic Info**
        <divider color="subtle"/>
        <box background="rgba(16,185,129,0.09)" padding={2} radius="md" align="center">
          Shard 1
        </box>
        <box background="rgba(16,185,129,0.09)" padding={2} radius="md" align="center">
          Shard 2
        </box>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} gap={2}>
        **Profile Info**
        <divider color="subtle"/>
        <box background="rgba(16,185,129,0.09)" padding={2} radius="md" align="center">
          Shard 1
        </box>
        <box background="rgba(16,185,129,0.09)" padding={2} radius="md" align="center">
          Shard 2
        </box>
      </box>
    </grid-item>
  </grid>
  <caption>First divide by columns, then distribute rows across shards.</caption>
</box>

This gives us flexibility in managing both storage and workload.

---

## 6. HLD Interview Questions

**Q1. What is the main difference between horizontal and vertical partitioning?**

Answer: Horizontal partitioning divides a table into multiple subsets of rows, whereas vertical partitioning divides a table into subsets of columns.

**Q2. Which approach is commonly used for database sharding?**

Answer: Horizontal partitioning, because different rows are distributed across independent database nodes.

**Q3. Does vertical partitioning require JOIN operations?**

Answer: Not always. However, when we need to reconstruct the complete original record from multiple vertically partitioned tables, we commonly use JOIN operations.

**Q4. Can horizontal and vertical partitioning be used together?**

Answer: Yes. We can first divide data by columns and then horizontally distribute each resulting table across multiple database servers.

**Q5. Does partitioning always improve performance?**

Answer: No. Poor partition design can introduce extra complexity, cross-partition queries, data skew and expensive joins.

---

## 7. Test your understanding

{@body const qs=[{q:"You divide a Users table into four parts, each containing different user records but identical columns. What is this?",o:["Vertical partitioning","Horizontal partitioning","Replication"],a:1},{q:"You separate User ID, Name and Email from Address and Profile Image. What is this?",o:["Horizontal partitioning","Vertical partitioning","Range sharding"],a:1},{q:"Which approach is generally used to distribute user records across multiple database servers?",o:["Horizontal partitioning","Vertical partitioning","Column indexing"],a:0},{q:"What is commonly used to reconstruct a record split across vertically partitioned tables?",o:["Hash function","JOIN using a common key","Load balancer"],a:1}]}
{@body const [ans,setAns]=DIL.useState({})}
{@body const [done,setDone]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row justify="between">
    **Phase 2 quiz**
    <badge color="info">{Object.keys(ans).length}/4 answered</badge>
  </row>
  {#each qs as q,i}
    <box gap={2}>
      **{i+1}. {q.q}**
      <radio-group direction="col" value={ans[i]===undefined?"":String(ans[i])} disabled={done} onChange={v=>setAns(p=>({...p,[i]:Number(v)}))}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if done}
        <text size="sm" color={ans[i]===q.a?"success":"danger"} weight="medium">{ans[i]===q.a?"Correct":"Incorrect. Correct answer: "+q.o[q.a]}</text>
      {/if}
    </box>
    {#if i!==3}<divider color="subtle"/>{/if}
  {/each}
  {#if done}
    <title size="xl">Score: {qs.filter((q,i)=>ans[i]===q.a).length}/4</title>
    <button block variant="outline" onClick={()=>{setAns({});setDone(false)}}>Retry</button>
  {:else}
    <button block disabled={Object.keys(ans).length!==4} onClick={()=>setDone(true)}>Submit answers</button>
  {/if}
</box>

---

<badge color="success">Phase 2 completed</badge>

**Next: Phase 3 — Range-Based Sharding**

We will learn how a database decides which shard stores a particular record using key ranges, how range boundaries work, and why range-based sharding can create hot partitions.

Type **next** when ready.

---

**User:**

next

---

**Assistant:**

# Phase 3 — Range-Based Sharding

In Phase 1, we learned what partitioning and sharding mean.

In Phase 2, we learned how horizontal partitioning divides rows.

Now we will learn our first sharding strategy: **Range-Based Sharding**.

The central question is:

**When a new record arrives, how does the database decide which shard should store it?**

Range-based sharding answers this question by dividing data according to ranges of a shard key.

## 1. What is Range-Based Sharding?

Range-based sharding means distributing records across multiple database shards based on a predefined range of values.

For example, suppose we have an e-commerce application with 9 million users.

We can divide users based on their `user_id`.

| Shard | User ID range | Records |
|---|---|---:|
| Shard 1 | 1–3,000,000 | 3M |
| Shard 2 | 3,000,001–6,000,000 | 3M |
| Shard 3 | 6,000,001–9,000,000 | 3M |

Each shard stores records belonging to its assigned range.

<box border radius="lg" padding={3} gap={3}>
  **Range-based sharding architecture**
  <box background="rgba(139,92,246,0.10)" radius="md" padding={3} align="center">
    **Application**
    <caption>Incoming user requests</caption>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <box background="rgba(139,92,246,0.10)" radius="md" padding={3} align="center">
    **Query Router**
    <caption>Checks user_id against range boundaries</caption>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary" size="lg"/>
  </box>
  <grid columns={3} gap={2}>
    {#each [{n:"Shard 1",r:"1–3M",c:"#3B82F6"},{n:"Shard 2",r:"3M–6M",c:"#10B981"},{n:"Shard 3",r:"6M–9M",c:"#D97706"}] as s}
      <grid-item>
        <box border radius="md" padding={2} align="center" gap={2}>
          <icon name="database" size="xl" color={s.c}/>
          **{s.n}**
          <text size="xs" color="secondary">{s.r}</text>
        </box>
      </grid-item>
    {/each}
  </grid>
</box>

The query router checks the user ID and sends the request to the corresponding shard.

---

## 2. How does Range-Based Sharding work?

Let's understand this with an actual example.

Suppose our application receives the following user IDs:

```text
101
500
1500
2500
3500
4500
5500
6500
7500
8500
```

We have three shards:

```text
Shard 1: 1 – 3000
Shard 2: 3001 – 6000
Shard 3: 6001 – 9000
```

Now let's distribute the records.

<box border radius="lg" padding={3} gap={3}>
  **Data distribution**
  <box gap={2}>
    <row justify="between" align="center">
      **Shard 1**
      <badge color="info">Range 1–3000</badge>
    </row>
    <box background="rgba(59,130,246,0.10)" padding={3} radius="md">
      <row wrap="wrap" gap={2}>
        {#each [101,500,1500,2500] as id}
          <badge color="info">{id}</badge>
        {/each}
      </row>
    </box>
    <row justify="between" align="center">
      **Shard 2**
      <badge color="success">Range 3001–6000</badge>
    </row>
    <box background="rgba(16,185,129,0.10)" padding={3} radius="md">
      <row wrap="wrap" gap={2}>
        {#each [3500,4500,5500] as id}
          <badge color="success">{id}</badge>
        {/each}
      </row>
    </box>
    <row justify="between" align="center">
      **Shard 3**
      <badge color="warning">Range 6001–9000</badge>
    </row>
    <box background="rgba(245,158,11,0.10)" padding={3} radius="md">
      <row wrap="wrap" gap={2}>
        {#each [6500,7500,8500] as id}
          <badge color="warning">{id}</badge>
        {/each}
      </row>
    </box>
  </box>
</box>

For example, if a user requests:

```http
GET /users/4500
```

The router checks:

```text
Is 4500 between 1 and 3000?
NO

Is 4500 between 3001 and 6000?
YES

Route to Shard 2.
```

The router doesn't need to query all three shards.

This is the basic working principle.

---

## 3. How does the Query Router know the ranges?

This is an important HLD concept.

The system maintains a mapping between key ranges and their corresponding shards.

For example:

| Minimum key | Maximum key | Shard |
|---:|---:|---|
| 1 | 3000 | Shard 1 |
| 3001 | 6000 | Shard 2 |
| 6001 | 9000 | Shard 3 |

When a request comes in, the router looks up the appropriate range.

A simplified routing algorithm:

```cpp
int findShard(int userId) {

    if (userId >= 1 && userId <= 3000)
        return 1;

    else if (userId >= 3001 && userId <= 6000)
        return 2;

    else if (userId >= 6001 && userId <= 9000)
        return 3;

    return -1;
}
```

This is just an illustrative implementation. Real systems typically maintain routing metadata instead of hardcoding ranges.

### Practical database example

Let's assume we use PostgreSQL partitioning.

We can create range partitions using SQL:

```sql
CREATE TABLE users (
    user_id INT NOT NULL,
    name VARCHAR(100),
    email VARCHAR(100)
)
PARTITION BY RANGE (user_id);
```

Create individual partitions:

```sql
CREATE TABLE users_p1
PARTITION OF users
FOR VALUES FROM (1) TO (3001);

CREATE TABLE users_p2
PARTITION OF users
FOR VALUES FROM (3001) TO (6001);

CREATE TABLE users_p3
PARTITION OF users
FOR VALUES FROM (6001) TO (9001);
```

Notice that PostgreSQL range partition boundaries use a lower-inclusive, upper-exclusive convention.

For example:

```text
Partition 1: 1 <= user_id < 3001
Partition 2: 3001 <= user_id < 6001
Partition 3: 6001 <= user_id < 9001
```

PostgreSQL automatically directs inserts and queries to the appropriate table partition.

**Important distinction:** These are PostgreSQL table partitions, not automatically independent database servers. Distributing them across machines requires an additional sharding architecture.

---

## 4. Different ways to choose a Range Shard Key

The shard key is the attribute used to decide where a record belongs.

We can use different attributes depending on our application's requirements.

### A. User ID

```text
User ID 1–1000      → Shard 1
User ID 1001–2000   → Shard 2
User ID 2001–3000   → Shard 3
```

Useful when records are frequently accessed by user ID.

### B. Timestamp

Imagine an application storing millions of orders.

```text
January – March  → Shard 1
April – June     → Shard 2
July – September → Shard 3
October – December → Shard 4
```

Useful for time-series data, logs and historical records.

### C. Geographic region

```text
Asia       → Shard 1
Europe     → Shard 2
North America → Shard 3
```

Useful when data access is geographically concentrated or when regional data residency matters.

<AsyncImageGroup query={["database range partitioning architecture diagram","time based database partitioning diagram","geographical database sharding architecture diagram"]} aspectRatio="5:4" layout="carousel"/>

---

## 5. Advantages of Range-Based Sharding

**1. Simple implementation**

We can easily define ranges and assign them to database nodes.

**2. Efficient range queries**

Suppose we need orders created between January and March.

If that time range belongs to Shard 1, we can query only Shard 1.

**3. Easy data management**

Older records can be archived or removed by managing specific time-based partitions.

**4. Query locality**

Records belonging to nearby key ranges are stored together.

This can make certain queries more efficient.

---

## 6. Disadvantages — The Hot Partition Problem

This is the most important limitation of range-based sharding.

Imagine an application where new orders are continuously generated.

We use `order_timestamp` as the shard key.

Our distribution looks like this:

```text
Shard 1 → January to March
Shard 2 → April to June
Shard 3 → July to September
Shard 4 → October to December
```

Now imagine we are currently in December.

Most new orders will be written to Shard 4.

<box border radius="lg" padding={3} gap={3}>
  **Uneven workload distribution**
  <box gap={1}>
    <row justify="between">
      **Shard 1**
      <text color="secondary" tabularNums>10% traffic</text>
    </row>
    <box background="surface-tertiary" height="12px" radius="full" clip>
      <box background="#3B82F6" height="12px" width="10%" radius="full"/>
    </box>
  </box>
  <box gap={1}>
    <row justify="between">
      **Shard 2**
      <text color="secondary" tabularNums>10% traffic</text>
    </row>
    <box background="surface-tertiary" height="12px" radius="full" clip>
      <box background="#3B82F6" height="12px" width="10%" radius="full"/>
    </box>
  </box>
  <box gap={1}>
    <row justify="between">
      **Shard 3**
      <text color="secondary" tabularNums>15% traffic</text>
    </row>
    <box background="surface-tertiary" height="12px" radius="full" clip>
      <box background="#3B82F6" height="12px" width="15%" radius="full"/>
    </box>
  </box>
  <box gap={1}>
    <row justify="between">
      **Shard 4**
      <badge color="danger">Hot partition</badge>
      <text color="danger" tabularNums>65% traffic</text>
    </row>
    <box background="surface-tertiary" height="12px" radius="full" clip>
      <box background="#DC2626" height="12px" width="65%" radius="full"/>
    </box>
  </box>
  <caption>Illustrative workload distribution, not actual benchmark data.</caption>
</box>

Shard 4 receives most of the traffic.

Consequences:

- CPU usage increases.
- Disk I/O increases.
- Write latency increases.
- Other shards remain underutilized.
- The application may experience performance degradation.

This is called a **hot partition**.

We will study hot partitions and hot keys deeply in Phase 7.

### Another problem: Sequential IDs

Suppose we use an auto-incrementing order ID.

```text
1001 → Shard 1
1002 → Shard 1
1003 → Shard 1
1004 → Shard 1
1005 → Shard 1
```

If the newest IDs always belong to the highest range, new writes may concentrate on one shard.

This is known as a write hotspot.

---

## 7. How can we reduce hot partitions?

Some possible solutions:

| Solution | Explanation |
|---|---|
| Better range boundaries | Distribute data according to actual workload |
| Split hot ranges | Divide an overloaded partition into smaller ranges |
| Hash-based sharding | Spread writes across multiple shards |
| Composite shard key | Combine multiple attributes to improve distribution |
| Caching | Reduce repeated reads hitting the same shard |

For example, instead of assigning all new orders to one timestamp-based shard, we could combine timestamp with a customer or bucket identifier.

However, this may make range queries more complicated.

There is always a trade-off between write distribution and query efficiency.

---

## 8. Range-Based vs Hash-Based Sharding

You should understand this difference before moving to Phase 4.

| Feature | Range-Based | Hash-Based |
|---|---|---|
| Distribution | Based on key ranges | Based on hash function |
| Range queries | Generally efficient | Usually require multiple shards |
| Data distribution | Can become uneven | Often more uniform with a good hash |
| Hotspots | More susceptible to sequential-key hotspots | Reduces sequential-key hotspots |
| Adding shards | Range boundaries may need adjustment | Basic modulo schemes can require extensive remapping |
| Complexity | Relatively simple | Requires hash and routing logic |

Example:

**Range-based:**

```text
User ID 1–1000 → Shard 1
User ID 1001–2000 → Shard 2
```

**Hash-based:**

```text
hash(user_id) % 3

Result 0 → Shard 1
Result 1 → Shard 2
Result 2 → Shard 3
```

We will study hash-based sharding in Phase 4.

---

## 9. Test your understanding

Try these questions before moving forward.

{@body const qs=[{q:"1. What determines the shard in range-based sharding?",o:["A hash function","A predefined key range","Random selection"],a:1,e:"The router checks which predefined range contains the shard key."},{q:"2. An application stores orders based on timestamp ranges. Where will new orders generally go if the latest time range is assigned to Shard 4?",o:["Shard 1","Shard 2","Shard 4"],a:2,e:"New records fall into the latest timestamp range, potentially creating a write hotspot."},{q:"3. Which query benefits most from range-based sharding?",o:["Find orders between two dates","Find randomly distributed users across all IDs","Count every record across all shards"],a:0,e:"A range query can often be routed to only the partitions covering that range."},{q:"4. What is a hot partition?",o:["A partition with no records","A partition receiving disproportionately high traffic","A partition used only for backups"],a:1,e:"A hot partition receives significantly more workload than other partitions."}]}
{@body const [ans,setAns]=DIL.useState({})}
{@body const [done,setDone]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row justify="between">
    **Phase 3 knowledge check**
    <badge color="info">{Object.keys(ans).length}/4 answered</badge>
  </row>
  {#each qs as q,i}
    <box gap={2}>
      **{q.q}**
      <radio-group direction="col" value={ans[i]===undefined?"":String(ans[i])} disabled={done} onChange={v=>setAns(p=>({...p,[i]:Number(v)}))}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if done}
        <box background="surface-secondary" padding={2} radius="md" gap={1}>
          <text color={ans[i]===q.a?"success":"danger"} weight="semibold" size="sm">{ans[i]===q.a?"Correct":"Incorrect — "+q.o[q.a]}</text>
          <caption>{q.e}</caption>
        </box>
      {/if}
    </box>
    {#if i!==3}<divider color="subtle"/>{/if}
  {/each}
  {#if done}
    <title size="xl">Score: {qs.filter((q,i)=>ans[i]===q.a).length}/4</title>
    <button block variant="outline" onClick={()=>{setAns({});setDone(false)}}>Retry quiz</button>
  {:else}
    <button block disabled={Object.keys(ans).length!==4} onClick={()=>setDone(true)}>Submit answers</button>
  {/if}
</box>

---

<badge color="success">Phase 3 completed</badge>

**Next: Phase 4 — Hash-Based Sharding**

We will cover:
- What is a hash function?
- How `hash(key) % N` works.
- Distributing records across shards.
- Why hash sharding reduces sequential write hotspots.
- Problems when adding or removing database nodes.

Type **next** when you're ready.

---

**User:**

next

---

**Assistant:**

# Phase 4 — Hash-Based Sharding

In Phase 3, we learned Range-Based Sharding, where records are distributed according to predefined key ranges.

However, range-based sharding has a major problem: **uneven data distribution and hot partitions**.

Imagine an e-commerce application where millions of new orders are generated every day. If we use sequential order IDs, most new writes might go to the same shard.

Hash-Based Sharding helps address this problem by distributing records using a hash function.

Let's understand how it works.

## 1. What is Hash-Based Sharding?

Hash-Based Sharding is a database distribution strategy in which a hash function is applied to a shard key to determine which database shard should store a record.

In simple words:

1. Take the record's shard key.
2. Apply a hash function.
3. Convert the result into a shard number.
4. Store the record on that shard.

For example, suppose we have three database shards:

- Shard 0
- Shard 1
- Shard 2

We can use this simplified formula:

\[
\text{Shard ID} = \text{hash(key)} \bmod N
\]

Where:

- `key` = value used for distribution.
- `hash()` = hash function.
- `N` = total number of shards.
- `mod` = modulo operation.

For our example, \(N=3\).

## 2. Understand the modulo operation first

Before understanding the complete architecture, let's understand `%`.

Suppose:

\[
17 \bmod 3 = 2
\]

Why?

Because:

\[
17 = (3 \times 5) + 2
\]

The remainder is 2.

Similarly:

| Number | Operation | Remainder |
|---:|---|---:|
| 10 | 10 % 3 | 1 |
| 11 | 11 % 3 | 2 |
| 12 | 12 % 3 | 0 |
| 13 | 13 % 3 | 1 |
| 14 | 14 % 3 | 2 |
| 15 | 15 % 3 | 0 |

Notice that the results are always 0, 1 or 2.

Therefore, we can use them as shard identifiers.

## 3. How does Hash-Based Sharding distribute records?

Let's take an Instagram-like application.

Suppose we have 12 users:

```text
User IDs:
101, 102, 103, 104,
105, 106, 107, 108,
109, 110, 111, 112
```

We have three database shards:

```text
Shard 0
Shard 1
Shard 2
```

For this demonstration, we use:

```cpp
shard_id = user_id % 3;
```

Let's calculate:

| User ID | Calculation | Shard |
|---:|---:|---|
| 101 | 101 % 3 = 2 | Shard 2 |
| 102 | 102 % 3 = 0 | Shard 0 |
| 103 | 103 % 3 = 1 | Shard 1 |
| 104 | 104 % 3 = 2 | Shard 2 |
| 105 | 105 % 3 = 0 | Shard 0 |
| 106 | 106 % 3 = 1 | Shard 1 |
| 107 | 107 % 3 = 2 | Shard 2 |
| 108 | 108 % 3 = 0 | Shard 0 |
| 109 | 109 % 3 = 1 | Shard 1 |
| 110 | 110 % 3 = 2 | Shard 2 |
| 111 | 111 % 3 = 0 | Shard 0 |
| 112 | 112 % 3 = 1 | Shard 1 |

Our final distribution:

<box border radius="lg" padding={3} gap={3}>
  **Hash-based data distribution**
  <grid columns={3} gap={2}>
    <grid-item>
      <box background="rgba(59,130,246,0.09)" radius="md" padding={2} align="center" gap={2}>
        <icon name="database" color="#3B82F6" size="2xl"/>
        **Shard 0**
        {#each [102,105,108,111] as id}
          <badge color="info">{id}</badge>
        {/each}
        <caption>4 users</caption>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(16,185,129,0.09)" radius="md" padding={2} align="center" gap={2}>
        <icon name="database" color="#10B981" size="2xl"/>
        **Shard 1**
        {#each [103,106,109,112] as id}
          <badge color="success">{id}</badge>
        {/each}
        <caption>4 users</caption>
      </box>
    </grid-item>
    <grid-item>
      <box background="rgba(245,158,11,0.09)" radius="md" padding={2} align="center" gap={2}>
        <icon name="database" color="#D97706" size="2xl"/>
        **Shard 2**
        {#each [101,104,107,110] as id}
          <badge color="warning">{id}</badge>
        {/each}
        <caption>4 users</caption>
      </box>
    </grid-item>
  </grid>
  <badge color="success">Even distribution in this example</badge>
</box>

Notice that consecutive user IDs are distributed across different shards.

This is one of the main benefits of hash-based sharding.

Unlike range-based sharding, consecutive IDs do not automatically end up in the same shard.

---

## 4. Complete architecture: How does a request work?

Imagine a user wants to retrieve their Instagram profile.

The request is:

```http
GET /users/105
```

The application needs to determine which database contains user 105.

The architecture looks like this:

<box border radius="lg" padding={3} gap={2}>
  <box background="rgba(59,130,246,0.09)" padding={3} radius="md" align="center">
    **Client**
    <text color="secondary" size="xs">GET /users/105</text>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(139,92,246,0.10)" padding={3} radius="md" align="center">
    **Application Server**
    <caption>Extracts user_id = 105</caption>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box background="rgba(139,92,246,0.10)" padding={3} radius="md" align="center">
    **Hash Router**
    <text weight="medium" tabularNums>105 % 3 = 0</text>
    <badge color="success">Shard 0 selected</badge>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
  </box>
  <box border={{size:1,color:"#3B82F6"}} radius="md" padding={3} align="center">
    <icon name="database" color="#3B82F6" size="2xl"/>
    **Shard 0**
    <title color="success">User 105</title>
    <caption>Database returns the profile</caption>
  </box>
</box>

The important thing is that the router doesn't need to check every database.

It calculates the shard ID and directly accesses the appropriate shard.

### What happens when we insert a new user?

Suppose a new user registers with ID 115.

```cpp
115 % 3 = 1
```

Therefore:

```text
INSERT user 115 → Shard 1
```

The same calculation is performed for both reads and writes.

---

## 5. What type of hash function is used?

A hash function converts an input into a hash value.

For example:

```text
Input: user_105

Hash Function

Output: 92837465
```

We then use the hash result to identify the shard.

There are different types of hash functions.

| Hash function | Characteristics |
|---|---|
| CRC32 | Fast, commonly used for checksums and some partitioning |
| MurmurHash | Fast, good distribution |
| xxHash | Very fast non-cryptographic hashing |
| SHA-256 | Cryptographic hash, generally more computationally expensive |

For distributed database sharding, systems often use fast, deterministic, non-cryptographic hashing.

**Important:** A hash function used for sharding does not need to be cryptographically secure. Its main requirement is consistent and sufficiently uniform distribution.

Also, every application server must use the same hash algorithm, key encoding and configuration. Otherwise, the same user could be routed to different shards by different servers.

---

## 6. Advantages of Hash-Based Sharding

### A. More uniform distribution

A good hash function distributes different keys across available shards.

For example:

```text
Shard 0 → 33.3%
Shard 1 → 33.3%
Shard 2 → 33.3%
```

This is an idealized distribution, not a guarantee. Actual distribution depends on the hash function and workload.

### B. Reduces sequential write hotspots

In range-based sharding:

```text
1001 → Shard 1
1002 → Shard 1
1003 → Shard 1
1004 → Shard 1
```

In hash-based sharding:

```text
1001 → Shard 2
1002 → Shard 0
1003 → Shard 1
1004 → Shard 2
```

Sequential IDs are spread across shards rather than concentrated in one range.

### C. Predictable routing

The application can calculate the destination shard using a deterministic formula.

### D. Parallel processing

Different shards can independently handle requests at the same time.

---

## 7. Major disadvantage: What happens when we add a new shard?

<badge color="danger">Important HLD concept</badge>

This is the biggest problem with basic modulo-based hash sharding.

Suppose initially we have three shards.

Our formula is:

```cpp
shard_id = user_id % 3;
```

For User ID 105:

```text
105 % 3 = 0
```

Therefore, User 105 is stored in Shard 0.

Now imagine our application grows, and we add a fourth shard.

We change the formula:

```cpp
shard_id = user_id % 4;
```

Now:

```text
105 % 4 = 1
```

User 105 should now be in Shard 1 according to the new formula.

But the actual record is still physically stored in Shard 0!

<box border radius="lg" padding={3} gap={2}>
  **Before adding a shard**
  <grid columns={3} gap={2}>
    {#each [0,1,2] as n}
      <grid-item>
        <box border radius="md" padding={2} align="center">
          **Shard {n}**
          <icon name="database" size="xl"/>
        </box>
      </grid-item>
    {/each}
  </grid>
  <caption>Routing formula: user_id % 3</caption>
  <divider color="subtle"/>
  **After adding a shard**
  <grid columns={4} gap={2}>
    {#each [0,1,2,3] as n}
      <grid-item>
        <box border radius="md" padding={2} align="center">
          **Shard {n}**
          <icon name="database" size="xl"/>
        </box>
      </grid-item>
    {/each}
  </grid>
  <caption>New routing formula: user_id % 4</caption>
  <badge color="danger">Many records may now map to different shards.</badge>
</box>

This means a large amount of existing data may need to move.

Otherwise, the application might look in the wrong shard and fail to find existing records.

### How serious is this?

Let's calculate how many records change their destination when moving from 3 to 4 shards.

For uniformly distributed keys, approximately:

\[
\text{Records retaining the same shard}
\approx \frac{1}{4}
\]

\[
\text{Records changing shards}
\approx \frac{3}{4}
\]

So, approximately 75% of the records may need to move.

This is a simplified estimate for standard modulo-based routing with uniformly distributed keys and a fixed shard numbering scheme.

**This problem is called massive data remapping.**

---

## 8. How can we solve this problem?

There are several approaches:

1. Consistent Hashing.
2. Directory-Based Sharding.
3. Virtual Shards or logical partitions.
4. Explicit resharding and data migration.

We will study Consistent Hashing in Phase 5.

The main idea behind consistent hashing is to minimize how much data needs to move when database nodes are added or removed.

---

## 9. Important limitations of Hash-Based Sharding

Despite its advantages, hash-based sharding has some limitations.

| Problem | Explanation |
|---|---|
| Range queries | Finding users between IDs 1000 and 5000 may require querying multiple shards. |
| Resharding | Adding or removing nodes can require extensive data movement with modulo hashing. |
| Hot keys | A popular user ID always maps to the same shard. |
| Joins | Joining data across different shards can be complicated. |
| Hash consistency | All application servers must use identical hashing and routing rules. |

### Understand the hot key problem

Suppose Instagram user ID 105 has 10 million followers.

Every request involving this user's profile maps to the same shard:

```text
hash(105) % 3 = 0
```

Even though the data is evenly distributed, Shard 0 can receive disproportionate traffic.

**Remember: Hash-based sharding helps distribute data, but it does not automatically distribute traffic evenly.**

We will explore this problem in Phase 7.

---

## 10. HLD Interview Questions

**Q1. Why do we use hash-based sharding?**

To distribute records across multiple database nodes using a deterministic hash function, generally improving distribution and avoiding sequential-key range hotspots.

**Q2. What does `hash(key) % N` mean?**

It calculates a hash value for a shard key and uses modulo N to determine the destination shard among N shards.

**Q3. What happens when we increase the number of shards?**

With basic modulo-based sharding, many keys map to different destinations. We need data migration or a more flexible routing strategy.

**Q4. Does hash-based sharding support range queries efficiently?**

Generally not. Related key ranges may be distributed across different shards, requiring scatter-gather queries.

**Q5. Does hash-based sharding prevent hot keys?**

No. A popular key still maps to one shard. We need additional strategies such as caching, replication or splitting the workload.

---

## 11. Knowledge Check

{@body const qs=[{q:"1. What is the primary formula used in basic hash-based sharding?",o:["key / number_of_shards","hash(key) % number_of_shards","key + number_of_shards"],a:1,e:"The hash result is mapped to a shard using modulo."},{q:"2. If user_id = 107 and N = 3, which shard is selected using user_id % 3?",o:["Shard 0","Shard 1","Shard 2"],a:2,e:"107 % 3 = 2."},{q:"3. What is the major problem with adding a shard in modulo-based sharding?",o:["All records get deleted","Many records map to different shards","Hashing stops working"],a:1,e:"Changing the modulo divisor changes the destination for many existing keys."},{q:"4. Does hash-based sharding guarantee that every shard receives equal traffic?",o:["Yes","No, hot keys can create uneven traffic","Only with SQL"],a:1,e:"A popular key can overload its assigned shard even when data distribution is uniform."}]}
{@body const [ans,setAns]=DIL.useState({})}
{@body const [done,setDone]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row justify="between">
    **Phase 4 quiz**
    <badge color="info">{Object.keys(ans).length}/4 answered</badge>
  </row>
  {#each qs as q,i}
    <box gap={2}>
      **{q.q}**
      <radio-group direction="col" value={ans[i]===undefined?"":String(ans[i])} disabled={done} onChange={v=>setAns(p=>({...p,[i]:Number(v)}))}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if done}
        <box background="surface-secondary" radius="md" padding={2} gap={1}>
          <text color={ans[i]===q.a?"success":"danger"} weight="semibold" size="sm">{ans[i]===q.a?"Correct":"Incorrect — "+q.o[q.a]}</text>
          <caption>{q.e}</caption>
        </box>
      {/if}
    </box>
    {#if i!==3}<divider color="subtle"/>{/if}
  {/each}
  {#if done}
    <title size="xl">Score: {qs.filter((q,i)=>ans[i]===q.a).length}/4</title>
    <button block variant="outline" onClick={()=>{setAns({});setDone(false)}}>Retry quiz</button>
  {:else}
    <button block disabled={Object.keys(ans).length!==4} onClick={()=>setDone(true)}>Submit answers</button>
  {/if}
</box>

---

<badge color="success">Phase 4 completed</badge>

### What comes next?

**Phase 5 — Consistent Hashing**

This is one of the most important topics in distributed systems and HLD interviews.

We will cover:

1. Why normal hash-based sharding creates resharding problems.
2. What consistent hashing is.
3. Hash rings and how they work.
4. How virtual nodes improve distribution.
5. What happens when a database node is added or removed.
6. Real-world architecture examples.

Type **next** to begin Phase 5.

---

**User:**

next

---

**Assistant:**

# Phase 5 — Consistent Hashing

<badge color="success">Important HLD concept</badge>

In Phase 4, we learned Hash-Based Sharding.

We also discovered its biggest problem:

**When we add or remove a database node, many existing records can get assigned to different shards.**

Let's understand the problem again.

Suppose we have three database servers:

```text
Shard 0
Shard 1
Shard 2
```

Our routing formula is:

```cpp
shard_id = hash(key) % 3;
```

Now our application grows, and we add another server.

```cpp
shard_id = hash(key) % 4;
```

The destination of many existing records changes.

This creates a massive data migration problem.

To solve this, distributed systems use **Consistent Hashing**.

---

## 1. What is Consistent Hashing?

Consistent Hashing is a hashing technique in which both database nodes and data keys are mapped onto a circular hash space called a **Hash Ring**.

Instead of directly calculating:

```cpp
hash(key) % number_of_shards
```

we use a circular space to determine which node owns a particular key.

The most important benefit:

**When a node is added or removed, only a relatively small portion of keys needs to be reassigned.**

Let's understand this step by step.

## 2. Understanding the Hash Ring

Imagine a circular ring.

This ring represents the entire hash space.

For demonstration, assume the hash space ranges from:

```text
0 to 999
```

We can place database servers at different positions on this ring.

For example:

- Server A → Position 100
- Server B → Position 400
- Server C → Position 750

<box border radius="lg" padding={3} gap={2}>
  **Consistent Hash Ring**
  <svg viewBox="0 0 340 280" width="100%" xmlns="http://www.w3.org/2000/svg">
    <circle cx="170" cy="132" r="94" fill="none" stroke="currentColor" strokeWidth="2" opacity="0.35"/>
    <path d="M170 38 A94 94 0 0 1 170 226" fill="none" stroke="#16A34A" strokeWidth="4" strokeLinecap="round"/>
    <circle cx="170" cy="38" r="7" fill="#3B82F6"/>
    <circle cx="264" cy="132" r="7" fill="#10B981"/>
    <circle cx="170" cy="226" r="7" fill="#D97706"/>
    <circle cx="76" cy="132" r="7" fill="#A855F7"/>
    <text x="170" y="18" textAnchor="middle" fontSize="12" fill="#3B82F6" fontWeight="bold">A · 100</text>
    <text x="278" y="129" fontSize="12" fill="#10B981" fontWeight="bold">B · 400</text>
    <text x="170" y="250" textAnchor="middle" fontSize="12" fill="#D97706" fontWeight="bold">C · 750</text>
    <text x="62" y="129" textAnchor="end" fontSize="12" fill="#A855F7">Hash space</text>
    <text x="170" y="136" textAnchor="middle" fontSize="12" fill="currentColor">Hash</text>
    <text x="170" y="151" textAnchor="middle" fontSize="12" fill="currentColor">Ring</text>
  </svg>
  <caption>Illustrative circular hash space. The nodes occupy positions on the ring.</caption>
</box>

The ring wraps around.

This means after reaching the maximum position, we return to position zero.

For example:

```text
999 → 0 → 1 → 2 → ...
```

This circular property is fundamental to consistent hashing.

---

## 3. How do we assign data to a server?

This is the most important rule.

**Clockwise Traversal Rule:**

1. Calculate the hash of the data key.
2. Find its position on the hash ring.
3. Move clockwise.
4. The first database node you encounter owns that key.

Let's take an example.

We have three servers:

```text
Server A → Position 100
Server B → Position 400
Server C → Position 750
```

Now suppose we have these user IDs:

```text
User 101 → Hash position 150
User 102 → Hash position 350
User 103 → Hash position 500
User 104 → Hash position 900
```

Let's distribute them.

| User | Hash position | First clockwise node | Destination |
|---|---:|---|---|
| 101 | 150 | B (400) | Server B |
| 102 | 350 | B (400) | Server B |
| 103 | 500 | C (750) | Server C |
| 104 | 900 | A (100, after wraparound) | Server A |

<box border radius="lg" padding={3} gap={2}>
  **Data ownership**
  <box background="rgba(59,130,246,0.09)" radius="md" padding={2} gap={1}>
    **Server A**
    <caption>User 104 · Hash position 900</caption>
  </box>
  <box background="rgba(16,185,129,0.09)" radius="md" padding={2} gap={1}>
    **Server B**
    <caption>Users 101 and 102 · Positions 150 and 350</caption>
  </box>
  <box background="rgba(245,158,11,0.09)" radius="md" padding={2} gap={1}>
    **Server C**
    <caption>User 103 · Position 500</caption>
  </box>
</box>

Notice that User 104 has hash position 900.

There is no server after position 900 before the ring ends.

Therefore, we wrap around to position zero and encounter Server A at position 100.

That's why User 104 belongs to Server A.

---

## 4. What happens when we add a new server?

Now let's understand why consistent hashing is powerful.

Initially:

```text
Server A → 100
Server B → 400
Server C → 750
```

Now we add:

```text
Server D → 550
```

What happens to the existing data?

Let's apply our clockwise rule.

Before adding Server D:

```text
Position 500 → Server C (750)
```

After adding Server D:

```text
Position 500 → Server D (550)
```

Therefore, keys in the interval:

```text
400 < key_position <= 550
```

will now belong to Server D instead of Server C.

Other keys remain on their original servers.

<box border radius="lg" padding={3} gap={2}>
  **Before adding Server D**
  <row align="center" gap={2}>
    <badge color="info">A</badge>
    <badge color="success">B</badge>
    <badge color="warning">C</badge>
  </row>
  <divider color="subtle"/>
  **After adding Server D**
  <row align="center" gap={2}>
    <badge color="info">A</badge>
    <badge color="success">B</badge>
    <badge color="discovery">D</badge>
    <badge color="warning">C</badge>
  </row>
  <box background="rgba(16,185,129,0.09)" radius="md" padding={2}>
    <text color="success" weight="semibold" size="sm">Only the keys in D's newly acquired interval change ownership.</text>
  </box>
</box>

Compare this with modulo-based sharding.

| Basic modulo hashing | Consistent hashing |
|---|---|
| Many keys may move | Only a fraction of keys move |
| Changing N affects mapping globally | Adding a node affects its local ring interval |
| Large migration can be required | Smaller migration is generally required |

**Important:** Consistent hashing does not eliminate data migration. It reduces how much data needs to be reassigned.

---

## 5. What happens when a server fails or is removed?

Suppose Server B goes down.

Initially:

```text
A → 100
B → 400
C → 750
```

Now Server B is unavailable.

What happens to the keys that belonged to B?

The clockwise traversal rule sends them to the next available server, Server C.

For example:

```text
Key position 150

Before:
150 → B (400)

After B is removed:
150 → C (750)
```

<box border radius="lg" padding={3} gap={2}>
  **Server failure**
  <grid columns={3} gap={2}>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        <icon name="database" color="success" size="xl"/>
        **A**
        <badge color="success">Online</badge>
      </box>
    </grid-item>
    <grid-item>
      <box border={{size:1,color:"#DC2626"}} radius="md" padding={2} align="center">
        <icon name="database" color="danger" size="xl"/>
        **B**
        <badge color="danger">Failed</badge>
      </box>
    </grid-item>
    <grid-item>
      <box border radius="md" padding={2} align="center">
        <icon name="database" color="success" size="xl"/>
        **C**
        <badge color="success">Online</badge>
      </box>
    </grid-item>
  </grid>
  <row justify="center">
    <icon name="arrow-down" color="secondary"/>
  </row>
  <box background="rgba(16,185,129,0.09)" radius="md" padding={3} align="center">
    **Keys previously owned by B**
    <icon name="arrow-down" color="success"/>
    **Routed to C**
  </box>
</box>

However, there is an important distinction:

Routing a request to another server does not mean the data magically exists there.

The receiving node must have the required data, usually through replication or a recovery/migration process.

For real database systems, replication and failover are essential alongside consistent hashing.

---

## 6. What are Virtual Nodes (VNodes)?

<badge color="success">Very important interview topic</badge>

Now we have another problem.

Imagine we have only three physical database servers.

```text
Server A
Server B
Server C
```

If we assign only one position to each server on the hash ring, the distribution may become uneven.

For example:

```text
Server A → 10% of ring
Server B → 60% of ring
Server C → 30% of ring
```

Server B would own a much larger portion of the hash space.

This could create uneven storage and workload distribution.

To solve this, we use **Virtual Nodes**.

### What is a Virtual Node?

A virtual node is a logical position on the hash ring that represents a physical server.

Instead of giving each physical server one position, we assign multiple positions.

For example:

```text
Physical Server A:
A1, A2, A3, A4

Physical Server B:
B1, B2, B3, B4

Physical Server C:
C1, C2, C3, C4
```

All these virtual nodes are distributed across the hash ring.

<AsyncImage query="consistent hashing virtual nodes hash ring multiple virtual nodes assigned to physical servers distributed systems architecture diagram" aspectRatio="16:9" width="100%" maxHeight={250} fit="contain"/>

Now each physical server owns multiple smaller ranges instead of one large continuous range.

### Why are virtual nodes useful?

**1. Better load distribution**

Multiple positions help distribute the hash space more evenly.

**2. Easier node addition**

A new physical server can receive a number of virtual nodes at different positions.

**3. Better failure distribution**

When a server fails, its virtual-node ranges can be reassigned across multiple remaining servers instead of concentrating all its workload on one successor.

**4. Flexible capacity allocation**

A powerful server can receive more virtual nodes than a smaller server.

For example:

| Physical server | Virtual nodes |
|---|---:|
| Server A | 100 |
| Server B | 100 |
| Server C | 200 |

Server C receives more hash-space ownership because it has greater capacity.

The exact number of virtual nodes depends on the system's requirements and implementation.

---

## 7. Consistent Hashing vs Hash-Based Sharding

Let's compare them.

| Feature | Basic Hash Sharding | Consistent Hashing |
|---|---|---|
| Mapping | hash(key) % N | Hash ring |
| Node addition | Many keys can remap | Limited keys remap |
| Node removal | Many keys can remap | Limited keys remap |
| Distribution | Generally uniform with good hash | Improved with virtual nodes |
| Complexity | Simple | More complex |
| Data migration | Potentially extensive | Generally smaller |

Remember:

Basic hash sharding is easier to implement, but consistent hashing is often more suitable when the number of nodes changes dynamically.

---

## 8. Where is Consistent Hashing used?

Consistent hashing is an important technique in distributed systems.

Examples include:

- <Entity value="Amazon Dynamo" category="software" disambig="Distributed key-value database architecture"/>: Uses consistent hashing concepts for data distribution.
- <Entity value="Apache Cassandra" category="software" disambig="Distributed NoSQL database"/>: Uses a token-ring architecture for partition ownership and data distribution.
- <Entity value="Memcached" category="software" disambig="Distributed memory caching system"/>: Consistent hashing can be used by clients to distribute cache keys across servers.
- Distributed caches and storage systems: Useful for limiting key remapping when nodes change.

One detail: production systems may use more sophisticated token assignment, replication and topology-aware placement rather than a basic textbook hash ring.

---

## 9. Interactive example — Understand the Hash Ring

Let's simulate adding and removing a server.

{@body const [nodes,setNodes]=DIL.useState([100,400,750])}
{@body const [key,setKey]=DIL.useState(500)}
{@body const sorted=[...nodes].sort((a,b)=>a-b)}
{@body const owner=sorted.find(n=>n>=key)??sorted[0]}
{@body const names={100:"A",250:"D",400:"B",550:"E",750:"C",900:"F"}}
<box border radius="lg" padding={3} gap={3}>
  **Consistent hashing simulator**
  <text color="secondary" size="xs">Move the key position and add or remove nodes to see how ownership changes.</text>
  <box gap={1}>
    <row justify="between">
      **Key position**
      <title size="xl" tabularNums>{key}</title>
    </row>
    <slider min={0} max={999} step={1} value={key} onChange={setKey}/>
  </box>
  <box gap={1}>
    **Current nodes**
    <row wrap="wrap" gap={2}>
      {#each sorted as n}
        <badge color="info">Server {names[n]} · {n}</badge>
      {/each}
    </row>
  </box>
  <row wrap="wrap" gap={2}>
    <button size="sm" color="success" disabled={nodes.includes(250)} onClick={()=>setNodes(p=>[...p,250])}>+ Add D (250)</button>
    <button size="sm" color="success" disabled={nodes.includes(550)} onClick={()=>setNodes(p=>[...p,550])}>+ Add E (550)</button>
    <button size="sm" color="danger" disabled={!nodes.includes(400)||nodes.length===1} onClick={()=>setNodes(p=>p.filter(n=>n!==400))}>Remove B (400)</button>
    <button size="sm" color="secondary" onClick={()=>{setNodes([100,400,750]);setKey(500)}}>Reset</button>
  </row>
  <divider color="subtle"/>
  <box background="rgba(16,185,129,0.09)" radius="md" padding={3} gap={2}>
    <caption>Routing result</caption>
    <title size="2xl" color="success">Server {names[owner]}</title>
    <text size="sm">Key position {key} is assigned to the first clockwise node at position {owner}.</text>
  </box>
  <caption>Educational simulation using fixed node positions, not a production hash implementation.</caption>
</box>

---

## 10. HLD Interview Questions

**Q1. What is consistent hashing?**

Consistent hashing maps data keys and nodes onto a circular hash space, allowing keys to be assigned to the next clockwise node.

**Q2. What happens when a new node is added?**

Only keys belonging to the new node's acquired hash-ring interval need to change ownership.

**Q3. What are virtual nodes?**

Virtual nodes are multiple logical positions on the hash ring assigned to a physical server to improve distribution and flexibility.

**Q4. Why is consistent hashing better than modulo-based hashing for dynamic clusters?**

It reduces the number of keys that need to be reassigned when nodes are added or removed.

**Q5. Does consistent hashing provide data replication?**

No. Consistent hashing determines ownership. Replication must be implemented separately.

---

## 11. Knowledge Check

{@body const qs=[{q:"1. What is the basic structure used in consistent hashing?",o:["Binary tree","Circular hash ring","SQL index"],a:1,e:"Nodes and keys are mapped to a circular hash space."},{q:"2. How is a key assigned to a node?",o:["Select the nearest node anticlockwise","Select the first node clockwise","Select a random node"],a:1,e:"Starting at the key's hash position, move clockwise to the first node."},{q:"3. What is the main benefit of virtual nodes?",o:["Eliminate database replication","Improve distribution across physical nodes","Remove the need for hashing"],a:1,e:"Multiple virtual positions help distribute ownership more evenly."},{q:"4. Does consistent hashing automatically copy data when a node fails?",o:["Yes","No, replication or recovery is needed","Only when using PostgreSQL"],a:1,e:"Routing ownership and data replication are separate concerns."}]}
{@body const [answers,setAnswers]=DIL.useState({})}
{@body const [submitted,setSubmitted]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row justify="between">
    **Phase 5 quiz**
    <badge color="info">{Object.keys(answers).length}/4 answered</badge>
  </row>
  {#each qs as q,i}
    <box gap={2}>
      **{q.q}**
      <radio-group direction="col" value={answers[i]===undefined?"":String(answers[i])} disabled={submitted} onChange={v=>setAnswers(p=>({...p,[i]:Number(v)}))}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if submitted}
        <box background="surface-secondary" radius="md" padding={2} gap={1}>
          <text color={answers[i]===q.a?"success":"danger"} weight="semibold" size="sm">{answers[i]===q.a?"Correct":"Incorrect — "+q.o[q.a]}</text>
          <caption>{q.e}</caption>
        </box>
      {/if}
    </box>
    {#if i!==3}<divider color="subtle"/>{/if}
  {/each}
  {#if submitted}
    <title size="xl">Score: {qs.filter((q,i)=>answers[i]===q.a).length}/4</title>
    <button block variant="outline" onClick={()=>{setAnswers({});setSubmitted(false)}}>Retry quiz</button>
  {:else}
    <button block disabled={Object.keys(answers).length!==4} onClick={()=>setSubmitted(true)}>Submit answers</button>
  {/if}
</box>

---

<badge color="success">Phase 5 completed</badge>

**Next: Phase 6 — Directory-Based Sharding**

We will learn:

1. What is a shard directory?
2. How mapping tables work.
3. How a query router finds the correct shard.
4. How directory-based sharding differs from hash and range sharding.
5. Advantages, disadvantages and real-world architecture.

Type **next** when you're ready.

---

**User:**

next

---

**Assistant:**

# Phase 6 — Directory-Based Sharding

In the previous phases, we studied Range-Based, Hash-Based and Consistent Hashing.

Now we'll learn another important strategy: **Directory-Based Sharding**.

The central idea is simple:

> Instead of calculating which shard should store a record, maintain a directory that tells us exactly where that record is stored.

## 1. Why do we need Directory-Based Sharding?

Let's revise how our previous strategies work.

**Range-Based Sharding**

```text
user_id = 1500

if user_id is between 1000–2000:
    route to Shard B
```

**Hash-Based Sharding**

```text
shard_id = hash(user_id) % N
```

**Consistent Hashing**

```text
Hash(user_id)
     |
     v
Find the next node clockwise
     |
     v
Route to that node
```

All three strategies determine the destination using a predefined rule or algorithm.

But imagine an e-commerce application with 10 million users.

- Some users generate very little traffic.
- Some users generate enormous traffic.
- Some enterprise customers need dedicated database shards.
- Some shards have more storage capacity than others.

A fixed mathematical formula may not provide enough flexibility.

For example, suppose User 105 is currently stored in Shard A. Due to increasing traffic, we want to move that user to Shard C.

With a simple hash formula, we cannot freely change the destination without changing the hashing arrangement or introducing another mechanism.

**Directory-Based Sharding solves this problem through an explicit mapping.**

## 2. What is Directory-Based Sharding?

Directory-Based Sharding maintains a separate mapping system that tells the application which shard contains a particular record or group of records.

Think of it like a phone directory.

You don't calculate someone's phone number using their name. You search the directory to find the number.

Similarly, instead of calculating a shard ID, the application looks up the shard location in a directory.

### Example

Suppose we have three database shards:

<box border radius="lg" padding={3} gap={3}>
  <title size="lg">Shard directory</title>
  <table>
    <table-row>
      <table-cell width="34%">
        **User ID**
      </table-cell>
      <table-cell>
        **Shard location**
      </table-cell>
    </table-row>
    {#each [["101","Shard A"],["102","Shard C"],["103","Shard B"],["104","Shard A"],["105","Shard C"],["106","Shard B"]] as item}
      <table-row>
        <table-cell>
          {item[0]}
        </table-cell>
        <table-cell>
          <badge color={item[1]==="Shard A"?"info":item[1]==="Shard B"?"success":"discovery"}>{item[1]}</badge>
        </table-cell>
      </table-row>
    {/each}
  </table>
  <text color="secondary" size="xs">Illustrative user-to-shard mapping.</text>
</box>

Notice something important:

- User 101 is in Shard A.
- User 102 is in Shard C.
- User 103 is in Shard B.
- User 104 is again in Shard A.

There is no requirement that users must be assigned according to a particular numerical range or hash formula.

The directory explicitly stores their locations.

## 3. Architecture of Directory-Based Sharding

Let's understand the complete architecture.

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="72%" align="center">
    <icon name="monitor-smartphone" size="xl"/>
    **Client**
    <text color="secondary" size="xs">GET /users/105</text>
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="72%" align="center">
    **Application Server**
    <text color="secondary" size="xs">Receives the request</text>
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box border={{size:1,color:"#0D9488"}} radius="md" padding={3} width="85%" align="center">
    <icon name="route" color="#0D9488" size="xl"/>
    **Shard Router**
    <text color="secondary" size="xs">Needs to find the correct database</text>
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box background="rgba(234,179,8,0.10)" radius="md" padding={3} width="85%" align="center">
    <icon name="book-open" color="#CA8A04" size="xl"/>
    **Shard Directory**
    <text color="secondary" size="xs">Lookup: user_id 105 → Shard C</text>
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <row width="100%" gap={2}>
    {#each ["Shard A","Shard B","Shard C"] as shard,i}
      <box flex="1" border={{size:1,color:i===2?"#16A34A":"default"}} radius="md" padding={2} align="center" gap={1}>
        <icon name="database" color={i===2?"success":"secondary"} size="xl"/>
        **{shard}**
        {#if i===2}
          <badge color="success">Selected</badge>
        {/if}
      </box>
    {/each}
  </row>
</box>

### How does a request work?

Suppose the client sends:

```http
GET /users/105
```

The process:

1. The application receives the request.
2. The application extracts `user_id = 105`.
3. The Shard Router asks the directory where user 105 is stored.
4. The directory returns `Shard C`.
5. The router forwards the request to Shard C.
6. Shard C retrieves the user record and returns it.

**Important:** The directory generally stores metadata about shard placement, not the actual user profile data.

## 4. Two types of Directory Mapping

This is an important design decision.

### A. Per-key mapping

Every individual user ID has an explicit mapping.

```text
101 → Shard A
102 → Shard C
103 → Shard B
104 → Shard A
105 → Shard C
```

Advantages:
- Very flexible.
- Individual users can be moved independently.
- Useful when placement needs to be controlled per record.

Disadvantages:
- Mapping can become enormous.
- More metadata to store and maintain.

For example, mapping 100 million individual users means potentially 100 million directory entries.

### B. Bucket-based mapping

Instead of storing a mapping for every user, first divide users into logical buckets.

Then map each bucket to a physical shard.

```text
User ID
   |
   v
Logical Bucket
   |
   v
Shard Directory
   |
   v
Physical Shard
```

Example:

| Bucket ID | Physical shard |
|---|---|
| Bucket 1 | Shard A |
| Bucket 2 | Shard B |
| Bucket 3 | Shard C |
| Bucket 4 | Shard A |
| Bucket 5 | Shard C |

Here, users are assigned to logical buckets using a deterministic rule, and the directory tells us which physical shard owns each bucket.

This reduces the number of directory entries.

For example, instead of mapping 100 million users individually, we might maintain mappings for 10,000 logical buckets.

<badge color="success">HLD insight</badge> Logical buckets make it easier to move a group of users between physical shards without changing the user's logical bucket assignment.

## 5. How does data insertion work?

Suppose a new user, User 107, registers.

The application needs to decide where to store the user.

A simplified workflow:

```text
New user: 107
     |
     v
Shard Router
     |
     v
Select Shard B
     |
     v
Write user data to Shard B
     |
     v
Update directory
107 → Shard B
```

There is an important consistency issue here.

What happens if the user data is inserted successfully, but the directory update fails?

The application might have data in Shard B but no mapping pointing to it.

A robust implementation must coordinate these operations.

Possible approaches include:

- Reserve the mapping before inserting data, with a pending state.
- Use transactions when metadata and data share a transactional database.
- Use retryable workflows and reconciliation when they are separate systems.
- Track states such as `PENDING`, `ACTIVE` and `MIGRATING`.

The exact solution depends on the architecture.

## 6. What happens when we move a user from one shard to another?

This is one of the biggest advantages of directory-based sharding.

Suppose User 105 currently belongs to Shard C.

Due to a capacity problem, we want to move the user to Shard A.

Initially:

```text
Directory:
105 → Shard C
```

We perform a migration:

1. Copy User 105's data from Shard C to Shard A.
2. Verify that the copied data is correct.
3. Handle writes during migration so no updates are lost.
4. Update the directory mapping to Shard A.
5. Route new requests to Shard A.
6. Retire the old copy after it is safe.

Final mapping:

```text
Directory:
105 → Shard A
```

Notice that we didn't need to change a global hash function or rebuild an entire hash ring.

We changed the explicit mapping.

However, simply updating the directory is not sufficient: the data must be migrated safely first.

## 7. Advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Flexible shard assignment | Additional lookup overhead |
| Easy to move users or buckets | Directory needs high availability |
| Supports uneven data distribution | Stale cache can cause incorrect routing |
| Can dedicate shards to large tenants | More operational complexity |
| Doesn't require fixed hash-to-node placement | Directory metadata must remain consistent |

### Is the directory a Single Point of Failure?

It could become one if designed as a single, unreplicated service.

But in a production HLD design, we generally protect it using:

- Replicated metadata storage.
- In-memory caching at application or router level.
- High availability and failover.
- Versioned mappings.
- Monitoring and recovery mechanisms.

For example, if a router has a cached mapping for User 105, it may continue routing without making a fresh directory request every time.

But cache invalidation is important when the user moves to another shard.

## 8. Comparison of all four strategies

| Feature | Range | Hash | Consistent Hash | Directory |
|---|---|---|---|---|
| Routing | Range check | Hash formula | Hash ring | Lookup |
| Distribution | Depends on ranges | Usually uniform | Usually balanced with virtual nodes | Explicitly controlled |
| Moving data | Range changes | Can be disruptive | Localized ownership changes | Update mapping after migration |
| Range queries | Good | Difficult | Difficult | Depends on mapping |
| Metadata lookup | No separate directory | No | Ring metadata | Required |

## 9. Real-world HLD scenario: Multi-tenant SaaS

Imagine we are designing a SaaS platform used by 10,000 companies.

Each company is a tenant.

```text
Tenant A → 100 users
Tenant B → 500 users
Tenant C → 5 million users
Tenant D → 200 users
```

If we use a simple hash strategy, Tenant C's data might share a shard with many other tenants.

But Tenant C is extremely large and generates substantial traffic.

With directory-based sharding:

```text
Tenant A → Shard 1
Tenant B → Shard 2
Tenant C → Dedicated Shard 3
Tenant D → Shard 1
```

This gives us flexibility to assign a dedicated database to a large tenant.

If Tenant C grows further, we can migrate it to a larger database and update the directory.

This is particularly useful in multi-tenant SaaS architectures.

---

## 10. Interview questions

**Q1. What is directory-based sharding?**

It is a sharding strategy where a separate directory or metadata service maps a shard key, tenant, or logical bucket to its physical database shard.

**Q2. How is it different from consistent hashing?**

Consistent hashing calculates ownership using a hash ring. Directory-based sharding uses an explicit mapping stored in a directory.

**Q3. What happens if the directory goes down?**

Routing may fail if no cached mapping is available. We prevent this using replication, failover, caching and recovery mechanisms.

**Q4. Why use bucket-based mapping instead of per-user mapping?**

It reduces metadata size and makes moving groups of users easier.

**Q5. Can directory-based sharding solve hot partitions?**

It can help by moving heavily used users or tenants to different shards. However, a single extremely popular key may still require caching, replication or workload distribution.

## 11. Test your understanding

{@body const questions=[{q:"1. What determines the destination shard in directory-based sharding?",opts:["A hash formula","An explicit mapping lookup","A fixed ID range","Random selection"],a:1,why:"The directory explicitly maps a key, tenant or bucket to a physical shard."},{q:"2. What does the shard directory normally store?",opts:["Complete user profile data","Only SQL queries","Shard placement metadata","Application source code"],a:2,why:"It stores placement metadata, not the actual user records."},{q:"3. Why are logical buckets useful?",opts:["They remove the need for databases","They reduce mapping entries and simplify migration","They eliminate network latency","They prevent every hot key"],a:1,why:"Many users can map to a smaller number of buckets, and buckets can be reassigned."},{q:"4. User 105 is moved from Shard C to Shard A. What must happen?",opts:["Only change the hash function","Delete the directory","Safely migrate data, then update routing metadata","Restart every client"],a:2,why:"Data must be copied and writes coordinated before routing changes."},{q:"5. What is a major risk of directory-based sharding?",opts:["It cannot support multiple shards","It always causes uneven distribution","Metadata availability and consistency problems","It requires sequential user IDs"],a:2,why:"The directory needs reliable availability and consistent mappings."}]}
{@body const [answers,setAnswers]=DIL.useState({})}
{@body const [submitted,setSubmitted]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Phase 6 quiz**
    <badge color="info">{Object.keys(answers).length}/5 answered</badge>
  </row>
  {#each questions as q,i}
    <box gap={2}>
      **{q.q}**
      <radio-group direction="col" value={answers[i]===undefined?"":String(answers[i])} disabled={submitted} onChange={v=>setAnswers(p=>({...p,[i]:Number(v)}))}>
        {#each q.opts as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if submitted}
        <box background="surface-secondary" radius="md" padding={2} gap={1}>
          <row align="center" gap={2}>
            {#if answers[i]===q.a}
              <icon name="check-circle-filled" color="success"/>
              <text color="success" weight="semibold" size="sm">Correct</text>
            {:else}
              <icon name="x-circle" color="danger"/>
              <text color="danger" weight="semibold" size="sm">Incorrect — {q.opts[q.a]}</text>
            {/if}
          </row>
          <text size="sm">{q.why}</text>
        </box>
      {/if}
    </box>
    {#if i!==4}
      <divider color="subtle"/>
    {/if}
  {/each}
  {#if submitted}
    **Your score: {questions.filter((q,i)=>answers[i]===q.a).length}/5**
    <button block variant="outline" onClick={()=>{setAnswers({});setSubmitted(false)}}>Try again</button>
  {:else}
    <button block disabled={Object.keys(answers).length!==5} onClick={()=>setSubmitted(true)}>Submit answers</button>
  {/if}
</box>

---

<badge color="success">Phase 6 completed</badge>

**Next: Phase 7 — Hot Partitions and Hot Keys**

We'll understand why a particular shard or database key receives disproportionate traffic, how it creates bottlenecks, and how to solve it in a distributed system.

I'll wait for you to type **next**.

---

**User:**

next

---

**Assistant:**

# Phase 7 — Hot Partitions and Hot Keys

This is one of the most important topics in database sharding and distributed system design.

So far, we have learned how to distribute data across multiple database shards.

But here is an important question:

**What if we distribute the data equally, but the traffic is not distributed equally?**

Even if every shard stores approximately the same amount of data, one shard might receive significantly more requests than the others.

This creates a **Hot Partition** problem.

Let's understand it from the fundamentals.

## 1. What is a Hot Partition?

A hot partition is a partition or shard that receives disproportionately high traffic compared with other partitions.

Imagine an application with three database shards.

<box border radius="lg" padding={3} gap={3}>
  **Incoming requests per second**
  {#each [{name:"Shard A",v:2000,c:"#16A34A"},{name:"Shard B",v:18000,c:"#DC2626"},{name:"Shard C",v:3000,c:"#16A34A"}] as s}
    <box gap={1}>
      <row align="center" justify="between">
        **{s.name}**
        <title size="lg" color={s.v===18000?"danger":"success"} tabularNums>{s.v.toLocaleString("en-IN")} RPS</title>
      </row>
      <box height="13px" radius="full" background="surface-tertiary" clip>
        <box height="100%" width={`${s.v/18000*100}%`} background={s.c} radius="full"/>
      </box>
      {#if s.v===18000}
        <badge color="danger">Hot partition</badge>
      {/if}
    </box>
  {/each}
  <divider color="subtle"/>
  <text color="secondary" size="xs">Illustrative traffic distribution. RPS = requests per second.</text>
</box>

Here:

- Shard A receives 2,000 requests/second.
- Shard B receives 18,000 requests/second.
- Shard C receives 3,000 requests/second.

Shard B is receiving the majority of the traffic.

Even though we have three database shards, our application may effectively be limited by the capacity of Shard B.

**This is called a Hot Partition problem.**

## 2. What is a Hot Key?

A hot key is a particular database key or record that receives an unusually large number of requests.

Let's understand the difference.

| Hot Partition | Hot Key |
|---|---|
| A partition receives excessive traffic | A specific key receives excessive traffic |
| Problem exists at partition level | Problem originates at key level |
| Can involve many records | Often involves one or a few records |
| Example: Shard B overloaded | Example: One celebrity's profile |

### Real-world example: Instagram

Imagine Instagram has millions of users.

One celebrity uploads a new photograph.

Within minutes, millions of people try to access that photograph.

Suppose the photograph has:

```text
post_id = 98765
```

The database stores this post on Shard B.

Now millions of requests are routed to Shard B because they all need the same post.

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="85%" align="center">
    **Millions of users**
    <text color="secondary" size="xs">Requesting the same post</text>
  </box>
  <icon name="arrow-down" color="secondary" size="lg"/>
  <box border={{size:1,color:"#DC2626"}} radius="md" padding={3} width="85%" align="center">
    **post_id = 98765**
    <badge color="danger">Hot key</badge>
  </box>
  <icon name="arrow-down" color="danger" size="lg"/>
  <box border={{size:1,color:"#DC2626"}} radius="md" padding={3} width="85%" align="center">
    <icon name="database" size="2xl" color="danger"/>
    **Shard B**
    <text color="danger" size="sm" weight="semibold">Overloaded with requests</text>
  </box>
</box>

Notice the distinction:

- The hot key is `post_id = 98765`.
- The hot partition is Shard B.

A single hot key can create a hot partition.

However, a hot partition can also result from many different hot keys stored on the same shard.

## 3. Why do Hot Partitions happen?

There are several common reasons.

### A. Uneven data distribution

Suppose we use Range-Based Sharding:

```text
Shard A: User IDs 1–100000
Shard B: User IDs 100001–200000
Shard C: User IDs 200001–300000
```

Now imagine most active users have IDs between 100001 and 200000.

Shard B receives significantly more requests.

This happens because equal-sized ranges do not necessarily contain equally active users.

### B. Celebrity or popular content

A popular post, product, video or account receives enormous traffic.

Example:

- Normal product: 100 requests/second.
- Popular product: 50,000 requests/second.

If that product is stored on one shard, it can create a hot key.

### C. Sequential writes

Consider a database storing orders using increasing IDs or timestamps.

```text
Order 1001
Order 1002
Order 1003
Order 1004
...
```

If the database uses a range partition based on the newest order IDs, new writes may concentrate on the newest partition.

This is called a write hotspot.

### D. Uneven tenant activity

Imagine a SaaS platform with 10,000 companies.

Most companies have only a few users, but one company has 5 million users.

If that tenant's records are placed on one shard, that shard may receive disproportionately high traffic.

## 4. How do we identify a Hot Partition?

In a production system, we monitor each shard independently.

Important metrics include:

| Metric | What it tells us |
|---|---|
| CPU utilization | How heavily the database processor is working |
| Memory usage | Whether the shard is running out of memory |
| Read QPS | Number of read queries per second |
| Write QPS | Number of write queries per second |
| P95/P99 latency | Whether requests are becoming slower |
| Connection count | Whether too many clients are connected |
| Disk I/O | Whether storage operations are overloaded |
| Queue depth | Whether requests are waiting to be processed |

### Example monitoring dashboard

<box border radius="lg" padding={3} gap={3}>
  <title size="lg">Database shard monitoring</title>
  <grid columns={3} gap={2}>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2}>
        <caption>Shard A CPU</caption>
        <title size="xl" color="success">32%</title>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2}>
        <caption>Shard B CPU</caption>
        <title size="xl" color="danger">98%</title>
      </box>
    </grid-item>
    <grid-item>
      <box background="surface-secondary" radius="md" padding={2}>
        <caption>Shard C CPU</caption>
        <title size="xl" color="success">41%</title>
      </box>
    </grid-item>
  </grid>
  <title size="md">P99 latency</title>
  <row align="center" justify="between">
    <text color="secondary" size="sm">Shard A</text>
    **35 ms**
  </row>
  <row align="center" justify="between">
    <text color="secondary" size="sm">Shard B</text>
    <text color="danger" weight="bold">1,800 ms</text>
  </row>
  <row align="center" justify="between">
    <text color="secondary" size="sm">Shard C</text>
    **42 ms**
  </row>
  <badge color="danger">Shard B needs investigation</badge>
</box>

Here, Shard B has high CPU and extremely high P99 latency.

This is a strong indication of a bottleneck.

**Important interview point:** High CPU alone does not prove a hot partition. Correlate traffic, latency, resource utilization and key-level access patterns.

## 5. How do we solve Hot Partitions?

Now comes the most important part.

There isn't one universal solution. The solution depends on whether the problem is caused by reads, writes, uneven data placement or one extremely popular key.

Let's understand five techniques.

### Solution 1: Caching

Caching is one of the most effective ways to reduce repeated reads.

Suppose 100,000 users request the same popular post.

Without caching:

```text
100,000 requests
       |
       v
    Shard B
```

With caching:

```text
      100,000 requests
              |
              v
          Redis Cache
              |
       Cache Hit?
          /     \
        Yes      No
         |        |
       Return   Database
       cached   Shard B
       result      |
                   v
              Store in cache
```

If the cache serves 95% of requests, only approximately 5,000 requests need to reach the database.

<badge color="success">Benefit</badge> Reduces database read load and improves response latency.

**Limitation:** Caching does not automatically solve a write hotspot, and cache invalidation must be handled carefully.

### Solution 2: Read Replicas

Suppose Shard B receives enormous read traffic.

Instead of directing every read to the primary database, create read replicas.

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="75%" align="center">
    **Shard B Primary**
    <badge color="info">Writes</badge>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <text color="secondary" size="xs">Replication</text>
  <row width="100%" gap={2}>
    {#each ["Replica 1","Replica 2","Replica 3"] as s}
      <box flex="1" border radius="md" padding={2} align="center">
        <icon name="database" color="success" size="xl"/>
        <text weight="semibold" size="xs">{s}</text>
        <badge color="success">Reads</badge>
      </box>
    {/each}
  </row>
</box>

Now:

- Writes go to the primary.
- Reads can be distributed across replicas.
- The primary handles fewer read requests.

**Limitation:** Replicas do not automatically distribute writes. They can also introduce replication lag, meaning a recent write might not immediately appear on a replica.

### Solution 3: Shard Splitting

Suppose Shard B contains too much data and receives too much traffic.

We can split it into smaller shards.

Initially:

```text
Shard A
Shard B
Shard C
```

After splitting:

```text
Shard A
Shard B1
Shard B2
Shard C
```

Example:

```text
Old Shard B:
Users 100001–200000

New Shard B1:
Users 100001–150000

New Shard B2:
Users 150001–200000
```

The data must be migrated and routing metadata updated safely.

**Limitation:** If the traffic comes from one extremely popular key, splitting the range may not help. That key might still exist entirely on B1.

### Solution 4: Key Salting

This technique is especially useful for distributing a hot key's workload.

Suppose we have one extremely popular post:

```text
post_id = 98765
```

Every request goes to the same database location.

We can introduce a salt or bucket identifier.

Instead of storing all associated workload under one logical key:

```text
98765
```

We distribute it across multiple keys:

```text
98765_0
98765_1
98765_2
98765_3
98765_4
```

Now the system can distribute the associated data across multiple partitions.

For example, if we are maintaining a post's like count:

| Key | Like counter |
|---|---:|
| 98765_0 | 10,000 |
| 98765_1 | 12,000 |
| 98765_2 | 9,000 |
| 98765_3 | 11,000 |
| 98765_4 | 8,000 |
| **Total** | **50,000** |

When users like the post, the application selects a bucket and increments its counter.

To retrieve the total:

\[
TotalLikes = \sum_{i=0}^{4} Counter_i
\]

This distributes writes across multiple keys.

**Important:** Key salting is not simply adding random text to a key. The application must know how to distribute writes and aggregate reads.

**Limitation:** Reading the final value may require combining multiple counters.

### Solution 5: Dedicated Shard for Heavy Tenants

Imagine a multi-tenant application.

One company generates 70% of the total workload.

Initially:

```text
Tenant A → Shard 1
Tenant B → Shard 1
Tenant C → Shard 1
Tenant D → Shard 2
```

Tenant C is creating a hotspot.

We can move it to a dedicated shard:

```text
Tenant A → Shard 1
Tenant B → Shard 1
Tenant C → Dedicated Shard 3
Tenant D → Shard 2
```

This isolates its workload from other tenants.

This is particularly useful in enterprise SaaS systems.

## 6. Read Hotspot vs Write Hotspot

You must understand this distinction for HLD interviews.

| Read Hotspot | Write Hotspot |
|---|---|
| Too many read requests | Too many write requests |
| Popular posts/products | Popular counters or sequential inserts |
| Cache can help | Key salting or write distribution can help |
| Read replicas can help | Replicas alone don't solve primary write load |
| Usually easier to mitigate | Often requires data model changes |

### Example

**Read hotspot:**

A popular YouTube video is watched by millions of users.

Solution: CDN, caching and read replicas.

**Write hotspot:**

A popular post receives millions of likes.

Solution: Sharded counters, batching and write distribution.

## 7. HLD Interview Scenario

Imagine an application like Instagram.

We have:

- 100 million users.
- 10 database shards.
- One celebrity's post suddenly receives 10 million views.
- The post is stored on Shard 5.

The interviewer asks:

**"How would you solve this problem?"**

A strong answer:

1. Identify whether the bottleneck is caused by reads or writes.
2. Monitor Shard 5's CPU, QPS, P99 latency and key-level access patterns.
3. For repeated reads, introduce Redis caching.
4. Use CDN for static media such as images and videos.
5. Use read replicas if database reads remain high.
6. If the problem is a write-heavy counter, use sharded counters and aggregate results.
7. If the issue is broad shard imbalance, consider splitting or moving partitions.

The key is to identify the root cause before selecting a solution.

---

## 8. Test your understanding

{@body const qs=[{q:"1. What is a hot key?",o:["A database with high storage","A particular key receiving unusually high traffic","A database without indexes","A replica that is offline"],a:1,e:"A hot key is an individual record or key receiving disproportionately high requests."},{q:"2. A popular post is receiving millions of READ requests. What should you try first?",o:["Redis caching","Delete the database","Increase the write replicas only","Disable sharding"],a:0,e:"Caching repeated reads can dramatically reduce database traffic."},{q:"3. Why don't read replicas solve every hotspot?",o:["They cannot serve reads","They automatically increase writes","They don't distribute primary write traffic","They remove all indexes"],a:2,e:"Read replicas distribute reads, but writes generally still go to the primary."},{q:"4. What is key salting useful for?",o:["Encrypting database passwords","Distributing workload associated with a hot key","Deleting old records","Creating database backups"],a:1,e:"Salting creates multiple subkeys or buckets to spread operations across partitions."},{q:"5. One tenant overloads a shard. What is a possible solution?",o:["Put all tenants on the same shard","Give the heavy tenant a dedicated shard","Remove the shard router","Disable monitoring"],a:1,e:"A dedicated shard isolates the heavy tenant's workload."}]}
{@body const [ans,setAns]=DIL.useState({})}
{@body const [done,setDone]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Phase 7 quiz**
    <badge color="info">{Object.keys(ans).length}/5 answered</badge>
  </row>
  {#each qs as q,i}
    <box gap={2}>
      **{q.q}**
      <radio-group direction="col" value={ans[i]===undefined?"":String(ans[i])} disabled={done} onChange={v=>setAns(p=>({...p,[i]:Number(v)}))}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if done}
        <box background="surface-secondary" radius="md" padding={2}>
          <text color={ans[i]===q.a?"success":"danger"} weight="semibold" size="sm">{ans[i]===q.a?"Correct":"Incorrect — "+q.o[q.a]}</text>
          <text size="sm">{q.e}</text>
        </box>
      {/if}
    </box>
    {#if i!==4}
      <divider color="subtle"/>
    {/if}
  {/each}
  {#if done}
    **Score: {qs.filter((q,i)=>ans[i]===q.a).length}/5**
    <button block variant="outline" onClick={()=>{setAns({});setDone(false)}}>Retry quiz</button>
  {:else}
    <button block disabled={Object.keys(ans).length!==5} onClick={()=>setDone(true)}>Submit answers</button>
  {/if}
</box>

---

<badge color="success">Phase 7 completed</badge>

**Next: Phase 8 — Rebalancing**

We'll learn how to redistribute data between database shards when:
- A new shard is added.
- An existing shard becomes overloaded.
- A shard runs out of storage.
- Traffic distribution changes.

I'll wait for your **next**.

---

**User:**

next

---

**Assistant:**

# Phase 8 — Rebalancing in Database Sharding

In the previous phase, we learned about Hot Partitions and Hot Keys.

Now imagine that our application is growing rapidly.

Initially, we have three database shards. Each shard stores approximately the same amount of data.

But after six months:

- Shard A has 80% storage utilization.
- Shard B has 95% storage utilization.
- Shard C has 35% storage utilization.

Shard B is almost full, while Shard C has plenty of free space.

**How can we redistribute the data so that the workload and storage are better balanced?**

This process is called **Database Rebalancing**.

## 1. What is Rebalancing?

Rebalancing is the process of redistributing data or workload across existing or new database shards to maintain an efficient distribution.

The goal is to avoid:

- One shard becoming overloaded.
- One shard running out of storage.
- Unequal traffic distribution.
- Unnecessary resource wastage.
- Poor application performance.

### Example: Before rebalancing

<box border radius="lg" padding={3} gap={3}>
  **Current database distribution**
  {#each [{n:"Shard A",v:80,c:"#D97706"},{n:"Shard B",v:95,c:"#DC2626"},{n:"Shard C",v:35,c:"#16A34A"}] as s}
    <box gap={1}>
      <row justify="between" align="center">
        **{s.n}**
        <title size="lg" color={s.v>=90?"danger":s.v>=70?"warning":"success"} tabularNums>{s.v}%</title>
      </row>
      <box height="14px" background="surface-tertiary" radius="full" clip>
        <box height="100%" width={`${s.v}%`} background={s.c} radius="full"/>
      </box>
    </box>
  {/each}
  <text color="secondary" size="xs">Illustrative storage utilization.</text>
</box>

Shard B is almost full.

We can move some partitions from Shard B to Shard C.

### After rebalancing

<box border radius="lg" padding={3} gap={3}>
  **Redistributed database**
  {#each [{n:"Shard A",v:65,c:"#16A34A"},{n:"Shard B",v:65,c:"#16A34A"},{n:"Shard C",v:60,c:"#16A34A"}] as s}
    <box gap={1}>
      <row justify="between" align="center">
        **{s.n}**
        <title size="lg" color="success" tabularNums>{s.v}%</title>
      </row>
      <box height="14px" background="surface-tertiary" radius="full" clip>
        <box height="100%" width={`${s.v}%`} background={s.c} radius="full"/>
      </box>
    </box>
  {/each}
</box>

Now storage utilization is more balanced.

**Important:** These are illustrative numbers. Real systems may balance CPU, storage, read/write traffic, latency and capacity rather than targeting equal storage percentages alone.

---

## 2. Why do we need Rebalancing?

There are five common reasons.

### A. Uneven data growth

Suppose we are building an e-commerce application.

- Shard A stores 2 million products.
- Shard B stores 8 million products.
- Shard C stores 3 million products.

Shard B is growing much faster.

We need to redistribute some data.

### B. Uneven traffic

Even if all shards have equal storage, their traffic may be different.

| Shard | Requests/sec |
|---|---:|
| Shard A | 5,000 |
| Shard B | 40,000 |
| Shard C | 6,000 |

We may move heavily accessed partitions or change placement to distribute traffic.

### C. Adding a new shard

Initially:

```text
Shard A
Shard B
Shard C
```

After increasing application capacity:

```text
Shard A
Shard B
Shard C
Shard D  ← New shard
```

We may need to move existing data to Shard D to use its capacity.

### D. Removing an underutilized shard

Suppose we have five shards, but our workload has decreased.

We may want to consolidate data into four shards and retire one.

Before removing a shard, its data must be safely migrated.

### E. Hardware capacity changes

Suppose Shard A runs on a machine with 32 GB RAM, while Shard B runs on a machine with 128 GB RAM.

We may want to distribute more workload to the machine with greater capacity.

---

## 3. How does Rebalancing work?

Let's understand a typical rebalancing architecture.

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="85%" align="center">
    **Application Servers**
    <text color="secondary" size="xs">Read and write requests</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(234,179,8,0.10)" radius="md" padding={3} width="85%" align="center">
    **Shard Router / Metadata Directory**
    <text color="secondary" size="xs">Knows the current partition locations</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box border radius="md" padding={3} width="95%" gap={2}>
    <title size="md" textAlign="center">Database Shards</title>
    <row gap={2}>
      {#each ["Shard A","Shard B","Shard C"] as s}
        <box flex="1" background="surface-secondary" radius="md" padding={2} align="center">
          <icon name="database" size="xl"/>
          <text weight="semibold" size="xs">{s}</text>
        </box>
      {/each}
    </row>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box border={{size:1,color:"#0D9488"}} radius="md" padding={3} width="85%" align="center">
    <icon name="arrow-left-right" size="xl" color="#0D9488"/>
    **Rebalancing Controller**
    <text color="secondary" size="xs">Plans and coordinates data movement</text>
  </box>
</box>

The rebalancing controller monitors shard utilization and coordinates the movement of data.

The router or metadata directory is updated so that future requests reach the correct destination.

## 4. Different Rebalancing Strategies

There are several approaches.

### Strategy 1: Manual Rebalancing

An administrator identifies an overloaded shard and manually moves some partitions.

Example:

```text
Shard A: 30 GB
Shard B: 90 GB
Shard C: 40 GB
```

Move 20 GB from Shard B to Shard A.

```text
After:

Shard A: 50 GB
Shard B: 70 GB
Shard C: 40 GB
```

**Advantages:**
- Simple to understand.
- More human control.
- Useful for small systems.

**Disadvantages:**
- Time-consuming.
- Risk of human error.
- Difficult to scale.

### Strategy 2: Automatic Rebalancing

The system monitors shard metrics and automatically moves partitions when certain thresholds are reached.

Example:

```text
IF shard_storage > 85%:
    identify movable partitions
    find destination shard
    start migration
    update routing metadata
```

Advantages:
- Less manual intervention.
- Responds to workload changes.
- Useful for large distributed systems.

Disadvantages:
- More complex.
- Requires safe migration logic.
- Poor decisions can cause unnecessary data movement.

**Important:** We shouldn't trigger rebalancing every time a metric fluctuates. Use thresholds, sustained measurements and cooldown periods to prevent continuous movement.

### Strategy 3: Consistent Hashing-Based Rebalancing

Remember our Phase 5 topic?

Consistent hashing uses a hash ring.

Suppose we initially have three nodes:

```text
A, B, C
```

We add Node D.

With consistent hashing, only a portion of key ownership generally changes rather than redistributing almost all keys.

<box border radius="lg" padding={3} gap={2}>
  <title size="md">Before</title>
  <row gap={2}>
    {#each ["A","B","C"] as n}
      <box flex="1" background="surface-secondary" radius="md" padding={3} align="center">
        <icon name="database" size="xl"/>
        **Node {n}**
      </box>
    {/each}
  </row>
  <icon name="arrow-down" color="secondary"/>
  <text color="secondary" size="sm" textAlign="center">Add a new node</text>
  <title size="md">After</title>
  <grid columns={4} gap={2}>
    {#each ["A","B","C","D"] as n}
      <grid-item>
        <box background={n==="D"?"rgba(22,163,74,0.12)":"surface-secondary"} radius="md" padding={2} align="center">
          <icon name="database" size="lg" color={n==="D"?"success":"default"}/>
          **{n}**
          {#if n==="D"}
            <badge color="success">New</badge>
          {/if}
        </box>
      </grid-item>
    {/each}
  </grid>
</box>

Consistent hashing reduces the number of keys whose ownership changes.

However, the data still needs to be physically transferred or replicated, and routing must be updated.

**Remember:** Consistent hashing helps determine which keys should move. It does not automatically perform a safe database migration.

### Strategy 4: Directory-Based Rebalancing

In Phase 6, we learned about Directory-Based Sharding.

Suppose our directory stores:

| Bucket | Current shard |
|---|---|
| B1 | Shard A |
| B2 | Shard B |
| B3 | Shard B |
| B4 | Shard C |

Shard B becomes overloaded.

We can move Bucket B3 to Shard A.

Updated directory:

| Bucket | New shard |
|---|---|
| B1 | Shard A |
| B2 | Shard B |
| B3 | Shard A |
| B4 | Shard C |

The router now uses the updated mapping.

This provides flexibility because we can move logical buckets without changing the key-to-bucket calculation.

---

## 5. The most important part: Online Rebalancing

Now let's discuss a real production problem.

Suppose our application is live and serving 50,000 requests per second.

We want to move data from Shard B to Shard C.

**Can we simply shut down Shard B, copy all the data, and restart the application?**

No. That would cause downtime.

We need to migrate data while the application continues serving requests.

This is called **Online Data Migration**.

### Step 1: Identify the data to move

Suppose we want to move:

```text
Users 100001–150000

FROM: Shard B
TO:   Shard C
```

### Step 2: Initial bulk copy

Copy the selected records from Shard B to Shard C.

```text
Shard B ───────────────→ Shard C
          Bulk Copy
```

The application can continue serving requests during this process.

However, data may change while the copy is running.

### Step 3: Capture ongoing writes

Imagine User 120001 changes their email while the initial copy is running.

If we only copy the initial snapshot, Shard C may contain an outdated email.

We must capture ongoing writes.

One common approach is Change Data Capture (CDC).

CDC captures database changes from a transaction log and applies them to the destination.

```text
Shard B
   |
   | Database changes
   v
Transaction Log / CDC
   |
   v
Shard C
```

Another option is application-level dual writes, but this requires careful handling of partial failures and ordering.

### Step 4: Verify data consistency

Before switching traffic, verify:

- Record counts.
- Data checksums or sampled records.
- Updates and deletes.
- Replication lag.
- Correct routing information.

### Step 5: Switch traffic

Once the destination is synchronized, update the routing metadata.

```text
Before:

User 120001 → Shard B

After:

User 120001 → Shard C
```

New requests now go to Shard C.

### Step 6: Retire old data

After confirming that requests are reaching Shard C correctly and the rollback window has passed, clean up the old data on Shard B.

<badge color="success">Important</badge> Never delete the source data immediately after changing the routing metadata. Keep a controlled rollback and verification process.

---

## 6. What is Dual Writing?

This is an important concept in distributed system interviews.

During migration, the application may temporarily write to both the old and new shards.

Example:

```text
                  Application
                       |
              Write User 120001
                       |
                +------+------+
                |             |
                v             v
             Shard B       Shard C
             (Old)         (New)
```

Why?

Because both databases need to remain synchronized during a migration period.

But there is a problem.

Suppose the write succeeds on Shard B but fails on Shard C.

Now the two databases contain different data.

Therefore, dual writing is not automatically safe.

We need mechanisms such as:

- Idempotent operations.
- Retries.
- Write ordering or version numbers.
- Durable change logs.
- Reconciliation jobs.

In many systems, a transaction-log-based CDC approach is preferred to relying on two independent writes succeeding together.

---

## 7. Rebalancing vs Resharding

These two concepts are related, but they are not identical.

| Rebalancing | Resharding |
|---|---|
| Redistributes data or workload | Changes the shard layout or partitioning scheme |
| Can happen without changing shard count | May involve changing shard count |
| Moves data to improve balance | Changes how data is divided or assigned |
| May move only selected partitions | Can require broader redistribution |

Example:

**Rebalancing:**

Move Bucket 5 from Shard A to Shard B.

**Resharding:**

Change the architecture from 3 shards to 6 shards and redistribute the data.

We will study Resharding in detail in Phase 9.

---

## 8. Important challenges in Rebalancing

| Challenge | Why it matters |
|---|---|
| Network bandwidth | Large data transfers consume bandwidth |
| Replication lag | Destination may fall behind source |
| Write consistency | Updates during migration must not be lost |
| Metadata updates | Router must know the correct location |
| Performance impact | Migration can compete with production queries |
| Rollback | Failed migration must be recoverable |

### How do we reduce the impact?

- Move data in small batches.
- Limit migration bandwidth.
- Run migration during lower-traffic periods where practical.
- Monitor source and destination latency.
- Track CDC lag.
- Use checkpoints so migration can resume after failure.
- Keep a rollback strategy.

---

## 9. Practical HLD example

Imagine we are designing a large e-commerce platform.

Initially:

```text
10 million users
3 database shards
```

After two years:

```text
50 million users
3 database shards
```

Shard B has become overloaded.

Our architecture could use:

<box border radius="lg" padding={3} gap={2} align="center">
  <box background="rgba(59,130,246,0.10)" radius="md" padding={3} width="85%" align="center">
    **Application**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(234,179,8,0.10)" radius="md" padding={3} width="85%" align="center">
    **Shard Router + Metadata Directory**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <row width="100%" gap={2}>
    {#each ["Shard A","Shard B","Shard C"] as n,i}
      <box flex="1" border={{size:1,color:i===1?"#DC2626":"default"}} radius="md" padding={2} align="center">
        <icon name="database" color={i===1?"danger":"secondary"} size="xl"/>
        <text weight="semibold" size="xs">{n}</text>
        {#if i===1}
          <badge color="danger">Overloaded</badge>
        {/if}
      </box>
    {/each}
  </row>
  <icon name="arrow-down" color="secondary"/>
  <box border={{size:1,color:"#0D9488"}} radius="md" padding={3} width="85%" align="center">
    **Rebalancing Controller**
    <text color="secondary" size="xs">Monitor → Plan → Copy → Verify → Switch</text>
  </box>
</box>

Our solution:

1. Monitor shard-level CPU, storage, latency and QPS.
2. Identify which logical buckets create the imbalance.
3. Select a destination shard.
4. Bulk-copy the selected data.
5. Synchronize ongoing changes using CDC.
6. Verify data consistency.
7. Update the directory.
8. Monitor the new distribution.
9. Retire the old copy when safe.

This is a strong practical HLD answer.

---

## 10. Interview questions

**Q1. What is database rebalancing?**

Redistributing data or workload across shards to maintain a healthy distribution of resources and traffic.

**Q2. Does consistent hashing automatically migrate data?**

No. It helps determine new key ownership, but physical migration and safe routing changes still need to be implemented.

**Q3. How can you rebalance a live database without downtime?**

Use online migration: bulk copy, capture ongoing changes, verify consistency, switch routing, and retire the old data safely.

**Q4. What is CDC?**

Change Data Capture tracks database changes, often through transaction logs, and propagates them to another database or system.

**Q5. Why is dual writing risky?**

One write can succeed while the other fails, leaving the databases inconsistent.

---

## 11. Test your understanding

{@body const qs=[{q:"1. What is the main purpose of database rebalancing?",o:["Increase the number of columns","Redistribute data or workload across shards","Delete database replicas","Stop all application requests"],a:1,e:"Rebalancing improves distribution of storage, traffic and workload."},{q:"2. Why do we use CDC during online migration?",o:["To encrypt the database","To capture ongoing changes during the initial data copy","To delete duplicate records","To generate shard IDs"],a:1,e:"CDC keeps the destination synchronized with writes occurring during migration."},{q:"3. What should happen before routing is switched to the destination shard?",o:["Delete the source immediately","Verify destination data and synchronize ongoing changes","Stop monitoring","Remove all replicas"],a:1,e:"Verification and synchronization reduce the risk of missing or stale data."},{q:"4. What is a major risk of dual writing?",o:["Both databases always become identical","One write can succeed while the other fails","It removes the need for transactions","It prevents all network failures"],a:1,e:"Partial failures can cause data inconsistency, so retries and reconciliation are necessary."},{q:"5. What is the difference between rebalancing and resharding?",o:["They are always identical","Rebalancing redistributes data; resharding changes the shard layout or partitioning scheme","Rebalancing deletes data","Resharding only adds indexes"],a:1,e:"Resharding changes the partitioning structure, while rebalancing redistributes placement or workload."}]}
{@body const [ans,setAns]=DIL.useState({})}
{@body const [done,setDone]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Phase 8 quiz**
    <badge color="info">{Object.keys(ans).length}/5 answered</badge>
  </row>
  {#each qs as q,i}
    <box gap={2}>
      **{q.q}**
      <radio-group direction="col" value={ans[i]===undefined?"":String(ans[i])} disabled={done} onChange={v=>setAns(p=>({...p,[i]:Number(v)}))}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if done}
        <box background="surface-secondary" radius="md" padding={2}>
          <text color={ans[i]===q.a?"success":"danger"} weight="semibold" size="sm">{ans[i]===q.a?"Correct":"Incorrect — "+q.o[q.a]}</text>
          <text size="sm">{q.e}</text>
        </box>
      {/if}
    </box>
    {#if i!==4}
      <divider color="subtle"/>
    {/if}
  {/each}
  {#if done}
    **Score: {qs.filter((q,i)=>ans[i]===q.a).length}/5**
    <button block variant="outline" onClick={()=>{setAns({});setDone(false)}}>Retry quiz</button>
  {:else}
    <button block disabled={Object.keys(ans).length!==5} onClick={()=>setDone(true)}>Submit answers</button>
  {/if}
</box>

---

<badge color="success">Phase 8 completed</badge>

**Next: Phase 9 — Resharding**

We'll study:
- Why resharding is needed.
- Vertical vs horizontal shard expansion.
- 3-to-6 shard migration.
- Modulo hashing problems during resharding.
- Online vs offline resharding.
- Zero-downtime migration strategies.

I'll wait for you to type **next**.

---

**User:**

next

---

**Assistant:**

# Phase 9 — Resharding in Database Sharding

In Phase 8, we learned **Rebalancing**, where we redistribute data or workload across database shards.

Now let's understand a related but bigger operation: **Resharding**.

Imagine we built an application with 3 database shards.

Initially, everything works fine.

After two years, our application grows from 10 million users to 100 million users.

Now:
- Storage capacity is insufficient.
- Database CPU utilization is increasing.
- Read and write traffic is growing.
- Some shards are becoming overloaded.

Adding more CPU or RAM might not be enough.

We may need to change the number of database shards.

This process is called **Resharding**.

## 1. What is Resharding?

Resharding is the process of changing the partitioning or sharding arrangement of a database, often by increasing or decreasing the number of shards and redistributing existing data.

For example:

<box border radius="lg" padding={3} gap={3}>
  **Before resharding**
  <row gap={2}>
    {#each ["Shard A","Shard B","Shard C"] as s}
      <box flex="1" background="surface-secondary" radius="md" padding={2} align="center">
        <icon name="database" size="xl"/>
        <text weight="semibold" size="xs">{s}</text>
      </box>
    {/each}
  </row>
  <row align="center" justify="center" gap={2}>
    <icon name="arrow-down" size="xl" color="secondary"/>
    <badge color="warning">Resharding</badge>
    <icon name="arrow-down" size="xl" color="secondary"/>
  </row>
  **After resharding**
  <grid columns={3} gap={2}>
    {#each ["Shard A","Shard B","Shard C","Shard D","Shard E","Shard F"] as s}
      <grid-item>
        <box background="rgba(22,163,74,0.10)" radius="md" padding={2} align="center">
          <icon name="database" color="success" size="xl"/>
          <text weight="semibold" size="xs">{s}</text>
        </box>
      </grid-item>
    {/each}
  </grid>
  <text color="secondary" size="xs">Illustration: expanding from 3 shards to 6 shards.</text>
</box>

We have changed the architecture from 3 shards to 6 shards.

But adding three empty database servers is not enough.

We must also redistribute existing data and update routing.

**That is the central challenge of resharding.**

## 2. Why do we need Resharding?

Let's understand four common reasons.

### A. Data growth

Suppose initially:

| Shard | Data |
|---|---:|
| A | 100 GB |
| B | 100 GB |
| C | 100 GB |

Total = 300 GB.

After two years:

| Shard | Data |
|---|---:|
| A | 900 GB |
| B | 950 GB |
| C | 850 GB |

Total = 2.7 TB.

Our existing infrastructure may no longer be sufficient.

We may expand from 3 shards to 6 shards.

### B. Traffic growth

Initially:

```text
Total traffic = 15,000 RPS
```

After growth:

```text
Total traffic = 150,000 RPS
```

Even if data storage is manageable, the existing shards may not be able to handle the increased request volume.

Adding shards can distribute the workload.

### C. Hot partitions

Suppose Shard B receives most of the traffic.

We may need to change the partitioning scheme so that the workload can be distributed more effectively.

### D. Changing business requirements

Initially, we may have used user ID to distribute data.

Later, our application might require tenant-based placement, geographic placement or a different shard key.

Changing the partition key or placement scheme may require resharding.

---

## 3. The biggest problem: Modulo Hashing

This is a very important HLD interview concept.

Remember the hash-based sharding formula?

\[
ShardID = hash(key)\ \%\ N
\]

Where:

- `key` = user ID or another shard key.
- `N` = total number of shards.

Let's understand what happens when N changes.

### Initial architecture: 3 shards

Assume:

\[
ShardID = userID \% 3
\]

| User ID | Calculation | Shard |
|---:|---|---|
| 101 | 101 % 3 = 2 | C |
| 102 | 102 % 3 = 0 | A |
| 103 | 103 % 3 = 1 | B |
| 104 | 104 % 3 = 2 | C |
| 105 | 105 % 3 = 0 | A |
| 106 | 106 % 3 = 1 | B |

### Now we add 3 more shards.

New architecture:

```text
Shard A
Shard B
Shard C
Shard D
Shard E
Shard F
```

New formula:

\[
ShardID = userID \% 6
\]

| User ID | Old result (% 3) | New result (% 6) |
|---:|---|---|
| 101 | C | E |
| 102 | A | C |
| 103 | B | D |
| 104 | C | E |
| 105 | A | F |
| 106 | B | A |

<badge color="danger">Problem</badge> Almost every existing user has a different calculated destination.

The application now expects data in a new location, but the actual data is still stored in the old shards.

This creates a routing and data migration problem.

### Why is this expensive?

Suppose we have 100 million records.

Changing the number of shards can require:

1. Recalculating the destination of records.
2. Moving records to their new locations.
3. Synchronizing writes during migration.
4. Updating routing metadata.
5. Verifying data consistency.

This is why naive modulo hashing makes shard-count changes expensive.

---

## 4. How can we reduce the cost of Resharding?

There are several strategies.

### Strategy A: Consistent Hashing

In Phase 5, we studied consistent hashing.

Instead of using:

\[
hash(key)\ \%\ N
\]

We place keys and database nodes on a hash ring.

When a new node is added, only a portion of the keys generally needs to move.

<box border radius="lg" padding={3} gap={2}>
  **Consistent hashing**
  <row gap={2}>
    <box flex="1" background="surface-secondary" radius="md" padding={2} align="center">
      **3 nodes**
      <text size="xs" color="secondary">A, B, C</text>
    </box>
    <box flex="1" background="rgba(22,163,74,0.10)" radius="md" padding={2} align="center">
      **4 nodes**
      <text size="xs" color="secondary">A, B, C, D</text>
    </box>
  </row>
  <text color="secondary" size="sm">Only keys whose ownership changes need to be migrated.</text>
</box>

**Advantages:**
- Reduces unnecessary key movement.
- Makes adding and removing nodes more manageable.
- Works well with virtual nodes.

**Limitation:** Consistent hashing still requires actual data migration, synchronization and routing updates.

### Strategy B: Virtual Shards / Logical Buckets

This is another important strategy.

Instead of mapping users directly to physical shards, create many logical partitions.

For example:

```text
100 logical buckets
        |
        v
Physical database shards
```

Initially:

```text
Buckets 1–33   → Shard A
Buckets 34–66  → Shard B
Buckets 67–100 → Shard C
```

After adding three shards:

```text
Buckets 1–17   → Shard A
Buckets 18–33  → Shard D

Buckets 34–50  → Shard B
Buckets 51–66  → Shard E

Buckets 67–83  → Shard C
Buckets 84–100 → Shard F
```

Now we can move logical buckets between physical shards.

The application can continue calculating a user's logical bucket using a stable rule, while a mapping system determines the physical destination.

**Why is this useful?**

We can move a smaller logical partition instead of changing the physical destination formula for every user.

This is closely related to the bucket-based directory approach from Phase 6.

---

## 5. Online vs Offline Resharding

This is frequently asked in system design interviews.

There are two broad approaches.

### A. Offline Resharding

In offline resharding, we temporarily stop or restrict writes while redistributing data.

Example:

```text
1. Stop writes
2. Copy data
3. Update routing
4. Verify data
5. Resume application traffic
```

<box border radius="lg" padding={3} gap={2}>
  <badge color="warning">Offline approach</badge>
  <box background="surface-secondary" radius="md" padding={2} align="center">
    **Application writes disabled**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="surface-secondary" radius="md" padding={2} align="center">
    **Move existing data**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="surface-secondary" radius="md" padding={2} align="center">
    **Update routing and verify**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(22,163,74,0.10)" radius="md" padding={2} align="center">
    **Resume writes**
  </box>
</box>

Advantages:
- Easier to implement.
- Simpler consistency management.
- Less complicated migration logic.

Disadvantages:
- Downtime or write unavailability.
- Not suitable for applications requiring continuous writes.
- Downtime increases with dataset size.

### B. Online Resharding

In online resharding, the application continues serving traffic while the data is redistributed.

This is more complex but suitable for large production systems.

A typical workflow:

```text
1. Create new shards
2. Copy existing data
3. Capture ongoing changes
4. Synchronize destination
5. Verify consistency
6. Switch routing
7. Retire old data
```

<box border radius="lg" padding={3} gap={2} align="center">
  <badge color="success">Online approach</badge>
  <box background="rgba(22,163,74,0.10)" radius="md" padding={3} width="85%" align="center">
    **Application stays online**
    <text color="secondary" size="xs">Requests continue</text>
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box border radius="md" padding={3} width="85%" align="center">
    **Initial bulk data copy**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box border radius="md" padding={3} width="85%" align="center">
    **CDC / Change synchronization**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box border radius="md" padding={3} width="85%" align="center">
    **Consistency verification**
  </box>
  <icon name="arrow-down" color="secondary"/>
  <box background="rgba(22,163,74,0.10)" radius="md" padding={3} width="85%" align="center">
    **Switch routing to new shards**
  </box>
</box>

The online approach is similar to the migration process we studied in Phase 8, but the scale can be much larger.

**Important:** Online resharding does not automatically mean zero downtime. The migration must carefully handle concurrent writes, cutover and possible retries.

---

## 6. Deep dive: How to perform Online Resharding

Let's take a practical example.

We have an e-commerce application.

Initially:

```text
10 million users
3 database shards
```

We want to expand to:

```text
10 million users
6 database shards
```

We will follow seven steps.

### Step 1: Create new shards

Initially:

<box border radius="lg" padding={2}>
  <row gap={2}>
    {#each ["A","B","C"] as s}
      <box flex="1" background="surface-secondary" padding={3} radius="md" align="center">
        <icon name="database" size="xl"/>
        **Shard {s}**
      </box>
    {/each}
  </row>
</box>

After creating new shards:

<box border radius="lg" padding={2}>
  <grid columns={3} gap={2}>
    {#each ["A","B","C","D","E","F"] as s,i}
      <grid-item>
        <box background={i>=3?"rgba(22,163,74,0.10)":"surface-secondary"} radius="md" padding={2} align="center">
          <icon name="database" color={i>=3?"success":"default"} size="xl"/>
          **Shard {s}**
          {#if i>=3}
            <badge color="success">New</badge>
          {/if}
        </box>
      </grid-item>
    {/each}
  </grid>
</box>

The new shards are empty at this stage.

### Step 2: Establish a new placement strategy

We need to determine which records will live on which new shard.

For example:

| Logical bucket | Destination |
|---|---|
| Bucket 1–17 | Shard A |
| Bucket 18–33 | Shard D |
| Bucket 34–50 | Shard B |
| Bucket 51–66 | Shard E |
| Bucket 67–83 | Shard C |
| Bucket 84–100 | Shard F |

The exact mapping depends on the data model and capacity of each shard.

### Step 3: Bulk data migration

We copy existing data to the destination shards in manageable batches.

```text
Old Shard A ────→ New Shard A / D
Old Shard B ────→ New Shard B / E
Old Shard C ────→ New Shard C / F
```

The source data remains available during this stage.

### Step 4: Capture ongoing writes

Suppose a user changes their address while their record is being copied.

The destination must receive that update.

We can use CDC to capture ongoing changes from the source database and apply them to the destination.

```text
Source DB
    |
    v
Transaction Log
    |
    v
CDC Pipeline
    |
    v
Destination DB
```

We need to monitor replication lag.

### Step 5: Verify data

Before cutover:

- Compare record counts.
- Validate data checksums or sampled records.
- Confirm deletes and updates were replicated.
- Check CDC lag.
- Verify routing metadata.

Do not switch traffic just because the bulk copy has completed.

### Step 6: Cutover

Now we switch routing.

Initially:

```text
User 105 → Old Shard A
```

After migration:

```text
User 105 → New Shard D
```

The routing system now points to the new destination.

A carefully coordinated cutover ensures that requests do not get lost or sent to stale locations.

### Step 7: Retire the old data

After the new shards are stable:

- Monitor errors and latency.
- Confirm no application requests depend on the old location.
- Keep rollback protection during the agreed safety window.
- Delete old copies when safe.

The resharding operation is complete.

---

## 7. What is Dual Read and Dual Write?

These are important concepts during online resharding.

### Dual Read

During a transition, the application may read from both the old and new locations, depending on the migration state.

For example:

```text
Read User 105
      |
      v
Old Shard A + New Shard D
      |
      v
Compare / select valid result
```

Dual reads can help validate migration correctness or support transitional routing.

However, they increase database load and need clear rules for which copy is authoritative.

### Dual Write

During a transition, writes may be sent to both old and new locations.

```text
             Application
                  |
              Write data
                  |
           +------+------+
           |             |
           v             v
        Old DB        New DB
```

The challenge is partial failure.

If the old write succeeds but the new write fails, the databases become inconsistent.

Therefore, a production migration needs:

- Idempotent writes.
- Retry mechanisms.
- Write versioning or ordering.
- Durable change logs.
- Reconciliation.

**Remember:** Dual reads and dual writes are migration techniques, not mandatory steps in every resharding design.

---

## 8. What happens if Resharding fails?

An interviewer may ask this to test your understanding of fault tolerance.

Suppose we copied 70% of the data, but the destination database suddenly crashes.

What should happen?

A robust migration system should support:

**1. Checkpointing**

Record how much data has already been copied.

**2. Retry**

Restart from the last successful checkpoint rather than copying everything again.

**3. Idempotency**

Repeatedly applying the same operation should not create incorrect duplicate effects.

**4. Reconciliation**

Compare source and destination to find missing or inconsistent records.

**5. Rollback**

If routing has been switched and the destination is faulty, a safe rollback may be required.

Rollback is only safe if the old copy has remained sufficiently synchronized and writes can be recovered correctly.

---

## 9. Resharding vs Rebalancing vs Replication

Let's make the differences crystal clear.

| Concept | Meaning | Example |
|---|---|---|
| Rebalancing | Redistribute data or workload | Move Bucket 5 from A to B |
| Resharding | Change the shard layout or partitioning scheme | Expand from 3 to 6 shards |
| Replication | Maintain copies of data | Primary DB → Read replica |

These three concepts solve different problems.

- Rebalancing improves distribution.
- Resharding changes the partitioning arrangement.
- Replication improves availability and can distribute reads.

A system may use all three together.

---

## 10. Interview scenario

Imagine you are designing the database architecture for an application like Instagram.

Initially:

```text
100 million users
5 database shards
```

After three years:

```text
500 million users
5 database shards
```

The interviewer asks:

**"How would you increase the number of shards from 5 to 10 without losing data or causing significant downtime?"**

A strong answer:

1. Introduce 5 new database shards.
2. Establish a new shard placement strategy.
3. Create a migration plan for logical partitions.
4. Bulk-copy existing data to the new destinations.
5. Use CDC to capture ongoing writes.
6. Verify record counts, checksums and replication lag.
7. Switch routing using versioned metadata or a controlled cutover.
8. Monitor the new architecture.
9. Retain rollback capability until migration is verified.
10. Clean up the old data after the rollback window.

**The key interview point:** Resharding is not simply adding more database servers. The difficult part is safely moving existing data while maintaining correct routing and consistency.

---

## 11. Test your understanding

{@body const qs=[{q:"1. What is resharding?",o:["Only adding more RAM","Changing the shard layout or partitioning scheme and redistributing data","Creating a database backup","Adding indexes"],a:1,e:"Resharding changes how data is divided or assigned across shards."},{q:"2. Why is modulo hashing expensive when shard count changes?",o:["It deletes all data","Many keys can map to different destinations after N changes","It requires no routing","It prevents reads"],a:1,e:"Changing N can change the calculated destination of a large portion of keys."},{q:"3. What is the purpose of CDC during online resharding?",o:["Capture ongoing database changes during data migration","Encrypt the shard router","Create virtual machines","Remove replicas"],a:0,e:"CDC keeps the destination synchronized with updates occurring during migration."},{q:"4. What is a logical bucket?",o:["A physical database server","A group of records mapped to a physical shard","A database password","A network load balancer"],a:1,e:"Logical buckets provide an intermediate placement layer that makes redistribution easier."},{q:"5. What should happen before deleting old shard data?",o:["Immediately delete it after bulk copy","Verify destination data and ensure routing is stable","Disable CDC before synchronization","Delete the shard directory"],a:1,e:"Verify the destination, ensure the cutover is stable and preserve rollback protection before cleanup."}]}
{@body const [ans,setAns]=DIL.useState({})}
{@body const [done,setDone]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Phase 9 quiz**
    <badge color="info">{Object.keys(ans).length}/5 answered</badge>
  </row>
  {#each qs as q,i}
    <box gap={2}>
      **{q.q}**
      <radio-group direction="col" value={ans[i]===undefined?"":String(ans[i])} disabled={done} onChange={v=>setAns(p=>({...p,[i]:Number(v)}))}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if done}
        <box background="surface-secondary" radius="md" padding={2}>
          <text color={ans[i]===q.a?"success":"danger"} weight="semibold" size="sm">{ans[i]===q.a?"Correct":"Incorrect — "+q.o[q.a]}</text>
          <text size="sm">{q.e}</text>
        </box>
      {/if}
    </box>
    {#if i!==4}
      <divider color="subtle"/>
    {/if}
  {/each}
  {#if done}
    **Score: {qs.filter((q,i)=>ans[i]===q.a).length}/5**
    <button block variant="outline" onClick={()=>{setAns({});setDone(false)}}>Retry quiz</button>
  {:else}
    <button block disabled={Object.keys(ans).length!==5} onClick={()=>setDone(true)}>Submit answers</button>
  {/if}
</box>

---

<badge color="success">Phase 9 completed</badge>

**Next: Phase 10 — Real-World HLD Architecture and Interview Scenarios**

This is our final phase. We'll combine everything:

1. Range, Hash and Consistent Hashing.
2. Directory-Based Sharding.
3. Hot Partitions and Hot Keys.
4. Rebalancing and Resharding.
5. Complete database sharding architecture.
6. Real-world interview design problem and trade-offs.

After Phase 10, you will have completed the entire 10-phase Partitioning and Sharding roadmap.

I'll wait for your **next**.

---

*This file was created with GPTAha Free. [Upgrade to remove this notice →](https://www.gptaha.com/pricing?utm_source=export_watermark)*
