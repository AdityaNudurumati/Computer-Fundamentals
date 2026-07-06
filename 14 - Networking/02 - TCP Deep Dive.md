# TCP Deep Dive — Reliable Delivery Over an Unreliable Network

> **Deep-dive 02 of Module 14 ([Networking](./01%20-%20Networking.md)).** Lesson 01 introduced TCP vs UDP and the 3-way handshake; here we go deep on *how* TCP turns a lossy, unordered network into a reliable, ordered byte stream — sequence numbers, acknowledgments, flow control, and congestion control. Prerequisites: Module 14 lesson 01, Module 8 lesson 02 (sockets/syscalls).

---

# 1. Definition

### What is TCP, precisely?

**TCP (Transmission Control Protocol)** is a transport-layer protocol that provides a **reliable, ordered, connection-oriented byte stream** on top of the unreliable, best-effort **IP** layer (lesson 01). It guarantees that the bytes you send arrive **completely, in order, and without duplication** — or the connection fails and you're told.

> **Recall (lesson 01):** the transport layer sits above IP (which just forwards packets, possibly losing/reordering/duplicating them). **TCP** adds reliability; **UDP** doesn't. TCP powers the web, APIs, email, file transfer — anything that must arrive intact.

> **New words:**
> - **Segment:** TCP's unit of data (a chunk of the byte stream + a TCP header).
> - **Sequence number:** a per-byte counter letting the receiver order bytes and detect gaps.
> - **Acknowledgment (ACK):** the receiver telling the sender "I've received up to byte N."
> - **Window:** how many bytes may be "in flight" (sent but not yet acknowledged) at once.

### Why does TCP exist? What problem does it solve?

The underlying network (IP) is **best-effort**: packets can be **lost, reordered, duplicated, or delayed** (the fallacies of distributed computing — Module 19 preview). But applications need a *reliable* stream — a downloaded file with one missing byte is corrupt; an HTTP response out of order is garbage. TCP bridges this gap: it takes the messy, lossy packet service and presents a clean abstraction — *"a pipe where bytes come out exactly as they went in."* It also prevents senders from overwhelming slow receivers (**flow control**) or a congested network (**congestion control**).

> **Why a Software Engineer needs this:** TCP underlies nearly all your networked code (HTTP, databases, RPC). Understanding it explains latency (round trips, handshake cost), throughput (windows, bandwidth-delay product), why connections are expensive to open (reuse them!), why retransmission/timeouts cause tail latency, and how congestion control shapes real performance. It's foundational to networking (Module 14) and system design (Module 18).

---

# 2. Real-world Analogy

### The "numbered-pages by mail with return receipts" analogy

You must send a 100-page document to a friend, but the postal service (IP) is unreliable — pages can get lost, arrive out of order, or be duplicated. How do you guarantee your friend reads the exact document?

- **Number every page (sequence numbers):** so your friend can reassemble them in order even if they arrive scrambled, and detect a missing page (a gap).
- **Ask for return receipts (ACKs):** your friend mails back "got pages 1–30." If you don't get a receipt for page 31 within a reasonable time, you **resend** it (retransmission on timeout).
- **Don't flood a slow reader (flow control):** if your friend says "my desk only holds 10 pages at a time," you send at most 10 before waiting for receipts — you match their pace.
- **Don't clog the postal network (congestion control):** if lots of your mail is getting lost, the network is overloaded, so you *slow down* sending; when mail flows smoothly, you speed up.
- **Agree to start first (handshake):** before mailing, you exchange "ready?" / "ready!" so both sides agree on starting page numbers.

That entire protocol — numbering, receipts, resends, pacing to the reader and the network, and a startup handshake — *is* TCP.

---

# 3. Internal Working

### The connection lifecycle: handshake → data → teardown

```
   OPEN (3-way handshake, lesson 01): agree on initial sequence numbers, establish the connection.
     Client ──SYN(seq=x)──▶ Server
     Client ◀─SYN-ACK(seq=y, ack=x+1)── Server
     Client ──ACK(ack=y+1)──▶ Server        → connection established
   DATA TRANSFER: reliable, ordered byte stream (sequence numbers + ACKs + retransmission).
   CLOSE (4-way teardown): each side sends FIN and gets an ACK to close its direction gracefully.
   → Opening costs a full round trip BEFORE any data (why connection reuse matters — Module 14 l.03).
```

