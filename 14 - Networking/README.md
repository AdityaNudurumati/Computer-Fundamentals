# Networking (Module 14)

How a request travels from your program to a server across the world and back. Begins the Application layer.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Networking](./01%20-%20Networking.md) | The TCP/IP layers & encapsulation, IP/port/socket, TCP vs UDP + the 3-way handshake, DNS, HTTP/HTTPS, latency vs bandwidth, "what happens when you type a URL", REST, CDNs, and network byte order |
| 02 | [TCP Deep Dive](./02%20-%20TCP%20Deep%20Dive.md) | Sequence numbers/ACKs/retransmission, flow control (sliding window), congestion control (slow start & AIMD), bandwidth-delay product, TCP as a byte stream (framing), and connection reuse |
| 03 | [HTTP, DNS & TLS](./03%20-%20HTTP%20DNS%20and%20TLS.md) | HTTP methods/status/headers & the 1.1→2→3 evolution (head-of-line blocking, QUIC), DNS resolution & caching/TTL, and the TLS handshake (certificates, encryption, the trust chain) |
| 04 | 🛠️ [Project — TCP Server/Client + Mini HTTP Server](./04%20-%20Project%20-%20TCP%20and%20HTTP%20Server.md) | **Build it:** a TCP echo server/client with message framing (TCP is a byte stream), a minimal HTTP server parsing requests → responses, and a DNS resolver — the DNS→TCP→HTTP flow, hands-on |

## Where this sits in the roadmap

```
   Language layer (done: Modules 11–13)
   →  MODULE 14: Networking   ← you are here (starts the Application layer)
      MODULE 15: Databases ...
```

> **The one idea to carry forward:** *Layering + encapsulation tames the internet's complexity — each layer trusts the ones below.* Latency ≠ bandwidth (reduce round trips, use CDNs); the network is unreliable (use timeouts + retries); every `fetch`/`requests` call is sockets → syscalls → bytes → bits.
