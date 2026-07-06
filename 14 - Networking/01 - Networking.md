# Networking — How Machines Talk to Each Other

> **Module 14 of the [ROADMAP](../ROADMAP.md).** Prerequisites: [Operating Systems](../08%20-%20Operating%20Systems/) (sockets are syscalls), [Understanding Binary](../02%20-%20Understanding%20Binary/) (lesson 04 — bytes & endianness). This module explains how a request travels from your program to a server across the world and back. Begins the Application layer.

---

# 1. Definition

### What is networking?

**Computer networking** is the set of hardware and protocols that let separate computers **exchange data**. A **protocol** is an agreed-upon set of rules for *how* to format, address, transmit, and interpret that data — so two machines built by different people can understand each other.

> **New word — "protocol":** a strict agreement on message format and behavior. Like two people agreeing to speak English and take turns — without shared rules, communication is impossible. TCP, IP, HTTP, and DNS are all protocols.

### Why does networking exist? Why layered protocols?

Programs need to share data across machines: browse the web, call an API, sync files, stream video, log in. But making distant computers cooperate is *hard* — cables fail, packets get lost, machines use different hardware, messages arrive out of order.

The solution is **layered protocols**: split the impossible-seeming problem into layers, each solving one concern and hiding it from the layer above. The application layer ("send this JSON") doesn't worry about lost packets (transport layer handles that), which doesn't worry about routing across continents (network layer), which doesn't worry about electrical signals on the wire (link layer).

> **Why a Software Engineer needs this:** almost all modern software is networked (web, mobile, cloud, microservices). Understanding the stack explains latency, timeouts, failures, security (Module 20), and how requests actually flow — essential for debugging "why is my app slow/failing?" and for System Design (Module 18).

---

# 2. Real-world Analogy

### The "postal system" analogy (the layered model)

Sending a letter internationally involves nested responsibilities:

- **You write a letter (application data)** — the actual message, e.g., an HTTP request.
- **You put it in an envelope with an address (transport + network)** — TCP ensures it's delivered reliably and reassembled in order; IP is the address that routes it.
- **The postal service moves it truck-by-truck, plane-by-plane (link layer)** — each hop only needs to know the *next* stop, not the whole journey.
- **The recipient opens the nested envelopes (decapsulation)** and reads your letter.

You don't care *how* the mail trucks route it; the post office doesn't read your letter. Each layer does its job and trusts the others — exactly like network protocol layers. This nesting of envelopes is called **encapsulation**.

### The "phone call vs postcard" analogy (TCP vs UDP)

- **TCP = a phone call:** you dial, they pick up ("handshake"), you confirm you can hear each other, and if the line garbles you say "repeat that" (reliable, ordered). Setup cost, but nothing is lost.
- **UDP = mailing postcards:** you just write and send; some may get lost or arrive out of order, and you won't be told. Fast and cheap, no guarantees. Good for live video/games where a lost frame is better than a delayed one.

---

# 3. Internal Working

### The two layer models (OSI vs TCP/IP)

The full **OSI model** has 7 layers (academic reference); the practical **TCP/IP model** has 4. Here's the practical one, top to bottom:
```
   Layer            Job                                  Examples / units
   ─────────────────────────────────────────────────────────────────────────
   APPLICATION      what the app wants to say            HTTP, DNS, SMTP  (messages)
   TRANSPORT        reliable/unreliable delivery,        TCP, UDP         (segments)
                    ports (which program)
   NETWORK (INTERNET) addressing & routing across nets    IP               (packets)
   LINK (+ physical) actual transmission on local media   Ethernet, Wi-Fi  (frames/bits)
```

### Encapsulation — how data is wrapped layer by layer

As your data goes *down* the stack to be sent, each layer adds its own **header** (like nesting envelopes); the receiver strips them off going *up*:
```
   Your data:                                   [ HTTP request ]
   Transport adds TCP header (ports, seq #):  [TCP|[ HTTP request ]]
   Network adds IP header (src/dst IP):    [IP|[TCP|[ HTTP request ]]]
   Link adds Ethernet header (MAC addrs): [ETH|[IP|[TCP|[ HTTP request ]]]]
        → transmitted as BITS on the wire (Binary lesson 01!)
   Receiver reverses this (decapsulation), handing the HTTP request up to the server app.
```

