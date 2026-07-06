# Programming Languages — Paradigms, Types, and Memory Models

> **Module 13 of the [ROADMAP](../ROADMAP.md).** Prerequisites: [Compilers](../11%20-%20Compilers/), [Interpreters](../12%20-%20Interpreters/), and hands-on coding in at least one language. This module steps back to the *design* of languages themselves — how features map to the machine you've studied.

---

# 1. Definition

### What is a programming language?

A **programming language** is a formal, human-usable notation for expressing computations that a computer can carry out (after compilation/interpretation — Modules 11–12). Languages differ along a few big axes:

- **Paradigm** — the *style* of organizing computation (imperative, object-oriented, functional, declarative).
- **Type system** — how the language treats data types (static/dynamic, strong/weak).
- **Memory model** — how memory is managed (manual, garbage-collected, ownership).
- **Concurrency model** — how it does many things at once (threads, async, isolates — Module 9).

> **Key idea:** a language is a **set of design choices** balancing *safety, speed, expressiveness, and simplicity*. No language wins on all — each picks tradeoffs. Understanding the axes lets you learn *any* new language fast and choose the right tool.

### Why do so many languages exist? Why not one language?

Because the tradeoffs genuinely conflict:
- **C** chooses raw speed and control → you manage memory (fast, but unsafe).
- **Python** chooses simplicity and productivity → dynamic typing + GC (easy, but slower).
- **Rust** chooses safety *and* speed → a strict ownership system (safe + fast, but a steeper learning curve).
- **JavaScript** chooses ubiquity in the browser → single-threaded event loop, dynamic typing.

Different problems (embedded firmware, web frontend, data science, systems) reward different tradeoffs, so many languages coexist.

> **Why a Software Engineer needs this:** you'll use several languages in a career. Understanding paradigms and type/memory models means you learn new ones quickly, avoid whole classes of bugs (aliasing, type errors), and pick the right language per task — a core senior-engineer skill.

---

# 2. Real-world Analogy

### The "vehicles for different terrain" analogy

Languages are like vehicles: there's no single best one.
- **C = a manual race car:** blazing fast, total control, but you must operate the clutch (memory) yourself; one mistake and you crash.
- **Python = an automatic city car:** easy, comfortable, gets you anywhere in town quickly; not built for the racetrack.
- **Rust = a modern car with advanced safety systems:** fast *and* prevents crashes (the borrow checker), but you must learn its systems first.
- **JavaScript = the vehicle that's already parked everywhere (every browser):** ubiquitous, so it wins by availability.

Choosing a language = matching the vehicle to the terrain (the problem).

### The "ways to give instructions" analogy (paradigms)

Telling someone to make tea:
- **Imperative:** "Boil water. Add a bag. Wait 3 minutes. Remove bag." (step-by-step *how*).
- **Functional:** "Tea = steep(add(boil(water), bag), 3min)." (compose *transformations*, no mutation).
- **Object-oriented:** "Kettle, boil yourself. Cup, receive tea." (objects with behavior).
- **Declarative:** "I want tea, medium strength." (state *what*, not *how* — the system figures it out, like SQL).

Same goal, different ways to express it — that's what paradigms are.

---

# 3. Internal Working

### How language features map to the machine (the recurring theme)

Every high-level feature reduces to what you've already learned:
```
   Feature                     Under the hood (Modules 5–12)
   ─────────────────────────   ─────────────────────────────────────────────
   variable                    a register or a stack/heap memory slot (Module 5)
   function call               push a stack frame; jump; RET (Module 5)
   object / OOP method call    a struct in memory + a VTABLE lookup (below)
   dynamic typing (Python)     each value is a tagged OBJECT (Binary lesson 07)
   static typing (C)           types resolved at compile time; bare bytes (Binary 07)
   closures                    a function + captured variables kept alive on the heap
   garbage collection          the runtime frees unreachable objects (Module 12)
   references / pointers        a value that IS a memory address (indirect addressing, M5)
```

### Value vs reference semantics (a top source of bugs)

> **New words:**
> - **Value semantics:** assigning/passing copies the *whole value*. Changing the copy doesn't affect the original. (C `int`, C++ objects by value, Python immutables like int/str/tuple.)
> - **Reference semantics:** assigning/passing copies a *reference (address)* to the same underlying object. Changing it affects everyone sharing the reference. (Python lists/dicts, Java objects, JS objects/arrays.)

