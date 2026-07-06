# Security (Module 20)

Protecting systems, data, and users. Cross-cutting — it touches every module you've studied.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Security](./01%20-%20Security.md) | The CIA triad, authentication vs authorization, password hashing (bcrypt+salt), cryptography (symmetric/asymmetric/hashing/TLS), OWASP Top 10, SQL injection & XSS, buffer overflows & Spectre, and defensive principles (least privilege, validate input, secure defaults) |
| 02 | [Cryptography in Depth](./02%20-%20Cryptography%20in%20Depth.md) | Symmetric (AES) vs asymmetric (RSA/ECC), hashing (integrity/passwords), key exchange (Diffie-Hellman), how TLS combines them, digital signatures, Kerckhoffs's principle, and secure randomness |
| 03 | [Web Vulnerabilities & Secure Coding](./03%20-%20Web%20Vulnerabilities%20and%20Secure%20Coding.md) | Injection (SQL/command), XSS, CSRF, broken access control (IDOR), the two unifying principles ("data≠code", "never trust the client"), least privilege & defense in depth |
| 04 | 🛠️ [Project — Secure Auth + Vulnerability Lab](./04%20-%20Project%20-%20Secure%20Auth%20and%20Vuln%20Lab.md) | **Build it:** bcrypt+salt password hashing & secure tokens, then *exploit and fix* SQL injection (`' OR '1'='1`) and XSS (`<script>`) with parameterized queries and output escaping |

## Where this sits in the roadmap

```
   Distributed Systems (done)
   →  MODULE 20: Security   ← you are here (cross-cutting)
      MODULE 21: Cloud Fundamentals ...
```

> **The one idea to carry forward:** *Never mix untrusted data with code* (the rule behind injection/XSS defenses), *never store plaintext passwords or roll your own crypto*, and *validate all input on the server with least privilege*. The internals you learned (the stack, speculation, the network) are the attack surfaces — understanding them is how you defend them.
