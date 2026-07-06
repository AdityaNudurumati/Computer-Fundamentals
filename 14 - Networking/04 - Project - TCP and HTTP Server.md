# Project — Build a TCP Server/Client + Mini HTTP Server

> **Hands-on project for Module 14 ([Networking](./01%20-%20Networking.md)).** You'll build networking from the socket up: a **TCP echo server + client** (with message framing), a **minimal HTTP server** that parses requests and returns responses, and a **DNS lookup** — turning the networking stack into working code. Prerequisites: Networking lessons 01–03, Module 8 lesson 02 (sockets = syscalls).

---

# 1. Project Overview

You'll build **netlab** — three connected pieces: (1) a **TCP echo server and client** using raw sockets, including **message framing** (because TCP is a byte stream, not messages — lesson 02); (2) a **minimal HTTP server** that parses the request line/headers and returns a proper HTTP response (lesson 03); and (3) a **DNS resolver** that turns names into IPs (lesson 01/03). You'll *see* the stack — DNS → TCP → HTTP — as running code.

**Why this cements Module 14:** the lessons covered the TCP/IP layers (01), TCP's reliable byte stream and framing (02), and HTTP/DNS (03). Here you *build a TCP server* (and hit the byte-stream/framing gotcha yourself), *build an HTTP server* (parsing methods/headers/status), and *resolve DNS* — the "what happens when you type a URL" flow, implemented.

> **The payoff:** a real server you can hit from a browser/`curl`, and the concrete understanding that HTTP is text over a TCP byte stream, sockets are OS syscalls, and DNS turns names into addresses.

---

# 2. Learning Objectives

- Use **TCP sockets** (bind/listen/accept/connect/send/recv) — the client-server model (lesson 01, Module 8 l.02).
- Handle TCP as a **byte stream**: implement **message framing** (length-prefix) since `recv` isn't message-bounded (lesson 02).
- Parse and construct **HTTP** requests/responses (methods, status codes, headers, body) (lesson 03).
- Perform **DNS resolution** (name → IP) and understand the request flow (lesson 01/03).
- Add robustness: **timeouts** and handling multiple clients (lesson 01/02, Module 9).

---

# 3. Prerequisites

- Networking lessons 01 (TCP/IP layers, IP/port/socket, DNS, HTTP), 02 (TCP: stream/framing/handshake), 03 (HTTP/DNS/TLS).
- Module 8 lesson 02 (sockets are syscalls). Basic Python `socket`, `threading`.

---

# 4. What You'll Build (spec)

```
   1. TCP ECHO: a server that accepts connections and echoes back; a client that connects and sends.
      + MESSAGE FRAMING: length-prefix each message so the receiver reassembles exactly (lesson 02).
   2. MINI HTTP SERVER: parse "GET /path HTTP/1.1" + headers → route → return "HTTP/1.1 200 OK\r\n...".
      Handle a few routes; return 404 for unknown paths; serve from a tiny dict of pages.
   3. DNS LOOKUP: resolve a hostname to an IP; show it's the first step of a request (lesson 01/03).
   ROBUSTNESS: socket timeouts (lesson 02); handle multiple clients with threads (Module 9).
```

---

# 5. Architecture / Design

```
   TCP SERVER: socket() → bind((host,port)) → listen() → accept() (per client) → recv/send → close.
     (each accept is one CONNECTION; the 3-way handshake happens inside accept/connect — lesson 02)
   FRAMING (lesson 02): TCP is a byte STREAM (no message boundaries) → prefix each message with its
     4-byte length; the receiver reads the length, then exactly that many bytes (recv_exact loop).
   HTTP SERVER: on a connection, read the request (until "\r\n\r\n"), parse the request line + headers,
     route by path, build "HTTP/1.1 <status>\r\n<headers>\r\n\r\n<body>" (lesson 03).
   DNS: socket.gethostbyname(name) → IP (the resolver walk happens under the hood — lesson 01/03).
   → the full stack: DNS (name→IP) → TCP (reliable connection) → HTTP (request/response).
```

---

# 6. Step-by-Step Build

### Milestone 1 — TCP echo server + client (raw sockets — lesson 01, Module 8 l.02)

```python
import socket

def echo_server(host="127.0.0.1", port=9200):
    srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)      # SOCK_STREAM = TCP (lesson 01)
    srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    srv.bind((host, port))                                        # bind to (IP, port) — the socket
    srv.listen()                                                  # listen for connections
    print(f"echo server on {host}:{port}")
    conn, addr = srv.accept()                                     # 3-way handshake completes here (lesson 02)
    with conn:
        data = conn.recv(1024)                                    # ordered, gap-free bytes (TCP hid loss)
        conn.sendall(b"echo: " + data)                            # send response
    srv.close()

def echo_client(host="127.0.0.1", port=9200, message=b"hello"):
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.settimeout(5)                                           # ALWAYS set a timeout (lesson 02)
        s.connect((host, port))                                   # opens the connection (handshake)
        s.sendall(message)
        return s.recv(1024)                                       # b"echo: hello"
```

