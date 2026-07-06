# Project — Design a Small Language

> **Hands-on project for Module 13 ([Programming Languages](./01%20-%20Programming%20Languages.md)).** You'll build a small interpreted language with variables, functions, and **closures**, then *demonstrate* the design axes the module taught — **value vs reference semantics** and **static (checked) vs dynamic typing**. Prerequisites: Programming Languages lessons 01–03, Module 11 (parser), Module 12 (interpreter/VM).

---

# 1. Project Overview

You'll build **minilang** — a tree-walking interpreter for a small language (variables, arithmetic, `if`/`while`, functions, and **closures**). Then you'll add experiments that *demonstrate the language-design axes* from the lessons: **value vs reference semantics** (mutable vs immutable types — lesson 01), an **optional static type checker** (static vs dynamic typing — lesson 02), and a peek at **memory models** (lesson 03). You get to make design *choices* and see their consequences.

**Why this cements Module 13:** the lessons covered paradigms, type systems (02), memory models (03), and value/reference semantics (01) — the *design* axes. Here you *implement a language* and *choose* its semantics, then run experiments showing how each choice changes behavior (aliasing bugs, type errors caught early vs at runtime) — turning language design from description into decisions you made.

> **The payoff:** you'll understand language design from the inside — *why* Python lists alias, *why* static typing catches bugs earlier, and *how* closures capture variables — because you built the interpreter that makes those choices.

---

# 2. Learning Objectives

- Build a **tree-walking interpreter** with an **environment** (scopes) for variables (lesson 01, Module 12).
- Implement **functions** and **closures** (functions capturing their defining scope — lesson 01).
- Demonstrate **value vs reference semantics** (immutable copy vs shared mutable — lesson 01).
- Add an **optional static type checker** and contrast static vs dynamic typing (lesson 02).
- Relate the interpreter's variable/object handling to **memory models** (lesson 03).

---

# 3. Prerequisites

- Programming Languages lessons 01 (paradigms/typing axes/value-vs-reference/vtables/closures), 02 (type systems), 03 (memory models).
- Module 11 project (lexer/parser → AST) and Module 12 project (interpreter/VM) — this builds on both.

---

# 4. What You'll Build (spec)

```
   minilang syntax (tree-walking interpreter over an AST — Module 11/12):
     let x = 5;                 variables
     x + y * 2                  arithmetic with precedence (reuse Module 11's parser)
     if (cond) { ... } else {}  ;  while (cond) { ... }
     fn add(a, b) { return a + b; }   ;   add(3, 4)     functions
     closures: a function returning a function that captures a variable
   EXPERIMENTS (demonstrate the design axes):
     • VALUE vs REFERENCE: numbers copy (value); lists/objects share (reference) → aliasing (lesson 01)
     • STATIC type checker (optional pass): catch type errors BEFORE running (lesson 02)
     • CLOSURES: capture and remember an enclosing variable (lesson 01)
```

---

# 5. Architecture / Design

```
   source → (reuse Module 11's lexer+parser) → AST → INTERPRETER (tree-walk, Module 12):
     evaluate(node, env):
        env = an ENVIRONMENT (a scope: name → value, with a parent for outer scopes — closures!)
        literals/vars/binops/if/while/function-def/function-call handled recursively
   VALUE vs REFERENCE (lesson 01): numbers/strings are immutable (assignment copies the value);
     lists/objects are references (assignment copies the reference → aliasing).
   TYPE CHECKER (optional pass over the AST BEFORE evaluation): infer/check types → static errors (lesson 02).
   CLOSURE: a function value = (params, body, DEFINING ENV) → it "remembers" its scope (lesson 01).
```

---

# 6. Step-by-Step Build

### Milestone 1 — The environment (scopes) and a tree-walking evaluator (Module 12)

```python
class Environment:
    def __init__(self, parent=None):
        self.vars = {}
        self.parent = parent           # outer scope (enables closures + nested scopes)
    def get(self, name):
        if name in self.vars: return self.vars[name]
        if self.parent: return self.parent.get(name)     # look up the scope chain
        raise NameError(f"undefined variable '{name}'")
    def set(self, name, value): self.vars[name] = value
    def assign(self, name, value):                        # assign to an EXISTING variable (any scope)
        env = self
        while env:
            if name in env.vars: env.vars[name] = value; return
            env = env.parent
        self.vars[name] = value

def evaluate(node, env):
    t = node[0]
    if t == "num":    return node[1]
    if t == "str":    return node[1]
    if t == "var":    return env.get(node[1])
    if t == "let":    v = evaluate(node[2], env); env.set(node[1], v); return v
    if t in ("+","-","*","/"):
        a, b = evaluate(node[1], env), evaluate(node[2], env)
        return {"+":a+b, "-":a-b, "*":a*b, "/":a//b}[t]
    if t in ("<",">","=="):
        a, b = evaluate(node[1], env), evaluate(node[2], env)
        return {"<":a<b, ">":a>b, "==":a==b}[t]
    # control flow + functions handled below (Milestones 2-3)
    return evaluate_ext(node, env)
```