```python
# Python: immutables behave like values; mutables like references
a = 5; b = a; b += 1        # a still 5 (int is immutable → new object)
x = [1,2]; y = x; y.append(3)  # x is now [1,2,3]!  (list shared by reference)
```
> This maps directly to Module 5's addressing: a reference *is* an address (indirect addressing). Confusing the two causes **aliasing bugs** — modifying data someone else still holds.

### VTables — how OOP polymorphism works at the metal

> **New word — "vtable (virtual method table)":** a hidden per-class table of function pointers. When you call `animal.speak()` and `speak` is overridden per subclass, the object carries a pointer to its class's vtable; the call looks up `speak`'s address there and jumps to it. **This is how "the right method" is chosen at runtime** (dynamic dispatch) — an extra indirection (Module 5) that OOP adds.

---

# 4. Step-by-Step Explanation

### Step 1 — The four major paradigms

```
   IMPERATIVE:   describe HOW step by step, using statements that change state.
                 (C, and the imperative style in most languages)
   OBJECT-ORIENTED (OOP): bundle data + behavior into OBJECTS; use encapsulation,
                 inheritance, polymorphism. (Java, C++, Python, Dart)
   FUNCTIONAL:   compute by composing pure FUNCTIONS; avoid mutation & side effects;
                 functions are values. (Haskell; functional style in JS/Python/Scala)
   DECLARATIVE:  state WHAT you want, not how to get it; a system computes it.
                 (SQL for data, HTML for structure, regex for patterns)
```
Most modern languages are **multi-paradigm** (Python and JS support all four styles).

### Step 2 — The type-system axes

> **New words (two independent axes):**
> - **Static vs dynamic typing:** *when* types are checked. **Static** (C, Java, Rust, TypeScript, Dart) = at *compile time*, before running → catches type errors early, enables optimization. **Dynamic** (Python, JS, Ruby) = at *runtime*, per operation → flexible, but type errors surface only when that code runs.
> - **Strong vs weak typing:** *how strictly* types are enforced. **Strong** (Python) = few implicit conversions; `"5" + 5` errors. **Weak** (JS) = many implicit coercions; `"5" + 5 === "55"`.

```
   Static + Strong:   Rust, Java      → safest; most errors caught before running
   Dynamic + Strong:  Python           → flexible but won't silently coerce nonsense
   Dynamic + Weak:    JavaScript        → very flexible; surprising coercions
```

### Step 3 — The three memory models

```
   MANUAL (C, C++):    you allocate (malloc/new) and free (free/delete) yourself.
        + fast, full control   − leaks, use-after-free, double-free (Module 20 security!)
   GARBAGE-COLLECTED (Python, Java, JS, Go, Dart): runtime frees unreachable objects.
        + safe, productive     − GC pauses, less control (Module 12)
   OWNERSHIP (Rust):   compile-time rules track who "owns" each value; memory freed
        automatically when the owner goes out of scope; the BORROW CHECKER forbids
        dangling references AT COMPILE TIME.
        + safe AND fast, no GC   − steeper learning curve
```
> **Rust's insight:** you can get memory safety *without* a garbage collector by proving safety at compile time. This is why Rust is prized for systems programming where both safety and speed matter.

### Step 4 — Key features and what they cost

```
   Closures:     a function bundled with variables it captured → captured vars must
                 outlive the stack frame → often heap-allocated (GC keeps them alive).
   Generics/templates: write code once for many types; C++ templates generate code
                 per type at compile time (fast, bigger binary); Java erases generics.
   Polymorphism: same interface, many implementations (via vtables, Step above).
   Exceptions vs error values: exceptions unwind the stack (Module 5) to a handler;
                 Go/Rust prefer returning explicit error values (no hidden control flow).
   Immutability: values that can't change → safer concurrency (no shared-mutable-state
                 races, Module 9) and easier reasoning (functional style).
```

### Step 5 — How to learn any new language fast

Ask these questions (they map to this module):
```
   1. Paradigm(s)?          (imperative/OOP/functional/declarative)
   2. Typing?               (static/dynamic, strong/weak)
   3. Memory model?         (manual / GC / ownership)
   4. Value or reference semantics for assignment?
   5. Concurrency model?    (threads / async / isolates — Module 9)
   6. Compiled, interpreted, or JIT'd? (Modules 11–12)
```
Answer these and you understand the *shape* of the language; the syntax is then just details.

