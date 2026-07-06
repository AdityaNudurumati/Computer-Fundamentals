# Security — Protecting Systems, Data, and Users

> **Module 20 of the [ROADMAP](../ROADMAP.md).** Prerequisites: cross-cutting — draws on [Networking](../14%20-%20Networking/) (TLS), [Databases](../15%20-%20Databases/) (SQL injection), [CPU Internals](../06%20-%20CPU%20Internals/) (Spectre), [Computer Architecture](../05%20-%20Computer%20Architecture/)/[Memory Hierarchy](../07%20-%20Memory%20Hierarchy/) (buffer overflows), [Operating Systems](../08%20-%20Operating%20Systems/) (privileges). Security touches *every* module.

---

# 1. Definition

### What is security?

**Computer security** (cybersecurity) is the practice of protecting systems, data, and users from unauthorized access, damage, theft, and disruption. It's about ensuring systems do **only what they should** — and nothing they shouldn't — even when facing a determined attacker.

The foundational goals are the **CIA triad**:
```
   CONFIDENTIALITY: only authorized parties can read the data (encryption, access control).
   INTEGRITY:       data can't be tampered with undetected (hashing, signatures).
   AVAILABILITY:    the system stays up for legitimate users (DDoS protection, redundancy).
```

> **New word — "threat model":** an analysis of *who* might attack, *what* they want, and *how* they might try — so you defend the things that actually matter against realistic attacks, rather than everything equally.

### Why does security matter? Why is it every engineer's job?

Software runs the world's money, communication, and infrastructure. A single vulnerability can leak millions of users' data, enable fraud, or take down critical services. Attackers are constant and automated. Recall the distributed-systems fallacy *"the network is secure"* (Module 19) — it never is.

Security can't be bolted on at the end; it must be designed in at **every layer** you've studied. A weakness anywhere (a SQL query, a memory bug, a misconfigured server) can compromise the whole system.

> **Why a Software Engineer needs this:** *every* engineer writes code that handles untrusted input, credentials, or sensitive data. Security bugs are among the most damaging and are heavily scrutinized in reviews and interviews. Understanding attacks lets you write code that resists them — and much of it builds directly on the internals you already learned.

---

# 2. Real-world Analogy

### The "securing a house" analogy

Protecting a system is like protecting a house against burglars:
- **Locks on doors (authentication):** prove you're allowed in (a key = a password/token).
- **Different keys for different rooms (authorization):** the cleaner can enter the kitchen but not the safe (least privilege).
- **A safe for valuables (encryption):** even if a burglar gets in, the valuables are unreadable without the combination.
- **Tamper-evident seals (integrity/hashing):** you can tell if someone opened a package.
- **Not hiding the key under the doormat (no hardcoded secrets):** obvious, yet common.
- **Checking IDs, not trusting claims (validate all input):** don't believe "I'm the plumber" without verification — the root of injection attacks.
- **Assume burglars will try (threat modeling):** design for attack, not just honest users.

Security is **layers of defense** (defense in depth): if one fails, others still protect you — just like the distributed-systems idea of no single point of failure, applied to attacks.

---

# 3. Internal Working

### Authentication vs authorization (often confused)

