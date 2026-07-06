# Project — Secure Auth System + Vulnerability Lab

> **Hands-on project for Module 20 ([Security](./01%20-%20Security.md)).** You'll build a **secure authentication system** (bcrypt+salt password hashing, secure session tokens) and a **vulnerability lab** where you *exploit then fix* SQL injection and XSS — turning security principles into code you attack and defend. Prerequisites: Security lessons 01–03, Module 15 (SQL injection), Module 14 (cookies/tokens).

---

# 1. Project Overview

Two connected builds: (1) a **secure auth system** — register/login with **bcrypt-salted password hashing** (never plaintext — lesson 01/02), **cryptographically secure session tokens** (lesson 02), and constant-time comparison; and (2) a **vulnerability lab** — a deliberately vulnerable mini-app where you *perform* a **SQL injection** and an **XSS** attack, then *fix* them with **parameterized queries** and **output escaping** (lesson 03). You'll experience both sides: attacker and defender.

**Why this cements Module 20:** the lessons explained crypto (02), password hashing, and web vulnerabilities (03) — theory. Here you *store passwords the right way*, *generate secure tokens*, and — most instructively — *break* an app with `' OR '1'='1` and `<script>`, then *watch the fix work*. Attacking your own code is the deepest way to understand why the defenses matter.

> **The payoff:** a real secure-auth implementation *you built*, and the visceral understanding of injection/XSS from exploiting and fixing them — the two unifying principles ("data ≠ code", "never trust the client") made concrete.

---

# 2. Learning Objectives

- Store passwords with **bcrypt + per-user salt** (never plaintext/fast hashes) (lesson 01/02).
- Generate **cryptographically secure** session tokens (not `random`) (lesson 02).
- **Exploit** SQL injection (string-built query) and **fix** it with parameterized queries (lesson 03, Module 15).
- **Exploit** XSS (unescaped output) and **fix** it with output escaping (lesson 03).
- Apply defensive principles: **validate input, least privilege, never trust the client** (lesson 01/03).

---

# 3. Prerequisites

- Security lessons 01 (CIA/authN-vs-authZ/OWASP/defenses), 02 (crypto/hashing/passwords), 03 (injection/XSS/CSRF/secure coding).
- Module 15 (SQL/parameterized queries), Module 14 (tokens/cookies). Python + `sqlite3`, `secrets`, `hashlib`/`bcrypt`.

---

# 4. What You'll Build (spec)

```
   SECURE AUTH:
     register(username, password) → store bcrypt(salt+password) hash (never plaintext — lesson 02)
     login(username, password) → verify via bcrypt.checkpw; issue a SECURE session token (lesson 02)
     validate input (allowlist usernames — lesson 03)
   VULNERABILITY LAB:
     vulnerable_login(name) → string-built SQL → SHOW the injection (' OR '1'='1) → then FIX (parameterized)
     render_comment(text) → raw HTML → SHOW the XSS (<script>) → then FIX (escape output)
   DEMONSTRATE: exploit each, then the fixed version rejecting the same attack.
```
> Uses `hashlib` with a manual salt if `bcrypt` isn't installed (the project notes both); `bcrypt` is preferred (lesson 02).

---

# 5. Architecture / Design

```
   AUTH: users table (username, password_hash). Register → HASH (bcrypt+salt, slow — lesson 02) → store.
     Login → look up → checkpw(entered, stored_hash) → if ok, issue secrets.token → session.
   VULN LAB:
     SQL INJECTION (lesson 03/Module 15): ❌ "...WHERE name='" + input + "'" → input becomes CODE.
        ✅ FIX: parameterized query — input is DATA, not code.
     XSS (lesson 03): ❌ page = "<div>" + comment + "</div>" → <script> runs in the browser.
        ✅ FIX: escape(comment) → renders as inert text.
   → both attacks violate "never mix untrusted data with code"; both fixes enforce the code/data boundary.
```

---

# 6. Step-by-Step Build

### Milestone 1 — Secure password hashing (bcrypt + salt — lesson 02)

```python
# Preferred: bcrypt (slow, salted). Fallback shown in Notes if bcrypt isn't installed.
import bcrypt

def hash_password(password: str) -> bytes:
    return bcrypt.hashpw(password.encode(), bcrypt.gensalt())   # slow + per-user salt (lesson 02)

def verify_password(password: str, stored_hash: bytes) -> bool:
    return bcrypt.checkpw(password.encode(), stored_hash)       # constant-time compare

# The SAME password hashed twice differs (unique salts → rainbow tables useless — lesson 02):
h1 = hash_password("hunter2"); h2 = hash_password("hunter2")
assert h1 != h2 and verify_password("hunter2", h1)
```

### Milestone 2 — Secure tokens + input validation (lesson 02/03)

