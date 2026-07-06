# Memory Models: Manual vs GC vs Ownership — How Languages Manage Memory

> **Deep-dive 03 of Module 13 ([Programming Languages](./01%20-%20Programming%20Languages.md)).** Lesson 01 named the three models; Module 12 lesson 03 covered GC. Here we compare all three head-to-head as deliberate design tradeoffs, and see how Rust achieves safety *without* a GC. Prerequisites: Module 13 lessons 01–02, Module 12 lesson 03 (GC), Module 5 lesson 03 (stack vs heap), Module 20 (memory-safety attacks — studied around here).

---

# 1. Definition

### What is a memory model (in the language-design sense)?

A language's **memory model** is its strategy for **allocating** memory for values and **reclaiming** it when no longer needed — and crucially, *who is responsible* for freeing it: the programmer, a runtime garbage collector, or the compiler via ownership rules.

> **The three models (lesson 01):**
> - **Manual** (C, C++): the programmer explicitly allocates (`malloc`/`new`) and frees (`free`/`delete`).
> - **Garbage-collected** (Python, Java, JS, Go, C#): a runtime **GC** automatically frees unreachable objects (Module 12 lesson 03).
> - **Ownership** (Rust): the **compiler** tracks who "owns" each value and inserts frees automatically at compile time — safe *and* GC-free.

> **New words:**
> - **Ownership:** a compile-time rule that each value has exactly one owner; when the owner goes out of scope, the value is freed.
> - **Borrowing:** temporarily accessing a value without owning it (a reference), under rules the compiler enforces.
> - **Borrow checker:** Rust's compile-time analysis that enforces ownership/borrowing rules, preventing memory-unsafety.
> - **RAII (Resource Acquisition Is Initialization):** C++'s idiom where a resource is freed when its owning object's scope ends (the seed of ownership).

### Why do different memory models exist?

Because the core goals conflict — the fundamental **safety vs speed vs control** triangle:
```
   Manual:    max control + no runtime overhead, but UNSAFE (leaks, use-after-free, double-free).
   GC:        max SAFETY + productivity, but runtime overhead + PAUSES + less control (Module 12 l.03).
   Ownership: safety AND speed (no GC), but a STEEPER learning curve (the borrow checker).
```
No model wins on all axes, so languages pick differently based on their domain (systems vs applications vs scripting). This is *the* defining design choice alongside typing (lesson 02).

> **Why a Software Engineer needs this:** the memory model determines a language's performance profile, safety guarantees, and the bugs you'll face (segfaults in C, GC pauses in Java, borrow-checker fights in Rust). Understanding all three lets you choose the right tool and reason about memory across every language you use — and it's why Rust exists.

---

# 2. Real-world Analogy

### The "shared workshop tools" analogy

A workshop lends out tools (memory), and tools must be returned so others can use them:

- **Manual (C) = an honor system with a sign-out sheet.** You borrow a tool and *must remember to return it*. Powerful and flexible, but people forget (leak: tool never returned → workshop runs out), grab a tool someone already returned and is being refurbished (use-after-free), or return the same tool twice confusing the log (double-free). Total freedom, total responsibility, real accidents.
- **GC (Java/Python) = a roaming attendant who periodically collects unused tools.** You never return anything; the attendant walks around, sees which tools nobody is holding (unreachable), and reclaims them. Safe and effortless — but the attendant's rounds occasionally **pause** all work (GC pause), and a tool you left "just in case" (a lingering reference) is never collected (leak by retention).
- **Ownership (Rust) = a strict checkout policy enforced at the door.** Each tool has exactly one owner; when you leave the room, your tools are automatically returned (freed at scope end). The **door guard (borrow checker)** refuses to let you leave with a tool someone else still needs, or lend the same tool to two people who'd both modify it. Checking in is stricter and you must learn the rules — but there are *no* accidents and *no* roaming attendant (no GC pauses).

Same problem (return the tools), three governance styles trading freedom, safety, and overhead.

---

# 3. Internal Working

### Where memory lives: stack vs heap (recap, Module 5 lesson 03)

All three models distinguish two regions:
```
   STACK (Module 5 l.03): automatic, LIFO, freed when a function returns. Fast (offset from rsp).
        Holds locals and small fixed-size values. Lifetime = the function call.
   HEAP: dynamically allocated, arbitrary lifetime, must be reclaimed somehow (the hard part).
        Holds data that outlives a single call or whose size is dynamic (objects, growing arrays).
   → The three memory models differ mainly in HOW HEAP memory is reclaimed. Stack memory is
     automatic in all of them.
```

### Model 1 — Manual (C/C++): you allocate and free

```
   int *p = malloc(4 * sizeof(int));   // allocate on the heap — YOU own the lifetime
   ... use p ...
   free(p);                            // YOU must free it; forget → LEAK
   The three classic bugs (Module 12 l.03 / Module 20):
   • LEAK: never free → memory grows.
   • USE-AFTER-FREE: use p after free(p) → reads/writes reclaimed memory → corruption/exploit (Module 20).
   • DOUBLE-FREE: free(p) twice → heap corruption.
   → Maximum speed/control (no runtime overhead), maximum responsibility. Powers OSes, drivers, engines.
```

### Model 2 — Garbage collection (Python/Java/JS/Go): the runtime frees

```
   Objects are allocated on the heap; a GC (Module 12 l.03) traces reachability from roots and
   reclaims unreachable objects automatically. You never free.
   + Eliminates leak/use-after-free/double-free (Module 20's memory-safety bug class).
   − Runtime CPU overhead, GC PAUSES (latency, Module 18), higher memory footprint, less control.
   − Leaks still possible via RETAINED references (Module 12 l.03) — but not the C-style bugs.
```

### Model 3 — Ownership (Rust): the compiler frees, checked at compile time

The key insight: **prove memory safety at compile time so you need neither manual free nor a GC.**
```
   OWNERSHIP RULES (enforced by the borrow checker at COMPILE time):
   1. Each value has exactly ONE owner.
   2. When the owner goes out of scope, the value is automatically FREED (like RAII).
   3. You can MOVE ownership (transfer it) or BORROW (take a reference) — but:
      • either MANY immutable borrows (&T)  OR  ONE mutable borrow (&mut T) — never both at once.
      • references must not outlive the data they point to (no dangling pointers).
   → These rules make use-after-free, double-free, data races (!), and dangling pointers
     IMPOSSIBLE — the code won't compile if they could occur. No runtime GC needed.
```

### How ownership prevents each bug at compile time

```
   USE-AFTER-FREE:  a reference can't outlive its owner (rule 3) → compiler rejects it.
   DOUBLE-FREE:     one owner → freed exactly once at scope end → impossible.
   LEAK (mostly):   values freed deterministically at scope end (leaks are hard, though possible via cycles).
   DATA RACES:      "one mutable XOR many immutable" borrows → no two threads mutate shared data
                    unsynchronized → data-race freedom AT COMPILE TIME (ties to Module 9!).
   → Rust moves the ENTIRE memory-safety bug class from runtime crashes to COMPILE errors.
```

---

# 4. Step-by-Step Explanation

### Step 1 — The tradeoff triangle (the whole point)

```
                 SAFE
                  /\
                 /  \
      Rust ●    /    \    ● GC (Java/Python/Go)
   (safe+fast) /      \   (safe+productive, pauses)
              /________\
           FAST         (productivity)
             ●
            C/C++
        (fast+control, unsafe)
   → Pick two, historically. Rust's contribution: safe AND fast (ownership), trading learning curve.
```

### Step 2 — Manual memory, and its failure modes (C)

```c
char* make_greeting(const char* name) {
    char* buf = malloc(64);          // heap allocation — caller must free
    sprintf(buf, "Hello, %s", name);
    return buf;                      // ownership implicitly passed to caller
}
char* g = make_greeting("Aditya");
puts(g);
free(g);                             // ✅ must remember; forgetting = leak
// puts(g);                          // ❌ use-after-free if uncommented (Module 20)
```

### Step 3 — GC memory (Python/Java) — just use it

```python
def make_greeting(name):
    return f"Hello, {name}"          # allocated on the heap; GC frees when unreachable (Module 12 l.03)
g = make_greeting("Aditya")
print(g)
# no free() — when g is no longer referenced, the GC reclaims it (eventually)
```

### Step 4 — Ownership (Rust) — safe, deterministic, no GC

```rust
fn make_greeting(name: &str) -> String {
    format!("Hello, {}", name)       // String owns heap data
}                                    // (returned → ownership MOVED to caller)
fn main() {
    let g = make_greeting("Aditya"); // g OWNS the String
    println!("{}", g);
}                                    // g goes out of scope → String freed AUTOMATICALLY (no GC, no free())
```

### Step 5 — Move vs borrow (the ownership mechanics)

```rust
let s = String::from("hi");
let t = s;              // MOVE: ownership transfers to t; s is now INVALID (compiler enforces)
// println!("{}", s);   // ❌ compile error: value moved — prevents double-free/use-after-free

let a = String::from("hi");
let r = &a;             // BORROW: r references a without owning it
println!("{} {}", a, r); // ✅ both usable; r must not outlive a (borrow checker)
```

### Step 6 — Choosing a memory model (and hybrids)

```
   MANUAL (C/C++):   OSes, drivers, embedded, game engines — need max control, no GC pauses,
                     accept the responsibility (and use tools/sanitizers — Module 11/20).
   GC (Java/Py/JS/Go): most applications, web services, scripting — productivity + safety win;
                     GC pauses acceptable (or tuned/concurrent — Module 12 l.03, Module 18).
   OWNERSHIP (Rust): systems needing BOTH safety AND no-GC performance — OS components,
                     browsers, high-performance services, WASM, security-critical code.
   Hybrids: C++ smart pointers (unique_ptr/shared_ptr) add RAII/refcounting to manual C++;
            Swift uses automatic reference counting (ARC); Python/Java tune their GCs.
   → The model shapes the language's niche (safety/speed/control tradeoff).
```

---

# 5. Visual Diagrams

### Who frees the memory?

```
   MANUAL (C):     YOU → free()          → risk: forget (leak) / free twice / use after free
   GC (Java/Py):   RUNTIME → GC          → safe, but pauses + overhead + retention leaks
   OWNERSHIP (Rust): COMPILER → auto at scope end → safe + fast, checked before running (borrow checker)
```

### Ownership move (prevents double-free/use-after-free)

```
   let s = String::from("hi");   s ──owns──▶ [heap: "hi"]
   let t = s;                    t ──owns──▶ [heap: "hi"] ;  s = INVALID (moved)
   → only ONE owner at a time → freed exactly once when the owner's scope ends. No double-free.
```

### Borrowing rules (prevents data races — Module 9)

```
   MANY readers OK:   &a, &a, &a   (immutable borrows) — safe concurrent reads
   ONE writer only:   &mut a       (exclusive) — no other borrow allowed simultaneously
   → "one mutable XOR many immutable" → no unsynchronized shared mutation → no data races (compile-time!)
```

---

# 6. Examples

**The C bug class in the wild:** use-after-free and double-free are among the most exploited security vulnerabilities (Module 20) — entire CVE categories. This is *why* memory-safe languages (GC or ownership) are increasingly mandated for security-critical code.

**GC pause:** a Java service occasionally spikes latency during a major collection (Module 12 l.03) — acceptable for most apps, addressed with concurrent GCs (ZGC) for low-latency needs (Module 18).

**Rust prevents a data race at compile time:** trying to mutate shared data from two threads without synchronization simply **won't compile** (borrow rules) — the concurrency bug from Module 9 becomes a compile error, not a production heisenbug.

**C++ smart pointers:** `std::unique_ptr` frees automatically at scope end (RAII), and `std::shared_ptr` reference-counts — bringing ownership/GC-like safety to C++ without a tracing GC (Step 6 hybrids).

---

# 7. Programming Connection

### The same task in three models
```c
// C — manual: you own the lifetime
int* arr = malloc(3 * sizeof(int));
arr[0] = 1;
free(arr);                    // must free; missing this = leak; using arr after = UB (Module 20)
```
```python
# Python — GC: allocate freely, never free
arr = [1, 2, 3]               # heap object; GC reclaims it when unreachable (Module 12 l.03)
```
```rust
// Rust — ownership: freed automatically at scope end, safety checked at compile time
fn main() {
    let arr = vec![1, 2, 3];  // Vec owns heap data
}                             // freed here automatically — no GC, no manual free, no leak
```

### Ownership move & borrow (Rust) — compile-time safety
```rust
fn takes_ownership(s: String) { println!("{}", s); }   // s is MOVED in
fn borrows(s: &String) { println!("{}", s); }          // s is BORROWED (not moved)
fn main() {
    let a = String::from("hi");
    borrows(&a);              // ✅ borrow — a still usable after
    takes_ownership(a);       // ✅ move — a is now invalid
    // borrows(&a);           // ❌ compile error: 'a' was moved (use-after-move prevented)
}
```

### See GC vs deterministic cleanup (Python context managers vs Rust scope)
```python
# Python: GC frees memory, but SCARCE resources (files) need deterministic cleanup:
with open("f.txt") as f:      # closed deterministically at block end (like RAII), NOT by GC timing
    data = f.read()
# Rust achieves this uniformly: Drop runs at scope end for ALL resources (memory + files).
```

> **Unifying idea:** heap memory must be reclaimed somehow — by **you** (manual, fast/unsafe), by a **runtime GC** (safe/productive, pauses — Module 12 l.03), or by the **compiler via ownership** (safe + fast, learning curve). This choice — alongside typing (lesson 02) — defines a language's character and niche in the safety/speed/control triangle.

---

# 8. Representation

The same heap value's lifetime under each model:
```
   MANUAL (C):     malloc → [heap block] → ... → free()  (YOU decide when; bugs if you get it wrong)
                   lifetime = between your malloc and your free.

   GC (Python):    x = obj → [heap object {type, refcount, value}] (Binary l.07)
                   lifetime = until UNREACHABLE, then reclaimed by GC (Module 12 l.03) at some later time.

   OWNERSHIP (Rust): let v = vec![...] → [heap block, owned by v]
                   lifetime = until v goes out of scope → freed THEN, deterministically, inserted
                   by the COMPILER (no runtime tracing). Borrow checker verified no dangling refs.
   → Same heap data; three different "who frees it and when" answers.
```

---

# 9. Common Misconceptions

**❌ "Garbage collection means memory is fully handled and free of concerns."**
✅ GC prevents the C bug class but has **overhead + pauses** (Module 12 l.03, Module 18) and still leaks via **retained references**. It's safe and productive, not cost-free.

**❌ "Rust has a garbage collector."**
✅ Rust has **no GC**. Ownership + the borrow checker insert frees at **compile time** (deterministic, at scope end) — that's the whole point: safety *without* a runtime collector or pauses.

**❌ "Manual memory management is just old/bad."**
✅ It offers **max control and no runtime overhead** — essential for OSes, drivers, embedded, and engines. Its risk (unsafety) is real, but the performance/control is why C/C++ still dominate systems programming.

**❌ "The borrow checker is just being annoying."**
✅ It's *proving* memory- and thread-safety at compile time (no use-after-free, no data races — Module 9). "Fighting the borrow checker" = the compiler catching real bugs before runtime.

**❌ "Move and copy are the same."**
✅ A **move** transfers ownership (the source becomes invalid, preventing double-free); a **copy/clone** duplicates the data. Rust moves by default for heap types to keep single ownership (Step 5).

**❌ "Memory model doesn't affect concurrency."**
✅ Rust's ownership rules provide **data-race freedom at compile time** (Module 9); GC languages need locks/atomics (Module 9 l.02); C's manual model offers no help. The memory model deeply shapes concurrency safety.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. Name the three memory-management models and who frees memory in each.
2. Stack vs heap — which is automatic, which needs reclaiming? (Module 5 l.03.)
3. What three bugs does manual memory management risk? (Module 12 l.03 / Module 20.)

**Intermediate**
4. How does GC free memory, and what are its costs? (Module 12 l.03.)
5. What is ownership, and how does Rust free memory without a GC?
6. What's the difference between a move and a borrow in Rust?

**Advanced**
7. How does the borrow checker prevent use-after-free, double-free, and data races at compile time? (Module 9.)
8. Explain the safety/speed/control tradeoff and where C, Java, and Rust sit.
9. What are C++ smart pointers (unique_ptr/shared_ptr) and how do they relate to ownership/GC?
10. Why are memory-safe languages increasingly required for security-critical code? (Module 20.)

---

# 11. Practice Questions

**Conceptual**
1. Explain the safety/speed/control triangle and why "pick two" applied historically.
2. How does Rust achieve safety without a GC, and what's the cost?

**Reasoning**
3. Which model for: (a) an OS kernel, (b) a web app backend, (c) a browser engine, (d) a data-analysis script?
4. Why does moving ownership prevent double-free?

**Prediction**
5. In Rust, `let s = String::from("x"); let t = s; println!("{}", s);` — compiles? Why or why not?
6. In C, what happens if you `free(p)` then read `*p`? (Module 20.)

**Comparison**
7. Give one advantage and one disadvantage of each: manual, GC, ownership.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw the safety/speed/control triangle and place C, Java/Python, and Rust.
2. For each model, state who frees heap memory and when.
3. Explain how "one owner" + "free at scope end" makes double-free impossible.
4. Explain how "one mutable XOR many immutable borrows" prevents data races (Module 9).

---

# 13. Programming Exercises

**1 — Contrast allocation/free across languages (read + reason):**
```python
# Python (GC): no free; reclaimed when unreachable
data = [i*i for i in range(1000)]
del data          # drop reference → becomes collectable (Module 12 l.03)
```
```c
/* C (manual): explicit lifetime */
int *data = malloc(1000 * sizeof(int));
/* ... use ... */
free(data);       /* must free; forgetting leaks; using after = UB */
```
```rust
// Rust (ownership): freed at scope end, checked at compile time
{
    let data: Vec<i32> = (0..1000).map(|i| i*i).collect();
    // use data...
}   // freed here automatically — no GC, no free()
```

**2 — Simulate ownership/move rules in Python (to feel the concept):**
```python
class Owned:
    def __init__(self, name): self.name = name; self.valid = True
    def move(self):
        if not self.valid: raise RuntimeError("use after move!")   # mimics Rust's move rule
        self.valid = False
        return Owned(self.name)
a = Owned("data")
b = a.move()          # ownership 'moves' to b
# a.move()            # ❌ RuntimeError: use after move (Rust catches this at COMPILE time)
print(b.name)
```

**3 — Deterministic cleanup (RAII-like) with context managers:**
```python
class Resource:
    def __enter__(self): print("acquire"); return self
    def __exit__(self, *args): print("release")   # runs at scope end (like Rust's Drop)
with Resource() as r:
    print("use")
# prints: acquire / use / release — deterministic, not GC-timed
```

---

# 14. Debugging Exercises (conceptual)

**1 — Use-after-free (manual, C):**
```c
int *p = malloc(4); free(p); *p = 5;   // ❌ writes freed memory → UB / exploit (Module 20)
// ✅ don't use after free; set p=NULL after free; or use a safe language / smart pointers
```

**2 — Leak by retention (GC):**
```python
cache = []
def handle(x): cache.append(x)   # ❌ grows forever → reachable → GC won't reclaim (Module 12 l.03)
# ✅ bound the cache (LRU, Module 17) so old items become unreachable
```

**3 — Fighting the borrow checker (Rust) — it's catching a real bug:**
```rust
let mut v = vec![1,2,3];
let first = &v[0];      // immutable borrow
v.push(4);              // ❌ mutable borrow while `first` is alive → compile error
println!("{}", first);  // (push could reallocate, invalidating `first` → dangling! prevented)
// ✅ finish using `first` before mutating v — the checker prevents a real use-after-free
```

---

# 15. Summary

- A language's **memory model** decides how heap memory is **allocated and reclaimed**, and *who* frees it. Stack memory is automatic in all models (Module 5 l.03); the heap is the hard part.
- **Manual** (C/C++): you `malloc`/`free` — max control, no runtime overhead, but risks **leaks, use-after-free, double-free** (Module 12 l.03 / Module 20). Powers OSes, drivers, engines.
- **Garbage-collected** (Python/Java/JS/Go): a runtime **GC** frees unreachable objects (Module 12 l.03) — safe and productive, but with **overhead, pauses**, and retention leaks. Most applications.
- **Ownership** (Rust): the **compiler** enforces one-owner + free-at-scope-end + borrow rules ("one mutable XOR many immutable"), making use-after-free, double-free, and **data races** (Module 9) *compile errors* — **safe AND GC-free**, at the cost of a learning curve.
- It's the **safety/speed/control triangle**: pick per domain. Hybrids exist (C++ smart pointers, Swift ARC, tuned/concurrent GCs). Memory model + type system (lesson 02) define a language's character.

---

# 16. Key Takeaways

1. **Someone must free heap memory** — you (manual), a runtime GC (safe/pauses), or the compiler via ownership (safe/fast/learning-curve).
2. **Rust's ownership gives memory *and* data-race safety at compile time — no GC** — its central innovation (Module 9 tie-in).
3. **The safety/speed/control triangle** explains why the models coexist and which language fits which domain.
4. **GC removes the C bug class but not all memory concerns** (pauses, retention leaks); **manual gives control at the cost of safety** (a top security-bug source — Module 20).
5. **Memory model + type system (lesson 02) are the two defining language-design axes** — master both to reason about and choose any language.

---

# 17. Next Deep-Dive Connection

🎉 **Module 13 is now deep — and the entire core Language layer (Modules 11–13) has deep-dives.** You understand how source becomes instructions (compilers), how it runs and manages memory (interpreters/VMs/GC), and the great design axes — **type systems** and **memory models** — that define languages.

So far, programs have run on a single machine. The remaining deep-dives climb into how programs **talk to other machines and the world**: networking, databases, algorithms/structures, and the systems layers.

Next: **Module 14 — [Networking](../14%20-%20Networking/)** deep-dives (TCP deep dive — handshake, flow/congestion control; HTTP, DNS & TLS in depth), where your programs reach across the network — building on sockets as syscalls (Module 8 lesson 02) and byte encoding (Binary lesson 04).

> **Type systems (lesson 02) and memory models (here) define how a language handles data and memory; the next layers connect programs to networks, data stores, and scale.** The Language layer's deep-dives are complete.

---

## Answers to Section 11
- **Q3:** (a) manual (C/C++) or Rust — kernels need control/no-GC; (b) GC (Java/Python/Go/JS) — productivity/safety; (c) Rust or C++ — safety + performance for a browser engine; (d) GC (Python) — scripting productivity.
- **Q4:** After a move, the source binding is **invalidated** by the compiler, so only the new owner frees the value (once, at its scope end) → the same block can't be freed twice.
- **Q5:** It does **not** compile — `let t = s` **moves** ownership to `t`, invalidating `s`; using `s` afterward is a compile error (use-after-move), preventing a double-free/use-after-free (Step 5).
- **Q6:** **Use-after-free** — reading `*p` after `free(p)` accesses reclaimed memory → undefined behavior: garbage values, corruption, or an exploitable vulnerability (Module 20).
- **Q7:** Manual: +control/speed, −unsafe (leaks/UAF). GC: +safe/productive, −pauses/overhead. Ownership: +safe & fast (no GC), −steeper learning curve (borrow checker).