### IP addresses and ports (who and which program)

> **New words:**
> - **IP address:** the numeric address of a *machine* on a network (IPv4 like `142.250.72.14`, or IPv6). Like a building's street address.
> - **Port:** a number (0–65535) identifying *which program/service* on that machine (HTTP=80, HTTPS=443, SSH=22). Like an apartment number within the building.
> - **Socket:** the combination `(IP address, port)` — one endpoint of a connection. Your program gets a socket (a file descriptor, Module 8) from the OS to send/receive.

### TCP's reliability: the 3-way handshake

TCP guarantees ordered, lossless delivery over an unreliable network. A connection starts with a **3-way handshake**:
```
   Client ──SYN──────────────▶ Server     "let's talk; my sequence # is X"
   Client ◀─────────SYN-ACK── Server     "ok; my # is Y, and I got your X"
   Client ──ACK──────────────▶ Server     "got your Y; connection established"
   → now both sides agree on sequence numbers to order and acknowledge every byte.
```
TCP then **numbers every byte**, the receiver **acknowledges** what it got, and unacknowledged data is **retransmitted** — that's how loss is hidden. It also does **flow control** (don't overwhelm a slow receiver) and **congestion control** (back off when the network is jammed).

### DNS — turning names into addresses

You type `google.com`, but routing needs an IP. **DNS (Domain Name System)** is the internet's phone book:
```
   Browser needs google.com's IP:
   1. Check local cache (OS/browser).  Miss?
   2. Ask a DNS RESOLVER (usually your ISP's).
   3. Resolver queries: ROOT server → .com TLD server → google.com's authoritative server
   4. Gets back an IP (e.g., 142.250.72.14), caches it (with a TTL), returns it.
```
> DNS is itself a networked protocol (usually over UDP) — a distributed, cached, hierarchical database (bridges to Module 19).

### HTTP — the language of the web

> **New word — "HTTP (HyperText Transfer Protocol)":** an application-layer, request/response protocol. The client sends a **request** (method + path + headers + optional body); the server sends a **response** (status code + headers + body).
```
   Request:                          Response:
   GET /index.html HTTP/1.1          HTTP/1.1 200 OK
   Host: example.com                 Content-Type: text/html
   Accept: text/html                 Content-Length: 1024
   (blank line)                      (blank line)
                                     <html>...</html>
   Methods: GET (read), POST (create), PUT (update), DELETE, PATCH...
   Status:  2xx success, 3xx redirect, 4xx client error (404!), 5xx server error (500)
```
**HTTPS** = HTTP inside **TLS** encryption (Module 20) — confidential and tamper-proof. **HTTP/2 and HTTP/3** improve performance (multiplexing, and HTTP/3 runs over UDP-based QUIC).

---

# 4. Step-by-Step Explanation

### Step 1 — "What happens when you type a URL and press Enter?" (the classic question)

This single question tests the whole stack:
```
   1. URL PARSING: browser splits https://www.example.com/page into scheme, host, path.
   2. DNS LOOKUP: resolve www.example.com → IP address (Section 3).
   3. TCP CONNECT: 3-way handshake to the server's IP on port 443.
   4. TLS HANDSHAKE: negotiate encryption keys (HTTPS — Module 20).
   5. HTTP REQUEST: browser sends "GET /page HTTP/1.1 Host: www.example.com".
   6. SERVER PROCESSES: web server (maybe a database query, Module 15) builds a response.
   7. HTTP RESPONSE: status 200 + HTML travels back (encapsulated → packets → frames → bits).
   8. RENDER: browser parses HTML, then fetches CSS/JS/images (more requests), draws page.
```
> Every layer you learned participates: DNS (naming), TCP (reliable transport), IP (routing), TLS (security), HTTP (application), and the OS sockets/syscalls underneath (Module 8).