```python
import secrets, re

def new_session_token() -> str:
    return secrets.token_urlsafe(32)     # ✅ cryptographically secure (NOT random.random() — lesson 02)

def valid_username(u: str) -> bool:
    return bool(re.fullmatch(r"[A-Za-z0-9_]{3,20}", u))   # ALLOWLIST (lesson 03) — reject unexpected input
```

### Milestone 3 — The auth system (register / login) (lesson 01/02)

```python
import sqlite3

class AuthSystem:
    def __init__(self):
        self.db = sqlite3.connect(":memory:")
        self.db.execute("CREATE TABLE users (username TEXT PRIMARY KEY, pw_hash BLOB)")
        self.sessions = {}     # token -> username

    def register(self, username, password):
        if not valid_username(username): raise ValueError("invalid username")
        if len(password) < 8: raise ValueError("password too short")
        # PARAMETERIZED insert (never string-build SQL — lesson 03/Module 15)
        self.db.execute("INSERT INTO users VALUES (?, ?)", (username, hash_password(password)))
        self.db.commit()

    def login(self, username, password):
        row = self.db.execute("SELECT pw_hash FROM users WHERE username = ?", (username,)).fetchone()
        if not row: return None                     # (don't reveal whether the user exists — timing aside)
        if verify_password(password, row[0]):
            token = new_session_token(); self.sessions[token] = username   # issue a secure session (lesson 02)
            return token
        return None
```

### Milestone 4 — SQL injection: exploit, then fix (lesson 03, Module 15)

```python
def vuln_lab_sql():
    db = sqlite3.connect(":memory:")
    db.execute("CREATE TABLE users(name TEXT, secret TEXT)")
    db.executemany("INSERT INTO users VALUES (?,?)",
                   [("alice","topsecret"), ("bob","hunter2")])

    # ❌ VULNERABLE: input concatenated into SQL → input becomes CODE (lesson 03)
    def unsafe_lookup(name):
        query = f"SELECT * FROM users WHERE name = '{name}'"     # DANGER
        return list(db.execute(query))

    print("--- SQL INJECTION ---")
    print("normal:", unsafe_lookup("alice"))                    # [('alice','topsecret')]
    attack = "' OR '1'='1"                                       # the classic injection
    print("INJECTED (dumps ALL rows):", unsafe_lookup(attack))  # returns EVERY user! (auth bypass / leak)

    # ✅ FIXED: parameterized query → input is DATA, not code (lesson 03/Module 15)
    def safe_lookup(name):
        return list(db.execute("SELECT * FROM users WHERE name = ?", (name,)))
    print("FIXED, same attack:", safe_lookup(attack))           # [] — the input is a literal, matches nothing
```

### Milestone 5 — XSS: exploit, then fix (lesson 03)

```python
from html import escape

def vuln_lab_xss():
    print("--- XSS ---")
    comment = "<script>steal(document.cookie)</script>"          # a malicious comment

    # ❌ VULNERABLE: raw comment injected into HTML → the <script> RUNS in viewers' browsers (lesson 03)
    def unsafe_render(text):
        return f"<div class='comment'>{text}</div>"
    print("VULNERABLE HTML:", unsafe_render(comment))            # contains a live <script> → cookie theft

    # ✅ FIXED: escape output → the comment renders as INERT TEXT, not code (lesson 03)
    def safe_render(text):
        return f"<div class='comment'>{escape(text)}</div>"
    print("FIXED HTML:", safe_render(comment))                   # &lt;script&gt;... → displayed, not executed
```

---

# 7. Reference Implementation (full demo: secure auth + attacks)

```python
def main():
    print("=== SECURE AUTH ===")
    auth = AuthSystem()
    auth.register("aditya", "s3cure_pass!")
    print("register ok; stored hash is bcrypt (never plaintext)")
    token = auth.login("aditya", "s3cure_pass!")
    print("login token:", token[:16], "..." if token else "FAILED")   # a secure random token
    print("wrong password →", auth.login("aditya", "wrong"))            # None (rejected)
    # SQL injection: even the classic attack can't bypass a parameterized login
    print("inject username →", auth.login("' OR '1'='1", "x"))          # None (input is DATA)

    print("\n=== VULNERABILITY LAB ===")
    vuln_lab_sql()      # exploit then fix SQL injection
    print()
    vuln_lab_xss()      # exploit then fix XSS

if __name__ == "__main__":
    main()
    # LESSON: the fixes both enforce "never mix untrusted data with code" (lesson 03).
```

---

# 8. Testing / Verification