### Milestone 2 — Message framing (TCP is a byte stream — lesson 02)

```python
import struct

def recv_exact(sock, n):                     # read EXACTLY n bytes (TCP may split/merge — lesson 02)
    buf = b""
    while len(buf) < n:
        chunk = sock.recv(n - len(buf))
        if not chunk: raise ConnectionError("connection closed")
        buf += chunk
    return buf

def send_msg(sock, payload: bytes):          # length-prefix framing: [4-byte length][payload]
    sock.sendall(struct.pack("!I", len(payload)) + payload)      # ! = network byte order (Binary l.04)

def recv_msg(sock):                          # read the length, then exactly that many bytes
    (length,) = struct.unpack("!I", recv_exact(sock, 4))
    return recv_exact(sock, length)
# → now messages are reassembled correctly regardless of how TCP chunks the stream (lesson 02)
```

### Milestone 3 — A minimal HTTP server (parse request → response — lesson 03)

```python
import socket

PAGES = {
    "/":      ("200 OK", "<h1>Home</h1><p>Welcome to netlab.</p>"),
    "/about": ("200 OK", "<h1>About</h1><p>A hand-built HTTP server.</p>"),
}

def parse_request(raw: str):
    lines = raw.split("\r\n")
    method, path, version = lines[0].split()                     # "GET /about HTTP/1.1" (lesson 03)
    headers = {}
    for line in lines[1:]:
        if not line: break
        k, _, v = line.partition(": ")
        headers[k.lower()] = v
    return method, path, headers

def build_response(status, body, content_type="text/html"):
    body_bytes = body.encode()
    return (
        f"HTTP/1.1 {status}\r\n"
        f"Content-Type: {content_type}\r\n"
        f"Content-Length: {len(body_bytes)}\r\n"
        f"Connection: close\r\n"
        f"\r\n"                                                   # blank line separates headers/body
    ).encode() + body_bytes

def http_server(host="127.0.0.1", port=9300):
    srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    srv.bind((host, port)); srv.listen()
    print(f"HTTP server on http://{host}:{port}")
    while True:
        conn, addr = srv.accept()
        with conn:
            raw = conn.recv(4096).decode(errors="replace")
            if not raw: continue
            method, path, headers = parse_request(raw)
            if path in PAGES:
                status, body = PAGES[path]
                resp = build_response(status, body)
            else:
                resp = build_response("404 Not Found", "<h1>404</h1>")   # unknown path → 404 (lesson 03)
            conn.sendall(resp)
        # (visit http://127.0.0.1:9300/ in a browser or `curl` it)
```

### Milestone 4 — DNS lookup (name → IP — lesson 01/03)

```python
import socket

def dns_lookup(hostname):
    ip = socket.gethostbyname(hostname)          # resolve name → IP (resolver walk under the hood)
    return ip

# The full request flow (lesson 01/03): DNS → TCP → HTTP
def fetch(hostname, path="/", port=80):
    ip = dns_lookup(hostname)                    # 1. DNS: name → IP
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.settimeout(5)
        s.connect((ip, port))                    # 2. TCP: connect (handshake, lesson 02)
        req = f"GET {path} HTTP/1.1\r\nHost: {hostname}\r\nConnection: close\r\n\r\n"
        s.sendall(req.encode())                  # 3. HTTP request (lesson 03)
        resp = b""
        while chunk := s.recv(4096): resp += chunk
    return resp.decode(errors="replace")
# print(dns_lookup("example.com")) ; print(fetch("example.com")[:120])
```

### Milestone 5 — Handle multiple clients (a thread per connection — Module 9)

```python
import threading

def threaded_http_server(host="127.0.0.1", port=9301):
    srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    srv.bind((host, port)); srv.listen()
    def handle(conn):
        with conn:
            raw = conn.recv(4096).decode(errors="replace")
            if raw:
                _, path, _ = parse_request(raw)
                status, body = PAGES.get(path, ("404 Not Found", "<h1>404</h1>"))
                conn.sendall(build_response(status, body))
    while True:
        conn, _ = srv.accept()
        threading.Thread(target=handle, args=(conn,), daemon=True).start()   # one thread per client (Module 9)
```

---

# 7. Reference Implementation (run the pieces)

```python
def demo_echo():
    import threading, time
    t = threading.Thread(target=echo_server, daemon=True); t.start(); time.sleep(0.2)
    print(echo_client(message=b"hello"))         # b"echo: hello"

def demo_dns():
    for host in ("example.com", "localhost"):
        try: print(f"{host} -> {dns_lookup(host)}")
        except Exception as e: print(f"{host}: {e}")

if __name__ == "__main__":
    demo_echo()
    demo_dns()
    # To try the HTTP server: run http_server() and open http://127.0.0.1:9300/ in a browser,
    # or from another terminal: curl -v http://127.0.0.1:9300/about
```