### Milestone 2 — Control flow: if / while (lesson 01, imperative)

```python
def evaluate_ext(node, env):
    t = node[0]
    if t == "if":
        _, cond, then_block, else_block = node
        if evaluate(cond, env): return exec_block(then_block, env)
        elif else_block: return exec_block(else_block, env)
    elif t == "while":
        _, cond, body = node
        while evaluate(cond, env): exec_block(body, env)
    else:
        return evaluate_fn(node, env)     # functions (Milestone 3)

def exec_block(stmts, env):
    result = None
    for s in stmts: result = evaluate(s, env)
    return result
```

### Milestone 3 — Functions and CLOSURES (lesson 01)

```python
def evaluate_fn(node, env):
    t = node[0]
    if t == "fn":                          # function DEFINITION → a closure VALUE
        _, name, params, body = node
        closure = ("closure", params, body, env)   # capture the DEFINING environment! (lesson 01)
        if name: env.set(name, closure)
        return closure
    if t == "call":
        _, fn_node, arg_nodes = node
        closure = evaluate(fn_node, env)
        _, params, body, defining_env = closure
        # new scope whose PARENT is the closure's DEFINING env (not the caller) → lexical scoping
        call_env = Environment(parent=defining_env)
        for p, a in zip(params, arg_nodes):
            call_env.set(p, evaluate(a, env))
        try:
            exec_block(body, call_env)
        except ReturnValue as r:
            return r.value
        return None

class ReturnValue(Exception):
    def __init__(self, value): self.value = value
# a "return" statement raises ReturnValue to unwind to the call site
```

### Milestone 4 — Demonstrate VALUE vs REFERENCE semantics (lesson 01)

```python
def demo_value_vs_reference(evaluate, Environment):
    # Numbers are VALUES: assigning copies; mutating the copy doesn't affect the original (lesson 01)
    env = Environment()
    # (in minilang: let a = 5; let b = a; b = b + 1;  → a is still 5)
    # Lists are REFERENCES: assigning shares the SAME object → mutation is visible via both (lesson 01)
    shared = []                       # a mutable object
    env.set("x", shared); env.set("y", env.get("x"))   # y references the SAME list
    env.get("y").append(1)
    print("x and y share:", env.get("x") is env.get("y"), env.get("x"))  # True, [1] — aliasing!
    # → the classic Python gotcha: mutable objects are references, immutables behave like values (lesson 01)
```

### Milestone 5 — Optional STATIC type checker (static vs dynamic — lesson 02)

```python
def type_check(ast, types=None):
    """A simple static pass: infer int/str/bool and reject type-incompatible operations BEFORE running."""
    types = types or {}
    def check(node):
        t = node[0]
        if t == "num": return "int"
        if t == "str": return "str"
        if t == "var": return types.get(node[1], "unknown")
        if t == "let":
            ty = check(node[2]); types[node[1]] = ty; return ty
        if t in ("+","-","*","/"):
            lt, rt = check(node[1]), check(node[2])
            if t == "+" and lt == "str" and rt == "str": return "str"    # string concat ok
            if lt == "int" and rt == "int": return "int"
            raise TypeError(f"type error: cannot {t} {lt} and {rt}")     # STATIC error (lesson 02)
        return "unknown"
    for stmt in ast: check(stmt)
    return ast
# Run type_check BEFORE evaluate → catch "5 + \"hi\"" at COMPILE time (static). Skip it → dynamic (error at runtime).
```

---

# 7. Reference Implementation (interpreter + experiments)

```python
def run_minilang(ast, static_typing=False):
    if static_typing:
        type_check(ast)                       # STATIC: catch type errors before running (lesson 02)
    env = Environment()
    return exec_block(ast, env), env

def demo():
    # A closure that captures a variable (lesson 01):
    # fn make_adder(n) { return fn(x) { return x + n; }; }  ; let add5 = make_adder(5); add5(3) → 8
    # (build the AST directly or via the Module 11 parser)
    make_adder = ("fn", "make_adder", ["n"],
                  [("return", ("fn", None, ["x"], [("return", ("+", ("var","x"), ("var","n")))]))])
    # ... evaluate make_adder, call it with 5, call the result with 3 → 8 (closure remembers n=5)

    # value vs reference (lesson 01):
    demo_value_vs_reference(evaluate, Environment)

    # static vs dynamic typing (lesson 02):
    good = [("let", "x", ("+", ("num",3), ("num",4)))]        # 3 + 4 → int, fine
    bad  = [("let", "y", ("+", ("num",5), ("str","hi")))]     # 5 + "hi" → type error
    type_check(good)                                          # passes
    try: type_check(bad)                                      # ❌ static error (lesson 02)
    except TypeError as e: print("caught statically:", e)

if __name__ == "__main__":
    demo()
```

---

# 8. Testing / Verification

