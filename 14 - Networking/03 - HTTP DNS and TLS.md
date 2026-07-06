# HTTP, DNS & TLS in Depth — The Protocols That Power the Web

> **Deep-dive 03 of Module 14 ([Networking](./01%20-%20Networking.md)).** Lesson 01 introduced HTTP/DNS/TLS; lesson 02 covered the TCP pipe they ride on. Here we go deep on the three application-layer protocols behind every web request. Prerequisites: Module 14 lessons 01–02, Module 20 (Security — TLS/crypto, studied around here), Module 8 lesson 02 (sockets).

---

# 1. Definition

### What are HTTP, DNS, and TLS?

The three protocols that turn TCP's raw byte pipe (lesson 02) into the usable web:
- **HTTP (HyperText Transfer Protocol):** the request/response protocol between clients (browsers, apps) and servers. Client asks (`GET /page`), server answers (`200 OK` + content).
- **DNS (Domain Name System):** the internet's phone book — translates human names (`google.com`) into IP addresses (`142.250.72.14`) that TCP/IP needs (lesson 01).
- **TLS (Transport Layer Security):** encrypts and authenticates the connection, turning HTTP into **HTTPS** — so traffic can't be read or tampered with in transit.

> **Recall (lesson 01):** these are all **application-layer** protocols (the top of the TCP/IP stack) that ride on TCP (lesson 02). "What happens when you type a URL" (lesson 01) uses all three: DNS to resolve, TCP+TLS to connect securely, HTTP to request.

> **New words:**
> - **Resource:** anything a URL identifies (a page, image, API endpoint).
> - **Header:** metadata key-value pairs in HTTP requests/responses (content type, cookies, caching).
> - **Certificate:** a TLS document proving a server's identity, signed by a trusted authority.
> - **Resolver / authoritative server:** the DNS servers that answer name lookups.

### Why do these protocols exist?

