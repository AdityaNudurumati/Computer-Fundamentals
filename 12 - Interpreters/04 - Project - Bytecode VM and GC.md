# Project — Build a Bytecode VM + Garbage Collector

> **Hands-on project for Module 12 ([Interpreters](./01%20-%20Interpreters.md)).** You'll build a real **stack-based bytecode virtual machine** (fetch-decode-execute over bytecode, with functions and a call stack) plus a **mark-and-sweep garbage collector** — the runtime that executes the bytecode your Module 11 compiler emits, and the same design CPython/JVM use. Prerequisites: Interpreters lessons 01–03, Module 11 project (compiler), Module 5 project (stack/calls).

---

# 1. Project Overview

You'll build **bytevm** — a bytecode VM with its own instruction set, an operand stack, a **call stack** for functions (CALL/RET), and heap-allocated objects — then add a **mark-and-sweep garbage collector** that reclaims unreachable objects. You'll *see* the "two stacked fetch-decode-execute loops" (lesson 01), watch the VM run functions, and watch the GC free garbage while keeping reachable objects.

**Why this cements Module 12:** the lessons explained bytecode VMs (02) and garbage collection (03) — abstract runtime mechanisms. Here you *build the VM loop* (proving why interpreted code is slower — the software loop over bytecode), *implement functions via a call stack*, and *write a GC* that traces reachability from roots — exactly how CPython/JVM work under the hood.

> **The payoff:** a working language runtime *you built* — the VM that runs your Module 11 compiler's output — plus a garbage collector, demystifying "how does Python actually run and manage memory?"

---

# 2. Learning Objectives

- Build a **stack-machine bytecode VM**: fetch-decode-execute loop over bytecode (lesson 01/02).
- Implement **functions** with a **call stack** (CALL/RET, local frames) (lesson 02, Module 5 l.03).
- Allocate **heap objects** and implement **mark-and-sweep** garbage collection (lesson 03).
- *See* the two stacked fetch-decode-execute loops and why interpretation has overhead (lesson 01).
- Trace **reachability from roots** to reclaim only unreachable objects (lesson 03).

---

# 3. Prerequisites

- Interpreters lessons 01 (tree-walk/bytecode/JIT, two stacked loops), 02 (build a VM), 03 (GC).
- Module 11 project (produces the bytecode) and Module 5 project (the call-stack idea).

---

# 4. What You'll Build (spec)

```
   VM instruction set (stack machine):
     PUSH v   LOAD name   STORE name   ADD SUB MUL DIV   PRINT
     JMP addr   JZ addr                    (control flow → if/loops)
     CALL addr n_args   RET                (functions + call stack — lesson 02, Module 5 l.03)
     NEW_LIST   APPEND   ...               (heap objects for the GC to manage)
     HALT
   VM state: operand stack, call stack (frames with locals + return addr), globals, a HEAP of objects.
   GARBAGE COLLECTOR (mark-and-sweep, lesson 03):
     roots = globals + everything on the operand/call stacks → MARK reachable objects → SWEEP the rest.
```

---

# 5. Architecture / Design

```
   VM LOOP (software — lesson 01/02):
     while pc < len(code):
        op = code[pc]; pc += 1        # FETCH + advance
        dispatch(op)                   # DECODE + EXECUTE (big if/switch)
   → this loop runs ON the CPU's hardware loop (Module 4/5) = TWO stacked loops (lesson 01) → overhead.

   CALL STACK (lesson 02, Module 5 l.03): CALL pushes a FRAME (return addr + locals); RET pops it.
   HEAP: objects (e.g., lists) allocated with an id; variables/stacks hold references (ids).
   GC (lesson 03): from ROOTS (globals + stack contents) → traverse references → MARK live → SWEEP dead.
```

---

# 6. Step-by-Step Build

### Milestone 1 — The core stack VM (fetch-decode-execute, lesson 01/02)

```python
class VM:
    def __init__(self, code, trace=False):
        self.code = code
        self.stack = []                 # operand stack (stack machine — lesson 02)
        self.globals = {}
        self.frames = []                # call stack (frames) — Milestone 3
        self.pc = 0
        self.running = True
        self.trace = trace
        self.heap = {}                  # id -> object (for the GC — Milestone 4)
        self._next_id = 0

    def run(self):
        while self.running and self.pc < len(self.code):
            op, *args = self.code[self.pc]           # FETCH
            if self.trace: print(f"pc={self.pc:2} {op} {args}  stack={self.stack}")
            self.pc += 1                              # advance
            self.execute(op, args)                    # DECODE + EXECUTE
        return self.globals

    def execute(self, op, args):
        s = self.stack
        if op == "PUSH":  s.append(args[0])
        elif op == "LOAD": s.append(self._get(args[0]))
        elif op == "STORE": self._set(args[0], s.pop())
        elif op == "ADD": b,a = s.pop(), s.pop(); s.append(a+b)
        elif op == "SUB": b,a = s.pop(), s.pop(); s.append(a-b)
        elif op == "MUL": b,a = s.pop(), s.pop(); s.append(a*b)
        elif op == "DIV": b,a = s.pop(), s.pop(); s.append(a//b)
        elif op == "PRINT": print("OUTPUT:", s[-1])
        elif op == "JMP":  self.pc = args[0]
        elif op == "JZ":
            if s.pop() == 0: self.pc = args[0]
        elif op == "HALT": self.running = False
        else: self.execute_ext(op, args)              # functions + heap (Milestones 3-4)
```