### Reliability: sequence numbers, ACKs, and retransmission

```
   • Every byte has a SEQUENCE NUMBER. The sender labels each segment with the seq of its first byte.
   • The receiver sends ACKs: "I have everything up to byte N" (cumulative acknowledgment).
   • If the sender doesn't get an ACK before a TIMEOUT (RTO — retransmission timeout), it RESENDS.
   • The receiver REORDERS out-of-order segments (buffers them) and DISCARDS duplicates.
   → Result: a lossy/unordered network becomes an ordered, gap-free byte stream. This is TCP's core job.
```

### Flow control: don't overwhelm the receiver (the sliding window)

> **New word — "flow control":** the receiver tells the sender how much buffer space it has (the **receive window**), so the sender never sends more than the receiver can hold.
```
   The receiver advertises a WINDOW SIZE in each ACK: "I can accept W more bytes."
   The sender may have at most W bytes UNACKNOWLEDGED (in flight) at once — the SLIDING WINDOW.
   As ACKs arrive, the window "slides" forward, allowing more to be sent.
   → If the receiver is slow (window → 0), the sender pauses. Prevents fast sender / slow receiver overload.
```

### Congestion control: don't overwhelm the network

> **New word — "congestion control":** TCP infers network congestion (from packet loss / delay) and throttles its sending rate to avoid collapsing the shared network.
```
   The sender keeps a CONGESTION WINDOW (cwnd) — a self-imposed limit separate from the receiver's window.
   SLOW START: begin small, DOUBLE cwnd each round trip (exponential ramp-up) until loss/threshold.
   CONGESTION AVOIDANCE: after the threshold, grow cwnd LINEARLY (cautious).
   ON LOSS (a congestion signal): SHRINK cwnd sharply (e.g., halve it) and back off, then rebuild.
   → This "additive increase, multiplicative decrease" (AIMD) makes many TCP flows share a link fairly
     and keeps the network from collapsing. Actual sending rate = min(receive window, congestion window).
```

### Bandwidth-delay product (why windows limit throughput)

```
   Max throughput ≈ WINDOW SIZE / RTT.  The BANDWIDTH-DELAY PRODUCT (bandwidth × RTT) is how much
   data must be "in flight" to keep a fat, long link full.
   → On high-latency links (satellite, cross-continent), a small window CAPS throughput regardless of
     bandwidth (ties to lesson 01: latency ≠ bandwidth). Large windows (window scaling) fix this.
```

---

# 4. Step-by-Step Explanation

### Step 1 — Reliable delivery, traced

```
   Sender sends bytes 1-1000 (seq=1), 1001-2000 (seq=1001), 2001-3000 (seq=2001).
   • Receiver gets 1-1000, 2001-3000 (the 1001-2000 segment was LOST).
   • Receiver ACKs "up to 1000" (can't ACK past the gap — cumulative ACK). It BUFFERS 2001-3000.
   • Sender's timer for 1001-2000 expires → RETRANSMITS it.
   • Receiver now has 1-3000 → ACKs "up to 3000". Bytes delivered to the app IN ORDER.
   → The app never sees the loss/reordering — TCP hid it (Section 1's abstraction).
```

### Step 2 — Fast retransmit (don't always wait for a timeout)

```
   Waiting for a timeout is slow. Optimization: if the receiver keeps getting later segments but
   is missing one, it sends DUPLICATE ACKs ("still stuck at 1000"). Three duplicate ACKs →
   the sender FAST-RETRANSMITS the missing segment immediately, without waiting for the timeout.
   → Reduces the latency penalty of a single lost packet.
```

### Step 3 — Flow control in action (sliding window)

```
   Receiver advertises window = 4000 bytes.
   Sender may send up to 4000 unacknowledged bytes, then must WAIT for ACKs to slide the window.
   If the receiver's app is slow to read, its buffer fills → it advertises a SMALLER window →
   sender slows → window may reach 0 → sender pauses until the receiver frees buffer space.
   → Matches the sender's rate to the receiver's consumption rate.
```