### Step 2 — TCP vs UDP (choosing transport)

```
   TCP: connection-oriented, reliable, ordered, flow/congestion control.
        Use for: web, APIs, file transfer, email — anything that must arrive intact.
   UDP: connectionless, no guarantees, minimal overhead, fast.
        Use for: live video/voice, gaming, DNS — where speed > perfect delivery.
```

### Step 3 — Latency vs bandwidth (the two performance dimensions)

> **New words:**
> - **Latency:** the *delay* for one message to travel there (and back) — measured in milliseconds (round-trip time, RTT). Bounded by distance/speed of light + processing hops.
> - **Bandwidth:** how much data per second the pipe can carry (Mbps/Gbps).
```
   Analogy: a pipe. Latency = how long water takes to reach the end.
            Bandwidth = how wide the pipe is (volume/second).
   A satellite link can have huge bandwidth but terrible latency (long distance).
```
> **Key engineering fact:** you can't beat latency with more bandwidth. A "chatty" protocol that makes many sequential round trips is slow *no matter how fast the pipe*. This is why batching requests and reducing round trips matters (and why CDNs put content physically closer — Step 6).

### Step 4 — The client-server model and sockets

```
   SERVER: opens a socket, BINDS to a port, LISTENS, and ACCEPTs incoming connections.
   CLIENT: opens a socket, CONNECTs to the server's (IP, port).
   Both then read()/write() bytes over the connection (syscalls, Module 8).
```
This is the foundation of the web, APIs, and most distributed systems.

### Step 5 — REST APIs and beyond

- **REST:** an architectural style using HTTP methods on **resources** (URLs), typically exchanging **JSON**. `GET /users/42`, `POST /orders`. Stateless (each request self-contained) → easy to scale (Module 18).
- **WebSockets:** a persistent, two-way connection (unlike request/response) for real-time apps (chat, live dashboards).
- **Serialization:** turning in-memory objects into bytes to send (JSON — human-readable; **Protocol Buffers/gRPC** — compact binary, faster). Ties to Binary lesson 04 (encoding) and endianness for binary formats.

### Step 6 — The physical reality: routers, NAT, CDNs

```
   ROUTERS: forward packets hop-by-hop toward the destination IP (each knows only
            the next hop — like postal sorting centers).
   NAT (Network Address Translation): lets many devices behind one router share a
            single public IP (why your laptop's 192.168.x.x isn't seen on the internet).
   CDN (Content Delivery Network): caches content on servers physically CLOSE to users
            worldwide → cuts LATENCY (Step 3). Netflix/YouTube rely on this.
```

---

# 5. Visual Diagrams

### The layered stack with encapsulation

```
   CLIENT                                          SERVER
   Application  [HTTP GET /page]  ───────────────▶ [HTTP GET /page]  Application
   Transport    [TCP| ... ]        reliable bytes   [TCP| ... ]        Transport
   Network      [IP| ... ]         routed packets   [IP| ... ]         Network
   Link         [ETH| bits ]  ───▶ routers ───▶     [ETH| bits ]       Link
                         (each layer talks to its peer on the other side)
```

### DNS resolution

```
   you: google.com?
        │
        ▼
   Resolver ──▶ Root ("ask .com") ──▶ .com TLD ("ask google's server") ──▶
   google's authoritative ("142.250.72.14") ──▶ cached & returned to you
```

### TCP 3-way handshake + data

```
   Client                    Server
     │────── SYN ──────────────▶│
     │◀───── SYN-ACK ───────────│
     │────── ACK ──────────────▶│   connection established
     │──── data (seq 1..) ─────▶│
     │◀──── ACK (got it) ───────│   lost segments are retransmitted
```

---

# 6. Examples

**Real-world:** loading a webpage triggers a DNS lookup, a TCP+TLS connection, an HTTP GET, then dozens more requests for images/CSS/JS — often to a CDN edge server near you. Your browser's DevTools "Network" tab shows every one with its timing.