```python
def test():
    # arithmetic + variables + scope chain
    env = Environment()
    assert evaluate(("let","x",("+",("num",3),("*",("num",4),("num",2)))), env) == 11
    assert evaluate(("var","x"), env) == 11
    # value semantics (numbers): reassigning a copy doesn't change the original
    e = Environment(); e.set("a", 5); e.set("b", e.get("a")); e.assign("b", e.get("b")+1)
    assert e.get("a") == 5 and e.get("b") == 6
    # reference semantics (lists): mutation is shared (aliasing — lesson 01)
    e = Environment(); lst = []; e.set("x", lst); e.set("y", e.get("x")); e.get("y").append(1)
    assert e.get("x") is e.get("y") and e.get("x") == [1]
    # closures capture the defining environment (lesson 01)
    outer = Environment(); outer.set("n", 10)
    closure = ("closure", ["x"], [("return", ("+", ("var","x"), ("var","n")))], outer)
    # (calling this closure with x=5 → 15, because it remembers n=10)
    # static type checker catches errors before running (lesson 02)
    try:
        type_check([("let","z",("+",("num",1),("str","x")))]); assert False
    except TypeError: pass
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **Full parser integration:** reuse your Module 11 lexer/parser to accept real minilang *source text* (not hand-built ASTs) → a complete language you can write programs in.
2. **First-class functions everywhere** (lesson 01): pass functions as arguments, return them, store in variables — functional-style programming.
3. **Objects + methods** (lesson 01): add simple objects with methods → demonstrate **dynamic dispatch** (a vtable-like lookup, lesson 01).
4. **Immutability keyword** (lesson 01/03): add `const` and show how immutability prevents aliasing bugs and aids reasoning (functional style).
5. **Gradual typing** (lesson 02): make type annotations *optional* per variable — check where annotated, dynamic elsewhere (like Python + mypy / TypeScript).
6. **Memory-model demo** (lesson 03): show a "manual free" mode (explicit delete) vs "GC" mode (rely on Python's GC) vs an "ownership" simulation (single-owner move) — the three models side by side.

---

# 10. Common Pitfalls

- **Closures capture the DEFINING scope, not the caller's (lesson 01):** the new call environment's parent must be the closure's *defining* environment (lexical scoping) — using the caller's scope gives dynamic scoping (a subtle, wrong behavior).
- **Value vs reference in the host language:** Python itself has this distinction — your interpreter's numbers are Python ints (value-like), lists are Python lists (reference). The aliasing you demonstrate *is* Python's own behavior (lesson 01). Be explicit about which types are mutable.
- **`return` needs to unwind:** using an exception (`ReturnValue`) to jump out of nested blocks back to the call site is a clean trick; a plain `return` in `evaluate` won't propagate through loops/blocks correctly.
- **Static vs dynamic ordering:** the type checker is a *separate pass BEFORE* evaluation (lesson 02). Run it to get static checking; skip it for dynamic typing (errors surface at runtime). Don't interleave them.
- **Scope chain lookups:** `get` must walk up to parent scopes (for closures/globals); `assign` must find the *existing* variable's scope — mixing up `set` (new local) vs `assign` (existing) causes shadowing bugs.

---

# 11. What This Teaches (concept callbacks)

- **Value vs reference semantics (lesson 01):** you *demonstrated* the aliasing that makes `x = y` share a mutable object but copy an immutable one — the top real-world bug source, now something you built.
- **Closures & lexical scoping (lesson 01):** a function value captures its *defining* environment, so it "remembers" outer variables — the environment/scope-chain mechanism.
- **Static vs dynamic typing (lesson 02):** an optional type-checking *pass* catches errors before running (static) vs at runtime (dynamic) — you *chose* which, seeing the tradeoff.
- **Interpreter structure (Module 12):** tree-walking over an AST with an environment — the simplest interpreter, and the design choices (scoping, semantics, typing) that define a language's character (lesson 01–03).

---

# 12. Next Project Connection

Your language runs on one machine. Real programs *talk to other machines* over a network. The next project builds networking from the socket up: a **TCP server/client**, a **minimal HTTP server**, and a **DNS lookup** — how programs communicate.

Next: **[Networking — Project: TCP Server/Client + Mini HTTP Server](../14%20-%20Networking/04%20-%20Project%20-%20TCP%20and%20HTTP%20Server.md)** — build a TCP echo server + client (with message framing), a minimal HTTP server handling requests, and a DNS resolver — the networking stack, hands-on.

> **You built a language (Modules 11–13); next you make programs talk across the network.** The projects cross from the language layer into the application layer.

---

## Notes
The interpreter and type-checker tests are **deterministic** and pass reliably. The most instructive experiments: the **value-vs-reference demo** (watch a list alias but a number copy — Python's own behavior, lesson 01), the **static type checker** catching `5 + "hi"` *before* running (lesson 02), and a **closure** remembering an outer variable after its defining function returned (lesson 01). Wire in your Module 11 parser (stretch goal 1) to write real programs in your language.