---

# 5. Visual Diagrams

### The design-tradeoff space (speed vs safety vs productivity)

```
        SAFE
         ▲
   Rust  │  Java/C#         (Rust: safe + fast; Java: safe + GC)
         │  Python/JS
         │
   ──────┼───────────────▶ FAST
         │            C/C++   (C: fast + full control, less safe)
         │
      (productivity tends to rise toward the dynamic/GC'd top-left)
```

### Value vs reference (the aliasing picture)

```
   VALUE:      a = 5    b = a      →  a:[5]   b:[5]   (two separate copies)
   REFERENCE:  x = [..] y = x      →  x ─┐
                                        ├─▶ [shared list object]
                                    y ─┘
               y.append(9) changes the ONE object → x sees it too.
```

### VTable dispatch (OOP polymorphism)

```
   Dog object ─▶ [ vtable ptr ] ─▶ Dog vtable: speak → 0x4A20 ("Woof")
   Cat object ─▶ [ vtable ptr ] ─▶ Cat vtable: speak → 0x4B80 ("Meow")
   animal.speak()  → follow vtable ptr → jump to the right speak(). (indirection, M5)
```

---

# 6. Examples

**Paradigm comparison (sum of squares):**
```python
# imperative
total = 0
for x in nums: total += x*x
# functional
total = sum(map(lambda x: x*x, nums))
```

**Weak vs strong typing:**
```javascript
"5" + 3      // "53"  (JS: weak — coerces number to string)
"5" - 3      // 2     (JS: coerces string to number here! surprising)
```
```python
"5" + 3      # TypeError (Python: strong — no silent coercion)
```

**Memory model in action:**
```c
int *p = malloc(sizeof(int));  // C: you own it
free(p);                       // ...and must free it (forget → leak)
```
```rust
let s = String::from("hi");    // Rust: `s` owns the string
// freed automatically when `s` goes out of scope — no GC, no manual free
```

**Value vs reference bug (Python default argument trap):**
```python
def add(item, lst=[]):    # ❌ the SAME list is reused across calls (reference!)
    lst.append(item); return lst
add(1); print(add(2))     # [1, 2] — surprising! Fix: default None, create inside.
```

---

# 7. Programming Connection

### Same concept, four languages — value vs reference
```python
# Python: mutable objects are references
x = [1,2]; y = x; y.append(3); print(x)   # [1,2,3]
```
```c
// C: explicit — pass by value copies; pass a pointer to share
void f(int a){ a = 99; }        // caller's int unchanged (copy)
void g(int *a){ *a = 99; }      // caller's int changed (pointer = address)
```
```java
// Java: primitives by value, objects by reference (the reference is copied)
int a = 5;               // value
int[] arr = {1,2}; modify(arr);   // arr contents can change (shared object)
```
```dart
// Dart: like Java — objects are references, num/bool behave as values
var list = [1,2]; var alias = list; alias.add(3); // list is [1,2,3]
```

### Typing spectrum in practice
```python
def f(x): return x + 1     # dynamic: works for int/float; errors at runtime for str
```
```typescript
function f(x: number): number { return x + 1; }  // static: type error caught at compile
```

> **Unifying idea:** all these behaviors trace back to the machine — a reference *is* an address (Module 5); a dynamic type *is* a tag on a heap object (Binary 07); GC *is* the runtime freeing unreachable memory (Module 12). The language just chooses how much to expose or hide.

---

# 8. Memory Representation

The same logical value, three memory models:
```
   C (manual, static):      int x = 42;
        stack: [ 42 ]   ← 4 bare bytes; type known at compile time; you manage lifetime

   Python (GC, dynamic):    x = 42
        name x → heap object [ refcount | type=int | value=42 ]   ← tagged, GC-managed

   Rust (ownership, static): let x = 42;
        stack: [ 42 ]   ← bare bytes like C, but the compiler tracks ownership/lifetime
                          and inserts the free automatically at scope end (no GC)
```
A **reference/pointer** in any language is just a value holding an **address**:
```
   y ─▶ [ 0x7FFE2A ]  ──────▶  [ the actual object at that address ]
   (assigning y to another variable copies the address, not the object → aliasing)
```