### Step 4 — Congestion control lifecycle

```
   Connection starts: cwnd small (slow start) → doubles each RTT → ramps up fast.
   Reaches ssthresh → switch to congestion avoidance → cwnd grows +1 segment per RTT (linear).
   Packet loss detected → congestion! → cwnd cut (e.g., halved), ssthresh lowered → rebuild.
   → The classic "sawtooth" cwnd graph: ramp up, back off on loss, ramp up again. Shares links fairly.
```

### Step 5 — The handshake/teardown cost (why reuse connections)

```
   Opening a TCP connection = 1 round trip (SYN, SYN-ACK, ACK) BEFORE any data.
   Add TLS (Module 14 l.03) = more round trips. On high-RTT links this dominates small requests.
   → HTTP KEEP-ALIVE and connection POOLS reuse connections to avoid re-paying the handshake per
     request. HTTP/2 multiplexes many requests on one connection. (Module 14 l.03 / Module 18.)
```

### Step 6 — TCP vs UDP, revisited with mechanism (lesson 01)

```
   TCP: handshake + seq/ACK + retransmit + flow/congestion control → RELIABLE, ORDERED, but with
        overhead and head-of-line blocking (a lost packet stalls later in-order delivery).
   UDP: none of that — just send datagrams. FAST, no setup, but lossy/unordered. The APP must
        handle any reliability it needs.
   → Live video/games/DNS use UDP (a late packet is worse than a lost one; app-level recovery).
     HTTP/3 famously runs over UDP (QUIC) to avoid TCP's head-of-line blocking (Module 14 l.03).
```

---

# 5. Visual Diagrams

### Connection lifecycle

```
   OPEN:   Client ─SYN→ Server ; Client ←SYN-ACK─ Server ; Client ─ACK→ Server   (1 RTT)
   DATA:   Client ⇄ Server  (reliable, ordered byte stream: seq/ACK/retransmit/windows)
   CLOSE:  each side ─FIN→ / ←ACK─  (graceful 4-way teardown)
```

### Reliability: loss + retransmit

```
   send seq=1(ok), seq=1001(LOST), seq=2001(ok, buffered)
   receiver ACKs "up to 1000" (gap at 1001) ─┐
   sender timeout (or 3 dup-ACKs) → RETRANSMIT seq=1001 ─┘
   receiver now has 1..3000 → ACK "up to 3000" → app gets bytes IN ORDER
```

### Congestion window sawtooth (AIMD)

```
   cwnd
    │        /|        /|         /|
    │       / |       / |        / |     slow start (exponential) then linear growth;
    │   ___/  |   ___/  |    ___/  |     on LOSS → sharp cut (multiplicative decrease)
    │__/      |__/      |___/      |
    └───────────────────────────────▶ time
   Ramp up, back off on loss, ramp up again → fair sharing + avoids network collapse.
```

---

# 6. Examples

**A lost packet, hidden from the app:** downloading a file, one segment is lost; TCP retransmits it and reorders — your file arrives byte-perfect and you never knew (Step 1). That's the reliability abstraction doing its job.

**Head-of-line blocking:** on a page loading many resources over one TCP connection, a single lost packet stalls *everything* behind it in the byte stream (Step 6) — a motivation for HTTP/3 over UDP/QUIC (Module 14 l.03).

**Latency caps throughput:** on a high-RTT satellite link, throughput ≈ window/RTT (Section 3), so a small window starves a fast link (Step: bandwidth-delay product) — bandwidth alone doesn't help (lesson 01's latency≠bandwidth).

**Connection reuse win:** an API client that opens a new TCP+TLS connection per request pays multiple round trips each time; switching to a connection pool / keep-alive dramatically cuts latency (Step 5) — a common real optimization (Module 18).

---

# 7. Programming Connection

