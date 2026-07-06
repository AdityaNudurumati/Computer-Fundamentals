# Cryptography in Depth — The Math That Secures Everything

> **Deep-dive 02 of Module 20 ([Security](./01%20-%20Security.md)).** Lesson 01 introduced crypto basics; here we go deep on symmetric/asymmetric encryption, hashing, key exchange, and how they combine (TLS, signatures, passwords). Prerequisites: Module 20 lesson 01, Module 14 lesson 03 (TLS/HTTPS), Binary lesson 07 (bits/bytes), Module 15 (password storage).

---

# 1. Definition

### What is cryptography?

**Cryptography** is the science of securing information using mathematical techniques — providing **confidentiality** (only authorized parties can read data), **integrity** (tampering is detectable), and **authenticity** (you can verify who sent it). It's how the **CIA triad** (lesson 01) is delivered in practice.

> **Recall (lesson 01):** symmetric encryption (one shared key), asymmetric encryption (public/private key pair), and hashing (one-way fingerprint); TLS combines asymmetric + symmetric (Module 14 lesson 03); passwords are stored as slow salted hashes (Module 15). This lesson opens *how* each works and why.

> **New words:**
> - **Plaintext / ciphertext:** the readable data / its encrypted (scrambled) form.
> - **Key:** the secret that controls encryption/decryption (the security rests on the key, not the algorithm).
> - **Symmetric:** one shared key encrypts *and* decrypts. **Asymmetric:** a key *pair* (public + private).
> - **Hash:** a fixed-size, one-way fingerprint of data (irreversible).

### Why does cryptography exist / matter?