---

# 9. Common Misconceptions

**❌ "All languages are the same, just different syntax."**
✅ They differ deeply in paradigm, typing, memory, and concurrency models — choices that change what bugs are possible and how you must think. Syntax is the *smallest* difference.

**❌ "Static typing just means more typing (keystrokes)."**
✅ Static typing catches whole classes of errors *before* running and enables optimization; it's about *when* types are checked, not verbosity (type inference reduces keystrokes anyway).

**❌ "Passing a list to a function copies it (in Python/Java)."**
✅ It passes a **reference** — the function can mutate the caller's object. Value vs reference semantics is a top real-world bug source (the mutable-default-argument trap).

**❌ "Garbage collection means you never think about memory."**
✅ You avoid *manual free* bugs, but leaks via retained references and GC pauses remain (Module 12). Rust shows safety without GC via ownership.

**❌ "Strong typing and static typing are the same thing."**
✅ Independent axes. Python is **dynamic + strong**; JS is **dynamic + weak**; Rust is **static + strong**. (Static = *when* checked; strong = *how strictly* enforced.)

**❌ "Object-oriented is always the best design."**
✅ OOP suits some problems; functional/immutable styles suit others (especially concurrency — Module 9). Multi-paradigm judgment beats dogma.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. Name the major programming paradigms with an example language each.
2. What's the difference between static and dynamic typing?
3. What is the difference between value and reference semantics?

**Intermediate**
4. Static vs dynamic and strong vs weak — put Python, JS, Rust, Java on both axes.
5. Compare manual memory management, GC, and ownership.
6. What is polymorphism and how is it implemented (vtables)?

**Advanced**
7. How does Rust achieve memory safety without a garbage collector?
8. What is a closure and where are captured variables stored?
9. Explain the mutable-default-argument bug in terms of reference semantics.
10. Exceptions vs error-return values — tradeoffs (control flow, Module 5).

---

# 11. Practice Questions

**Conceptual**
1. Why do multiple languages exist instead of one best language?
2. Explain how a reference relates to Module 5's indirect addressing.

**Prediction**
3. JS: `"3" * 2`, `"3" + 2`, `true + 1` → ? *(6, "32", 2)*
4. Python: `a=[1]; b=a; b+=[2]; print(a)` → ? *([1, 2])*

**Classification**
5. Classify Go, Haskell, TypeScript, C++ by (paradigm, typing, memory model).

**Reasoning**
6. You need memory safety AND no GC pauses for a game engine. Which model/language and why?
7. Why is immutability helpful for concurrency (Module 9)?

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Place C, Python, Java, Rust, JavaScript on both typing axes (static/dynamic, strong/weak).
2. Write the six "learn any language fast" questions and answer them for a language you know.
3. Predict value vs reference: `x = (1,2); y = x` vs `x = [1,2]; y = x`, then mutate — which changes affect both?
4. Rewrite an imperative sum-of-list as a functional one-liner.

---

# 13. Programming Exercises (Python)

**1 — Demonstrate value vs reference clearly:**
```python
def show(label, a, b): print(label, a, b)
# value-like (immutable):
a = 10; b = a; b += 5; show("int", a, b)          # 10 15
# reference (mutable):
x = [1]; y = x; y.append(2); show("list", x, y)   # [1,2] [1,2]  (same object!)
# safe copy:
import copy
p = [1,[2]]; q = copy.deepcopy(p); q[1].append(9); show("deepcopy", p, q)
```

**2 — See dynamic typing (type tags at runtime — Binary 07):**
```python
for v in [42, 3.14, "hi", [1,2], {"k":1}]:
    print(v, "→", type(v).__name__)   # the runtime type tag drives behavior
```

**3 — One problem in three paradigms:**
```python
nums = [1,2,3,4,5]
# imperative
s = 0
for n in nums:
    if n % 2 == 0: s += n
# functional
s2 = sum(filter(lambda n: n % 2 == 0, nums))
# (OOP would wrap nums in a class with an .even_sum() method)
print(s, s2)   # 6 6
```

**4 — Fix the mutable-default-argument trap:**
```python
def bad(x, acc=[]): acc.append(x); return acc      # ❌ shared list
def good(x, acc=None):                              # ✅ fresh list each call
    if acc is None: acc = []
    acc.append(x); return acc
print(bad(1), bad(2))    # [1] [1, 2]  ← bug
print(good(1), good(2))  # [1] [2]     ← correct
```