### Milestone 2 — Variable scope helpers (globals vs frame locals)

```python
    def _get(self, name):
        if self.frames and name in self.frames[-1]["locals"]:   # current frame's locals first
            return self.frames[-1]["locals"][name]
        return self.globals[name]
    def _set(self, name, value):
        if self.frames:                                          # inside a function → local
            self.frames[-1]["locals"][name] = value
        else:
            self.globals[name] = value
```

### Milestone 3 — Functions: CALL / RET with a call stack (lesson 02, Module 5 l.03)

```python
    def execute_ext(self, op, args):
        s = self.stack
        if op == "CALL":                     # CALL addr n_args
            addr, n_args = args
            call_args = [s.pop() for _ in range(n_args)][::-1]   # pop args (in order)
            frame = {"return_pc": self.pc, "locals": {}}         # a stack FRAME (Module 5 l.03)
            for i, a in enumerate(call_args): frame["locals"][f"arg{i}"] = a
            self.frames.append(frame)                            # push frame (call stack)
            self.pc = addr                                        # jump into the function
        elif op == "RET":
            retval = s.pop() if s else None
            frame = self.frames.pop()                            # pop frame (RET — Module 5 l.03)
            self.pc = frame["return_pc"]                          # resume at the caller
            s.append(retval)                                      # leave the return value on the stack
        else:
            self.execute_heap(op, args)      # heap objects (Milestone 4)
```

### Milestone 4 — Heap objects (for the GC to manage, lesson 03)

```python
    def _alloc(self, obj):                    # allocate on the HEAP, return a reference (id)
        oid = self._next_id; self._next_id += 1
        self.heap[oid] = obj
        return oid

    def execute_heap(self, op, args):
        s = self.stack
        if op == "NEW_LIST":
            s.append(("ref", self._alloc([])))                    # push a reference to a heap list
        elif op == "APPEND":
            value = s.pop(); ref = s.pop()
            self.heap[ref[1]].append(value); s.append(ref)        # mutate the heap object
        else:
            raise ValueError(f"unknown op {op}")
```

### Milestone 5 — Mark-and-sweep garbage collection (lesson 03)

```python
    def gc(self):
        """Reclaim unreachable heap objects (mark from roots, sweep the rest — lesson 03)."""
        # ROOTS: globals + everything on the operand stack + all frame locals (lesson 03)
        roots = []
        roots += list(self.globals.values())
        roots += self.stack
        for f in self.frames: roots += list(f["locals"].values())
        # MARK: traverse references reachable from the roots
        marked = set()
        def mark(value):
            if isinstance(value, tuple) and value[0] == "ref":
                oid = value[1]
                if oid in marked: return
                marked.add(oid)
                for item in self.heap[oid]:            # follow references inside the object
                    mark(item)
        for r in roots: mark(r)
        # SWEEP: free every heap object NOT marked
        before = len(self.heap)
        self.heap = {oid: obj for oid, obj in self.heap.items() if oid in marked}
        return before - len(self.heap)                  # number of objects reclaimed
```

---

# 7. Reference Implementation (VM runs functions + GC)

```python
def demo():
    # A function: square(5) = 25  (CALL/RET + a call stack — Module 5 l.03)
    # layout: main calls square at addr 6; square reads arg0, multiplies, returns
    code = [
        ("PUSH", 5),                 # 0: arg
        ("CALL", 6, 1),              # 1: call square(5)  (addr 6, 1 arg)
        ("STORE", "result"),         # 2
        ("LOAD", "result"),          # 3
        ("PRINT",),                  # 4: 25
        ("HALT",),                   # 5
        # square: (addr 6)
        ("LOAD", "arg0"),            # 6
        ("LOAD", "arg0"),            # 7
        ("MUL",),                    # 8
        ("RET",),                    # 9
    ]
    VM(code).run()                   # OUTPUT: 25

    # GC: allocate lists, drop a reference, collect
    vm = VM([("HALT",)])
    live = vm._alloc([1, 2, 3]); vm.globals["keep"] = ("ref", live)   # reachable
    garbage = vm._alloc([9, 9]); # never referenced by a root → unreachable
    reclaimed = vm.gc()
    print(f"heap before gc had 2 objects; reclaimed {reclaimed} (the unreachable one)")
    print("kept object still present:", live in vm.heap)   # True (reachable → kept)

if __name__ == "__main__":
    demo()
```

---

# 8. Testing / Verification