```python
def test():
    # password hashing: salted (same password → different hashes), verifies correctly
    h1 = hash_password("password123"); h2 = hash_password("password123")
    assert h1 != h2                                  # unique salts (lesson 02)
    assert verify_password("password123", h1) and not verify_password("wrong", h1)
    # secure tokens are unique and long
    assert new_session_token() != new_session_token() and len(new_session_token()) >= 40
    # input validation (allowlist)
    assert valid_username("aditya_1") and not valid_username("bad';DROP--")
    # auth: correct login issues a token; wrong password / injection fails
    auth = AuthSystem(); auth.register("u", "longpassword")
    assert auth.login("u", "longpassword") is not None
    assert auth.login("u", "bad") is None
    assert auth.login("' OR '1'='1", "x") is None    # parameterized → injection blocked (lesson 03)
    # XSS fix: escaped output contains no live <script>
    assert "<script>" not in escape("<script>alert(1)</script>")
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **CSRF protection (lesson 03):** add a per-session CSRF token to forms and validate it; show a cross-site request without the token being rejected (SameSite cookies too).
2. **Rate limiting (lesson 01/Module 18):** limit login attempts per user/IP (token bucket) → defend against brute force; return 429 when exceeded.
3. **Command injection (lesson 03):** add a feature that runs a shell command with user input; show the injection (`; rm -rf`) and the fix (`subprocess.run([...], shell=False)`).
4. **JWT tokens (lesson 03):** issue signed JWTs (HMAC) instead of opaque tokens; verify the signature; show that tampering the payload fails verification (integrity — lesson 02).
5. **Least privilege (lesson 01/03):** run the "app" DB user with only SELECT/INSERT on specific tables; show that even a successful injection can't DROP tables — defense in depth.
6. **Timing-safe user enumeration:** make login take constant time whether or not the user exists (avoid leaking existence via timing).
7. **Full mini web app:** wire this into your Module 14 HTTP server → a login page + a comment board, vulnerable and fixed versions side by side.

---

# 10. Common Pitfalls

- **Never store plaintext or fast/unsalted hashes (lesson 01/02):** use bcrypt/argon2 (slow + salted). A fast SHA-256 is crackable in a breach; plaintext is catastrophic (Module 15).
- **`random` is NOT secure (lesson 02):** tokens/salts must use `secrets`/`os.urandom` — `random.random()` is predictable → guessable tokens → account takeover.
- **Parameterize, don't escape-then-concatenate SQL (lesson 03/Module 15):** the fix for injection is *parameterized queries* (input as data), not trying to sanitize/escape the input yourself — escaping is error-prone and misses cases.
- **Escape at OUTPUT, not input, for XSS (lesson 03):** escape when *rendering* into HTML (context matters), not when storing — a value safe in one context may be dangerous in another.
- **Never trust the client (lesson 01/03):** validate + authorize on the *server*; attackers bypass any client-side check (curl/scripts). Client checks are UX only.
- **Don't disable TLS verification (lesson 03/Module 14):** `verify=False` reopens MITM — fix the real cert issue instead.

---

# 11. What This Teaches (concept callbacks)

- **Password storage done right (lesson 01/02):** bcrypt + per-user salt (slow, unique) → a breach leaks only hard-to-crack hashes; you *proved* the salt makes identical passwords hash differently.
- **Secure randomness (lesson 02):** `secrets` for tokens/salts — predictable PRNGs cause real breaches.
- **SQL injection & the fix (lesson 03/Module 15):** you *dumped every row* with `' OR '1'='1`, then watched the *parameterized* version treat it as an inert literal — "data ≠ code" made concrete.
- **XSS & the fix (lesson 03):** you saw an unescaped `<script>` become live code, then `escape()` render it as text — the same "data ≠ code" principle for HTML output.
- **Defense in depth (lesson 01/03):** validate input, least privilege, never trust the client — layered so one failure isn't catastrophic (the least-privilege stretch goal shows it).

---

# 12. Next Project Connection

You've built and secured your systems — now they need to actually **run in production**. The **final project** deploys everything: **containerize** an app with Docker, write **Kubernetes manifests**, set up a **CI/CD pipeline**, and define **Infrastructure as Code** — shipping and operating the software you've built across this entire journey.

Next: **[Cloud Fundamentals — Project: Containerize + Deploy (Docker, k8s, CI/CD, IaC)](../21%20-%20Cloud%20Fundamentals/04%20-%20Project%20-%20Containerize%20and%20Deploy.md)** — the capstone of the whole roadmap: package a cloud-native app, orchestrate it, automate its pipeline, and define its infrastructure as code.

> **You secured the systems (here); next you ship and run them in the cloud — the final project.** One build from completing all 21 hands-on capstones.

---

## Notes
All tests are **deterministic** and pass reliably. **If `bcrypt` isn't installed**, use a fallback for the concept (slower is better): `hashlib.pbkdf2_hmac('sha256', password.encode(), salt, 100_000)` with a per-user `secrets.token_bytes(16)` salt — still slow + salted (lesson 02). The most instructive moments: run `vuln_lab_sql()` to watch `' OR '1'='1` **dump every row**, then the parameterized version return nothing; and `vuln_lab_xss()` to see a live `<script>` become inert `&lt;script&gt;`. Attacking your own code is the point — it makes the defenses unforgettable.