**Ports in action:** a server can run a website (port 443), SSH (22), and a database (5432) simultaneously — the port number routes each connection to the right program on the same IP.

**404 vs 500:** `GET /nonexistent` → **404** (client asked for something that doesn't exist); a crash in the server's code → **500** (server's fault). The status-code class tells you who to blame.

**Latency reality:** a round trip from India to a US server is ~250 ms *minimum* (distance). A page that makes 10 sequential requests to it wastes ~2.5 s in round trips alone — fixed by batching or a nearby CDN, not more bandwidth.

---

# 7. Programming Connection

### Python — raw TCP sockets (the foundation) + high-level HTTP
```python
# Low-level TCP client (sockets = OS syscalls, Module 8)
import socket
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)  # TCP socket
s.connect(("example.com", 80))                          # (IP/host, port)
s.sendall(b"GET / HTTP/1.1\r\nHost: example.com\r\n\r\n")
print(s.recv(4096).decode())                            # read the response bytes
s.close()

# High-level (what you normally use)
import urllib.request
print(urllib.request.urlopen("https://example.com").status)  # 200
```

### Python — a minimal TCP server
```python
import socket
srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
srv.bind(("127.0.0.1", 9000))   # bind to a port
srv.listen()                    # listen for connections
conn, addr = srv.accept()       # accept one (blocks until a client connects)
data = conn.recv(1024)          # read request bytes
conn.sendall(b"HTTP/1.1 200 OK\r\n\r\nHello")   # send response
conn.close()
```

### JavaScript — fetch (async, Module 9)
```javascript
const res = await fetch("https://api.example.com/users/42");  // HTTP GET
const user = await res.json();                                 // parse JSON body
console.log(res.status, user);                                 // 200, {...}
```

### The engineering essentials (any language)
```python
import requests
# ALWAYS set a timeout — the network is unreliable and slow (never wait forever)
r = requests.get(url, timeout=5)
# Retries with backoff for transient failures; check status codes; handle exceptions.
```

> **Unifying idea:** high-level HTTP clients (`fetch`, `requests`) sit atop TCP sockets, which are **OS syscalls** (Module 8) sending **bytes** (Binary lesson 04) wrapped through the protocol layers. The abstractions hide the layers — until latency or failures force you to understand them.

---

# 8. Memory/Wire Representation

An HTTP request as it actually travels — nested headers around your bytes:
```
   [ Ethernet header | IP header | TCP header |   HTTP payload            | ]
     dst/src MAC       src/dst IP   src/dst port   "GET / HTTP/1.1\r\n..."
                       142.x→93.x    54312 → 443
   → all of this is ultimately BITS on the wire (voltage/light — Binary lesson 01).
```
Multi-byte header fields (IP addresses, port numbers, TCP sequence numbers) use **big-endian "network byte order"** — the endianness you met in Binary lesson 04. A little-endian x86 machine (Module 7) must byte-swap when reading/writing these fields:
```
   Port 443 = 0x01BB → on the wire (big-endian): byte 0x01, then 0xBB
   (x86 stores it little-endian internally, so the OS swaps it for the network)
```

---

# 9. Common Misconceptions

**❌ "The internet and the web are the same thing."**
✅ The **internet** is the global network infrastructure (IP, routers, cables). The **web** is *one application* running on it (HTTP + browsers). Email, video calls, and games also use the internet without being "the web."

**❌ "More bandwidth always makes things faster."**
✅ **Latency** (round-trip delay) often dominates, especially for chatty protocols. You can't fix a many-round-trip design with a fatter pipe. Reduce round trips / use a CDN.

**❌ "TCP guarantees my message arrives instantly / can't fail."**
✅ TCP guarantees *reliable, ordered* delivery *if the connection stays up* — but connections can drop, time out, or be slow. Always set timeouts and handle failures.

**❌ "A URL points directly to a server by address."**
✅ A URL uses a **domain name** that must first be resolved to an IP via **DNS**. The name and the address are decoupled (so servers can move/scale behind the same name).

**❌ "HTTPS just hides the URL bar padlock stuff."**
✅ HTTPS **encrypts** the traffic (TLS, Module 20) so it can't be read or tampered with in transit, and authenticates the server. It's core security, not cosmetic.

**❌ "Networking is reliable enough to ignore failures in code."**
✅ The network is unreliable and variable by nature (the "fallacies of distributed computing" — Module 19). Robust code assumes packets drop, latency spikes, and servers fail.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is an IP address? A port? A socket?
2. What is the difference between TCP and UDP?
3. What is DNS and what problem does it solve?

**Intermediate**
4. Explain the TCP 3-way handshake.
5. What happens when you type a URL and press Enter? (Walk the whole stack.)
6. What do HTTP status codes 200, 301, 404, 500 mean?

**Advanced**
7. Latency vs bandwidth — define both; why can't bandwidth fix latency?
8. What are the layers of the TCP/IP model and what does each do? (Encapsulation.)
9. How does HTTPS/TLS provide security? (Bridge to Module 20.)
10. What is a CDN and how does it reduce latency? What is NAT?

---

# 11. Practice Questions

**Conceptual**
1. Why are network protocols layered? Give the job of each TCP/IP layer.
2. Explain encapsulation with the envelope analogy.

**Reasoning**
3. Your API call is slow only for users far away, though your bandwidth is huge. Diagnose and propose a fix.
4. Choose TCP or UDP: (a) bank transfer, (b) live video call, (c) downloading a file, (d) DNS query.

**Prediction**
5. What status code for: requesting a deleted page? a server bug throwing an exception? a successful GET?

**Numerical**
6. If RTT is 100 ms and a protocol makes 8 sequential round trips before showing anything, minimum delay? *(800 ms)*

**Trace**
7. List the steps (DNS, TCP, TLS, HTTP...) to load `https://shop.example.com/cart`.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw the 4 TCP/IP layers and label a real protocol + the data unit at each.
2. Sketch the 3-way handshake with SYN/SYN-ACK/ACK.
3. Write out the DNS resolution path for `mail.google.com` (root → TLD → authoritative).
4. Convert port 8080 to hex and give its big-endian wire bytes. *(0x1F90 → 0x1F, 0x90)*

---

# 13. Programming Exercises (Python)

**1 — DNS lookup + inspect:**
```python
import socket
print(socket.gethostbyname("example.com"))   # resolve name → IP
print(socket.getservbyname("https"))          # 443  (port for a service)
```

**2 — Minimal HTTP client over raw sockets (see the protocol):**
```python
import socket
def http_get(host, path="/"):
    s = socket.socket(); s.connect((host, 80))
    req = f"GET {path} HTTP/1.1\r\nHost: {host}\r\nConnection: close\r\n\r\n"
    s.sendall(req.encode())
    resp = b""
    while chunk := s.recv(4096): resp += chunk
    s.close()
    return resp.decode(errors="replace")
print(http_get("example.com")[:200])   # status line + headers
```

**3 — Echo server + client (client-server model):**
```python
# server.py
import socket
srv = socket.socket(); srv.bind(("127.0.0.1", 9001)); srv.listen()
print("listening on 9001...")
conn, addr = srv.accept()
data = conn.recv(1024); conn.sendall(b"echo: " + data); conn.close()
# client.py (run separately)
# c = socket.socket(); c.connect(("127.0.0.1", 9001))
# c.sendall(b"hi"); print(c.recv(1024)); c.close()
```

**4 — Robust HTTP with timeout + retry:**
```python
import urllib.request, time
def fetch(url, retries=3, timeout=5):
    for attempt in range(retries):
        try:
            with urllib.request.urlopen(url, timeout=timeout) as r:
                return r.read()
        except Exception as e:
            print("retry", attempt, e); time.sleep(2 ** attempt)  # exponential backoff
    raise RuntimeError("all retries failed")
```

---

# 14. Debugging Exercises

**1 — No timeout (hangs forever):**
```python
# ❌ if the server never responds, this blocks indefinitely
requests.get(url)
# ✅ always bound the wait
requests.get(url, timeout=5)
```

**2 — Chatty protocol killing performance:**
```python
# ❌ N sequential requests → N round trips → N × RTT latency
for id in ids: fetch(f"/user/{id}")
# ✅ batch into one request, or parallelize (async, Module 9)
fetch("/users?ids=" + ",".join(ids))
```

**3 — Ignoring status codes:**
```python
r = requests.get(url)
data = r.json()          # ❌ may be an error page (404/500), not the data
if r.status_code == 200: # ✅ check before trusting the body
    data = r.json()
```

**4 — Endianness bug in a binary protocol:**
```python
import struct
# ❌ sending native byte order — breaks across machines (Binary lesson 04)
struct.pack("i", 443)
# ✅ use network byte order (big-endian) for the wire
struct.pack("!i", 443)
```

---

# 15. Summary

- **Networking** lets machines exchange data via agreed **protocols**, organized in **layers** (TCP/IP: Application → Transport → Network → Link), each solving one concern via **encapsulation** (nested headers).
- **IP address** = which machine; **port** = which program; **socket** = `(IP, port)` endpoint (an OS file descriptor, Module 8).
- **TCP** = reliable, ordered, connection-oriented (3-way handshake, acknowledgments, retransmission, flow/congestion control); **UDP** = fast, connectionless, no guarantees. Choose by whether loss is acceptable.
- **DNS** resolves names → IPs (hierarchical, cached, distributed). **HTTP** is the web's request/response protocol (methods + status codes); **HTTPS** adds TLS encryption (Module 20).
- **Latency** (round-trip delay) vs **bandwidth** (throughput): bandwidth can't fix latency — reduce round trips, use **CDNs** to shorten distance.
- Multi-byte fields use **big-endian network byte order** (Binary lesson 04); it's all **bits on the wire** underneath (Binary lesson 01).

---

# 16. Key Takeaways

1. **Layering + encapsulation** is how the internet tames an impossibly complex problem — each layer trusts the ones below.
2. **TCP vs UDP** is a reliability-vs-speed choice you'll make repeatedly.
3. **Latency ≠ bandwidth** — the #1 misunderstanding behind slow networked apps; minimize round trips.
4. **The network is unreliable by nature** — always use timeouts, retries with backoff, and check status codes.
5. **Every abstraction (fetch/requests) is sockets → syscalls → bytes → bits** — the whole stack you've built reappears.

---

# 17. Next Topic Connection

Networked programs constantly need to **store and retrieve data reliably** — user accounts, orders, posts. That data must survive crashes, support fast queries, and stay consistent under concurrent access (Module 9). Files alone (Module 10) aren't enough; we need **databases**.

Next: **Module 15 — [Databases](../15%20-%20Databases/)** — the relational model, SQL, indexing (B-trees, building on Module 10's disk blocks and Module 7's locality), transactions/ACID, and SQL vs NoSQL. Then Algorithms & Data Structures (16–17) sharpen efficiency before we combine everything in System Design (18).

> **The through-line:** the Language layer built programs → **now they reach outward: networking connects machines (here) → databases persist and query data → then algorithms, scale, security, cloud.** The Application layer is underway. 🌐

---

## Answers to Section 11
- **Q3:** It's a **latency** problem (physical distance → high RTT), not bandwidth. Fix: use a **CDN** / servers closer to users, and reduce round trips (batch/cache).
- **Q4:** (a) TCP, (b) UDP, (c) TCP, (d) UDP.
- **Q5:** deleted page → 404; server bug → 500; successful GET → 200.
- **Q6:** 8 × 100 ms = **800 ms** minimum.
- **Q7:** parse URL → DNS resolve shop.example.com → TCP handshake to port 443 → TLS handshake → HTTP GET /cart → server processes (maybe DB query) → 200 + response → browser renders + fetches assets.