### TCP sockets (the reliable stream you already use — Module 8 lesson 02)
```python
import socket
# TCP client — you get a reliable, ordered byte STREAM (TCP hides loss/reordering)
s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)   # SOCK_STREAM = TCP
s.connect(("example.com", 80))                           # triggers the 3-way handshake (Step 5)
s.sendall(b"GET / HTTP/1.1\r\nHost: example.com\r\nConnection: close\r\n\r\n")
data = s.recv(4096)                                      # bytes arrive in order, gap-free
s.close()                                                # FIN teardown
```

### recv() returns a STREAM, not messages (a classic gotcha)
```python
# ❌ TCP is a BYTE STREAM, not message-framed: one recv() may return partial or multiple "messages"
chunk = s.recv(1024)     # could be half a message, or 1.5 messages — TCP doesn't preserve boundaries
# ✅ you must FRAME messages yourself (length-prefix or delimiter), then reassemble:
def recv_exact(sock, n):
    buf = b""
    while len(buf) < n:
        part = sock.recv(n - len(buf))
        if not part: raise ConnectionError("closed")
        buf += part
    return buf            # reads EXACTLY n bytes across multiple TCP segments
```

### Reuse connections (avoid re-handshaking — Step 5)
```python
import requests
session = requests.Session()      # reuses the underlying TCP connection (keep-alive) across requests
for url in urls:
    session.get(url)               # ✅ no new handshake per request → much faster (Module 18)
```

### Tune timeouts (the network is unreliable — lesson 01)
```python
s.settimeout(5)   # don't block forever on a stalled connection; retransmission/timeouts cause tail latency
```

> **Unifying idea:** TCP turns IP's lossy packets into the reliable byte stream your `socket`/`requests`/HTTP code depends on — via sequence numbers, ACKs, retransmission, and windows. Understanding it explains connection cost (reuse them!), message framing (TCP is a stream), and why latency/loss shape real throughput.

---

# 8. Segment/State Representation

A TCP segment header (the metadata around your bytes) and connection state:
```
   TCP segment = [ TCP header | your data bytes ]
   Header fields (key ones):
   ┌────────────┬────────────┬───────────────┬────────────┬─────────┬─────────────┐
   │ src port   │ dst port   │ SEQUENCE #    │ ACK #      │ flags   │ WINDOW size │
   │ (which app)│ (which app)│ (byte order)  │ (got up to)│ SYN/ACK/│ (flow ctrl) │
   │            │            │               │            │ FIN/... │             │
   └────────────┴────────────┴───────────────┴────────────┴─────────┴─────────────┘
   → wrapped inside an IP packet (src/dst IP) inside a link frame (lesson 01's encapsulation).

   Sender's view of the stream (sliding window):
   [ acked bytes ][ sent, awaiting ACK ][ can send now (within window) ][ can't send yet ]
                   └──────── in flight (≤ min(recv window, cwnd)) ───────┘
```
Sequence/ACK numbers and window sizes are multi-byte fields in **big-endian network byte order** (Binary lesson 04) — the endianness that matters on the wire.

---

# 9. Common Misconceptions

**❌ "TCP guarantees my message arrives instantly / can't fail."**
✅ TCP guarantees *reliable, ordered* delivery **while the connection holds** — but connections drop, time out, or stall; retransmission adds latency. Always set timeouts and handle failure (lesson 01).

**❌ "recv() returns exactly one message I sent."**
✅ TCP is a **byte stream** with no message boundaries — one `recv` may return partial or multiple messages. You must **frame** messages yourself (length-prefix/delimiter) (Section 7).

**❌ "More bandwidth always means faster TCP transfers."**
✅ Throughput ≈ window/RTT; on high-latency links a small window caps throughput regardless of bandwidth (bandwidth-delay product). Latency and window size matter as much as bandwidth (lesson 01).

**❌ "Opening a connection is cheap, so open one per request."**
✅ Each open costs a round-trip handshake (plus TLS — Module 14 l.03). **Reuse** connections (keep-alive/pools; HTTP/2 multiplexing) to avoid re-paying it (Step 5, Module 18).

**❌ "TCP and UDP differ only in speed."**
✅ TCP adds reliability, ordering, flow & congestion control (and head-of-line blocking); UDP has none — the app must add any reliability. The choice is about *guarantees vs latency*, not just "fast/slow" (lesson 01, Step 6).