> **New words:**
> - **Authentication (authN):** verifying *who you are* (login: password, token, biometrics).
> - **Authorization (authZ):** verifying *what you're allowed to do* (permissions: can this user delete that record?).
> Authentication comes first (prove identity), then authorization (check permissions). Confusing them causes serious bugs (e.g., a logged-in user accessing another user's data — "broken access control", the #1 OWASP risk).

### How passwords are stored (never in plaintext)

Storing passwords as plaintext is catastrophic — one breach exposes everyone. Instead:
```
   1. HASH the password with a slow, one-way function (bcrypt, argon2, scrypt).
      A hash is irreversible: you can't get the password back from the hash.
   2. Add a unique random SALT per user before hashing → identical passwords get
      different hashes, and precomputed "rainbow tables" become useless.
   3. On login: hash the entered password (with the stored salt) and compare hashes.
   → The database never stores the actual password. A breach leaks only slow-to-crack hashes.
```
> **Why slow hashes?** Fast hashes (like SHA-256 alone) let attackers try billions of guesses/second. bcrypt/argon2 are deliberately slow (and memory-hard) to make brute-forcing infeasible. **Never use plain SHA/MD5 for passwords.**

### Cryptography basics (building on Binary — it's all bit math)

```
   SYMMETRIC encryption (AES): one shared secret key encrypts AND decrypts. Fast.
        Problem: how do both sides get the key securely? (key exchange)
   ASYMMETRIC encryption (RSA, ECC): a KEY PAIR — a public key (shareable) and a
        private key (secret). Encrypt with the public key → only the private key decrypts.
        Sign with the private key → anyone verifies with the public key (integrity/authenticity).
   HASHING (SHA-256): one-way fingerprint of data — used for integrity checks and
        (with salt + slowness) passwords. Not encryption (can't be reversed).
   TLS (HTTPS, Module 14): uses ASYMMETRIC crypto to safely exchange a SYMMETRIC session
        key, then encrypts the conversation with the fast symmetric key. Best of both.
```

### How TLS secures a connection (ties Module 14 + crypto)

```
   1. Client connects; server presents a CERTIFICATE (its public key, signed by a
      trusted Certificate Authority) → proves the server is who it claims (authenticity).
   2. They use asymmetric crypto to agree on a shared SYMMETRIC session key.
   3. All further traffic is encrypted with that fast symmetric key (confidentiality)
      and integrity-protected (tamper detection).
   → This is the padlock in your browser: encrypted, authenticated, tamper-proof.
```

---

# 4. Step-by-Step Explanation

### Step 1 — The OWASP Top 10 mindset (the most common web vulnerabilities)

You don't need to memorize all ten, but internalize the biggest classes:
```
   BROKEN ACCESS CONTROL: users doing things they shouldn't (authZ failures). #1 risk.
   INJECTION (SQL, command): untrusted input treated as code (Step 2).
   CRYPTOGRAPHIC FAILURES: weak/missing encryption, plaintext passwords.
   XSS (Cross-Site Scripting): injecting malicious scripts into web pages (Step 3).
   CSRF (Cross-Site Request Forgery): tricking a logged-in user's browser into acting.
   SECURITY MISCONFIGURATION: default passwords, open ports, verbose errors.
   VULNERABLE DEPENDENCIES: using libraries with known holes (supply chain).
```

### Step 2 — SQL injection (the classic, ties to Module 15)

Untrusted input is concatenated into a query, so the input becomes *code*:
```
   ❌ query = "SELECT * FROM users WHERE name = '" + user_input + "'"
   Attacker enters:   '; DROP TABLE users; --
   Resulting query:   SELECT * FROM users WHERE name = ''; DROP TABLE users; --'
   → the database executes the injected command! Data stolen or destroyed.
```
**The fix — parameterized queries (Module 15):** send the query and the data *separately* so input is always treated as data, never code:
```python
   cur.execute("SELECT * FROM users WHERE name = ?", (user_input,))   # ✅ safe
```
> **General principle: never mix untrusted data with code.** This same idea underlies preventing command injection, XSS, and more — the boundary between "code" and "data" (a theme from Binary/Compilers) must be enforced.

### Step 3 — XSS (injecting code into the browser)

If a site displays user input without escaping it, an attacker can inject a `<script>`:
```
   Attacker posts a comment:  <script>steal(document.cookie)</script>
   Other users' browsers RUN that script → session/cookie theft.
   Fix: ESCAPE/encode output (turn < into &lt;), use a Content-Security-Policy,
        and never inject untrusted data into HTML/JS.
```

### Step 4 — Memory-safety attacks (ties to Modules 5–7, 11)

Low-level languages (C/C++) let bugs become exploits:
```
   BUFFER OVERFLOW: writing past an array's bounds overwrites adjacent memory —
        including the function's RETURN ADDRESS on the stack (Module 5). An attacker
        overwrites it to jump to their own malicious code. Classic remote exploit.
   USE-AFTER-FREE: using memory after it's freed (Modules 12–13) → hijackable.
   Defenses: memory-safe languages (Rust, Java, Python), and OS/compiler protections:
        ASLR (randomize memory addresses so attackers can't predict them),
        DEP/NX (mark stack non-executable), stack canaries (detect overflow).
   SPECTRE/MELTDOWN (Module 6): speculative execution leaks data via cache timing —
        a hardware side-channel; a performance feature became a security hole.
```
> This is why the internals you learned matter for security: an overflow is meaningful only if you understand the stack (Module 5) and memory (Module 7); Spectre only if you understand speculation (Module 6).

### Step 5 — Tokens, sessions, and modern auth

```
   SESSION + COOKIE: server stores a session; browser holds a session ID cookie.
   JWT (JSON Web Token): a signed token the client holds; the server verifies the
        signature (no server-side session needed) — stateless, scales well (Module 18).
   OAuth / OpenID Connect: "Log in with Google" — delegate authentication to a trusted
        provider; your app gets a token, never the user's password.
   → Always transmit these over HTTPS (Module 14); a stolen token = a stolen identity.
```

### Step 6 — Core defensive principles

```
   LEAST PRIVILEGE: give each user/service the MINIMUM access needed (Module 8's
        user/kernel modes are this idea in the OS). Limits blast radius of a compromise.
   DEFENSE IN DEPTH: multiple layers; don't rely on one control.
   VALIDATE ALL INPUT: treat every input as hostile; validate/sanitize on the server
        (client-side checks are for UX, not security — attackers bypass them).
   SECURE DEFAULTS: safe out of the box (no default passwords, deny by default).
   NEVER ROLL YOUR OWN CRYPTO: use vetted libraries; custom crypto is almost always broken.
   MANAGE SECRETS: never hardcode keys/passwords in code or commits; use a secrets manager.
   KEEP DEPENDENCIES UPDATED: patch known vulnerabilities (supply-chain risk).
```

---

# 5. Visual Diagrams

### The CIA triad

```
            CONFIDENTIALITY
           (encryption, authZ)
                 /\
                /  \
               /    \
   INTEGRITY  /______\  AVAILABILITY
   (hashing,           (redundancy,
    signatures)         DDoS defense)
   All three together = a secure system.
```

### SQL injection: data vs code boundary

```
   ❌ string-building:  [ SELECT ... WHERE name = ' | USER INPUT becomes CODE | ' ]
   ✅ parameterized:    [ SELECT ... WHERE name = ? ]  +  (USER INPUT stays DATA)
   The fix ENFORCES the code/data boundary so input can't become executable SQL.
```

### Buffer overflow overwriting the return address (Module 5 stack)

```
   Normal stack:   [ local buffer ][ saved regs ][ RETURN ADDRESS → caller ]
   Overflow:       [ AAAAAAAAAAAA...AAAA | overwrites → ][ RETURN ADDR = attacker's code ]
   → on RET, the CPU jumps to attacker-controlled code. (Why memory safety matters.)
```

### TLS handshake (asymmetric → symmetric)

```
   Client ──hello──▶ Server ──certificate (public key)──▶ Client (verifies via CA)
   Client & Server ──asymmetric key exchange──▶ agree on a shared SYMMETRIC session key
   Then: all traffic encrypted with the fast symmetric key. 🔒
```

---

# 6. Examples

**Real-world SQL injection:** the input `' OR '1'='1` in a login field turns `WHERE user='x' AND pass='...'` into a condition that's always true → login bypass. Fixed by parameterized queries (Module 15).

**Password breach comparison:** a site storing plaintext passwords leaks every account instantly on breach; a site using bcrypt+salt leaks only slow-to-crack hashes, buying users time to change passwords. Same breach, vastly different damage.

**XSS:** a comment field that renders `<script>` lets an attacker steal other visitors' session cookies — mitigated by escaping output and a Content-Security-Policy.

**Least privilege in action:** a web app's database user has only SELECT/INSERT on specific tables — so even if SQL injection occurs, the attacker can't DROP tables or read other databases. Defense in depth limited the damage.

**Spectre (Module 6):** researchers read memory across security boundaries purely by timing cache accesses after speculative execution — forcing global CPU/OS patches.

---

# 7. Programming Connection

### Python — password hashing (never plaintext)
```python
import bcrypt
# Registration: hash with a per-user salt (bcrypt generates & embeds the salt)
hashed = bcrypt.hashpw(b"user_password", bcrypt.gensalt())
# store `hashed` in the DB (never the plaintext)
# Login: verify
ok = bcrypt.checkpw(b"user_password", hashed)   # True/False, constant-time compare
```

### Preventing SQL injection (Module 15)
```python
# ❌ NEVER build SQL with string formatting / f-strings
cur.execute(f"SELECT * FROM users WHERE email = '{email}'")
# ✅ parameterized query — input is always treated as data
cur.execute("SELECT * FROM users WHERE email = ?", (email,))
```

### Input validation & output escaping
```python
# Validate on the SERVER (client checks are bypassable)
if not re.fullmatch(r"[a-zA-Z0-9_]{3,20}", username):
    raise ValueError("invalid username")
# Escape output to prevent XSS (frameworks like Jinja2 auto-escape by default)
from html import escape
safe = escape(user_comment)   # <script> → &lt;script&gt;
```

### Secure randomness & secrets
```python
import secrets
token = secrets.token_hex(32)      # ✅ cryptographically secure (NOT random.random())
# secrets/os.urandom for tokens, keys, salts — never the 'random' module for security.
# Load secrets from environment/secret manager, NEVER hardcode:
api_key = os.environ["API_KEY"]    # not a literal in the source
```

> **Unifying idea:** security is applied fundamentals — injection is the code/data boundary (Binary/Compilers), overflows are the stack (Module 5), TLS is crypto over networking (Module 14), least privilege is the OS's user/kernel split (Module 8). Use vetted libraries; enforce boundaries; assume hostile input.

---

# 8. Representation: plaintext vs hashed storage

How a users table should (and shouldn't) store credentials:
```
   ❌ INSECURE (plaintext — catastrophic on breach):
   id | email     | password
   1  | a@x.com   | hunter2

   ✅ SECURE (salted hash — irreversible, slow to crack):
   id | email     | password_hash
   1  | a@x.com   | $2b$12$Ke4...<bcrypt: algo+cost+salt+hash>...
   → The hash reveals nothing usable; each user's salt makes identical passwords differ.
```
A JWT token (base64-encoded, signed — not encrypted, so never put secrets in it):
```
   header.payload.signature
   {alg,typ}.{user_id, exp, ...}.<HMAC/RSA signature the server verifies>
   → Tamper the payload → signature check fails → rejected. (Integrity via crypto.)
```

---

# 9. Common Misconceptions

**❌ "Security is the security team's job, not mine."**
✅ Every engineer writes code handling untrusted input and sensitive data. Most breaches come from ordinary app bugs (injection, access control), not exotic attacks.

**❌ "Hashing and encryption are the same."**
✅ **Encryption** is reversible (with a key) — for confidentiality. **Hashing** is one-way — for integrity and password storage. Don't "encrypt" passwords; **hash** them (slowly, salted).

**❌ "Client-side validation keeps my app secure."**
✅ Attackers bypass the client entirely (curl, scripts). **Always validate on the server.** Client checks are only for user experience.

**❌ "I'll write my own encryption — it'll be more secure/obscure."**
✅ Custom crypto is almost always broken. **Use vetted libraries** (AES, RSA, bcrypt via standard libs). "Security by obscurity" is not security.

**❌ "SQL injection is old / not relevant anymore."**
✅ It's still rampant wherever queries are string-built. Parameterized queries prevent it — a discipline you must always follow (Module 15).

**❌ "HTTPS makes my whole app secure."**
✅ HTTPS secures data *in transit* only. It doesn't stop injection, broken access control, weak passwords, or server bugs. It's necessary, not sufficient.

**❌ "A logged-in user is a trusted user."**
✅ Authentication ≠ authorization. You must still check *permissions* on every action (broken access control is the #1 OWASP risk).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is the CIA triad?
2. What's the difference between authentication and authorization?
3. Why should passwords never be stored in plaintext? How should they be stored?

**Intermediate**
4. What is SQL injection and how do you prevent it?
5. Symmetric vs asymmetric encryption — differences and uses.
6. What is XSS and how do you defend against it?

**Advanced**
7. How does HTTPS/TLS work (asymmetric → symmetric)? What does a certificate prove?
8. What is a buffer overflow and how can it lead to code execution? (Module 5 stack.)
9. What is the principle of least privilege and where have you seen it (OS, DB)?
10. Why are bcrypt/argon2 preferred over SHA-256 for passwords?
11. Explain a side-channel attack (e.g., Spectre — Module 6).

---

# 11. Practice Questions

**Conceptual**
1. Explain the CIA triad with an example threat to each.
2. Why is "never mix untrusted data with code" the unifying idea behind injection defenses?

**Reasoning**
3. A login form is vulnerable to `' OR '1'='1`. What's the flaw and the fix?
4. Your app hashes passwords with plain MD5. Give two reasons this is insecure and the fix.

**Identify the vulnerability**
5. `os.system("ping " + user_input)` — what attack, and how to fix?
6. A profile page shows `"Welcome, " + name` as raw HTML. What attack, and the fix?

**Design**
7. Design secure password storage + login (hashing, salt, comparison).

**Prediction**
8. An attacker steals your database, which stores bcrypt+salted hashes. How bad is it vs plaintext, and why?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Classify each as confidentiality, integrity, or availability: encryption, a checksum, DDoS protection, a digital signature, access control.
2. Rewrite a string-concatenated SQL query as a parameterized one.
3. Explain, using the stack diagram (Module 5), how a buffer overflow overwrites a return address.
4. List five defensive principles and give a one-line example of each.

---

# 13. Programming Exercises (Python)

**1 — Secure password storage and verification:**
```python
import bcrypt
def register(password: str) -> bytes:
    return bcrypt.hashpw(password.encode(), bcrypt.gensalt())   # salted, slow hash
def login(password: str, stored_hash: bytes) -> bool:
    return bcrypt.checkpw(password.encode(), stored_hash)
h = register("s3cret")
print(login("s3cret", h), login("wrong", h))   # True False
```

**2 — Safe vs unsafe DB query (demonstrate the difference):**
```python
import sqlite3
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users(name TEXT, pw TEXT)")
db.execute("INSERT INTO users VALUES ('admin','x')")
evil = "' OR '1'='1"
# ❌ unsafe (never do this): the injection returns ALL rows
# print(list(db.execute(f"SELECT * FROM users WHERE name = '{evil}'")))
# ✅ safe: parameterized — 'evil' is treated as a literal name (matches nothing)
print(list(db.execute("SELECT * FROM users WHERE name = ?", (evil,))))  # []
```

**3 — Secure token generation:**
```python
import secrets, hashlib
token = secrets.token_urlsafe(32)             # cryptographically secure random token
print(token)
# Integrity check with a hash:
data = b"important message"
digest = hashlib.sha256(data).hexdigest()     # fingerprint; recompute to detect tampering
print(digest)
```

**4 — Input validation (allowlist, not denylist):**
```python
import re
def valid_username(u):
    return bool(re.fullmatch(r"[A-Za-z0-9_]{3,20}", u))   # allow only known-good chars
print(valid_username("aditya_1"), valid_username("robert'); DROP TABLE--"))  # True False
```

---

# 14. Debugging Exercises

**1 — SQL injection via string formatting:**
```python
cur.execute("SELECT * FROM users WHERE id = %s" % user_id)   # ❌ % formatting → injection
cur.execute("SELECT * FROM users WHERE id = %s", (user_id,)) # ✅ parameterized
```

**2 — Weak password hashing:**
```python
import hashlib
pw_hash = hashlib.md5(password.encode()).hexdigest()   # ❌ fast, unsalted, broken
# ✅ bcrypt.hashpw(password.encode(), bcrypt.gensalt())  (slow, salted)
```

**3 — Trusting client-side validation:**
```javascript
// ❌ only the browser checks the amount; attacker calls the API directly with any value
if (amount > 0) submit();
// ✅ ALWAYS re-validate on the server before acting
```

**4 — Hardcoded secret in source (leaks via git):**
```python
API_KEY = "sk_live_abcd1234"          # ❌ committed to the repo → exposed forever
API_KEY = os.environ["API_KEY"]       # ✅ load from environment / secrets manager
```

**5 — Insecure randomness for tokens:**
```python
import random
token = str(random.random())          # ❌ predictable — not for security
import secrets; token = secrets.token_hex(16)   # ✅ cryptographically secure
```

---

# 15. Summary

- Security protects the **CIA triad** (Confidentiality, Integrity, Availability) against attackers; it's designed in at **every layer**, guided by a **threat model**.
- **Authentication** (who you are) precedes **authorization** (what you may do); confusing them causes **broken access control** (the #1 web risk).
- **Store passwords as slow, salted hashes** (bcrypt/argon2) — never plaintext, never fast/unsalted hashes. **Encryption is reversible; hashing is one-way.**
- **Crypto:** symmetric (fast, shared key), asymmetric (key pair, enables key exchange + signatures), and TLS combines them (HTTPS — Module 14).
- **Injection (SQL/command) and XSS** all come from mixing **untrusted data with code** — fix by **parameterized queries**, **output escaping**, and **validating all input on the server**.
- **Memory-safety attacks** (buffer overflow → overwrite return address, Module 5; use-after-free; Spectre, Module 6) show why internals matter; defenses include memory-safe languages, ASLR/DEP/canaries.
- **Core principles:** least privilege, defense in depth, secure defaults, never roll your own crypto, manage secrets, patch dependencies.

---

# 16. Key Takeaways

1. **Security is every engineer's job** — most breaches are ordinary app bugs (injection, access control, weak passwords).
2. **Never mix untrusted data with code** — the unifying rule behind SQL injection, command injection, and XSS defenses.
3. **Hash passwords slowly and salted; never store plaintext; never invent your own crypto.**
4. **Validate on the server, apply least privilege, defense in depth** — assume every input is hostile and every layer can fail.
5. **The internals you learned are attack surfaces** — the stack (overflows), speculation (Spectre), the network (interception) — understanding them is what makes you able to defend them.

---

# 17. Next Topic Connection

You can now design, distribute, and secure systems. The final piece is *where and how they run in production*: modern software deploys to the **cloud** — rented, elastic infrastructure with managed services, containers, and automated operations.

Next: **Module 21 — Cloud Fundamentals** — service models (IaaS/PaaS/SaaS), compute/storage/networking, containers vs VMs, Kubernetes, CI/CD, and infrastructure as code. It's where every prior module (OS, networking, databases, distributed systems, security, scaling) becomes something you actually deploy and operate.

> **The through-line:** distributed systems → **securing everything (here)** → running it all in the cloud (Cloud). One module from completing the entire transistor-to-planet-scale journey. 🔐

---

## Answers to Section 11
- **Q3:** The query is string-built, so `' OR '1'='1` makes the WHERE always true → auth bypass. Fix: parameterized query so input is data, not SQL.
- **Q4:** MD5 is (1) fast (billions of guesses/sec) and (2) unsalted (rainbow tables + identical passwords share hashes). Fix: bcrypt/argon2 with a per-user salt.
- **Q5:** **Command injection** — input like `; rm -rf /` runs shell commands. Fix: avoid shells; use `subprocess.run([...], shell=False)` with an argument list, and validate input.
- **Q6:** **XSS** — a `name` of `<script>...</script>` executes in visitors' browsers. Fix: escape/encode output; use auto-escaping templates + CSP.
- **Q8:** Far less bad than plaintext: bcrypt+salt hashes are slow and unique per user, so attackers must brute-force each one individually (infeasible for strong passwords), buying time to rotate credentials. Plaintext exposes everyone instantly.