---

# 14. Debugging Exercises

**1 — Aliasing bug (reference semantics):**
```python
grid = [[0]*3]*3        # ❌ three references to the SAME inner list!
grid[0][0] = 1          # changes ALL rows → [[1,0,0],[1,0,0],[1,0,0]]
grid = [[0]*3 for _ in range(3)]   # ✅ independent rows
```

**2 — Weak-typing surprise (JS):**
```javascript
const ids = ["10", "9", "100"];
ids.sort();             // ❌ lexicographic: ["10","100","9"] (string compare)
ids.sort((a,b)=>a-b);   // ✅ numeric compare
```

**3 — Use-after-free (C, manual memory):**
```c
int *p = malloc(sizeof(int));
free(p);
*p = 5;   // ❌ use-after-free = undefined behavior (Module 11) & security hole (M20)
```

**4 — Assuming GC frees promptly:**
```python
data = load_huge()
# ❌ keeping 'data' referenced (e.g., in a global/cache) prevents GC from freeing it
process(data)
# ✅ drop references you no longer need so objects become unreachable
```

---

# 15. Summary

- A language is a bundle of **design choices** across **paradigm** (imperative/OOP/functional/declarative), **type system** (static/dynamic × strong/weak), **memory model** (manual/GC/ownership), and **concurrency model** (Module 9).
- Many languages exist because the tradeoffs (**speed, safety, productivity, control**) genuinely conflict; match the language to the problem.
- **Static typing** catches errors before running and enables optimization; **dynamic typing** is flexible but defers errors to runtime. **Strong** vs **weak** is a separate axis (how strict about coercions).
- **Value vs reference semantics** is a top bug source: a reference *is* an address (Module 5); mutating shared objects affects all holders (aliasing).
- Memory models: **manual** (C — fast, unsafe), **GC** (Python/Java/JS — safe, pauses), **ownership** (Rust — safe *and* fast, compile-time checked).
- Every feature maps to the machine you've studied: functions→stack frames, objects→structs+vtables, dynamic types→tagged heap objects, GC→freeing unreachable memory.

---

# 16. Key Takeaways

1. **Understand the axes, and you can learn any language fast** — syntax is the least of it.
2. **Value vs reference (aliasing)** and **static vs dynamic typing** cause the most real-world confusion — master them.
3. **Memory models embody the safety/speed tradeoff**; Rust's ownership shows you don't always need GC to be safe.
4. **Language features are abstractions over the hardware** — the whole roadmap lets you see through them.
5. **Multi-paradigm judgment** (pick the style per problem) beats dogmatic adherence to one paradigm.

---

# 17. Next Topic Connection

You now understand computers **from transistors up to the languages** we program in, and how those languages run. Programs so far have run on *one* machine. The next layers are about programs that **talk to other machines and store/query lots of data**.

Next: **Module 14 — Networking** (how machines communicate: TCP/IP, HTTP, DNS) and **Module 15 — Databases** (how data is stored, indexed, and queried reliably at scale). Then **Algorithms & Data Structures (16–17)** sharpen efficiency, and **System Design / Distributed Systems / Security / Cloud (18–21)** combine everything into large-scale software.

> **The through-line:** we've climbed from silicon through the OS and languages — the **Language layer is complete**. Now the software reaches outward: **networks → data → algorithms → scale**. The application and systems layers begin. 🌐

---

## Answers to Section 11
- **Q3:** `"3"*2` → 6 (coerced to number), `"3"+2` → "32" (coerced to string), `true+1` → 2 (true→1).
- **Q4:** `[1, 2]` — `b += [2]` mutates the shared list in place (list `+=` is extend), so `a` sees it.
- **Q5:** Go (imperative/multi, static+strong, GC); Haskell (functional, static+strong, GC); TypeScript (multi, static+strong-ish, GC — runs as JS); C++ (multi/OOP, static+strong-ish, manual/RAII).
- **Q6:** Rust with its ownership model — memory safety enforced at compile time (borrow checker) and no GC → no unpredictable pauses, ideal for a game engine's latency needs.
- **Q7:** Immutable data can't be changed by another thread, so there's no shared-mutable-state to race on (Module 9) — you can share freely without locks.