**❌ "Congestion control is optional / just slows me down."**
✅ It's essential — it prevents network collapse and shares links fairly (AIMD). Without it, everyone flooding would melt down the shared network (Step 4).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What does TCP provide that IP doesn't? (Reliable, ordered stream.)
2. Explain the 3-way handshake. (Lesson 01.)
3. TCP vs UDP — when to use each? (Lesson 01.)

**Intermediate**
4. How does TCP achieve reliability? (Sequence numbers, ACKs, retransmission.)
5. What is flow control (the sliding/receive window)?
6. Why is TCP a "byte stream," and what problem does that create for apps? (Framing.)

**Advanced**
7. Explain congestion control (slow start, AIMD) and why it exists.
8. What is the bandwidth-delay product and how does it limit throughput? (Latency≠bandwidth.)
9. What is head-of-line blocking, and how does HTTP/3 (QUIC over UDP) address it? (Module 14 l.03.)
10. Why is connection reuse important, and how do keep-alive/HTTP/2 help? (Module 18.)

---

# 11. Practice Questions

**Conceptual**
1. Explain how TCP turns a lossy, unordered network into a reliable ordered stream.
2. Why is flow control (receiver-driven) different from congestion control (network-driven)?

**Reasoning**
3. A segment is lost. Describe two ways TCP detects it and recovers (timeout vs fast retransmit).
4. On a 200 ms RTT link with a 64 KB window, estimate max throughput. *(64 KB / 0.2 s ≈ 320 KB/s)*

**Prediction**
5. You `recv(1024)` once and assume it's a full message; sometimes it's half. Why, and the fix?
6. Your API is slow because it opens a fresh TCP+TLS connection per call. What fixes it? (Module 18.)

**Numerical**
7. How many round trips before the first byte of application data on a plain TCP connection? *(1 — the handshake)*

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw the 3-way handshake with SEQ/ACK numbers, then a data exchange, then FIN teardown.
2. Trace a lost segment: show the ACKs and the retransmission (Step 1).
3. Sketch the congestion-window sawtooth and label slow start, avoidance, and loss.
4. Explain, with the sliding window, why a slow receiver throttles a fast sender.

---

# 13. Programming Exercises (Python)

**1 — TCP echo server + client (see the reliable stream):**
```python
# server.py
import socket
srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
srv.bind(("127.0.0.1", 9100)); srv.listen()
conn, addr = srv.accept()          # 3-way handshake completes here
data = conn.recv(1024)             # ordered, gap-free bytes (TCP hid any loss)
conn.sendall(b"echo:" + data); conn.close()
# client.py: c=socket.socket(); c.connect(("127.0.0.1",9100)); c.sendall(b"hi"); print(c.recv(1024))
```

**2 — Message framing over the byte stream (fix the gotcha):**
```python
import struct
def send_msg(sock, payload: bytes):
    sock.sendall(struct.pack("!I", len(payload)) + payload)   # 4-byte length prefix (big-endian)
def recv_msg(sock):
    raw_len = recv_exact(sock, 4)
    (length,) = struct.unpack("!I", raw_len)
    return recv_exact(sock, length)                            # read exactly 'length' bytes
def recv_exact(sock, n):
    buf = b""
    while len(buf) < n:
        part = sock.recv(n - len(buf))
        if not part: raise ConnectionError("closed")
        buf += part
    return buf
# Now messages are correctly reassembled regardless of how TCP splits them into segments.
```

**3 — Connection reuse vs per-request (measure the handshake cost):**
```python
import requests, time
urls = ["https://example.com"] * 20
t=time.time(); [requests.get(u) for u in urls]; print("new conn each:", round(time.time()-t,2))
s = requests.Session()
t=time.time(); [s.get(u) for u in urls]; print("reused (keep-alive):", round(time.time()-t,2))
```

---

# 14. Debugging Exercises (conceptual)

**1 — Assuming message boundaries on TCP:**
```python
msg = sock.recv(1024)            # ❌ may be partial or multiple messages (byte stream!)
# ✅ frame messages (length-prefix/delimiter) and reassemble with recv_exact (Section 7)
```