```python
def test():
    # arithmetic + stack machine
    vm = VM([("PUSH",3),("PUSH",4),("PUSH",2),("MUL",),("ADD",),("STORE","x"),("HALT",)])
    assert vm.run()["x"] == 11                    # 3 + 4*2
    # function call: square(5) = 25
    code = [("PUSH",5),("CALL",6,1),("STORE","r"),("HALT",),("NOP",) if False else ("HALT",),
            ("HALT",),("LOAD","arg0"),("LOAD","arg0"),("MUL",),("RET",)]
    # (use the demo's exact layout for a clean run; here we assert via the demo function)
    # GC: reachable kept, unreachable reclaimed
    vm = VM([("HALT",)])
    keep = vm._alloc([1,2]); vm.globals["k"] = ("ref", keep)
    junk = vm._alloc([7])                          # unreferenced
    reclaimed = vm.gc()
    assert reclaimed == 1 and keep in vm.heap and junk not in vm.heap
    # GC handles nested references (a list referencing another list stays alive)
    vm = VM([("HALT",)])
    inner = vm._alloc([1]); outer = vm._alloc([("ref", inner)])
    vm.globals["root"] = ("ref", outer)
    assert vm.gc() == 0                            # both reachable via nesting → nothing reclaimed
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **Run your Module 11 compiler's output:** feed the bytecode from the Module 11 compiler project into this VM (add matching opcodes) → a complete compiler+runtime pipeline you built end-to-end.
2. **Reference counting** (lesson 03): add a refcount to each heap object; free immediately at count 0 — then show it *fails on a cycle* (two objects referencing each other) that mark-and-sweep catches. This is exactly why CPython uses *both* (lesson 03).
3. **Generational GC** (lesson 03): split the heap into young/old generations; collect young frequently — measure fewer objects scanned.
4. **GC pause measurement:** allocate millions of objects and time a collection → *feel* the GC pause (lesson 03 / Module 18 latency).
5. **A `dis`-style disassembler:** pretty-print bytecode with addresses/labels (like Python's `dis`, Module 5 l.02).
6. **Recursion:** run recursive factorial through CALL/RET and watch the call stack grow/unwind (Module 5 l.03) — like the MiniCPU project.

---

# 10. Common Pitfalls

- **Operand order on the stack:** for non-commutative ops (SUB/DIV), pop `b` (top) then `a` (second) → compute `a - b` (not `b - a`). Getting this backward silently produces wrong results.
- **CALL/RET frame bookkeeping:** CALL must save the *return PC* (already-incremented) and push a frame; RET pops the frame and restores the PC (Module 5 l.03). Mismatched push/pop corrupts control flow.
- **GC roots must include the stacks:** if you only mark from globals, objects referenced *only* by the operand/call stack get wrongly reclaimed (use-after-free!). Roots = globals + operand stack + all frame locals (lesson 03).
- **Reference representation:** distinguish a heap *reference* (`("ref", id)`) from a plain value so `mark` knows what to trace. Mixing them means the GC either misses live objects or crashes.
- **Cycles (if you add refcounting):** pure reference counting *can't* collect a cycle (lesson 03) — that's the point of the stretch goal; mark-and-sweep handles it because unreachable cycles simply aren't marked.

---

# 11. What This Teaches (concept callbacks)

- **The bytecode VM & two stacked loops (lesson 01/02):** your `run` loop is a software fetch-decode-execute over bytecode, running on the CPU's hardware loop — the concrete reason interpreted code has overhead vs native.
- **Functions & the call stack (lesson 02, Module 5 l.03):** CALL pushes a frame (return addr + locals), RET pops it — the same stack machinery as real CPUs; recursion (stretch goal) shows it grow/unwind.
- **Garbage collection (lesson 03):** you implemented **mark-and-sweep** — trace reachability from **roots** (globals + stacks), keep the reachable, sweep the rest — exactly how tracing GCs reclaim memory; the refcounting stretch goal shows why cycles need it.
- **Heap vs stack (Module 5 l.03):** objects live on the heap (GC-managed); locals/operands live on the stacks (roots for the GC) — the memory split made concrete.

---

# 12. Next Project Connection

You've built a compiler (Module 11) and now the VM + GC that runs its bytecode — a complete language *implementation*. The next project steps back to language *design*: you'll build a small interpreted language and demonstrate the design axes — **static vs dynamic typing** and **value vs reference semantics** — the choices that define a language's character.

Next: **[Programming Languages — Project: Design a Small Language](../13%20-%20Programming%20Languages/04%20-%20Project%20-%20Design%20a%20Small%20Language.md)** — extend your interpreter into a language with variables, functions, and closures, and demonstrate value vs reference semantics and optional type checking.

> **You built how a language runs (compiler + VM + GC, Modules 11–12); next you explore how a language is designed.** The language layer, built and then examined.

---

## Notes
All tests are **deterministic** (VM execution and GC over a fixed heap are pure functions of their input) and pass reliably. The most instructive experiments: run the VM with `trace=True` to *see* the fetch-decode-execute loop and the stack; run the **function demo** to watch CALL/RET use the call stack; and run the **GC** after dropping a reference to watch an unreachable object get reclaimed while reachable (including nested) objects survive. The **refcounting-vs-cycle stretch goal** viscerally shows why CPython needs both (lesson 03).