The network is **not secure** (lesson 01's fallacy; Module 14): anyone on the path (Wi-Fi, ISPs, routers) can read or tamper with traffic. Cryptography makes that impossible without the key — so passwords, payments, and messages stay private and unforgeable across an untrusted network. It underpins HTTPS (Module 14 lesson 03), password storage (Module 15), authentication tokens (JWT/OAuth), digital signatures, and blockchain.

> **The foundational principle — Kerckhoffs's principle:** a cryptosystem must be secure even if *everything about it except the key* is public. **Security rests on the secrecy of the KEY, not the algorithm.** This is why you use *vetted, public* algorithms (AES, RSA) and never "roll your own crypto" (lesson 01) — obscurity is not security.

> **Why a Software Engineer needs this:** you'll handle passwords, tokens, TLS, and encrypted data constantly. Understanding symmetric vs asymmetric, hashing vs encryption, and key exchange lets you use crypto correctly (the #1 rule: use libraries, never invent), store passwords safely (Module 15), and reason about HTTPS (Module 14) — avoiding catastrophic security bugs.

---

# 2. Real-world Analogy

### The three tools: locked box, mailbox, and tamper-seal

- **Symmetric encryption = a locked box with ONE key.** You and a friend share an identical key; either can lock (encrypt) or unlock (decrypt) the box. Fast and simple — but *how do you both get the same key* without an eavesdropper copying it in transit? That's the **key-distribution problem**.
- **Asymmetric encryption = a public mailbox with a slot.** Anyone can drop a letter in your mailbox slot (encrypt with your *public* key), but only *you* have the key to open it and read it (your *private* key). This solves key distribution — you can publish your public key openly. But it's *slow* for large data.
- **Hashing = a tamper-evident seal / fingerprint.** Run data through a hash to get a fixed fingerprint; if the data changes at all, the fingerprint changes completely. You can't reverse the fingerprint back to the data (one-way). Used to *detect tampering* (integrity) and store passwords (you compare fingerprints, never the password itself).
- **The clever combination (TLS):** use the slow *mailbox* (asymmetric) just once to secretly agree on a shared *box key* (symmetric), then use the fast *box* for all the actual data. Best of both — Module 14 lesson 03.

---

# 3. Internal Working

### Symmetric encryption (fast, shared key)

```
   One SECRET KEY encrypts AND decrypts. Modern standard: AES (Advanced Encryption Standard).
   plaintext + key → [AES] → ciphertext ;  ciphertext + key → [AES] → plaintext
   + FAST (hardware-accelerated) → used for the bulk of data (files, TLS session traffic, disk encryption).
   − KEY DISTRIBUTION problem: both sides need the SAME secret key without an eavesdropper getting it.
   Modes: AES needs a MODE (GCM, CBC...) + an IV/nonce. Use AUTHENTICATED encryption (AES-GCM) which
   also provides INTEGRITY (detects tampering), not just confidentiality.
```

### Asymmetric encryption (solves key distribution, but slow)

```
   A KEY PAIR: a PUBLIC key (shareable) and a PRIVATE key (secret). Mathematically linked so:
   • Encrypt with the PUBLIC key → only the PRIVATE key can decrypt → CONFIDENTIALITY (anyone can send
     you a secret only you can read).
   • Sign with the PRIVATE key → anyone verifies with the PUBLIC key → AUTHENTICITY + INTEGRITY (proves
     it came from you and wasn't altered).
   Algorithms: RSA (based on factoring large numbers), ECC (elliptic curves — smaller keys, faster).
   − SLOW (heavy math) → NOT used for bulk data; used for KEY EXCHANGE and SIGNATURES.
   → Public keys can be published openly (Kerckhoffs); only the private key must stay secret.
```

### Hashing (one-way fingerprint — integrity & passwords)

```
   A hash function maps any input to a fixed-size output (fingerprint), with key properties:
   • DETERMINISTIC: same input → same hash.
   • ONE-WAY: infeasible to reverse the hash back to the input.
   • AVALANCHE: a tiny input change → a totally different hash.
   • COLLISION-RESISTANT: infeasible to find two inputs with the same hash.
   Uses: INTEGRITY (recompute the hash to detect tampering — file checksums, Git commits), and
   PASSWORD storage (store the hash, compare hashes — Module 15).
   ⚠ Cryptographic hashes (SHA-256) ≠ hash-table hashes (Module 17, fast but not secure) ≠ PASSWORD
     hashes (bcrypt/argon2 — deliberately SLOW). Don't confuse them (Section 4).
```

### Key exchange: agreeing on a shared secret over an open channel

```
   How do two parties get the SAME symmetric key without an eavesdropper learning it (the key-
   distribution problem)? DIFFIE-HELLMAN key exchange: using public math, both sides derive the SAME
   shared secret while an eavesdropper who sees the exchanged public values CANNOT compute it.
   → This lets you establish a symmetric key over an untrusted network (Module 14) — the core of TLS.
```

### How TLS combines them (Module 14 lesson 03, deepened)

```
   1. Server presents a CERTIFICATE (its public key, signed by a trusted CA) → client verifies identity
      (AUTHENTICATION — stops impersonation/MITM).
   2. Client & server use ASYMMETRIC crypto / Diffie-Hellman to agree on a shared SYMMETRIC session key
      (KEY EXCHANGE — no eavesdropper learns it).
   3. All further data is encrypted with the fast SYMMETRIC key (CONFIDENTIALITY) + authenticated
      (INTEGRITY, via AES-GCM/HMAC).
   → Asymmetric solves key distribution + identity ONCE; symmetric does the fast bulk work. Best of both.
```

---

# 4. Step-by-Step Explanation

### Step 1 — Choosing the right primitive

```
   Need CONFIDENTIALITY for bulk data (files, traffic)     → SYMMETRIC (AES-GCM), fast.
   Need to EXCHANGE a key / prove IDENTITY over a network  → ASYMMETRIC (RSA/ECC) or Diffie-Hellman.
   Need INTEGRITY / a fingerprint / detect tampering       → cryptographic HASH (SHA-256) or HMAC.
   Need to STORE PASSWORDS                                 → SLOW password hash (bcrypt/argon2) + salt.
   Need AUTHENTICITY (prove sender + unaltered)            → DIGITAL SIGNATURE (sign with private key).
   → Match the tool to the goal; combining them (like TLS) is the norm (Section 3).
```

### Step 2 — Password storage (the most common crypto task — Module 15)

```
   NEVER store plaintext. NEVER use a FAST hash (SHA-256 alone) for passwords.
   1. HASH with a SLOW, memory-hard function: bcrypt / argon2 / scrypt (deliberately slow to resist
      brute force — billions/sec become thousands/sec).
   2. Add a unique random SALT per user (bcrypt embeds it) → identical passwords get different hashes;
      precomputed "rainbow tables" become useless.
   3. Login: hash the entered password (with the stored salt) and compare hashes (constant-time compare).
   → The DB stores only the slow salted hash; a breach leaks hard-to-crack hashes, not passwords (Module 15).
   → Why SLOW? A fast hash lets attackers try billions of guesses/sec; bcrypt/argon2 make that infeasible.
```

### Step 3 — Digital signatures (authenticity + integrity)

```
   To prove a message came from you AND wasn't altered:
   1. Hash the message → fingerprint.  2. Encrypt the fingerprint with your PRIVATE key → the SIGNATURE.
   3. Recipient: hash the received message, decrypt the signature with your PUBLIC key, compare.
      Match → it's genuinely from you (only your private key could produce it) AND unaltered (hashes match).
   → Powers TLS certificates (a CA signs the server's key), code signing, JWT tokens (Module 20 lesson 01),
     and blockchain transactions.
```

### Step 4 — Three kinds of "hash" — don't confuse them

```
   HASH-TABLE hash (Module 17): fast, spreads keys for O(1) lookup. NOT secure (predictable).
   CRYPTOGRAPHIC hash (SHA-256): one-way, collision-resistant. For integrity/signatures/checksums. FAST.
   PASSWORD hash (bcrypt/argon2): deliberately SLOW + salted. ONLY for passwords.
   ❌ Using a hash-table hash for security, or a fast crypto hash for passwords → serious vulnerabilities.
   → Different jobs, different functions (Section 3 / Step 2).
```

### Step 5 — Randomness matters (a subtle but critical point)

```
   Crypto needs UNPREDICTABLE randomness for keys, salts, IVs, tokens. Ordinary PRNGs (random.random,
   Math.random) are PREDICTABLE → an attacker can guess "random" tokens/keys → total compromise.
   → Use CRYPTOGRAPHICALLY SECURE randomness: Python `secrets`/`os.urandom`, not `random` (lesson 01).
   Weak randomness has caused real breaches (predictable session tokens, keys).
```

### Step 6 — Common crypto mistakes (why "use libraries")

```
   • ROLLING YOUR OWN crypto/algorithm → almost always broken (Kerckhoffs; use AES/RSA via vetted libs).
   • Using a FAST hash (or no salt) for passwords → cracked in a breach (Step 2).
   • Reusing an IV/nonce, or using ECB mode (leaks patterns) → weakens AES.
   • Weak/predictable randomness for keys/tokens (Step 5).
   • Not VERIFYING signatures/certificates (e.g., `verify=False` in HTTP — Module 14 l.03) → MITM.
   • Confusing encryption (reversible) with hashing (one-way) — "encrypting" passwords is wrong; HASH them.
   → The overarching rule (lesson 01): use well-vetted libraries correctly; don't invent crypto.
```

---

# 5. Visual Diagrams

### Symmetric vs asymmetric

```
   SYMMETRIC (AES):   plaintext ─[encrypt with SHARED KEY]→ ciphertext ─[decrypt with SAME KEY]→ plaintext
                      fast; but both sides need the same secret key (distribution problem).

   ASYMMETRIC (RSA/ECC):  encrypt with PUBLIC key ──▶ decrypt with PRIVATE key   (confidentiality)
                          sign with PRIVATE key ──▶ verify with PUBLIC key       (authenticity/integrity)
                          slow; solves key distribution + identity.
```

### Hashing (one-way, avalanche)

```
   "hello"  ──SHA-256──▶ 2cf24dba5fb0a30e...   (fixed size, irreversible)
   "hellp"  ──SHA-256──▶ 9c1185a5c5e9fc54...   (one char changed → totally different — avalanche)
   → recompute to detect tampering (integrity); compare hashes for passwords (never store the password).
```

### TLS = asymmetric (once) → symmetric (bulk) — Module 14 l.03

```
   Client ⇄ Server: verify CERTIFICATE (CA-signed public key) → identity confirmed
   Client ⇄ Server: Diffie-Hellman / asymmetric → agree on a shared SYMMETRIC session key (eavesdropper can't learn it)
   Client ⇄ Server: encrypt ALL traffic with the fast SYMMETRIC key (AES-GCM) → confidential + integrity-protected 🔒
```

---

# 6. Examples

**Password breach comparison (Module 15):** a site storing plaintext leaks every account instantly; one using **bcrypt+salt** leaks only slow-to-crack hashes — attackers must brute-force each individually (infeasible for strong passwords), buying time (Step 2). Same breach, vastly different damage.

**HTTPS padlock (Module 14 l.03):** every https:// connection does the asymmetric→symmetric dance — verify the server's certificate, agree on a session key, then AES-encrypt traffic. Eavesdroppers see only ciphertext (Section 3).

**Digital signature in the wild:** app stores verify a **code signature** (signed with the developer's private key) before installing — proving the app is genuinely from that developer and unaltered (Step 3).

**Weak-randomness breach:** systems that generated session tokens with a predictable PRNG have been compromised because attackers guessed valid tokens — the reason to use `secrets`/`os.urandom` (Step 5).

---

# 7. Programming Connection

### Password hashing — the right way (Module 15)
```python
import bcrypt
# Registration: slow, salted hash (bcrypt generates + embeds a random salt)
hashed = bcrypt.hashpw(b"user_password", bcrypt.gensalt())   # store `hashed`, NOT the password
# Login: verify (constant-time compare)
ok = bcrypt.checkpw(b"user_password", hashed)                 # True/False
# ❌ NEVER: hashlib.sha256(pw).hexdigest()  (fast + unsalted → cracked in a breach — Step 2/4)
```

### Symmetric encryption (bulk data) — use a vetted library
```python
from cryptography.fernet import Fernet   # authenticated symmetric encryption (AES + HMAC)
key = Fernet.generate_key()              # keep this secret! (and use secure randomness)
f = Fernet(key)
token = f.encrypt(b"sensitive data")     # ciphertext (confidential + integrity-protected)
print(f.decrypt(token))                  # b"sensitive data" (only with the key)
# ✅ don't hand-roll AES modes/IVs — the library does it correctly (Step 6)
```

### Cryptographic hash (integrity / fingerprint — not for passwords)
```python
import hashlib
data = b"important document"
digest = hashlib.sha256(data).hexdigest()   # fingerprint; recompute later to detect tampering
print(digest)                                 # integrity check (files, Git, checksums) — Step 4
```

### Secure randomness (Step 5) — never `random` for security
```python
import secrets
token = secrets.token_urlsafe(32)   # ✅ cryptographically secure random token (session/API/reset)
salt = secrets.token_bytes(16)      # ✅ secure salt
# ❌ import random; str(random.random())   → PREDICTABLE → guessable tokens (breach — Step 5)
```

### Verify certificates (don't disable — Module 14 l.03)
```python
import requests
requests.get(url)                    # ✅ verifies the TLS certificate by default (identity)
# requests.get(url, verify=False)    # ❌ disables verification → vulnerable to MITM (Step 6, Module 14)
```

> **Unifying idea:** cryptography delivers the CIA triad (lesson 01) via three tools — **symmetric** (fast bulk confidentiality), **asymmetric** (key exchange + identity/signatures), and **hashing** (one-way integrity + passwords) — combined in TLS (Module 14). The unbreakable rule: **use vetted libraries correctly, secure randomness, and slow salted hashes for passwords — never invent crypto** (Kerckhoffs, lesson 01).

---

# 8. Representation

Secure password storage vs the wrong ways (Module 15), and a signature:
```
   ❌ PLAINTEXT:        password = "hunter2"                     (catastrophic on breach)
   ❌ FAST HASH:        sha256("hunter2") = ef797c8118f0...       (crackable: fast + unsalted, rainbow tables)
   ✅ SLOW SALTED HASH: $2b$12$Ke4h...<bcrypt: algo+cost+salt+hash>...
        → per-user salt + deliberately slow → each guess is expensive; identical passwords differ.

   DIGITAL SIGNATURE (authenticity + integrity):
   message ──hash──▶ fingerprint ──encrypt with PRIVATE key──▶ SIGNATURE (attached)
   verify: hash(message) == decrypt(signature, PUBLIC key)?  match → genuine + unaltered (Step 3)
```

---

# 9. Common Misconceptions

**❌ "Encryption and hashing are the same."**
✅ **Encryption is reversible** (with a key) — for confidentiality. **Hashing is one-way** — for integrity and password storage. You **hash** passwords (compare fingerprints), never "encrypt" them (Section 3, Step 4).

**❌ "Keeping the algorithm secret makes it secure."**
✅ **Kerckhoffs's principle:** security must rest on the **key**, not algorithm secrecy. Use *public, vetted* algorithms (AES/RSA); "security by obscurity" fails (Section 1, Step 6).

**❌ "SHA-256 is fine for passwords."**
✅ Fast hashes let attackers try billions of guesses/sec. Passwords need **slow, salted** hashes (**bcrypt/argon2**) — Step 2/4. SHA-256 is for integrity, not passwords.

**❌ "Asymmetric encryption is better, so use it for everything."**
✅ Asymmetric is **slow** — used for **key exchange and signatures**, not bulk data. Bulk data uses fast **symmetric** encryption (AES). TLS combines both for a reason (Section 3).

**❌ "`random` is random enough for tokens/keys."**
✅ Ordinary PRNGs are **predictable** → guessable tokens/keys → breaches. Use **cryptographically secure** randomness (`secrets`/`os.urandom`) — Step 5.

**❌ "I'll write my own encryption for extra security."**
✅ Custom crypto is **almost always broken** (subtle math/implementation bugs). Use well-vetted libraries correctly (Kerckhoffs, lesson 01) — the single most important crypto rule (Step 6).

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What are confidentiality, integrity, and authenticity? (CIA — lesson 01.)
2. Symmetric vs asymmetric encryption — the difference and a use of each.
3. Why hash passwords instead of encrypting or storing them plainly? (Module 15.)

**Intermediate**
4. Why is asymmetric encryption used for key exchange but not bulk data?
5. What properties make a good cryptographic hash (one-way, avalanche, collision-resistant)?
6. Why use bcrypt/argon2 (slow) instead of SHA-256 for passwords?

**Advanced**
7. How does TLS combine asymmetric + symmetric crypto? (Module 14 l.03.)
8. How do digital signatures provide authenticity + integrity?
9. What is Kerckhoffs's principle and why does it forbid "rolling your own"?
10. Why does secure randomness matter, and what's the risk of a weak PRNG?

---

# 11. Practice Questions

**Conceptual**
1. Explain how symmetric, asymmetric, and hashing each map to a CIA-triad goal.
2. Why does TLS need *both* asymmetric and symmetric crypto?

**Reasoning**
3. A site stores passwords as unsalted SHA-256. Give two attacks this enables and the fix.
4. Why can you publish your public key but must guard your private key?

**Selection**
5. Choose the primitive: (a) encrypt a 1 GB file, (b) prove a message is from you, (c) store a password, (d) detect if a download was tampered with, (e) agree on a shared key over the internet.

**Prediction**
6. Is `random.random()` safe for generating a password-reset token? Why or why not? *(No — predictable)*

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Match each to its CIA goal: AES, RSA signature, SHA-256, bcrypt.
2. Explain the key-distribution problem and how asymmetric crypto / Diffie-Hellman solves it.
3. Describe why a salt defeats rainbow tables.
4. List the three kinds of "hash" (table/crypto/password) and one correct use of each.

---

# 13. Programming Exercises (Python)

**1 — Secure password store + verify (Module 15):**
```python
import bcrypt
def register(pw: str) -> bytes: return bcrypt.hashpw(pw.encode(), bcrypt.gensalt())
def login(pw: str, stored: bytes) -> bool: return bcrypt.checkpw(pw.encode(), stored)
h = register("s3cret")
print(login("s3cret", h), login("wrong", h))   # True False
# Note the SAME password hashed twice differs (unique salts):
print(register("s3cret") != register("s3cret"))   # True (salted)
```

**2 — Symmetric encryption round-trip (vetted library):**
```python
from cryptography.fernet import Fernet
key = Fernet.generate_key()
f = Fernet(key)
ct = f.encrypt(b"secret message")
print(f.decrypt(ct).decode())   # "secret message" (only with the key)
```

**3 — Hash for integrity + secure token:**
```python
import hashlib, secrets
print(hashlib.sha256(b"file contents").hexdigest())   # fingerprint (integrity)
print(secrets.token_hex(16))                           # secure random token (NOT random.random)
```

---

# 14. Debugging Exercises (conceptual)

**1 — Fast/unsalted password hash:**
```python
import hashlib
pw_hash = hashlib.md5(password.encode()).hexdigest()   # ❌ fast, unsalted, broken
# ✅ bcrypt.hashpw(password.encode(), bcrypt.gensalt())  (slow, salted — Step 2)
```

**2 — Predictable "random" token (weak randomness):**
```python
import random
token = str(random.random())        # ❌ predictable → guessable (Step 5)
import secrets; token = secrets.token_urlsafe(32)   # ✅ cryptographically secure
```

**3 — Disabling certificate verification (MITM — Module 14 l.03):**
```python
requests.get(url, verify=False)      # ❌ no identity check → man-in-the-middle possible
requests.get(url)                    # ✅ verify the certificate (fix the real cert issue instead)
```

**4 — "Encrypting" passwords (reversible = wrong):**
```python
# ❌ storing reversibly-encrypted passwords → if the key leaks, ALL passwords are recovered
# ✅ HASH passwords (one-way, slow, salted) — you never need to recover them, only compare (Step 2/4)
```

---

# 15. Summary

- **Cryptography** delivers the **CIA triad** (lesson 01) using three tools: **symmetric** encryption (one shared key — fast, for bulk confidentiality; AES-GCM adds integrity), **asymmetric** encryption (public/private key pair — solves key distribution + provides signatures/identity, but slow), and **hashing** (one-way fingerprint — integrity + password storage).
- **Kerckhoffs's principle:** security rests on the **key**, not algorithm secrecy → use **vetted public algorithms**, never roll your own.
- **TLS** (Module 14 l.03) combines them: verify the certificate (identity), asymmetric/Diffie-Hellman **key exchange** for a shared symmetric key, then fast **symmetric** encryption for all traffic.
- **Passwords**: store **slow, salted** hashes (**bcrypt/argon2**) — never plaintext, never fast/unsalted hashes (Module 15). **Signatures** (hash + private-key encrypt) give authenticity + integrity. Use **secure randomness** (`secrets`/`os.urandom`) for keys/salts/tokens.
- Don't confuse the three "hashes" (table/crypto/password); don't confuse encryption (reversible) with hashing (one-way); always **verify certificates** — the recurring theme is **use libraries correctly, don't invent crypto** (lesson 01).

---

# 16. Key Takeaways

1. **Three tools, three jobs:** symmetric (fast bulk confidentiality), asymmetric (key exchange + signatures/identity), hashing (one-way integrity + passwords) — combined in TLS.
2. **Never roll your own crypto** (Kerckhoffs) — use vetted libraries; security is in the key, not the algorithm.
3. **Hash passwords slowly + salted** (bcrypt/argon2), never plaintext or fast/unsalted (Module 15) — the most common, highest-impact crypto task.
4. **Encryption ≠ hashing** (reversible vs one-way); the three kinds of hash have different jobs — don't mix them.
5. **Use cryptographically secure randomness** and **always verify certificates** — weak randomness and skipped verification are real, catastrophic breaches.

---

# 17. Next Deep-Dive Connection

Cryptography protects data *in transit and at rest* — but most breaches exploit ordinary **application bugs**: injection, XSS, broken access control (lesson 01). Even perfect crypto can't save an app that trusts user input or leaks data through a vulnerable query.

Next: **[03 - Web Vulnerabilities & Secure Coding](./03%20-%20Web%20Vulnerabilities%20and%20Secure%20Coding.md)** — the OWASP Top 10 in depth (SQL injection, XSS, CSRF, broken access control), and the secure-coding practices (validate input, parameterize queries, least privilege) that stop them — building on Module 15 (SQL injection) and lesson 01.

> **Cryptography (here) secures data mathematically; secure coding (next) stops the application-level attacks that crypto can't prevent.** One module (Cloud) from completing the entire deep-dive expansion.

---

## Answers to Section 11
- **Q3:** Unsalted SHA-256 enables (1) **rainbow-table** attacks (precomputed hash→password lookups) and (2) **fast brute force** (billions of guesses/sec), plus identical passwords share a hash. Fix: **bcrypt/argon2 with a per-user salt** (slow + unique — Step 2).
- **Q4:** The public key can only *encrypt to you* or *verify your signatures* — useless for reading your data or forging your signature. The **private key** does the decrypting/signing, so it must stay secret; the pair is mathematically linked but the private key can't be derived from the public one (Section 3).
- **Q5:** (a) symmetric AES; (b) digital signature (sign with your private key); (c) slow salted hash (bcrypt/argon2); (d) cryptographic hash (SHA-256) checksum; (e) asymmetric / Diffie-Hellman key exchange.
- **Q6:** **No** — `random.random()` is a predictable PRNG; an attacker could guess reset tokens and hijack accounts. Use `secrets.token_urlsafe()` (cryptographically secure) — Step 5.