- **HTTP** exists to give a **uniform, stateless** way for any client to request resources from any server — so browsers, apps, and services built by different people interoperate (the web's universality).
- **DNS** exists because humans can't remember IP addresses and servers move/scale — a name (`google.com`) is stable and human-friendly while the underlying IPs change freely behind it.
- **TLS** exists because the network is **not secure** (lesson 01's fallacy; Module 20): without encryption, anyone on the path (Wi-Fi, ISPs, routers) could read passwords/cookies or inject malicious content. TLS provides **confidentiality, integrity, and authentication**.

> **Why a Software Engineer needs this:** you build and debug web/API systems daily. Understanding HTTP explains status codes, caching, REST, and the HTTP/2-3 performance evolution; DNS explains latency, propagation delays, and outages; TLS explains the padlock, certificate errors, and how security (Module 20) is delivered. It's the practical top of the networking stack.

---

# 2. Real-world Analogy

### The combined "international phone call" analogy

Calling a business overseas involves all three ideas:
- **DNS = directory assistance.** You know the *name* ("Acme Corp") but not the number. You ask directory assistance (a **resolver**), which may ask higher directories until it finds Acme's number, then caches it so next time is instant.
- **TLS = a scrambled, verified line.** Before discussing anything sensitive, you verify you're really talking to Acme (they show credentials — a **certificate**), then switch to a scrambler only you two can understand (encryption) — so eavesdroppers on the line hear gibberish and can't impersonate Acme.
- **HTTP = the conversation protocol.** You make a **request** ("I'd like your catalog"), they give a **response** ("here it is" / "we don't have that" / "we're closed"). Each call is self-contained — you re-introduce yourself each time (**stateless**), presenting an ID card (**cookie/token**) if you want to be remembered.

Directory lookup → verified scrambled line → structured request/response — that's DNS → TLS → HTTP, exactly what your browser does per page.

---

# 3. Internal Working

### HTTP: request/response structure (lesson 01, deepened)

```
   REQUEST:                                  RESPONSE:
   GET /users/42 HTTP/1.1                     HTTP/1.1 200 OK
   Host: api.example.com                      Content-Type: application/json
   Accept: application/json                   Content-Length: 84
   Authorization: Bearer <token>              Cache-Control: max-age=300
   Cookie: session=abc                        Set-Cookie: session=xyz
   (blank line)                               (blank line)
   (optional body for POST/PUT)               {"id":42,"name":"Aditya"}

   METHODS:  GET(read) POST(create) PUT(replace) PATCH(update) DELETE  HEAD  OPTIONS
   STATUS:   2xx success · 3xx redirect · 4xx client error (400/401/403/404) · 5xx server error (500/503)
   → HTTP is STATELESS: each request is independent. State (login) is carried via cookies/tokens.
```

### HTTP evolution: 1.1 → 2 → 3 (a performance story)

```
   HTTP/1.1: one request at a time per TCP connection (or a few connections). HEAD-OF-LINE
        BLOCKING at the HTTP level: a slow response blocks others on that connection. Keep-alive
        reuses the connection (lesson 02) but requests are still serialized.
   HTTP/2: MULTIPLEXING — many concurrent requests/responses ("streams") over ONE TCP connection,
        plus header compression. Fixes HTTP-level HoL — BUT a single lost TCP packet still stalls
        ALL streams (TCP-level head-of-line blocking, lesson 02).
   HTTP/3: runs over QUIC (built on UDP, lesson 02) with its own reliability + per-stream ordering,
        so one lost packet only stalls ITS stream → no TCP-level HoL. Faster connection setup too.
   → The evolution is largely about killing head-of-line blocking and reducing round trips (lesson 02).
```

### DNS: hierarchical, cached name resolution (lesson 01, deepened)

```
   Resolving api.example.com:
   1. Check CACHES (browser → OS → resolver) — each entry has a TTL (time-to-live).  Miss?
   2. RESOLVER asks the ROOT servers → "ask the .com servers."
   3. Asks the .com TLD servers → "ask example.com's AUTHORITATIVE servers."
   4. Asks example.com's authoritative server → returns the IP (an A/AAAA record).
   5. Resolver CACHES the result (for its TTL) and returns it.
   → Hierarchical (root → TLD → authoritative) + heavily CACHED (why DNS is fast despite the walk).
   Record types: A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail), TXT, NS. Usually over UDP (lesson 01).
```
> **DNS caching + TTL** is why changing a domain's IP takes time to "propagate" — old IPs stay cached until their TTL expires. Low TTLs enable fast failover; high TTLs reduce lookups.

### TLS: how HTTPS secures a connection (bridging Module 20)

```
   After the TCP handshake (lesson 02), TLS runs its own handshake:
   1. Client says hello (supported ciphers). Server presents its CERTIFICATE (its public key,
      signed by a trusted Certificate Authority — CA).
   2. Client VERIFIES the certificate: is it signed by a trusted CA? does the name match? not expired?
      → proves the server's IDENTITY (AUTHENTICATION) — stops impersonation/man-in-the-middle.
   3. Using ASYMMETRIC crypto (Module 20), they securely agree on a shared SYMMETRIC session key.
   4. All further HTTP traffic is encrypted with that fast symmetric key (CONFIDENTIALITY) and
      integrity-protected (tamper detection).
   → HTTPS = HTTP inside this encrypted, authenticated tunnel. TLS 1.3 cut the handshake to ~1 RTT
     (fewer round trips than older TLS — lesson 02's round-trip cost).
```

---

# 4. Step-by-Step Explanation

### Step 1 — "Type a URL, press Enter" (all three protocols — lesson 01, now detailed)

```
   https://api.example.com/users/42
   1. Parse URL → scheme=https, host=api.example.com, path=/users/42, port=443.
   2. DNS: resolve api.example.com → IP (cache or hierarchical walk — Section 3).
   3. TCP: 3-way handshake to that IP:443 (lesson 02).
   4. TLS: handshake → verify certificate → agree on session key → encrypted tunnel (Section 3).
   5. HTTP: send "GET /users/42 HTTP/1.1 Host: api.example.com ..." over the tunnel.
   6. Server processes (maybe a DB query — Module 15), returns "200 OK" + JSON.
   7. Client parses/uses the response (browser renders; fetches more resources → more requests).
   → DNS → TCP → TLS → HTTP, in that order, every secure request.
```

### Step 2 — HTTP methods, idempotency, and REST (lesson 01)

```
   SAFE methods (no side effects): GET, HEAD — cacheable, retry-safe.
   IDEMPOTENT (same result if repeated): GET, PUT, DELETE — safe to retry on network failure (lesson 02).
   NON-IDEMPOTENT: POST (may create duplicates on retry — needs idempotency keys, Module 19).
   REST: model RESOURCES as URLs, use methods as verbs: GET /users/42, POST /orders, DELETE /cart/9.
   → Idempotency matters because TCP retransmits and clients retry (lesson 02) — retrying a POST can double-create.
```

### Step 3 — HTTP caching (a huge performance lever — Module 18)

```
   Cache-Control: max-age=300     → cache this response for 300s (no re-request within it).
   ETag / If-None-Match           → conditional request: server returns 304 Not Modified if unchanged
                                     (saves resending the body — validates cheaply).
   → Browser cache + CDN (lesson 01) use these headers to avoid round trips. This is the HTTP-level
     version of caching (Module 7's idea, Module 18's scaling lever).
```

### Step 4 — DNS in practice: propagation, failover, load balancing

```
   • TTL controls caching: low TTL → changes propagate fast but more lookups; high TTL → fewer lookups
     but slow propagation (Section 3).
   • DNS can return MULTIPLE IPs (round-robin) or geo-route to the nearest server (a load-balancing
     and CDN mechanism — lesson 01 / Module 18).
   • DNS outages/misconfig take sites "down" even when servers are fine — a common real incident.
```

### Step 5 — TLS trust and certificate errors (Module 20)

```
   Trust chain: your device trusts a set of ROOT CAs → they sign INTERMEDIATE CAs → which sign
   the server's certificate. The browser verifies this CHAIN (Section 3).
   Common errors you'll see: expired certificate, name mismatch (cert for wrong domain), untrusted
   issuer (self-signed / unknown CA). These are the security system REFUSING an unverified server —
   not to be bypassed casually (Module 20).
```

### Step 6 — Putting it together for performance (Module 18)

```
   • Reuse connections (keep-alive/HTTP-2, lesson 02) → avoid repeated TCP+TLS handshakes.
   • Cache aggressively (HTTP caching + CDN) → avoid round trips (Step 3, lesson 01).
   • Use HTTP/2 or HTTP/3 → multiplexing + less head-of-line blocking (Section 3).
   • Minimize DNS lookups; keep TLS 1.3 → fewer round trips (Sections 3).
   → All of this fights LATENCY (round trips), the dominant web-performance factor (lesson 01/02).
```

---

# 5. Visual Diagrams

### The full secure request (DNS → TCP → TLS → HTTP)

```
   browser ──DNS query──▶ resolver ──▶ (root → .com → authoritative) ──▶ IP  (Section 3)
   browser ──TCP 3-way handshake──▶ server:443  (lesson 02)
   browser ──TLS handshake (verify cert, agree key)──▶ server  (Section 3 / Module 20)
   browser ──HTTP GET (encrypted)──▶ server ──HTTP 200 + body (encrypted)──▶ browser
```

### HTTP/1.1 vs 2 vs 3 (head-of-line blocking)

```
   HTTP/1.1: [req1][resp1][req2][resp2]...  serialized per connection → slow (HoL at HTTP level)
   HTTP/2:   one TCP conn, MANY streams multiplexed  → but 1 lost TCP packet stalls ALL (TCP HoL)
   HTTP/3:   over QUIC/UDP, per-stream reliability   → 1 lost packet stalls only ITS stream (no TCP HoL)
```

### DNS resolution hierarchy

```
   you: api.example.com?
     → resolver → ROOT ("ask .com") → .com TLD ("ask example.com's NS") → authoritative ("= 1.2.3.4")
     → cached (TTL) → returned. Next lookup within TTL = instant (cache hit).
```

---

# 6. Examples

**Status codes tell you who's at fault:** `404` (you asked for something nonexistent — client), `401/403` (not authenticated/authorized — Module 20), `500` (server bug), `503` (server overloaded/down). The class (4xx vs 5xx) points to client vs server.

**DNS propagation delay:** you change a domain's IP, but some users still hit the old server for hours — old records are cached until their **TTL** expires (Step 4). Lowering TTL beforehand speeds future changes.

**Certificate error:** a browser warns "your connection is not private" when a cert is expired or issued for the wrong domain (Step 5) — TLS refusing to trust an unverified server, protecting you from a possible impersonation (Module 20).

**HTTP/3 speedup:** a lossy mobile connection loads a page faster over HTTP/3 (QUIC) than HTTP/2 because one lost packet no longer stalls every stream (Section 3) — real-world head-of-line-blocking relief.

---

# 7. Programming Connection

### Make HTTP requests (the everyday interface)
```python
import requests
r = requests.get("https://api.example.com/users/42",
                 headers={"Authorization": "Bearer TOKEN"}, timeout=5)  # timeout! (lesson 02)
print(r.status_code)        # 200 (check before trusting the body — lesson 01)
print(r.headers["Content-Type"])
data = r.json()             # parse the JSON body (Binary lesson 04 encoding)
```

### DNS resolution and HTTPS under the hood
```python
import socket, ssl
print(socket.gethostbyname("example.com"))   # DNS: name → IP (Section 3)

# A raw TLS connection (what HTTPS does before HTTP):
ctx = ssl.create_default_context()           # loads trusted CAs; verifies the cert (Section 3)
with socket.create_connection(("example.com", 443)) as sock:
    with ctx.wrap_socket(sock, server_hostname="example.com") as tls:  # TLS handshake here
        print(tls.version())                  # e.g., TLSv1.3
        tls.sendall(b"GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n")
        print(tls.recv(200))                  # encrypted in transit, decrypted for you
```

### Caching and conditional requests (Step 3)
```python
import requests
r = requests.get(url)
etag = r.headers.get("ETag")
# Later: ask only if changed → server may reply 304 Not Modified (no body resent)
r2 = requests.get(url, headers={"If-None-Match": etag})
print(r2.status_code)   # 304 if unchanged → saved bandwidth + a round trip
```

### Reuse connections + retries (lesson 02 / Module 19)
```python
import requests
s = requests.Session()                        # reuse TCP+TLS (avoid re-handshaking — lesson 02)
# For non-idempotent POST retries, use an idempotency key (Module 19) to avoid duplicates.
```

> **Unifying idea:** every `requests.get(...)` runs **DNS → TCP (lesson 02) → TLS → HTTP** — resolving a name, opening a reliable pipe, securing it, then exchanging a request/response. Understanding these lets you debug status codes, cert errors, DNS issues, and tune performance (caching, connection reuse, HTTP/2-3).

---

# 8. Message/Trust Representation

An HTTPS request, and the TLS trust chain:
```
   ON THE WIRE (encrypted by TLS, so eavesdroppers see ciphertext):
   [ Ethernet | IP | TCP | TLS-encrypted( HTTP: "GET /users/42 ... Cookie: session=abc" ) ]
                                          └── plaintext only INSIDE the endpoints, never in transit

   TLS TRUST CHAIN (verified during the handshake — Section 3 / Module 20):
   [ Root CA (trusted by your device) ] ──signs──▶ [ Intermediate CA ] ──signs──▶ [ server cert ]
   Browser checks: chain valid? name matches host? not expired? → trust established → encrypt.

   DNS RESULT cached with TTL:
   api.example.com → 1.2.3.4  (expires in 300s) → reused until TTL, then re-resolved.
```

---

# 9. Common Misconceptions

**❌ "HTTPS just hides the URL/adds a padlock."**
✅ HTTPS **encrypts** the traffic (confidentiality), **verifies** the server's identity (authentication), and **detects tampering** (integrity) via TLS (Section 3 / Module 20). It's core security, not cosmetic.

**❌ "HTTP is stateful — the server remembers me between requests."**
✅ HTTP is **stateless**; each request is independent. "Remembering" is done via **cookies/tokens** the client re-sends each time (Section 3). The server doesn't inherently retain per-client state.

**❌ "DNS changes take effect instantly."**
✅ DNS is **cached with TTLs**; old records persist until they expire ("propagation delay"). Lower the TTL *before* a planned change to speed it up (Step 4).

**❌ "HTTP/2 fully solves head-of-line blocking."**
✅ HTTP/2 fixes it at the *HTTP* level (multiplexing) but a lost **TCP** packet still stalls all streams (TCP-level HoL, lesson 02). **HTTP/3 over QUIC/UDP** solves the TCP-level HoL (Section 3).

**❌ "A 500 error means I (the client) did something wrong."**
✅ **4xx** = client error (your request); **5xx** = server error (their bug/overload). A 500 is the server's fault; check its logs, not your request (Step 2 / lesson 01).

**❌ "You can safely click through certificate warnings."**
✅ A cert error means TLS couldn't **verify the server** (expired, wrong name, untrusted issuer) — potentially an impersonation/MITM (Module 20). Don't bypass casually; investigate (Step 5).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What are HTTP, DNS, and TLS, and what does each do?
2. What do status codes 200, 301, 404, 500 mean? (Lesson 01.)
3. What does HTTPS provide over HTTP?

**Intermediate**
4. Walk "type a URL, press Enter" through DNS → TCP → TLS → HTTP. (Lesson 01, detailed.)
5. How does DNS resolution work (hierarchy + caching/TTL)?
6. Why is HTTP stateless, and how is login state maintained?

**Advanced**
7. HTTP/1.1 vs 2 vs 3 — what problem does each solve (head-of-line blocking)? (Lesson 02.)
8. How does the TLS handshake provide confidentiality, integrity, and authentication? (Module 20.)
9. What is HTTP caching (Cache-Control, ETag/304) and why does it help? (Module 18.)
10. Why does idempotency matter for HTTP methods and retries? (Lesson 02 / Module 19.)

---

# 11. Practice Questions

**Conceptual**
1. Explain the ordered role of DNS, TCP, TLS, and HTTP in one secure request.
2. Why is TLS necessary given the "network is not secure" fallacy? (Lesson 01 / Module 20.)

**Reasoning**
3. You changed your site's IP but old users still hit the old server. Explain and prevent next time.
4. A page with many resources loads slowly on a lossy link over HTTP/2. What upgrade helps and why?

**Prediction**
5. What status code for: a deleted resource? an unauthenticated request? a server exception? *(404; 401; 500)*
6. Is retrying a failed POST safe? What makes it safe? *(Not inherently; use an idempotency key — Module 19)*

**Trace**
7. List the round trips (DNS, TCP, TLS, HTTP) for a first-time HTTPS request to a new domain.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Write a minimal HTTP GET request and a 200 response with headers.
2. Draw DNS resolution for `mail.google.com` (root → TLD → authoritative), noting caching.
3. List the TLS handshake steps and which security property each provides.
4. Classify methods as safe/idempotent/neither: GET, POST, PUT, DELETE, PATCH.

---

# 13. Programming Exercises (Python)

**1 — Inspect a real request (status, headers, timing):**
```python
import requests, time
t = time.time()
r = requests.get("https://example.com", timeout=5)
print("status:", r.status_code, "time:", round(time.time()-t, 3))
for k in ("Content-Type", "Server", "Cache-Control", "ETag"):
    print(k, "=", r.headers.get(k))
```

**2 — DNS + raw HTTPS with TLS (see the layers):**
```python
import socket, ssl
host = "example.com"
print("IP:", socket.gethostbyname(host))                 # DNS (Section 3)
ctx = ssl.create_default_context()
with socket.create_connection((host, 443), timeout=5) as s:
    with ctx.wrap_socket(s, server_hostname=host) as tls:  # TLS handshake + cert verification
        print("TLS:", tls.version(), "cipher:", tls.cipher()[0])
        tls.sendall(f"GET / HTTP/1.1\r\nHost: {host}\r\nConnection: close\r\n\r\n".encode())
        print(tls.recv(120))                               # first bytes of the response
```

**3 — Conditional request with ETag (caching, Step 3):**
```python
import requests
r = requests.get("https://example.com")
etag = r.headers.get("ETag")
if etag:
    r2 = requests.get("https://example.com", headers={"If-None-Match": etag})
    print("second request status:", r2.status_code)   # 304 Not Modified if unchanged
```

---

# 14. Debugging Exercises (conceptual)

**1 — Ignoring status codes:**
```python
data = requests.get(url).json()   # ❌ may parse a 404/500 error page as if it were data
r = requests.get(url)
if r.status_code == 200: data = r.json()   # ✅ check first (lesson 01)
else: handle_error(r.status_code)
```

**2 — DNS change not taking effect:**
```
# ❌ "I updated the DNS record but it's still pointing to the old server"
# ✅ old records are cached until TTL expires; lower the TTL beforehand and wait it out (Step 4)
```

**3 — Bypassing TLS verification (security hole — Module 20):**
```python
requests.get(url, verify=False)   # ❌ disables cert verification → vulnerable to MITM (Module 20)
# ✅ keep verification on; fix the real cert issue (expired/name mismatch/untrusted CA — Step 5)
```

---

# 15. Summary

- **HTTP, DNS, and TLS** are the application-layer protocols (on top of TCP — lesson 02) that make the web usable: **HTTP** = stateless request/response (methods, status codes, headers); **DNS** = names → IPs (hierarchical, cached with TTLs); **TLS** = encryption + authentication + integrity (HTTP → HTTPS).
- A secure request runs **DNS → TCP → TLS → HTTP** in order (lesson 01, detailed). HTTP is **stateless**; login is carried via **cookies/tokens**.
- **HTTP evolution** targets head-of-line blocking and round trips: 1.1 (serialized) → 2 (multiplexing over one TCP conn, but TCP-level HoL remains) → 3 (QUIC over UDP, per-stream, no TCP HoL) — building on lesson 02's TCP concepts.
- **DNS caching/TTL** explains propagation delays and enables failover/load balancing; **TLS** uses a **certificate trust chain** (root → intermediate → server, verified by the client) and asymmetric→symmetric key exchange (Module 20).
- **Performance** = fight latency (lesson 01/02): reuse connections (keep-alive/HTTP-2), cache (Cache-Control/ETag/CDN — Module 18), use HTTP/2-3 and TLS 1.3.

---

# 16. Key Takeaways

1. **DNS → TCP → TLS → HTTP** is the ordered pipeline of every secure web request (lesson 01, now detailed).
2. **HTTP is stateless** — state lives in cookies/tokens the client re-sends; understand methods, idempotency (retries — lesson 02/Module 19), and status-code classes (4xx client, 5xx server).
3. **DNS is cached with TTLs** — the reason for propagation delays and a lever for failover/load balancing.
4. **TLS provides confidentiality, integrity, and authentication** via a verified certificate chain and key exchange — core security (Module 20); don't bypass cert checks.
5. **Web performance is about round trips** — connection reuse, HTTP caching, and HTTP/2-3 (killing head-of-line blocking) are the main tools (Module 18, lesson 02).

---

# 17. Next Deep-Dive Connection

🎉 **Module 14 is now deep** — you understand the reliable pipe (TCP, lesson 02) and the protocols riding it (HTTP/DNS/TLS, this lesson). Your programs can now talk to the world securely and efficiently.

Networked applications need to **store and query data** reliably behind these requests — user accounts, orders, sessions. The deep internals of how databases do that (indexing, transactions) are next.

Next: **Module 15 — [Databases](../15%20-%20Databases/)** deep-dives (indexing & B-trees in depth; transactions, ACID, isolation & MVCC), where the data behind your HTTP/API requests is stored, indexed, and kept consistent — building on file systems (Module 10) and concurrency (Module 9).

> **Networking (Module 14) connects clients to servers; databases (Module 15) are what those servers query to answer requests.** The Application layer's deep-dives continue.

---

## Answers to Section 11
- **Q5:** deleted resource → **404**; unauthenticated request → **401** (or 403 if authenticated-but-forbidden); server exception → **500**.
- **Q6:** Not inherently safe — a retried **POST** can create duplicates. Make it safe with an **idempotency key** the server dedupes on (Module 19), or use an idempotent method (PUT).
- **Q7:** DNS lookup (≥1 round trip if uncached) → TCP handshake (1 RTT) → TLS handshake (~1 RTT with TLS 1.3, more with older TLS) → HTTP request/response (1 RTT) — roughly 3–4 round trips for a cold, first-time HTTPS request (why reuse/caching matter — Step 6).
