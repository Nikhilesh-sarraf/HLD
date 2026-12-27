> Exported with **GPTAha Free**. [Remove watermark & unlock unlimited exports →](https://www.gptaha.com/pricing?utm_source=export_watermark)

# Learn Proxy Servers

**User:**

today we are going the learn the reverse proxy and forward proxy in details

---

**Assistant:**

Perfect! Today we will learn **Forward Proxy and Reverse Proxy in High-Level Design (HLD)** in detail, starting from the basics and gradually moving towards real-world system design, architecture, and interview questions.

We will follow our usual **phase-by-phase learning approach**. We will move to the next phase only when you type **next**.

# Learning Roadmap: Forward Proxy & Reverse Proxy

<box border radius="lg" gap={3} padding={3}>
  <row align="center" justify="between">
    **HLD – Proxy Servers**
    <badge color="success">Beginner to Advanced</badge>
  </row>
  <list connector="solid" marker="number" gap={2}>
    <list-item>
      **Phase 1: Proxy Fundamentals**

      What is a proxy? Why do we need it? How does it work?
      <badge color="success">Starting now</badge>
    </list-item>
    <list-item>
      **Phase 2: Forward Proxy (In Depth)**

      Architecture, request flow, use cases, privacy, filtering and caching.
    </list-item>
    <list-item>
      **Phase 3: Reverse Proxy (In Depth)**

      Architecture, request flow, load balancing, SSL termination and routing.
    </list-item>
    <list-item>
      **Phase 4: Forward Proxy vs Reverse Proxy**

      Detailed comparison, practical examples and interview differences.
    </list-item>
    <list-item>
      **Phase 5: Reverse Proxy in Distributed Systems**

      Nginx, HAProxy, API Gateway, CDN and microservices.
    </list-item>
    <list-item>
      **Phase 6: Practical Implementation**

      Configure forward and reverse proxies using Nginx.
    </list-item>
    <list-item>
      **Phase 7: HLD Architecture & Interview Scenarios**

      Design real-world architectures and solve interview questions.
    </list-item>
  </list>
</box>

# Phase 1: Proxy Fundamentals

## 1. What is a Proxy Server?

A **proxy server** is an intermediate server that sits between two communicating systems and forwards requests or responses.

In simple words:

Instead of communicating directly with the destination, a client communicates through another server called a proxy.

Let's understand with an example.

### Without a proxy

Suppose you are using your laptop to access Google.

<AsyncImage query="simple client laptop directly connecting to internet web server network architecture diagram" aspectRatio="16:9" width="100%" fit="contain"/>

The communication happens like this:

1. Your laptop sends a request to Google.
2. Google's server receives the request.
3. Google processes the request.
4. Google sends the response directly to your laptop.

Here, there is no intermediate proxy server.

### With a proxy

Now imagine that an intermediate server exists between your laptop and Google.

<AsyncImage query="simple proxy server between client laptop and internet web server network architecture diagram" aspectRatio="16:9" width="100%" fit="contain"/>

The communication happens like this:

1. Your laptop sends a request to the proxy server.
2. The proxy server receives the request.
3. The proxy forwards the request to Google.
4. Google sends the response to the proxy.
5. The proxy forwards the response to your laptop.

The proxy acts as an intermediary.

## 2. Why do we need Proxy Servers?

Let's understand the major reasons.

| Purpose | Explanation |
|---|---|
| Security | Adds an intermediate layer between systems. |
| Privacy | Can hide the client's IP from the destination server. |
| Access control | Controls which websites or resources can be accessed. |
| Caching | Stores frequently requested content. |
| Load distribution | A reverse proxy can distribute requests across servers. |
| SSL termination | A reverse proxy can handle HTTPS encryption and decryption. |

Notice that these are not all responsibilities of every proxy. Different proxy types serve different purposes.

## 3. Two major types of Proxy

There are two important types that we will study.

<grid columns={2} gap={3}>
  <grid-item>
    <box border radius="lg" padding={2} gap={2}>
      <AsyncImage query="forward proxy architecture diagram client proxy internet web servers" aspectRatio="5:4" width="100%" fit="contain"/>
      **Forward Proxy**
      <text color="secondary" size="sm">Represents and forwards requests on behalf of clients.</text>
    </box>
  </grid-item>
  <grid-item>
    <box border radius="lg" padding={2} gap={2}>
      <AsyncImage query="reverse proxy architecture diagram internet clients reverse proxy backend web servers" aspectRatio="5:4" width="100%" fit="contain"/>
      **Reverse Proxy**
      <text color="secondary" size="sm">Receives requests on behalf of backend servers.</text>
    </box>
  </grid-item>
</grid>

The most important difference:

- **Forward Proxy:** Sits in front of clients.
- **Reverse Proxy:** Sits in front of servers.

Remember this distinction. It is the foundation of today's topic.

## 4. Real-world example

Imagine a university with 1,000 students.

The university wants to control internet access.

It configures a proxy server:

- Students send internet requests through the proxy.
- The proxy checks whether a website is allowed.
- If allowed, it forwards the request.
- If blocked, it denies the request.

This is a **Forward Proxy**.

Now imagine an e-commerce website with millions of users.

It has multiple backend servers:

- Server 1 handles product requests.
- Server 2 handles payment requests.
- Server 3 handles user requests.

Instead of allowing users to communicate directly with these servers, the company puts a reverse proxy in front of them.

The reverse proxy receives incoming requests and forwards them to the appropriate backend server.

This is a **Reverse Proxy**.

---

## 5. Check your understanding

Before moving to Phase 2, answer these three questions.

{@body const questions = [{q:"A university wants to control which websites students can access. Which proxy should it use?",o:["Reverse Proxy","Forward Proxy","Both are mandatory"],a:"Forward Proxy",e:"The forward proxy sits between students (clients) and the internet."},{q:"An e-commerce company wants to hide its backend servers behind an intermediate server. Which proxy is suitable?",o:["Forward Proxy","Reverse Proxy","DNS Server"],a:"Reverse Proxy",e:"A reverse proxy sits in front of backend servers and handles incoming client requests."},{q:"Where is a forward proxy generally positioned?",o:["In front of backend servers","In front of clients","Inside the database"],a:"In front of clients",e:"The forward proxy represents clients when communicating with external servers."}]}
{@body const [answers,setAnswers] = DIL.useState({})}
{@body const [submitted,setSubmitted] = DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each questions as q,i}
    <box gap={2}>
      **{i+1}. {q.q}**
      <radio-group direction="col" value={answers[i] || ""} onChange={v=>{setAnswers(p=>({...p,[i]:v}));setSubmitted(false);}}>
        {#each q.o as opt}
          <radio value={opt}>{opt}</radio>
        {/each}
      </radio-group>
      {#if submitted}
        <box background="surface-secondary" radius="md" padding={2} gap={1}>
          <row align="center" gap={2}>
            {#if answers[i]===q.a}
              <icon name="check-circle-filled" color="success"/>
              <text color="success" weight="semibold">Correct</text>
            {:else}
              <icon name="x-circle" color="danger"/>
              <text color="danger" weight="semibold">Incorrect – {q.a}</text>
            {/if}
          </row>
          <text size="sm">{q.e}</text>
        </box>
      {/if}
    </box>
    {#if i!==2}
      <divider color="subtle"/>
    {/if}
  {/each}
  <button block disabled={Object.keys(answers).length!==3} onClick={()=>setSubmitted(true)}>Submit answers</button>
  {#if submitted}
    **Score: {questions.filter((q,i)=>answers[i]===q.a).length}/3**
  {/if}
</box>

**Today's key takeaway:**

A proxy is an intermediary. A forward proxy protects or controls the client side, whereas a reverse proxy manages access to the server side.

When you finish Phase 1, type **next**. We will study Forward Proxy in depth, including its complete request-response flow and architecture.

---

**User:**

next

---

**Assistant:**

# Phase 2: Forward Proxy (In Depth)

In this phase, we will understand how a Forward Proxy works internally, how requests travel through it, and how companies use it in real-world systems.

## 1. What exactly is a Forward Proxy?

A **Forward Proxy** is an intermediate server that acts on behalf of clients when they communicate with external servers.

It sits between the client and the internet.

For example, imagine you are using your university laptop to access YouTube.

Instead of your laptop communicating directly with YouTube, the request goes through the university's Forward Proxy.

<AsyncImage query="forward proxy detailed architecture diagram client university LAN forward proxy internet website server" aspectRatio="16:9" width="100%" fit="contain"/>

The proxy becomes the gateway through which clients access external resources.

## 2. Complete request-response flow

Let's understand the flow step by step.

Suppose you enter:

`https://www.youtube.com`

Your university has configured a Forward Proxy.

<box border radius="lg" padding={3} gap={3}>
  **Architecture**
  <box background="rgba(59,130,246,0.08)" radius="md" padding={3} align="center">
    <icon name="laptop" size="2xl"/>
    **Client (Your Laptop)**
    <text color="secondary" size="xs">192.168.1.10</text>
  </box>
  <box align="center" gap={1}>
    <icon name="arrow-down" color="secondary" size="lg"/>
    <text color="secondary" size="xs">Request: youtube.com</text>
  </box>
  <box border={{size:1,color:"#3B82F6"}} radius="md" padding={3} align="center">
    <icon name="server" size="2xl" color="#3B82F6"/>
    **Forward Proxy**
    <text color="secondary" size="xs">192.168.1.100</text>
    <badge color="info">Access control + filtering + caching</badge>
  </box>
  <box align="center" gap={1}>
    <icon name="arrow-down" color="secondary" size="lg"/>
    <text color="secondary" size="xs">Forwarded request</text>
  </box>
  <box background="rgba(34,197,94,0.08)" radius="md" padding={3} align="center">
    <icon name="globe" size="2xl"/>
    **YouTube Server**
    <text color="secondary" size="xs">External destination</text>
  </box>
  <divider color="subtle"/>
  <text color="success" weight="semibold" textAlign="center" size="sm">Response travels back through the proxy to your laptop.</text>
</box>

### Step-by-step explanation

**Step 1: Client sends a request**

Your laptop wants to access YouTube.

It sends its request to the configured proxy instead of directly to YouTube.

**Step 2: Proxy receives the request**

The proxy checks things such as:

- Who is making the request?
- Is the destination website allowed?
- Does the request violate university policies?

**Step 3: Proxy forwards the request**

If the website is allowed, the proxy communicates with YouTube on behalf of your laptop.

**Step 4: Destination server responds**

YouTube processes the request and returns the response to the proxy.

**Step 5: Proxy returns the response**

The proxy sends the response back to your laptop.

Your browser displays the website.

---

## 3. What happens to the IP address?

This is an important interview question.

Suppose:

| Component | IP address |
|---|---|
| Your laptop | 192.168.1.10 |
| Forward Proxy | 192.168.1.100 |
| YouTube server | 142.250.x.x |

Without a proxy:

```text
Laptop (192.168.1.10)
       |
       v
YouTube Server
```

With a proxy:

```text
Laptop (192.168.1.10)
       |
       v
Forward Proxy (192.168.1.100)
       |
       v
YouTube Server
```

The YouTube server generally sees the proxy's public-facing IP as the network source, rather than your laptop's private IP.

**Important:** A proxy does not guarantee anonymity. It may forward the original IP in HTTP headers such as `X-Forwarded-For`, and the proxy itself can log client information.

## 4. Major responsibilities of a Forward Proxy

Let's understand five important responsibilities.

### A. Access Control

A company wants employees to access only approved websites.

Example:

```text
Employee → Forward Proxy → YouTube

Proxy checks:
Is YouTube allowed?

YES → Forward request
NO  → Block request
```

### B. Content Filtering

A university may block:

- Gambling websites
- Malicious websites
- Unauthorized downloads
- Certain social media websites

The proxy checks the destination against configured policies.

### C. Caching

Suppose 100 students request the same software documentation.

Without caching:

```text
100 students → Internet server
```

With caching:

```text
100 students
      |
      v
 Forward Proxy
      |
      v
 Cached response
```

If the requested content is cached and still valid, the proxy can return it without contacting the external server.

This reduces:
- Network bandwidth.
- External requests.
- Response latency.

Note: Not all content can safely be cached. Personalized or sensitive responses usually require special cache rules.

### D. Authentication

A company may require employees to authenticate before accessing the internet.

```text
Employee → Proxy

Proxy: Enter credentials

Valid credentials → Allow
Invalid credentials → Deny
```

### E. Monitoring and Logging

Organizations can monitor:

- Which websites are accessed.
- How much bandwidth is consumed.
- Which requests are blocked.
- Potential security threats.

---

## 5. Types of Forward Proxy

There are several deployment styles.

| Type | Explanation |
|---|---|
| Explicit Proxy | Client is configured to use a specific proxy. |
| Transparent Proxy | Network infrastructure intercepts traffic without requiring explicit client proxy configuration. |
| Anonymous Proxy | Attempts to conceal the client's IP from destination servers. |
| High-Anonymity Proxy | Attempts to avoid identifying itself as a proxy to destinations. |

Let's understand the most important two.

**Explicit Proxy**

You manually configure your browser or operating system:

```text
Proxy IP: 192.168.1.100
Port: 8080
```

Now the browser sends supported requests through that proxy.

**Transparent Proxy**

You don't configure anything manually.

The network administrator redirects selected traffic through a proxy using network infrastructure.

---

## 6. How does HTTPS work with a Forward Proxy?

This is an important HLD and networking concept.

Suppose you access:

`https://example.com`

For a conventional HTTP proxy, your browser may establish a tunnel using the HTTP `CONNECT` method.

Example:

```http
CONNECT example.com:443 HTTP/1.1
Host: example.com:443
```

The proxy establishes a TCP connection to the destination and responds:

```http
HTTP/1.1 200 Connection Established
```

Now an encrypted TLS connection is established through the tunnel between your browser and the destination.

<AsyncImage query="HTTPS forward proxy CONNECT method TLS tunnel browser proxy destination server architecture diagram" aspectRatio="16:9" width="100%" fit="contain"/>

**Important distinction:**

- Without TLS inspection, the proxy can generally see connection metadata, but not the encrypted HTTPS content.
- With authorized TLS inspection, the proxy can terminate and re-establish TLS connections using a trusted organization certificate. This allows inspection of content but introduces privacy and security considerations.

---

## 7. Real-world Forward Proxy software

Some commonly used solutions:

<box gap={3}>
  <row align="center" gap={3}>
    <AsyncImage query="Squid proxy server software logo" aspectRatio="1:1" maxWidth="64px"/>
    <box flex="1" gap={1}>
      **<Entity value="Squid Proxy" category="software"/>**
      <text color="secondary" size="sm">Caching, access control and HTTP/HTTPS proxying.</text>
      <text size="xs" color="secondary"><Link url="https://www.squid-cache.org/" title="Official website"/></text>
    </box>
  </row>
  <divider color="subtle"/>
  <row align="center" gap={3}>
    <AsyncImage query="Tinyproxy software logo" aspectRatio="1:1" maxWidth="64px"/>
    <box flex="1" gap={1}>
      **<Entity value="Tinyproxy" category="software"/>**
      <text color="secondary" size="sm">Lightweight HTTP/HTTPS proxy.</text>
      <text size="xs" color="secondary"><Link url="https://tinyproxy.github.io/" title="Official website"/></text>
    </box>
  </row>
  <divider color="subtle"/>
  <row align="center" gap={3}>
    <AsyncImage query="Microsoft Windows Server logo" aspectRatio="1:1" maxWidth="64px"/>
    <box flex="1" gap={1}>
      **<Entity value="Microsoft Windows Server" category="software"/>**
      <text color="secondary" size="sm">Supports organizational proxy configurations and enterprise network policies through compatible infrastructure.</text>
      <text size="xs" color="secondary"><Link url="https://learn.microsoft.com/en-us/windows-server/" title="Microsoft documentation"/></text>
    </box>
  </row>
</box>

---

## 8. Interview questions

Try answering these before moving forward.

{@body const qs=[{q:"A university wants to block certain websites for students. Which component performs this function?",o:["Load Balancer","Forward Proxy","Database"],a:1,e:"A Forward Proxy can enforce destination access policies."},{q:"What does the CONNECT method do in a conventional HTTPS forward proxy?",o:["Deletes TLS encryption","Creates a tunnel to the destination","Changes the destination IP"],a:1,e:"CONNECT establishes a tunnel through which TLS traffic can pass."},{q:"If a forward proxy has a valid cached response, what can it do?",o:["Always contact the origin server","Return the cached response","Restart the client"],a:1,e:"A valid cache hit can avoid an external origin request."},{q:"Does a Forward Proxy guarantee complete anonymity?",o:["Yes, always","No","Only with HTTPS"],a:1,e:"The proxy can expose identifying information, and the proxy itself may log the client."}]}
{@body const [ans,setAns]=DIL.useState({})}
{@body const [done,setDone]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each qs as q,i}
    <box gap={2}>
      **Q{i+1}. {q.q}**
      <radio-group direction="col" value={ans[i]===undefined?"":String(ans[i])} onChange={v=>{setAns(p=>({...p,[i]:Number(v)}));setDone(false);}}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if done}
        <text size="sm" color={ans[i]===q.a?"success":"danger"}>{ans[i]===q.a?"Correct!":"Incorrect."} {q.e}</text>
      {/if}
    </box>
    {#if i!==qs.length-1}
      <divider color="subtle"/>
    {/if}
  {/each}
  <button block disabled={Object.keys(ans).length!==4} onClick={()=>setDone(true)}>Submit answers</button>
  {#if done}
    **Your score: {qs.filter((q,i)=>ans[i]===q.a).length}/4**
  {/if}
</box>

**Phase 2 key takeaway:**

A Forward Proxy represents clients when they communicate with external servers. Its primary responsibilities include access control, content filtering, caching, authentication and monitoring.

When you type **next**, we will move to **Phase 3: Reverse Proxy in Depth** — especially how Nginx handles incoming requests, routes traffic to backend servers, performs load balancing and handles SSL termination.

---

**User:**

next

---

**Assistant:**

# Phase 3: Reverse Proxy (In Depth)

<badge color="success">Starting Phase 3</badge>

Now we will study one of the most important components in High-Level Design: **Reverse Proxy**.

Reverse proxies are heavily used in production systems such as e-commerce websites, banking applications, social media platforms and microservices architectures.

By the end of this phase, you should understand:
- What a reverse proxy is and why we need it.
- How requests travel from clients to backend servers.
- How reverse proxies hide backend infrastructure.
- How Nginx works as a reverse proxy.
- Load balancing and SSL termination.
- Real-world architecture and interview scenarios.

## 1. What is a Reverse Proxy?

A **Reverse Proxy** is an intermediate server that sits in front of one or more backend servers and receives client requests on their behalf.

Unlike a Forward Proxy, which represents clients, a Reverse Proxy represents servers.

Let's understand with an e-commerce example.

Suppose you are building an e-commerce application like Amazon.

Your backend infrastructure contains:

| Backend server | Responsibility |
|---|---|
| Server 1 | User Service |
| Server 2 | Product Service |
| Server 3 | Payment Service |
| Server 4 | Order Service |

You have millions of users accessing your application.

Should every user directly communicate with individual backend servers?

No. We can put a Reverse Proxy in front of the backend servers.

<AsyncImage query="reverse proxy architecture diagram clients internet reverse proxy nginx multiple backend application servers" aspectRatio="16:9" width="100%" fit="contain"/>

The Reverse Proxy becomes the entry point for incoming client requests.

## 2. Why do we need a Reverse Proxy?

Imagine the following architecture without a Reverse Proxy.

<box border radius="lg" padding={3} gap={2}>
  **Without Reverse Proxy**
  <box background="rgba(59,130,246,0.08)" radius="md" padding={2} align="center">
    <icon name="users" size="xl"/>
    **Millions of clients**
  </box>
  <grid columns={2} gap={2}>
    <grid-item>
      <box align="center" gap={1}>
        <icon name="arrow-down"/>
        <box border radius="md" padding={2} width="100%" align="center">
          **User Server**
        </box>
      </box>
    </grid-item>
    <grid-item>
      <box align="center" gap={1}>
        <icon name="arrow-down"/>
        <box border radius="md" padding={2} width="100%" align="center">
          **Product Server**
        </box>
      </box>
    </grid-item>
    <grid-item>
      <box align="center" gap={1}>
        <icon name="arrow-down"/>
        <box border radius="md" padding={2} width="100%" align="center">
          **Payment Server**
        </box>
      </box>
    </grid-item>
    <grid-item>
      <box align="center" gap={1}>
        <icon name="arrow-down"/>
        <box border radius="md" padding={2} width="100%" align="center">
          **Order Server**
        </box>
      </box>
    </grid-item>
  </grid>
</box>

Problems:

1. Clients need to know about individual backend services.
2. Backend servers are directly exposed to incoming traffic.
3. Managing SSL certificates separately can become complicated.
4. Traffic distribution becomes harder.
5. Centralized routing and security policies are difficult to manage.

Now let's introduce a Reverse Proxy.

<box border radius="lg" padding={3} gap={2}>
  **With Reverse Proxy**
  <box background="rgba(59,130,246,0.08)" radius="md" padding={3} align="center">
    <icon name="users" size="xl"/>
    **Millions of clients**
  </box>
  <box align="center" gap={1}>
    <icon name="arrow-down" color="secondary"/>
    <text color="secondary" size="xs">HTTP / HTTPS requests</text>
  </box>
  <box border={{size:1,color:"#3B82F6"}} radius="md" padding={3} align="center">
    <icon name="server" size="2xl" color="#3B82F6"/>
    **Reverse Proxy (Nginx)**
    <badge color="info">Routing + SSL + Load Balancing</badge>
  </box>
  <box align="center">
    <icon name="arrow-down" color="secondary"/>
    <text color="secondary" size="xs">Internal network requests</text>
  </box>
  <grid columns={2} gap={2}>
    {#each ["User Service","Product Service","Payment Service","Order Service"] as s}
      <grid-item>
        <box border radius="md" padding={2} align="center">
          <icon name="server" color="secondary"/>
          **{s}**
        </box>
      </grid-item>
    {/each}
  </grid>
</box>

Now clients communicate with one public-facing entry point. The Reverse Proxy decides where each request should go.

## 3. Complete Reverse Proxy Request Flow

Let's take a practical example.

You open:

`https://www.amazon.com/products`

Assume the application has a Reverse Proxy running Nginx.

<AsyncImage query="nginx reverse proxy complete HTTP request response flow client proxy backend application server diagram" aspectRatio="16:9" width="100%" fit="contain"/>

Let's understand the flow.

**Step 1: Client sends a request**

Your browser sends:

```http
GET /products HTTP/1.1
Host: www.amazon.com
```

**Step 2: Reverse Proxy receives the request**

Nginx receives the request through its public-facing address.

For example:

```text
www.amazon.com
      |
      v
203.0.113.10
(Nginx Reverse Proxy)
```

**Step 3: Reverse Proxy examines the URL**

Nginx checks the requested path.

For example:

```text
/products  → Product Service
/users     → User Service
/payments  → Payment Service
/orders    → Order Service
```

This is called **request routing**.

**Step 4: Reverse Proxy forwards the request**

Nginx forwards `/products` to the Product Service.

```text
Nginx → 10.0.0.20:3000
```

**Step 5: Backend processes the request**

The Product Service fetches the product data from its database and generates a response.

**Step 6: Response returns to the client**

The backend response travels back through Nginx, which sends it to your browser.

The browser does not need to know the internal IP address of the Product Service.

## 4. Important concept: Backend Server Hiding

This is one of the major advantages of a Reverse Proxy.

Suppose your infrastructure contains:

```text
Public IP:
203.0.113.10

Internal backend servers:
10.0.0.20
10.0.0.21
10.0.0.22
```

The client communicates with:

```text
203.0.113.10
```

The backend servers are accessible only through the internal network and permitted infrastructure paths.

**Why is this useful?**

- Backend IP addresses don't need to be exposed publicly.
- You can change backend servers without changing the client-facing endpoint.
- You can enforce security policies at the entry point.

Important: A Reverse Proxy alone does not guarantee backend security. Firewall rules, private networking and access controls must prevent unauthorized direct access.

## 5. Major responsibilities of a Reverse Proxy

Now let's understand the most important responsibilities from an HLD perspective.

### A. Load Balancing

This is one of the most important uses of a Reverse Proxy.

Suppose your application receives 100,000 requests per second.

You have three backend servers running the same application.

If every request goes to Server 1, it may become overloaded.

Instead, the Reverse Proxy distributes requests across multiple servers.

<AsyncImage query="reverse proxy load balancing three backend servers round robin architecture diagram" aspectRatio="16:9" width="100%" fit="contain"/>

For example:

```text
             Clients
                |
                v
         Reverse Proxy
                |
       +--------+--------+
       |        |        |
       v        v        v
    Server 1 Server 2 Server 3
```

Suppose 9 requests arrive.

A Round Robin load balancer distributes them like this:

| Request | Destination |
|---|---|
| R1 | Server 1 |
| R2 | Server 2 |
| R3 | Server 3 |
| R4 | Server 1 |
| R5 | Server 2 |
| R6 | Server 3 |
| R7 | Server 1 |
| R8 | Server 2 |
| R9 | Server 3 |

Each server receives 3 requests.

**Other load-balancing algorithms:**

1. Round Robin – distributes requests sequentially.
2. Weighted Round Robin – distributes according to server capacity.
3. Least Connections – selects the server with the fewest active connections.
4. IP Hash – uses the client's IP to select a server consistently.

We will study these algorithms in more detail when we cover load balancing separately.

### B. SSL/TLS Termination

This is another very important concept.

First, understand the problem.

When users access your application through HTTPS, communication is encrypted using TLS.

Your backend servers could each handle TLS encryption and decryption, but managing certificates and TLS configuration across many servers can become complicated.

A Reverse Proxy can handle TLS at a central entry point.

<AsyncImage query="SSL TLS termination reverse proxy architecture HTTPS client HTTP backend servers diagram" aspectRatio="16:9" width="100%" fit="contain"/>

Example:

```text
Browser
   |
   | HTTPS (Encrypted)
   v
Nginx Reverse Proxy
   |
   | HTTP (Internal network)
   v
Backend Server
```

How does it work?

1. Browser establishes an HTTPS connection with Nginx.
2. Nginx decrypts the incoming request.
3. Nginx forwards the request to the backend.
4. Backend processes the request.
5. Nginx sends the response to the browser over HTTPS.

This process is called **SSL/TLS Termination**.

Important: HTTP between Nginx and the backend is not encrypted. In production systems, you can also use HTTPS between the proxy and backend for end-to-end encryption across network segments.

### C. Caching

A Reverse Proxy can cache frequently requested responses.

Imagine 10,000 users request the same product page.

Without caching:

```text
10,000 requests
       |
       v
 Reverse Proxy
       |
       v
 Product Backend
       |
       v
    Database
```

With caching:

```text
10,000 requests
       |
       v
 Reverse Proxy
       |
       v
   Cache Check
       |
    +--+--+
    |     |
   HIT   MISS
    |     |
    v     v
 Client  Backend
```

- Cache HIT: Return the cached response.
- Cache MISS: Forward the request to the backend and potentially cache its response.

Benefits:

- Reduces backend workload.
- Reduces database queries.
- Improves response time.
- Reduces infrastructure costs.

### D. Compression

Suppose your backend generates a 2 MB JSON response.

The Reverse Proxy can compress it before sending it to the client.

```text
Backend response: 2 MB
        |
        v
Reverse Proxy
        |
        v
Compressed response: 400 KB
        |
        v
      Client
```

These numbers are illustrative; actual compression depends on the response content.

Common compression algorithms include:

- Gzip
- Brotli

This reduces bandwidth consumption and can improve page-loading performance.

### E. Security and Request Filtering

A Reverse Proxy can act as an additional security layer.

It can:

- Restrict allowed HTTP methods.
- Apply request size limits.
- Block unwanted IP addresses.
- Enforce TLS.
- Apply basic request filtering.
- Integrate with a Web Application Firewall (WAF).

For example:

```text
Client sends request
       |
       v
Reverse Proxy
       |
       v
Check request
       |
  +----+----+
  |         |
Valid      Invalid
  |         |
  v         v
Backend    Reject
```

A dedicated WAF can provide more sophisticated protection against attacks such as SQL injection and cross-site scripting.

## 6. How does a Reverse Proxy know which backend to choose?

This is called **Path-Based Routing**.

Suppose your application has the following endpoints:

| Incoming URL | Backend |
|---|---|
| `/users` | User Service |
| `/products` | Product Service |
| `/orders` | Order Service |
| `/payments` | Payment Service |

The Reverse Proxy examines the incoming request URL and forwards it to the appropriate backend.

<AsyncImage query="nginx path based routing reverse proxy microservices users products orders payments architecture diagram" aspectRatio="16:9" width="100%" fit="contain"/>

For example:

```text
https://example.com/users
        |
        v
   Reverse Proxy
        |
        v
    User Service
```

Another example:

```text
https://example.com/products
        |
        v
   Reverse Proxy
        |
        v
   Product Service
```

You can also route using hostnames:

```text
api.example.com     → API Service
admin.example.com   → Admin Service
shop.example.com    → Shopping Service
```

This is called **Host-Based Routing**.

## 7. Health Checks and Failure Handling

Imagine you have three backend servers.

```text
Server 1 → Healthy
Server 2 → Down
Server 3 → Healthy
```

What happens if the Reverse Proxy forwards requests to Server 2?

Users will experience failures.

To avoid this, load-balancing infrastructure can perform health checks.

<box border radius="lg" padding={3} gap={3}>
  **Backend health status**
  <row align="center" justify="between">
    **Server 1**
    <badge color="success">Healthy</badge>
  </row>
  <row align="center" justify="between">
    **Server 2**
    <badge color="danger">Unhealthy</badge>
  </row>
  <row align="center" justify="between">
    **Server 3**
    <badge color="success">Healthy</badge>
  </row>
  <divider color="subtle"/>
  <text color="secondary" size="xs">Traffic is directed only to healthy servers, according to the configured health-check and failover policy.</text>
</box>

For example, a health-check endpoint might be:

```http
GET /health
```

Expected response:

```http
HTTP/1.1 200 OK
```

If a server repeatedly fails health checks, the load balancer can stop sending it new requests.

When it becomes healthy again, it can be added back to the available backend pool.

Note: Nginx Open Source has passive upstream failure handling; active health checks are available through Nginx Plus or other load-balancing solutions.

## 8. Real-world software used for Reverse Proxy

<box gap={3}>
  <row align="center" gap={3}>
    <AsyncImage query="NGINX logo" aspectRatio="1:1" maxWidth="64px"/>
    <box flex="1" gap={1}>
      **<Entity value="Nginx" category="software"/>**
      <text color="secondary" size="sm">Reverse proxy, load balancing, caching and TLS termination.</text>
      <Link url="https://nginx.org/" title="Official website"/>
    </box>
  </row>
  <divider color="subtle"/>
  <row align="center" gap={3}>
    <AsyncImage query="HAProxy logo" aspectRatio="1:1" maxWidth="64px"/>
    <box flex="1" gap={1}>
      **<Entity value="HAProxy" category="software"/>**
      <text color="secondary" size="sm">High-performance TCP and HTTP load balancing and proxying.</text>
      <Link url="https://www.haproxy.org/" title="Official website"/>
    </box>
  </row>
  <divider color="subtle"/>
  <row align="center" gap={3}>
    <AsyncImage query="Traefik proxy logo" aspectRatio="1:1" maxWidth="64px"/>
    <box flex="1" gap={1}>
      **<Entity value="Traefik" category="software"/>**
      <text color="secondary" size="sm">Reverse proxy and dynamic routing, commonly used with Docker and Kubernetes.</text>
      <Link url="https://traefik.io/traefik/" title="Official website"/>
    </box>
  </row>
</box>

## 9. Nginx Reverse Proxy Configuration (Basic Example)

Let's see how Nginx actually performs reverse proxying.

Suppose:
- Nginx runs on port `80`.
- Your Node.js application runs on port `3000`.
- Users access your application through Nginx.

Basic configuration:

```nginx
server {
    listen 80;

    server_name example.com;

    location / {
        proxy_pass http://localhost:3000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

Let's understand the important directives:

| Directive | Purpose |
|---|---|
| `listen 80` | Nginx listens on port 80. |
| `server_name` | Specifies the domain name. |
| `location /` | Matches incoming URL paths. |
| `proxy_pass` | Forwards requests to the backend. |
| `proxy_set_header Host` | Passes the original host header. |
| `X-Real-IP` | Passes the client IP observed by Nginx. |
| `X-Forwarded-For` | Maintains the forwarded client IP chain. |

The most important line is:

```nginx
proxy_pass http://localhost:3000;
```

It tells Nginx where to forward incoming requests.

We will implement and test this configuration practically in Phase 6.

## 10. Important HLD consideration: Is Reverse Proxy a Single Point of Failure?

Imagine you have 10 backend servers, but only one Reverse Proxy.

What happens if that Reverse Proxy crashes?

<AsyncImage query="single point of failure reverse proxy multiple backend servers architecture diagram" aspectRatio="16:9" width="100%" fit="contain"/>

Your backend servers may all be healthy, but users cannot reach them through the failed entry point.

This is called a **Single Point of Failure (SPOF)**.

Solution: Deploy multiple Reverse Proxy instances.

<AsyncImage query="high availability architecture multiple reverse proxy instances redundant load balancer multiple backend servers diagram" aspectRatio="16:9" width="100%" fit="contain"/>

For example:

```text
             Clients
                |
                v
        External Load Balancer
                |
          +-----+-----+
          |           |
          v           v
       Nginx 1     Nginx 2
          |           |
          +-----+-----+
                |
         Backend Servers
```

Now, if Nginx 1 fails, traffic can be directed to Nginx 2.

This improves availability.

---

# 11. Test Your Understanding

These are HLD and interview-oriented questions.

{@body const qs=[{q:"Which component sits in front of backend servers?",o:["Forward Proxy","Reverse Proxy","DNS Resolver"],a:1,e:"A Reverse Proxy receives requests on behalf of backend servers."},{q:"Which technique distributes incoming requests across three backend servers?",o:["SSL Termination","Load Balancing","Caching"],a:1,e:"Load balancing distributes requests across available backend servers."},{q:"What is SSL/TLS termination?",o:["Deleting HTTPS","Handling TLS encryption and decryption at the proxy","Stopping the backend server"],a:1,e:"The proxy terminates the client's TLS connection and handles encryption/decryption."},{q:"What happens when a Reverse Proxy detects an unhealthy backend?",o:["It must continue sending requests there","It can stop sending new requests to that backend","It deletes all other servers"],a:1,e:"Health-aware load balancing can remove unhealthy servers from the available pool."},{q:"What is a Single Point of Failure in a Reverse Proxy architecture?",o:["One proxy instance whose failure makes the application inaccessible","Multiple backend servers","A cached response"],a:0,e:"A single entry-point proxy can become a SPOF unless redundancy is implemented."}]}
{@body const [answers,setAnswers]=DIL.useState({})}
{@body const [submitted,setSubmitted]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each qs as q,i}
    <box gap={2}>
      **Q{i+1}. {q.q}**
      <radio-group direction="col" value={answers[i]===undefined?"":String(answers[i])} onChange={v=>{setAnswers(p=>({...p,[i]:Number(v)}));setSubmitted(false);}}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if submitted}
        <box background="surface-secondary" radius="md" padding={2}>
          <text color={answers[i]===q.a?"success":"danger"} weight="semibold" size="sm">{answers[i]===q.a?"Correct!":"Incorrect!"}</text>
          <text size="sm">{q.e}</text>
        </box>
      {/if}
    </box>
    {#if i!==4}
      <divider color="subtle"/>
    {/if}
  {/each}
  <button block disabled={Object.keys(answers).length!==5} onClick={()=>setSubmitted(true)}>Submit answers</button>
  {#if submitted}
    <title size="xl" color="success" tabularNums>{qs.filter((q,i)=>answers[i]===q.a).length}/5</title>
    **Your score**
  {/if}
</box>

## Phase 3: Final revision

Remember these six responsibilities of a Reverse Proxy:

| Responsibility | Meaning |
|---|---|
| Load Balancing | Distributes traffic |
| SSL Termination | Handles TLS connections |
| Caching | Stores frequently requested responses |
| Routing | Selects the appropriate backend |
| Security | Filters and controls requests |
| Health Checks | Avoids unhealthy backends |

**One important HLD distinction:**

A Reverse Proxy and an API Gateway are related but not identical.

An API Gateway typically provides additional API-specific capabilities such as authentication, authorization, quotas, rate limiting and API versioning. It can itself be implemented using reverse-proxy technology.

---

When you type **next**, we will start:

**Phase 4: Forward Proxy vs Reverse Proxy — Complete Comparison**

We will compare their architecture, request flow, IP visibility, security, caching, use cases and real-world examples, including interview questions.

---

**User:**

next

---

**Assistant:**

# Phase 4: Forward Proxy vs Reverse Proxy (Complete Comparison)

In this phase, we will connect everything we have learned so far and understand the differences from an HLD and interview perspective.

## 1. First, understand the fundamental difference

The biggest difference is **whose behalf the proxy represents**.

<grid columns={2} gap={3}>
  <grid-item>
    <box border radius="lg" padding={2} gap={2}>
      <AsyncImage query="forward proxy network architecture client forward proxy internet server diagram" aspectRatio="5:4" width="100%" fit="contain"/>
      **Forward Proxy**
      <badge color="info">Client side</badge>
      Represents the client when accessing external servers.
    </box>
  </grid-item>
  <grid-item>
    <box border radius="lg" padding={2} gap={2}>
      <AsyncImage query="reverse proxy network architecture internet client reverse proxy backend servers diagram" aspectRatio="5:4" width="100%" fit="contain"/>
      **Reverse Proxy**
      <badge color="success">Server side</badge>
      Represents backend servers when receiving client requests.
    </box>
  </grid-item>
</grid>

Remember:

- Forward Proxy = Client → Proxy → Internet.
- Reverse Proxy = Internet → Proxy → Backend Servers.

## 2. Architecture comparison

### Forward Proxy architecture

Imagine a university network.

```text
 Student 1 ----\
 Student 2 -----\
 Student 3 ------> Forward Proxy ----> Internet
 Student 4 -----/
 Student 5 ----/
```

The university controls outgoing traffic.

The external destination generally sees the proxy's public-facing IP rather than each student's private IP.

### Reverse Proxy architecture

Imagine an e-commerce application.

```text
                    Client 1
                       |
                    Client 2
                       |
                    Client 3
                       |
                       v
                Reverse Proxy
                       |
          +------------+------------+
          |            |            |
          v            v            v
       User         Product       Order
       Server       Server        Server
```

The Reverse Proxy controls incoming traffic.

Clients communicate with the proxy rather than directly with the backend servers.

## 3. Complete comparison table

This table is particularly important for interviews.

| Feature | Forward Proxy | Reverse Proxy |
|---|---|---|
| Position | In front of clients | In front of servers |
| Represents | Clients | Servers |
| Main direction | Outgoing requests | Incoming requests |
| Primary purpose | Client access control and privacy | Server protection and traffic management |
| Client awareness | Usually configured or transparently intercepted | Usually unaware of backend proxy |
| Server awareness | Destination sees proxy connection | Backend receives proxied request |
| IP visibility | Can hide client IP | Can hide backend IP |
| Load balancing | Not its primary role | Commonly used |
| SSL termination | Possible, including TLS inspection | Commonly used |
| Caching | Possible | Commonly used |
| Access control | Controls client internet access | Controls access to backend resources |
| Examples | Squid, Tinyproxy | Nginx, HAProxy, Traefik |

Note: Some products can perform both forward and reverse proxy functions. These are functional distinctions, not absolute software limitations.

## 4. IP address visibility: Important interview concept

Let's understand this with a practical example.

Suppose:

```text
Client IP:          192.168.1.10
Forward Proxy IP:   203.0.113.10
Reverse Proxy IP:   203.0.113.20
Backend IP:         10.0.0.20
```

### Forward Proxy

```text
Client
192.168.1.10
     |
     v
Forward Proxy
203.0.113.10
     |
     v
External Server
```

The external server sees the Forward Proxy's source IP at the network connection level.

### Reverse Proxy

```text
Client
     |
     v
Reverse Proxy
203.0.113.20
     |
     v
Backend
10.0.0.20
```

The backend server sees the Reverse Proxy's IP as the network connection source.

However, the Reverse Proxy can forward the original client IP through HTTP headers such as:

```http
X-Real-IP: 192.168.1.10
X-Forwarded-For: 192.168.1.10
```

**Important:** These headers must be trusted only when supplied by trusted proxy infrastructure. Otherwise, clients can forge them.

## 5. Real-world scenarios: Identify the proxy

Let's see whether you can identify the correct proxy in practical situations.

<box border radius="lg" padding={3} gap={3}>
  **Scenario 1: University Network**

  The university wants to block students from visiting certain websites.

  <badge color="info">Forward Proxy</badge>
  <divider color="subtle"/>
  **Scenario 2: E-commerce Website**

  An e-commerce company has 10 backend servers and wants to distribute incoming requests.

  <badge color="success">Reverse Proxy</badge>
  <divider color="subtle"/>
  **Scenario 3: Company Employees**

  A company wants to monitor which external websites its employees access.

  <badge color="info">Forward Proxy</badge>
  <divider color="subtle"/>
  **Scenario 4: Microservices Architecture**

  A company wants requests to `/users` to reach User Service and `/orders` to reach Order Service.

  <badge color="success">Reverse Proxy</badge>
  <divider color="subtle"/>
  **Scenario 5: Backend Protection**

  A company doesn't want its backend application servers directly exposed to the public internet.

  <badge color="success">Reverse Proxy</badge>
</box>

## 6. Can we use Forward Proxy and Reverse Proxy together?

Yes! This is an interesting HLD concept.

Imagine a company where employees access an external application through a company Forward Proxy, and that external application uses a Reverse Proxy in front of its backend servers.

<AsyncImage query="forward proxy and reverse proxy together architecture diagram client corporate forward proxy internet reverse proxy backend servers" aspectRatio="16:9" width="100%" fit="contain"/>

The communication path:

```text
Employee Laptop
      |
      v
Forward Proxy
      |
      v
    Internet
      |
      v
Reverse Proxy
      |
      v
Backend Servers
```

Let's understand:

1. Employee sends a request.
2. Company Forward Proxy checks the outgoing request.
3. Forward Proxy sends it to the external application.
4. External application's Reverse Proxy receives it.
5. Reverse Proxy routes it to the correct backend.
6. Response travels back through the same network path.

This shows that both proxies can exist in the same communication flow while serving different purposes.

## 7. Important distinction: Proxy vs Load Balancer vs API Gateway

These three terms are often confused in HLD interviews.

| Component | Main responsibility |
|---|---|
| Forward Proxy | Represents and controls client requests |
| Reverse Proxy | Represents backend servers and manages incoming requests |
| Load Balancer | Distributes traffic across multiple servers |
| API Gateway | Manages API requests and API-specific policies |

One important relationship:

A Reverse Proxy can perform load balancing, and an API Gateway can use reverse-proxy functionality internally.

They are not necessarily four separate physical servers.

---

## 8. Interview questions

Try these questions without looking at the previous explanations.

{@body const qs=[{q:"Which proxy represents clients when they access external websites?",o:["Reverse Proxy","Forward Proxy","Load Balancer"],a:1,e:"Forward Proxy operates on behalf of clients."},{q:"Which proxy commonly hides backend servers from direct public access?",o:["Forward Proxy","Reverse Proxy","DNS"],a:1,e:"Reverse Proxy sits in front of backend servers."},{q:"Can Forward Proxy and Reverse Proxy be used in the same communication flow?",o:["Yes","No","Only with UDP"],a:0,e:"The client-side Forward Proxy and destination-side Reverse Proxy serve different roles."},{q:"Which component primarily distributes incoming traffic across backend servers?",o:["Forward Proxy","Load Balancer","DNS Cache"],a:1,e:"Load balancing distributes requests across multiple backend instances."},{q:"An employee accesses the internet through a company proxy. Which IP will the destination generally see at the network connection level?",o:["Employee's private IP","Forward Proxy's public IP","Database IP"],a:1,e:"The destination generally sees the proxy's outgoing connection IP."},{q:"Which component typically provides API authentication, rate limiting and API version management?",o:["API Gateway","Forward Proxy only","Database Proxy"],a:0,e:"These are common API Gateway capabilities."}]}
{@body const [answers,setAnswers]=DIL.useState({})}
{@body const [submitted,setSubmitted]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each qs as q,i}
    <box gap={2}>
      **Q{i+1}. {q.q}**
      <radio-group direction="col" value={answers[i]===undefined?"":String(answers[i])} onChange={v=>{setAnswers(p=>({...p,[i]:Number(v)}));setSubmitted(false);}}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if submitted}
        <box background="surface-secondary" radius="md" padding={2}>
          <text color={answers[i]===q.a?"success":"danger"} weight="semibold" size="sm">{answers[i]===q.a?"Correct":"Incorrect – "+q.o[q.a]}</text>
          <text size="sm">{q.e}</text>
        </box>
      {/if}
    </box>
    {#if i!==5}
      <divider color="subtle"/>
    {/if}
  {/each}
  <button block disabled={Object.keys(answers).length!==6} onClick={()=>setSubmitted(true)}>Submit answers</button>
  {#if submitted}
    <title size="2xl" color="success" tabularNums>{qs.filter((q,i)=>answers[i]===q.a).length}/6</title>
    **Your score**
  {/if}
</box>

---

## 9. Phase 4 revision notes

Remember these four points:

1. Forward Proxy → Protects and controls clients' outgoing access.
2. Reverse Proxy → Manages incoming requests to backend servers.
3. Load Balancer → Distributes traffic across backend instances.
4. API Gateway → Provides centralized API management and policies.

## What comes next?

<box border radius="lg" padding={3} gap={2}>
  <badge color="success">Phase 5</badge>
  **Reverse Proxy in Distributed Systems**

  We will study how Reverse Proxies fit into large-scale HLD architectures.

  Topics:
  1. Nginx vs HAProxy vs API Gateway.
  2. Reverse Proxy vs CDN.
  3. Reverse Proxy in microservices.
  4. Multiple Reverse Proxy instances.
  5. Connection pooling and keep-alive.
  6. Scaling and high availability.
  7. Where to place Reverse Proxy in a complete HLD architecture.
</box>

Type **next** when you're ready.

---

**User:**

next

---

**Assistant:**

# Phase 5: Reverse Proxy in Distributed Systems

<badge color="success">Advanced HLD</badge>

So far, we have learned how a Reverse Proxy works with individual backend servers.

Now let's move to a real-world distributed system where:
- Millions of users send requests.
- Multiple application instances run simultaneously.
- Different microservices handle different responsibilities.
- Traffic needs to be distributed.
- The system must remain available even when servers fail.

This is where Reverse Proxies become extremely important.

## 1. Where does a Reverse Proxy fit in a large-scale architecture?

Imagine we are designing an e-commerce application like Amazon.

Assumptions:

| Parameter | Value |
|---|---:|
| Daily Active Users | 10 million |
| Requests per day | 500 million |
| Peak traffic | 20,000 requests/sec |
| Application services | 5 |
| Instances per service | 3 |

Our architecture might look like this:

<AsyncImage query="large scale distributed ecommerce system architecture CDN DNS load balancer Nginx reverse proxy API gateway microservices database diagram" aspectRatio="16:9" width="100%" fit="contain"/>

Let's understand each layer.

```text
              USERS
                |
                v
               DNS
                |
                v
               CDN
                |
                v
        External Load Balancer
                |
                v
          Reverse Proxy
                |
                v
           API Gateway
                |
       +--------+--------+
       |        |        |
       v        v        v
     User    Product    Order
    Service  Service   Service
       |        |        |
       v        v        v
     Database  Database  Database
```

This is an illustrative architecture. A production system may combine or rearrange several of these layers.

### Understand the responsibilities

| Component | Responsibility |
|---|---|
| DNS | Resolves domain names to IP addresses |
| CDN | Serves cached content from edge locations |
| External Load Balancer | Distributes incoming traffic |
| Reverse Proxy | Routes and forwards requests |
| API Gateway | Applies API-specific policies |
| Microservices | Execute business logic |
| Database | Stores application data |

**Important:** You do not always need a separate Reverse Proxy and API Gateway. An API Gateway often already performs reverse-proxy functions.

---

## 2. Nginx vs HAProxy vs API Gateway

These three are commonly discussed in system design interviews.

<box gap={3}>
  <row align="center" gap={3}>
    <AsyncImage query="NGINX software logo" aspectRatio="1:1" maxWidth="76px"/>
    <box flex="1" gap={1}>
      **1. <Entity value="Nginx" category="software"/>**
      <text color="secondary" size="sm">Web server, reverse proxy, HTTP load balancer and caching.</text>
      <text size="xs"><Link url="https://nginx.org/en/docs/" title="Documentation"/></text>
    </box>
  </row>
  <divider color="subtle"/>
  <row align="center" gap={3}>
    <AsyncImage query="HAProxy logo" aspectRatio="1:1" maxWidth="76px"/>
    <box flex="1" gap={1}>
      **2. <Entity value="HAProxy" category="software"/>**
      <text color="secondary" size="sm">Specialized high-performance TCP/HTTP proxy and load balancer.</text>
      <text size="xs"><Link url="https://docs.haproxy.org/" title="Documentation"/></text>
    </box>
  </row>
  <divider color="subtle"/>
  <row align="center" gap={3}>
    <AsyncImage query="Kong API Gateway logo" aspectRatio="1:1" maxWidth="76px"/>
    <box flex="1" gap={1}>
      **3. <Entity value="Kong Gateway" category="software"/>**
      <text color="secondary" size="sm">API gateway with plugins for authentication, rate limiting and traffic management.</text>
      <text size="xs"><Link url="https://docs.konghq.com/gateway/latest/" title="Documentation"/></text>
    </box>
  </row>
</box>

### Comparison

| Feature | Nginx | HAProxy | API Gateway |
|---|---|---|---|
| Reverse proxy | Yes | Yes | Usually |
| Load balancing | Yes | Yes | Often |
| HTTP routing | Yes | Yes | Yes |
| TCP proxying | Yes | Yes | Product-dependent |
| API authentication | Basic/integrated options | ACL-based options | Common feature |
| Rate limiting | Available | Available | Common feature |
| API versioning | Configuration-dependent | Configuration-dependent | Common feature |
| API management | Limited | Limited | Primary purpose |

**Interview takeaway:**

- Nginx: Commonly used for web traffic handling and reverse proxying.
- HAProxy: Particularly well-known for load balancing and proxying.
- API Gateway: Used for centralized API management.

---

## 3. Reverse Proxy vs CDN

This is a very important distinction in HLD.

First, understand what a CDN is.

A **Content Delivery Network (CDN)** is a geographically distributed network of servers that delivers content to users from locations closer to them.

Example: Suppose your application server is in Mumbai, but a user is in Delhi.

Without CDN:

```text
Delhi User
    |
    v
Mumbai Server
    |
    v
Response
```

With CDN:

```text
Delhi User
    |
    v
Nearby CDN Edge
    |
    v
Cached Content
```

The CDN can serve cached content without contacting the origin server.

<AsyncImage query="content delivery network CDN edge servers user origin server architecture diagram" aspectRatio="16:9" width="100%" fit="contain"/>

### Comparison

| Feature | Reverse Proxy | CDN |
|---|---|---|
| Main purpose | Manage incoming server requests | Deliver content efficiently |
| Location | Usually near origin infrastructure | Distributed globally |
| Caching | Supported | Core capability |
| Load balancing | Common | Often supported |
| Dynamic requests | Commonly handled | Can be forwarded to origin |
| Static content | Can serve it | Particularly effective |

### Can we use both together?

Absolutely.

```text
Users
  |
  v
CDN
  |
  v
Load Balancer
  |
  v
Reverse Proxy
  |
  v
Backend Servers
```

Example:

- CDN serves product images and CSS.
- Reverse Proxy forwards API requests.
- Backend services process business logic.

**Remember:** A CDN can itself use reverse proxies internally. They are not mutually exclusive technologies.

---

## 4. Reverse Proxy in Microservices Architecture

Now let's understand one of the most important applications.

Suppose we have a food delivery application.

It contains these microservices:

1. User Service
2. Restaurant Service
3. Order Service
4. Payment Service
5. Delivery Service

Each service has its own application instances.

Without centralized routing, clients would need to know the address of every service.

That creates complexity.

Instead, we introduce a Reverse Proxy or API Gateway.

<AsyncImage query="microservices architecture API gateway reverse proxy user restaurant order payment delivery services diagram" aspectRatio="16:9" width="100%" fit="contain"/>

Example routing:

| Request | Destination |
|---|---|
| `/api/users` | User Service |
| `/api/restaurants` | Restaurant Service |
| `/api/orders` | Order Service |
| `/api/payments` | Payment Service |
| `/api/delivery` | Delivery Service |

The client only needs one public-facing entry point.

### What happens if Order Service has 3 instances?

```text
              API Gateway
                   |
                   v
             Order Service
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Order 1  Order 2  Order 3
```

The gateway or its underlying load-balancing layer can distribute traffic across these instances.

This makes scaling individual services easier.

---

## 5. Multiple Reverse Proxies: Why do we need them?

Suppose your application receives 100,000 requests per second.

Can one Reverse Proxy handle everything?

It depends on hardware, configuration, connection patterns and workload. We should not assume a single instance will always be sufficient.

We can deploy multiple Reverse Proxy instances.

<AsyncImage query="high availability multiple Nginx reverse proxy instances behind external load balancer architecture diagram" aspectRatio="16:9" width="100%" fit="contain"/>

Architecture:

```text
              Users
                |
                v
       External Load Balancer
                |
          +-----+-----+
          |           |
          v           v
       Nginx 1     Nginx 2
          |           |
          +-----+-----+
                |
                v
         Backend Services
```

Benefits:

- High availability.
- Horizontal scaling.
- Better traffic distribution.
- Reduced single-point-of-failure risk.

### What is Horizontal Scaling?

Horizontal scaling means adding more machines or instances to handle additional traffic.

For example:

```text
Initially:

       Reverse Proxy
              |
          Backend 1
```

After horizontal scaling:

```text
       Load Balancer
              |
       +------+------+
       |             |
       v             v
    Proxy 1        Proxy 2
       |             |
       +------+------+
              |
         Backend Pool
```

Instead of increasing the power of one server, we add more servers.

---

## 6. Connection Pooling and Keep-Alive

This is an advanced but important topic.

Suppose 10,000 users send requests to your application.

If Nginx establishes a completely new TCP connection with the backend for every request, it can create unnecessary connection overhead.

A Reverse Proxy can reuse backend connections through HTTP Keep-Alive.

### Without connection reuse

```text
Request 1 → New TCP connection → Backend
Request 2 → New TCP connection → Backend
Request 3 → New TCP connection → Backend
```

### With connection reuse

```text
Reverse Proxy
      |
      | Persistent connection
      |
      v
Backend Server

Request 1 ──────>
Request 2 ──────>
Request 3 ──────>
```

Benefits:

- Reduces TCP handshake overhead.
- Reduces connection establishment costs.
- Improves resource utilization.
- Can improve response latency.

Important Nginx detail: Client-side Keep-Alive and upstream Keep-Alive are different configurations. Nginx must be configured appropriately to reuse upstream connections.

---

## 7. What happens if the Reverse Proxy fails?

Let's consider a failure scenario.

You have two Reverse Proxy instances:

```text
Nginx 1 → DOWN
Nginx 2 → HEALTHY
```

If an external load balancer detects that Nginx 1 is unhealthy, it can send new traffic to Nginx 2.

This is called **Failover**.

But what if both Reverse Proxies fail?

The application may become inaccessible.

Therefore, production architectures also need:

- Multiple proxy instances.
- Health monitoring.
- Redundant external load balancers.
- Capacity planning.
- Failure detection and recovery mechanisms.

---

## 8. Important distinction: Reverse Proxy vs Service Mesh

You may encounter another technology in advanced distributed systems: Service Mesh.

Examples include:

- <Entity value="Istio" category="software"/> 
- <Entity value="Linkerd" category="software"/>

A Service Mesh manages communication between services, often using sidecar proxies or node-level data-plane proxies.

<AsyncImage query="service mesh architecture sidecar proxies microservices control plane diagram Istio" aspectRatio="16:9" width="100%" fit="contain"/>

Compare:

| Reverse Proxy | Service Mesh |
|---|---|
| Commonly manages client-to-service traffic | Manages service-to-service communication |
| Centralized entry point is common | Distributed proxy infrastructure |
| Routes external requests | Handles internal service communication policies |
| Can perform TLS termination | Can provide mutual TLS between services |

A Service Mesh may also include an ingress gateway for external traffic.

---

# 9. Complete HLD Architecture: Putting Everything Together

Let's combine the concepts.

Suppose we are designing a large-scale e-commerce platform.

<AsyncImage query="complete enterprise ecommerce high level system architecture users DNS CDN WAF load balancer API gateway reverse proxy microservices Redis Kafka databases diagram" aspectRatio="16:9" width="100%" fit="contain"/>

The request flow:

1. User accesses the application.
2. DNS resolves the domain.
3. CDN serves cached static content where possible.
4. WAF filters malicious traffic.
5. Load Balancer distributes incoming traffic.
6. Reverse Proxy handles routing and forwards requests.
7. API Gateway applies API-level policies.
8. Microservices execute business logic.
9. Redis provides caching.
10. Databases persist application data.
11. Kafka supports asynchronous communication between services.

This is a conceptual architecture; individual components can be combined depending on system requirements.

---

# 10. Test your understanding

{@body const qs=[{q:"Which technology is primarily designed to distribute HTTP/TCP traffic across backend servers?",o:["HAProxy","MongoDB","Kafka"],a:0,e:"HAProxy is a specialized proxy and load-balancing solution."},{q:"What is the primary purpose of a CDN?",o:["Store relational data","Deliver content from geographically distributed edge locations","Authenticate database users"],a:1,e:"CDNs improve content delivery through distributed edge infrastructure."},{q:"Why use multiple Reverse Proxy instances?",o:["To eliminate databases","For high availability and horizontal scaling","To remove DNS"],a:1,e:"Multiple instances reduce dependency on a single proxy and increase capacity."},{q:"What does HTTP Keep-Alive help achieve?",o:["Reuse connections","Delete HTTP headers","Encrypt database data"],a:0,e:"Persistent connections reduce repeated connection establishment overhead."},{q:"Which technology commonly manages service-to-service communication in microservices?",o:["Service Mesh","Forward Proxy only","DNS only"],a:0,e:"A Service Mesh manages internal service communication policies and traffic."},{q:"Where is a CDN generally positioned in a large-scale web architecture?",o:["Near users, at distributed edge locations","Inside every database","Only behind the database"],a:0,e:"CDN edge locations are distributed geographically close to users."}]}
{@body const [ans,setAns]=DIL.useState({})}
{@body const [done,setDone]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each qs as q,i}
    <box gap={2}>
      **Q{i+1}. {q.q}**
      <radio-group direction="col" value={ans[i]===undefined?"":String(ans[i])} onChange={v=>{setAns(p=>({...p,[i]:Number(v)}));setDone(false);}}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if done}
        <box background="surface-secondary" radius="md" padding={2}>
          <text color={ans[i]===q.a?"success":"danger"} weight="semibold" size="sm">{ans[i]===q.a?"Correct!":"Incorrect!"}</text>
          <text size="sm">{q.e}</text>
        </box>
      {/if}
    </box>
    {#if i!==5}
      <divider color="subtle"/>
    {/if}
  {/each}
  <button block disabled={Object.keys(ans).length!==6} onClick={()=>setDone(true)}>Submit answers</button>
  {#if done}
    <title size="2xl" color="success">{qs.filter((q,i)=>ans[i]===q.a).length}/6</title>
    **Your score**
  {/if}
</box>

---

## Phase 5 Revision

You should now understand these concepts:

| Topic | Key takeaway |
|---|---|
| Nginx | Reverse proxy and web server |
| HAProxy | Load balancing and proxying |
| API Gateway | API management |
| CDN | Distributed content delivery |
| Microservices | Routes requests to individual services |
| Horizontal scaling | Adds more proxy instances |
| Keep-Alive | Reuses connections |
| Failover | Moves traffic away from failed instances |
| Service Mesh | Manages internal service communication |

**Next: Phase 6 – Practical Implementation using Nginx**

We will perform hands-on practice:

1. Install Nginx on Ubuntu.
2. Run a backend Node.js application.
3. Configure Nginx as a Reverse Proxy.
4. Forward requests from port 80 to port 3000.
5. Configure multiple backend servers.
6. Implement Round Robin load balancing.
7. Test what happens when a backend server fails.

Type **next** when you are ready for practical implementation.

---

**User:**

next

---

**Assistant:**

# Phase 6: Practical Implementation – Nginx Reverse Proxy

<badge color="success">Hands-on Practice</badge>

Today we will implement a real Reverse Proxy using **Nginx on Ubuntu**.

We will not just memorize commands. We will understand what happens internally when Nginx receives a request and forwards it to a backend application.

## 1. What are we going to build?

Suppose we have a Node.js application running on port `3000`.

We want users to access it through Nginx on port `80`.

<box border radius="lg" padding={3} gap={3}>
  **Our target architecture**
  <box background="rgba(59,130,246,0.08)" radius="md" padding={3} align="center">
    <icon name="laptop" size="2xl"/>
    **Client / Browser**
    <text color="secondary" size="xs">http://YOUR_SERVER_IP</text>
  </box>
  <box align="center" gap={1}>
    <icon name="arrow-down"/>
    <text color="secondary" size="xs">HTTP request – Port 80</text>
  </box>
  <box border={{size:1,color:"#3B82F6"}} radius="md" padding={3} align="center">
    <icon name="server" size="2xl" color="#3B82F6"/>
    **Nginx Reverse Proxy**
    <badge color="info">Port 80</badge>
  </box>
  <box align="center" gap={1}>
    <icon name="arrow-down"/>
    <text color="secondary" size="xs">proxy_pass</text>
  </box>
  <box background="rgba(34,197,94,0.08)" radius="md" padding={3} align="center">
    <icon name="code" size="2xl"/>
    **Node.js Backend**
    <badge color="success">Port 3000</badge>
  </box>
</box>

The client will communicate with port 80, but the actual application will run on port 3000.

**Our objective:** The client should not need to know that the backend application is running on port 3000.

## 2. Prerequisites

You need:

- Ubuntu machine or Ubuntu VM.
- SSH or terminal access.
- Internet connectivity for installing packages.
- Sudo privileges.

Since you have previously worked with Ubuntu VMs and SSH, you can use the same environment.

First, update the package list:

```bash
sudo apt update
```

Install Nginx:

```bash
sudo apt install nginx -y
```

Check its status:

```bash
sudo systemctl status nginx
```

You should see:

```text
Active: active (running)
```

If it is not running:

```bash
sudo systemctl start nginx
```

Enable it to start automatically after reboot:

```bash
sudo systemctl enable nginx
```

## 3. Test Nginx before configuring the Reverse Proxy

Run:

```bash
curl http://localhost
```

You should receive the default Nginx HTML page.

Now open your browser:

```text
http://YOUR_PUBLIC_IP
```

<AsyncImage query="default nginx welcome page browser screenshot welcome to nginx" aspectRatio="16:9" width="100%" fit="contain"/>

If you are using an AWS EC2 instance, ensure its Security Group allows inbound TCP port 80.

**What happened here?**

Your browser sent a request to port 80, and Nginx served its default HTML page.

We haven't configured the Reverse Proxy yet.

---

## 4. Create a backend Node.js application

Now we need an actual backend application.

Create a project directory:

```bash
mkdir reverse-proxy-practice
cd reverse-proxy-practice
```

Create a file:

```bash
nano server.js
```

Add this code:

```javascript
const http = require('http');

const server = http.createServer((req, res) => {

    res.writeHead(200, {
        'Content-Type': 'text/plain'
    });

    res.end('Hello! Response from Node.js Backend');

});

server.listen(3000, '127.0.0.1', () => {
    console.log('Backend running on port 3000');
});
```

Save the file.

Run the application:

```bash
node server.js
```

Expected output:

```text
Backend running on port 3000
```

Keep this terminal running.

### Understand the code

| Code | Meaning |
|---|---|
| `http.createServer()` | Creates an HTTP server |
| `req` | Incoming request |
| `res` | Response object |
| `res.writeHead()` | Sets HTTP status and headers |
| `res.end()` | Sends the response |
| `listen(3000)` | Starts the server on port 3000 |

Notice this line:

```javascript
server.listen(3000, '127.0.0.1', ...)
```

It means our backend listens only on the local loopback interface.

That is useful because we want Nginx to communicate with it locally, rather than expose the backend port publicly.

## 5. Test the backend independently

Open another terminal and execute:

```bash
curl http://127.0.0.1:3000
```

Expected output:

```text
Hello! Response from Node.js Backend
```

At this point, our architecture is:

```text
Browser / curl
      |
      v
Node.js Backend
   Port 3000
```

The backend works independently.

Next, we will put Nginx in front of it.

## 6. Configure Nginx as a Reverse Proxy

Now comes the most important step.

We need to tell Nginx:

"When a client sends a request to port 80, forward that request to my Node.js application running on port 3000."

### Step 1: Create an Nginx configuration file

```bash
sudo nano /etc/nginx/sites-available/reverse-proxy
```

Add:

```nginx
server {

    listen 80 default_server;

    server_name _;

    location / {

        proxy_pass http://127.0.0.1:3000;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    }

}
```

### Step 2: Understand each directive

**1. `listen 80 default_server;`**

Nginx listens for incoming HTTP requests on port 80 and uses this server block as the default for unmatched hostnames.

**2. `server_name _;`**

This acts as a catch-all hostname in this configuration.

**3. `location /`**

Matches requests beginning with `/`, which includes requests to the root path.

**4. `proxy_pass`**

```nginx
proxy_pass http://127.0.0.1:3000;
```

This is the most important instruction.

It tells Nginx to forward the request to our Node.js backend.

**5. `proxy_set_header`**

These directives pass information about the original request to the backend.

For example:

```nginx
proxy_set_header X-Real-IP $remote_addr;
```

This allows the backend to identify the client IP observed by Nginx.

### Step 3: Enable the configuration

Create a symbolic link:

```bash
sudo ln -s /etc/nginx/sites-available/reverse-proxy /etc/nginx/sites-enabled/reverse-proxy
```

Remove the default site link to avoid the default configuration taking precedence:

```bash
sudo rm /etc/nginx/sites-enabled/default
```

### Step 4: Test the configuration

Before restarting Nginx, validate the configuration:

```bash
sudo nginx -t
```

Expected output:

```text
syntax is ok
test is successful
```

Reload Nginx:

```bash
sudo systemctl reload nginx
```

## 7. Test your Reverse Proxy

Now execute:

```bash
curl http://localhost
```

Expected output:

```text
Hello! Response from Node.js Backend
```

<badge color="success">Reverse Proxy working</badge>

Now understand what just happened:

```text
curl http://localhost
          |
          v
      Nginx :80
          |
          | proxy_pass
          v
    Node.js :3000
          |
          v
       Response
          |
          v
       Nginx
          |
          v
        curl
```

Notice something important:

You executed:

```bash
curl http://localhost
```

You did NOT execute:

```bash
curl http://localhost:3000
```

Yet you received the Node.js response.

**That is exactly what a Reverse Proxy does.**

It receives the request on behalf of the backend and forwards it internally.

---

## 8. Observe the difference between direct and proxied access

Try both commands:

**Direct backend access:**

```bash
curl http://127.0.0.1:3000
```

**Access through Nginx:**

```bash
curl http://127.0.0.1:80
```

Both return:

```text
Hello! Response from Node.js Backend
```

But their request paths are different.

| Command | Request destination |
|---|---|
| `curl localhost:3000` | Directly to Node.js |
| `curl localhost:80` | Nginx, then Node.js |

In our configuration, the Node.js application listens only on `127.0.0.1`, so external machines cannot directly connect to port 3000.

---

## 9. View Nginx logs

Logs are extremely important for troubleshooting.

**Access logs:**

```bash
sudo tail -f /var/log/nginx/access.log
```

These show incoming requests.

**Error logs:**

```bash
sudo tail -f /var/log/nginx/error.log
```

These help identify issues such as:

- Backend unavailable.
- Connection refused.
- Configuration errors.
- Permission issues.

For example, if Node.js stops running, Nginx will typically return:

```text
502 Bad Gateway
```

Why?

Because Nginx is running, but it cannot connect to the backend application.

This is a very common real-world troubleshooting scenario.

# Part 2: Reverse Proxy Load Balancing Practice

Now let's extend our implementation.

Currently:

```text
Nginx
  |
  v
Node.js Server 1 (3000)
```

We will create another backend server.

## 10. Create a second backend server

Create another file:

```bash
nano server2.js
```

Add:

```javascript
const http = require('http');

const server = http.createServer((req, res) => {

    res.writeHead(200, {
        'Content-Type': 'text/plain'
    });

    res.end('Hello! Response from Backend Server 2');

});

server.listen(3001, '127.0.0.1', () => {
    console.log('Backend 2 running on port 3001');
});
```

Run it:

```bash
node server2.js
```

Now we have:

```text
Backend Server 1 → Port 3000
Backend Server 2 → Port 3001
```

## 11. Configure Nginx Load Balancing

Now we want Nginx to distribute incoming requests across both backend servers.

Open:

```bash
sudo nano /etc/nginx/sites-available/reverse-proxy
```

Replace the previous configuration with:

```nginx
upstream backend_pool {

    server 127.0.0.1:3000;

    server 127.0.0.1:3001;

}

server {

    listen 80 default_server;

    server_name _;

    location / {

        proxy_pass http://backend_pool;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    }

}
```

### Understand `upstream`

```nginx
upstream backend_pool {
    server 127.0.0.1:3000;
    server 127.0.0.1:3001;
}
```

The `upstream` block defines a group of backend servers.

Here, `backend_pool` is simply the name of our group.

Nginx distributes requests across the two servers using Round Robin by default.

### Apply the configuration

```bash
sudo nginx -t
```

If successful:

```bash
sudo systemctl reload nginx
```

## 12. Test Round Robin Load Balancing

Execute this command multiple times:

```bash
curl http://localhost
```

You should see responses alternating between the servers:

<box border radius="lg" padding={3} gap={2}>
  **Example request distribution**
  <table>
    <table-row>
      <table-cell width="30%">
        **Request**
      </table-cell>
      <table-cell>
        **Response**
      </table-cell>
    </table-row>
    {#each [{r:"1",s:"Backend Server 1"},{r:"2",s:"Backend Server 2"},{r:"3",s:"Backend Server 1"},{r:"4",s:"Backend Server 2"},{r:"5",s:"Backend Server 1"},{r:"6",s:"Backend Server 2"}] as x}
      <table-row>
        <table-cell>{x.r}</table-cell>
        <table-cell>
          <badge color={x.s.endsWith("1")?"info":"success"}>{x.s}</badge>
        </table-cell>
      </table-row>
    {/each}
  </table>
  <text color="secondary" size="xs">Illustrative sequence for successive requests from the same test client.</text>
</box>

Why does this happen?

Because Nginx distributes requests across available upstream servers in Round Robin order.

**Important:** Round Robin is request-based, not necessarily user-based. A browser making multiple requests can reach different backend instances.

---

## 13. What happens if one backend fails?

Let's simulate a real production failure.

Currently:

```text
Backend 1 → Running
Backend 2 → Running
```

Stop Backend 2 by pressing `Ctrl + C` in its terminal.

Now execute:

```bash
curl http://localhost
```

Initially, Nginx may attempt to contact the stopped backend. It can return a 502 for that request, depending on the retry configuration.

Let's configure passive failure handling and retry.

Update the upstream block:

```nginx
upstream backend_pool {

    server 127.0.0.1:3000 max_fails=2 fail_timeout=10s;

    server 127.0.0.1:3001 max_fails=2 fail_timeout=10s;

}
```

Add this inside `location /`:

```nginx
proxy_next_upstream error timeout http_502 http_503 http_504;
```

Validate and reload:

```bash
sudo nginx -t

sudo systemctl reload nginx
```

Now test again while Backend 2 is stopped.

Nginx can retry a failed request against another upstream server.

**How does this work?**

1. Nginx attempts to contact an upstream server.
2. The connection fails.
3. Nginx can retry another eligible upstream server.
4. Repeated failures can temporarily mark a peer unavailable according to its passive failure settings.

Note: Open-source Nginx uses passive health checks in this configuration. It does not continuously probe a backend independently. Also, retrying is subject to request and response conditions; it cannot safely retry every request.

<badge color="success">Practical concept completed</badge>

---

## 14. Useful Nginx troubleshooting commands

| Command | Purpose |
|---|---|
| `sudo nginx -t` | Test configuration |
| `sudo systemctl status nginx` | Check service status |
| `sudo systemctl restart nginx` | Restart Nginx |
| `sudo systemctl reload nginx` | Reload configuration |
| `sudo journalctl -u nginx` | View service logs |
| `sudo tail -f /var/log/nginx/error.log` | Monitor errors |
| `sudo ss -tulpn` | Check listening ports |
| `curl -I localhost` | Inspect HTTP response headers |

# 15. Your Practical Assignment

Try these tasks yourself without copying the previous commands.

{@body const tasks=["Install Nginx on Ubuntu.","Create and run a Node.js backend on port 3000.","Configure Nginx to forward port 80 requests to port 3000.","Verify that localhost:80 returns the backend response.","Create a second backend on port 3001.","Configure an upstream backend pool with both servers.","Verify Round Robin distribution.","Stop one backend and observe Nginx's failure handling.","Inspect Nginx access and error logs."]}
{@body const [completed,setCompleted]=DIL.useState([])}
<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Practice checklist**
    <badge color={completed.length===tasks.length?"success":"info"}>{completed.length}/{tasks.length} completed</badge>
  </row>
  <box background="surface-tertiary" height="7px" radius="full" clip>
    <box background="#16A34A" height="7px" radius="full" width={`${completed.length/tasks.length*100}%`}/>
  </box>
  {#each tasks as task,i}
    <checkbox checked={completed.includes(i)} onChange={v=>setCompleted(p=>v?[...p,i]:p.filter(x=>x!==i))}>{task}</checkbox>
  {/each}
</box>

## 16. Interview Questions

{@body const qs=[{q:"Which Nginx directive defines a group of backend servers?",o:["location","upstream","server_name"],a:1},{q:"What is the default load-balancing algorithm in an Nginx upstream group?",o:["IP Hash","Least Connections","Round Robin"],a:2},{q:"What does a 502 Bad Gateway commonly indicate in our setup?",o:["Backend connection failure","Successful request","DNS cache hit"],a:0},{q:"Which command validates Nginx configuration before reloading?",o:["nginx -t","nginx -d","nginx -p"],a:0},{q:"Which port is the backend listening on in our first implementation?",o:["80","3000","443"],a:1}]}
{@body const [ans,setAns]=DIL.useState({})}
{@body const [done,setDone]=DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  {#each qs as q,i}
    <box gap={2}>
      **Q{i+1}. {q.q}**
      <radio-group direction="col" value={ans[i]===undefined?"":String(ans[i])} onChange={v=>{setAns(p=>({...p,[i]:Number(v)}));setDone(false);}}>
        {#each q.o as opt,j}
          <radio value={String(j)}>{opt}</radio>
        {/each}
      </radio-group>
      {#if done}
        <text color={ans[i]===q.a?"success":"danger"} size="sm">{ans[i]===q.a?"Correct":"Incorrect"} – {q.o[q.a]}</text>
      {/if}
    </box>
    {#if i!==4}
      <divider color="subtle"/>
    {/if}
  {/each}
  <button block disabled={Object.keys(ans).length!==5} onClick={()=>setDone(true)}>Submit answers</button>
  {#if done}
    **Score: {qs.filter((q,i)=>ans[i]===q.a).length}/5**
  {/if}
</box>

---

## Phase 6: What you have learned

You have covered:

1. Installing Nginx.
2. Running a Node.js backend.
3. Configuring a Reverse Proxy.
4. Understanding `proxy_pass`.
5. Creating an upstream group.
6. Implementing Round Robin.
7. Understanding backend failure and retry.
8. Troubleshooting with Nginx logs.

## Final Phase Remaining

<box border radius="lg" padding={3} gap={2}>
  <badge color="success">Phase 7 – Final Phase</badge>
  **HLD Architecture & Interview Scenarios**

  We will cover:
  1. Design a Reverse Proxy for 1 million users.
  2. Reverse Proxy placement in system architecture.
  3. Single point of failure and high availability.
  4. Scaling multiple proxy instances.
  5. Reverse Proxy with Redis, Kafka and microservices.
  6. Real-world system design interview scenarios.
  7. Complete revision and interview questions.
</box>

When you finish the practical work, type **next** and we will move to Phase 7.

---

**User:**

next

---

**Assistant:**

# Phase 7: HLD Architecture & Real-World Interview Scenarios

<badge color="success">Final Phase</badge> <badge color="info">High-Level Design</badge>

In this phase, we'll apply everything you've learned about Forward Proxy and Reverse Proxy to real-world system design problems.

## 1. Design a Reverse Proxy for 1 Million Users

Imagine you're designing an e-commerce application like Amazon.

**Requirement:** The system must handle 1 million registered users.

First, remember:

**1 million users does NOT mean 1 million simultaneous requests.**

Let's make some assumptions for our design:

| Metric | Assumption |
|---|---:|
| Total registered users | 1 million |
| Daily active users (DAU) | 200,000 |
| Requests per active user per day | 100 |
| Peak traffic multiplier | 3× |

**Step 1: Calculate average daily requests**

\[
200,000 \times 100 = 20,000,000
\]

So, the application receives 20 million requests per day.

**Step 2: Calculate average QPS**

\[
QPS = \frac{20,000,000}{86,400}
\]

\[
QPS \approx 231
\]

**Step 3: Calculate peak QPS**

\[
Peak\ QPS = 231 \times 3 = 693
\]

We should design for approximately 700 requests per second under these assumptions.

## 2. Design the Architecture

<AsyncImage query="distributed e-commerce reverse proxy architecture diagram clients DNS load balancer nginx reverse proxy API gateway microservices database" aspectRatio="16:9" width="100%" fit="contain"/>

Our conceptual architecture:

```text
             1 Million Users
                    |
                    v
                   DNS
                    |
                    v
                   CDN
                    |
                    v
          External Load Balancer
                    |
          +---------+---------+
          |                   |
          v                   v
      Nginx Proxy 1       Nginx Proxy 2
          |                   |
          +---------+---------+
                    |
                    v
               API Gateway
                    |
       +------------+------------+
       |            |            |
       v            v            v
   User Service  Product      Order
                 Service      Service
       |            |            |
       v            v            v
     User DB     Product DB    Order DB
                    |
                    v
                   Redis
                    |
                    v
                   Kafka
```

*This is one possible architecture. In a real system, Redis and Kafka would usually be accessed by the relevant services, not necessarily through one shared sequential path.*

### Understand each component

| Component | Responsibility |
|---|---|
| DNS | Resolves the application domain |
| CDN | Delivers cached content from nearby locations |
| External Load Balancer | Distributes traffic across proxy instances |
| Nginx Reverse Proxy | Receives requests and forwards them |
| API Gateway | Handles API-level authentication, rate limiting and routing |
| Microservices | Execute business logic |
| Redis | Provides fast caching |
| Kafka | Handles asynchronous event communication |
| Databases | Persist application data |

**Important interview point:** Why do we need multiple Nginx instances?

Because a single reverse proxy can become a bottleneck or a single point of failure.

## 3. Single Point of Failure (SPOF)

Imagine we have this architecture:

```text
         Users
           |
           v
       Nginx Proxy
           |
           v
       Backend Servers
```

What happens if Nginx crashes?

<badge color="danger">System unavailable</badge>

All incoming requests depend on that one proxy.

This is called a **Single Point of Failure (SPOF)**.

### Solution: High Availability

```text
                Users
                  |
                  v
          External Load Balancer
                  |
           +------+------+
           |             |
           v             v
        Nginx 1       Nginx 2
           |             |
           +------+------+
                  |
                  v
             Backend Pool
```

Now, if Nginx 1 fails, the external load balancer can route traffic to Nginx 2.

Other important considerations:

1. Health checks to detect unhealthy proxy instances.
2. Multiple availability zones to reduce infrastructure failure risk.
3. Auto-scaling to handle increased traffic.
4. Monitoring CPU, memory, connections and latency.
5. Redundant load balancers so the load balancer itself does not become a SPOF.

## 4. How Does Reverse Proxy Scale?

There are three important scaling approaches.

**A. Vertical scaling**

Increase the resources of an existing proxy server.

For example:

- 2 CPU → 8 CPU
- 4 GB RAM → 16 GB RAM

Limitation: Hardware resources have an upper limit.

**B. Horizontal scaling**

Add more proxy instances.

```text
             Load Balancer
                   |
       +-----------+-----------+
       |           |           |
       v           v           v
    Nginx 1     Nginx 2     Nginx 3
       |           |           |
       +-----------+-----------+
                   |
              Backend Pool
```

This is generally preferred for distributed systems because it improves capacity and availability.

**C. Auto-scaling**

Automatically increase or decrease proxy instances based on metrics such as:

- CPU utilization
- Memory utilization
- Active connections
- Request rate
- Request latency

For example, when traffic increases significantly, the infrastructure may scale from 3 Nginx instances to 8.

## 5. Reverse Proxy with Redis and Kafka

Let's understand how they work together in an e-commerce application.

A user requests product information:

```text
Client
  |
  v
Reverse Proxy
  |
  v
Product Service
  |
  v
Redis Cache
  |
  +---- Cache Hit ----> Return Product
  |
  +---- Cache Miss ---> Product Database
                              |
                              v
                         Update Cache
                              |
                              v
                         Return Product
```

The reverse proxy forwards the request to the Product Service.

The Product Service checks Redis first. If the product is not cached, it fetches the information from the database.

Now imagine the user places an order.

```text
Client
  |
  v
Reverse Proxy
  |
  v
Order Service
  |
  v
Order Database
  |
  v
Kafka Event
  |
  +------> Notification Service
  |
  +------> Analytics Service
  |
  +------> Inventory Service
```

Here:

- Reverse Proxy handles incoming HTTP traffic.
- Redis reduces database reads.
- Kafka enables asynchronous communication between services.

**Remember:** Redis and Kafka do not replace a reverse proxy. They solve different problems.

---

## 6. Real-World HLD Interview Questions

Try answering these without looking at the explanations.

{@body const questions = [{q:"Why do we need a reverse proxy in a microservices architecture?",o:["To replace all databases","To provide a common entry point and route requests to backend services","To store all application data","To compile backend code"],a:1,e:"A reverse proxy provides a common entry point, hides backend topology and can route incoming traffic."},{q:"What happens if our only reverse proxy crashes?",o:["Nothing happens","Only Redis stops","The system may become unavailable","Kafka automatically replaces it"],a:2,e:"A single proxy can become a SPOF. Multiple instances and redundant load balancing improve availability."},{q:"Which approach is generally preferred to increase proxy capacity?",o:["Horizontal scaling","Deleting backend servers","Disabling health checks","Using one larger database"],a:0,e:"Horizontal scaling adds more proxy instances and distributes incoming traffic."},{q:"Which component is primarily responsible for asynchronous event communication?",o:["Nginx","DNS","Kafka","CDN"],a:2,e:"Kafka transports events between producers and consumers asynchronously."},{q:"Does 1 million registered users mean 1 million simultaneous requests?",o:["Yes","No"],a:1,e:"Registered users, DAU, concurrency and QPS are different metrics."}]}
{@body const [answers,setAnswers] = DIL.useState({})}
{@body const [submitted,setSubmitted] = DIL.useState(false)}
<box border radius="lg" padding={3} gap={3}>
  <row align="center" justify="between">
    **Interview practice**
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
    <title size="xl" color="success">Score: {questions.filter((q,i)=>answers[i]===q.a).length}/5</title>
    <button block variant="outline" onClick={()=>{setAnswers({});setSubmitted(false)}}>Try again</button>
  {:else}
    <button block disabled={Object.keys(answers).length!==5} onClick={()=>setSubmitted(true)}>Submit answers</button>
  {/if}
</box>

## 7. Final Revision

| Topic | Key concept |
|---|---|
| Forward Proxy | Represents clients |
| Reverse Proxy | Represents backend servers |
| Nginx | Reverse proxy and load balancer |
| HAProxy | Specialized proxy and load balancer |
| API Gateway | API-specific traffic management |
| SSL Termination | Decrypts client HTTPS at the proxy |
| Load Balancing | Distributes traffic across backends |
| Health Checks | Detects unhealthy instances |
| Horizontal Scaling | Adds more proxy instances |
| High Availability | Avoids single points of failure |

**You've now completed all 7 phases of Forward Proxy and Reverse Proxy in HLD.**

The next useful step is to practise a complete system-design interview problem where you design an e-commerce request-routing architecture from scratch.

---

*This file was created with GPTAha Free. [Upgrade to remove this notice →](https://www.gptaha.com/pricing?utm_source=export_watermark)*