---

# 8. Testing / Verification

```python
def test():
    import threading, time
    # HTTP request parsing
    method, path, headers = parse_request("GET /about HTTP/1.1\r\nHost: x\r\n\r\n")
    assert method == "GET" and path == "/about" and headers["host"] == "x"
    # response building
    resp = build_response("200 OK", "<h1>Hi</h1>")
    assert resp.startswith(b"HTTP/1.1 200 OK\r\n") and b"Content-Length: 12" in resp
    # message framing round-trips exactly (even for large messages TCP would chunk)
    import socket
    a, b = socket.socketpair()                    # a connected socket pair (for testing framing)
    big = b"x" * 100_000
    threading.Thread(target=lambda: send_msg(a, big)).start()
    assert recv_msg(b) == big                     # reassembled exactly (framing works — lesson 02)
    # DNS: localhost resolves
    assert dns_lookup("localhost") in ("127.0.0.1", "::1")
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **HTTP methods + a tiny REST API** (lesson 03): handle POST with a body, parse JSON, store/return data → a mini API (routes like `GET /users/1`, `POST /users`).
2. **Connection keep-alive** (lesson 02): reuse a connection for multiple requests (HTTP/1.1 keep-alive) instead of `Connection: close` — measure the handshake savings.
3. **A UDP version** (lesson 01/02): re-do the echo with `SOCK_DGRAM` (UDP) — no handshake, no guaranteed delivery; contrast with TCP.
4. **A tiny TLS client** (lesson 03, Module 20): wrap the socket with `ssl` to do HTTPS; inspect the certificate — the DNS→TCP→**TLS**→HTTP flow.
5. **Concurrency with asyncio** (Module 9): rebuild the server with `asyncio` (an event loop) to handle thousands of connections on one thread — contrast with the thread-per-client model.
6. **"What happens when you type a URL" script:** print each step (parse URL → DNS → TCP connect → HTTP request → response) with timings (lesson 01).

---

# 10. Common Pitfalls

- **TCP is a byte stream, not messages (lesson 02):** one `recv` may return part of a message or several messages merged. Use **framing** (Milestone 2) — the framing test proves it with a 100 KB message.
- **HTTP needs `\r\n` line endings and a blank line** (lesson 03): headers end with `\r\n`, and a blank `\r\n\r\n` separates headers from the body. Getting this wrong makes browsers reject the response.
- **`Content-Length` must match the body** (lesson 03): mismatched length hangs or truncates the client. Compute it from the encoded body bytes.
- **`SO_REUSEADDR`:** without it, restarting the server quickly fails with "address already in use" (the OS holds the port briefly — Module 8).
- **No timeout = hang forever (lesson 02):** always `settimeout` on client sockets; the network is unreliable (lesson 01). Blocking `recv` on a dead peer never returns otherwise.
- **Blocking accept:** the single-threaded server handles one client at a time; use threads (Milestone 5) or async for concurrency (Module 9).

---

# 11. What This Teaches (concept callbacks)

- **Sockets & the client-server model (lesson 01, Module 8 l.02):** bind/listen/accept/connect are the OS syscalls that move bytes; `accept`/`connect` trigger the TCP 3-way handshake (lesson 02).
- **TCP is a byte stream → framing (lesson 02):** you hit the gotcha and fixed it with length-prefix framing — the reliable, ordered stream carries bytes, not messages.
- **HTTP is text over TCP (lesson 03):** you parsed a request line + headers and built a status/headers/body response — HTTP demystified as structured text on a byte stream.
- **DNS → TCP → HTTP (lesson 01/03):** your `fetch` implements "what happens when you type a URL" — resolve the name, open the connection, send the request, read the response.

---

# 12. Next Project Connection

Your servers handle requests — but real apps must **store and query data** behind those requests. The next project builds a **mini database** with a **B-tree index** (fast lookups) and **write-ahead-log transactions** (crash-safe, atomic) — the persistence layer behind a web service.

Next: **[Databases — Project: Mini Database (B-tree Index + WAL Transactions)](../15%20-%20Databases/04%20-%20Project%20-%20Mini%20Database.md)** — build a key-value store with a B-tree index for O(log n) lookups and a write-ahead log for atomic, durable transactions.

> **You built the servers that receive requests (here); next you build the database they query.** The projects continue through the application layer.

---

## Notes
The parsing, framing, and DNS tests are **deterministic** and pass reliably (`socketpair` lets the framing test run without a real network). The **servers** are meant to be *run and hit* — open `http_server()`'s URL in a browser or `curl` it to see your hand-built HTTP response render. The **framing gotcha** (Milestone 2) is the key lesson: send a 100 KB message and watch reassembly work, proving TCP is a stream (lesson 02).