**2 — No timeout on a stalled connection:**
```python
sock.recv(1024)                  # ❌ blocks forever if the peer stalls / network drops
sock.settimeout(5)               # ✅ bound the wait; handle timeouts/retries (lesson 01)
```

**3 — New connection per request (handshake tax):**
```python
for u in urls: requests.get(u)   # ❌ new TCP+TLS handshake each time → slow on high RTT
s = requests.Session(); [s.get(u) for u in urls]   # ✅ reuse the connection (Step 5)
```

---

# 15. Summary

- **TCP** provides a **reliable, ordered, connection-oriented byte stream** over unreliable **IP** (lesson 01). It hides packet loss, reordering, and duplication from the application.
- **Reliability** = **sequence numbers** (order + gap detection) + **cumulative ACKs** + **retransmission** (on timeout, or **fast retransmit** after 3 duplicate ACKs).
- **Flow control** (the receiver's advertised **window**) matches the sender to the receiver's pace; **congestion control** (**slow start** + **AIMD** on the congestion window) matches the sender to the network, sharing links fairly and preventing collapse. Sending rate = **min(receive window, congestion window)**.
- Throughput ≈ **window / RTT** (bandwidth-delay product) — on high-latency links, window size caps throughput regardless of bandwidth (lesson 01's latency≠bandwidth).
- TCP is a **byte stream** (no message boundaries → you must **frame** messages), and opening a connection costs a **round-trip handshake** (+TLS — Module 14 l.03) → **reuse connections** (keep-alive/pools/HTTP-2) to avoid re-paying it.

---

# 16. Key Takeaways

1. **TCP turns lossy packets into a reliable ordered stream** — via sequence numbers, ACKs, and retransmission (the abstraction your networked code relies on).
2. **Flow control protects the receiver; congestion control protects the network** — both cap the in-flight window; sending rate is the min of the two.
3. **TCP is a byte stream, not messages** — frame your own messages (length-prefix/delimiter).
4. **Latency and window size shape throughput** (bandwidth-delay product) — bandwidth alone isn't enough (lesson 01).
5. **Connections are expensive to open — reuse them** (keep-alive, pools, HTTP/2) to avoid handshake/TLS round trips (Module 18).

---

# 17. Next Deep-Dive Connection

TCP delivers bytes reliably — but the **web** is built on higher-level protocols that ride on TCP: **HTTP** (request/response), **DNS** (names → IPs), and **TLS** (encryption). How do those work, and how do HTTP/2 and HTTP/3 improve on the basics?

Next: **[03 - HTTP, DNS & TLS in Depth](./03%20-%20HTTP%20DNS%20and%20TLS.md)** — HTTP methods/status/headers and the HTTP/1.1→2→3 evolution (including QUIC over UDP to beat head-of-line blocking), DNS resolution and caching, and how TLS provides encryption/authentication (bridging to Security, Module 20).

> **TCP (here) is the reliable pipe; HTTP/DNS/TLS (next) are the application protocols that ride it to power the web.** The Application layer's deep-dives continue.

---

## Answers to Section 11
- **Q3:** (1) **Timeout (RTO):** no ACK arrives before the retransmission timer expires → resend. (2) **Fast retransmit:** three duplicate ACKs (receiver stuck at the same byte) signal a gap → resend immediately without waiting for the timeout.
- **Q4:** ≈ 64 KB / 0.2 s = **320 KB/s** (window/RTT) — the small window caps throughput despite any available bandwidth.
- **Q5:** TCP is a **byte stream** with no message boundaries; one `recv` may return a partial or combined message. Fix: **frame** messages (length-prefix or delimiter) and reassemble with a `recv_exact` loop (Section 7).
- **Q6:** Opening a TCP+TLS connection per call pays multiple round trips each time; **reuse connections** via keep-alive / a connection pool (`requests.Session`) or HTTP/2 multiplexing (Step 5, Module 18).
- **Q7:** **1 round trip** (the 3-way handshake) before the first application byte on plain TCP (more if TLS is added — Module 14 l.03).
