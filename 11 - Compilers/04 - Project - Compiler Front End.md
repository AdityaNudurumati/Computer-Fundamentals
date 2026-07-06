# Project — Build a Compiler Front End (Lexer → Parser → AST → Codegen)

> **Hands-on project for Module 11 ([Compilers](./01%20-%20Compilers.md)).** You'll build a compiler for a small language: a **lexer** (text → tokens), a **recursive-descent parser** (tokens → AST), an **optimizer** (constant folding), and a **code generator** (AST → bytecode) — then run it on your Module 5 VM. Prerequisites: Compilers lessons 01–03, Module 5 project (MiniCPU), Module 12 (VM).

---

# 1. Project Overview

You'll build **minicompiler** — a compiler for a tiny expression/statement language (`let x = 3 + 4 * 2; print x;`). It runs the full pipeline (lessons 01–03): **lex** the source into tokens, **parse** into an **AST** with correct precedence, **optimize** the AST (constant folding), and **generate** stack-machine bytecode — which you then execute (previewing the Module 12 VM project).

**Why this cements Module 11:** the lessons covered the pipeline (01), lexing/parsing (02), and optimization/codegen (03) — the theory. Here you *build every phase* and watch `let x = 3 + 4*2` become tokens, then a tree encoding precedence, then folded (`3 + 8` → `11`), then bytecode — the complete source-to-executable journey, by hand.

> **The payoff:** a working compiler *you wrote*, demystifying error messages, precedence, and why `-O2` output doesn't match your source — plus a foundation for the Module 12 bytecode-VM project.

---

# 2. Learning Objectives

- Build a **lexer** (a finite-state scanner producing tokens — lesson 02, Module 4 l.03).
- Build a **recursive-descent parser** producing an **AST** with correct precedence (lesson 02).
- Implement a **symbol table** and simple **semantic checks** (undefined variables — lesson 01).
- Implement an **optimization pass** (constant folding — lesson 03).
- Generate **stack-machine bytecode** from the AST (lesson 03) and run it.

---

# 3. Prerequisites

- Compilers lessons 01 (pipeline/compile-time vs runtime/UB), 02 (lexer/grammar/recursive descent/AST), 03 (IR/optimizations/codegen).
- Module 5 project (MiniCPU) and/or Module 12 (bytecode VM) — the target that runs the output.

---

# 4. What You'll Build (spec)

**The language** (a small imperative subset):
```
   let x = <expr>;         variable declaration/assignment
   print <expr>;           output
   <expr>: + - * / with precedence, parentheses, variables, integer literals
   e.g.:  let a = 3 + 4 * 2;  let b = (a - 1) * 2;  print b;
```
**The compiler pipeline:**
```
   source text → LEXER → tokens → PARSER → AST → SEMANTIC CHECK (symbol table)
              → OPTIMIZER (constant folding) → CODEGEN → bytecode → (run on a stack VM)
```

---

# 5. Architecture / Design

```
   "let x = 3+4*2; print x;"
        │ LEXER (FSM over chars — lesson 02 / Module 4 l.03)
        ▼
   [LET][ID:x][=][NUM:3][+][NUM:4][*][NUM:2][;][PRINT][ID:x][;]
        │ PARSER (recursive descent; grammar nesting = precedence — lesson 02)
        ▼
   AST: [ Let(x, +(3, *(4,2))) , Print(Var x) ]
        │ SEMANTIC CHECK (symbol table: is x defined before use? — lesson 01)
        │ OPTIMIZER (constant folding: +(3,*(4,2)) → 11 — lesson 03)
        ▼
   CODEGEN (post-order walk → stack bytecode — lesson 03)
        ▼
   [PUSH 11][STORE x][LOAD x][PRINT]  →  run on a stack VM (Module 12 project)
```

---

# 6. Step-by-Step Build

### Milestone 1 — The lexer (text → tokens, lesson 02)

```python
import re

def tokenize(src):
    spec = [
        ("NUM",   r"\d+"),
        ("ID",    r"[A-Za-z_]\w*"),
        ("OP",    r"[+\-*/]"),
        ("ASSIGN",r"="),
        ("LP",    r"\("), ("RP", r"\)"), ("SEMI", r";"),
        ("WS",    r"\s+"),
    ]
    keywords = {"let", "print"}
    regex = "|".join(f"(?P<{n}>{p})" for n, p in spec)
    tokens = []
    for m in re.finditer(regex, src):
        kind, val = m.lastgroup, m.group()
        if kind == "WS": continue
        if kind == "ID" and val in keywords: kind = val.upper()   # keyword vs identifier (lesson 02)
        tokens.append((kind, val))
    tokens.append(("EOF", ""))
    return tokens
```

### Milestone 2 — The parser (tokens → AST; precedence via grammar nesting, lesson 02)

```python
# AST nodes as tuples: ("num", n) ("var", name) (op, left, right) ("let", name, expr) ("print", expr)
class Parser:
    def __init__(self, tokens): self.toks = tokens; self.i = 0
    def peek(self): return self.toks[self.i]
    def eat(self, kind=None):
        t = self.toks[self.i]
        if kind and t[0] != kind: raise SyntaxError(f"expected {kind}, got {t}")
        self.i += 1; return t
    # program → statement* EOF
    def parse(self):
        stmts = []
        while self.peek()[0] != "EOF": stmts.append(self.statement())
        return stmts
    def statement(self):
        if self.peek()[0] == "LET":
            self.eat("LET"); name = self.eat("ID")[1]; self.eat("ASSIGN")
            expr = self.expr(); self.eat("SEMI"); return ("let", name, expr)
        if self.peek()[0] == "PRINT":
            self.eat("PRINT"); expr = self.expr(); self.eat("SEMI"); return ("print", expr)
        raise SyntaxError(f"unexpected {self.peek()}")
    # expr → term (('+'|'-') term)*    (lower precedence, outer — lesson 02)
    def expr(self):
        node = self.term()
        while self.peek()[1] in ("+", "-"):
            op = self.eat()[1]; node = (op, node, self.term())
        return node
    # term → factor (('*'|'/') factor)*  (higher precedence, nested inside expr)
    def term(self):
        node = self.factor()
        while self.peek()[1] in ("*", "/"):
            op = self.eat()[1]; node = (op, node, self.factor())
        return node
    # factor → NUM | ID | '(' expr ')'
    def factor(self):
        k, v = self.peek()
        if k == "NUM": self.eat(); return ("num", int(v))
        if k == "ID":  self.eat(); return ("var", v)
        if k == "LP":  self.eat("LP"); n = self.expr(); self.eat("RP"); return n
        raise SyntaxError(f"unexpected {self.peek()}")
```

### Milestone 3 — Semantic check (symbol table; undefined variables, lesson 01)

```python
def semantic_check(ast):
    declared = set()
    def check_expr(node):
        if node[0] == "var" and node[1] not in declared:
            raise NameError(f"use of undeclared variable '{node[1]}'")   # a SEMANTIC error (lesson 01)
        if node[0] in ("+","-","*","/"):
            check_expr(node[1]); check_expr(node[2])
    for stmt in ast:
        if stmt[0] == "let":   check_expr(stmt[2]); declared.add(stmt[1])
        elif stmt[0] == "print": check_expr(stmt[1])
    return ast
```

### Milestone 4 — Optimizer (constant folding, lesson 03)

```python
def fold(node):                              # fold constant subexpressions at COMPILE time (lesson 03)
    if node[0] in ("num", "var"): return node
    op, a, b = node
    a, b = fold(a), fold(b)
    if a[0] == "num" and b[0] == "num":
        val = {"+":a[1]+b[1], "-":a[1]-b[1], "*":a[1]*b[1], "/":a[1]//b[1]}[op]
        return ("num", val)                  # both constant → compute now
    return (op, a, b)

def optimize(ast):
    out = []
    for stmt in ast:
        if stmt[0] == "let":   out.append(("let", stmt[1], fold(stmt[2])))
        elif stmt[0] == "print": out.append(("print", fold(stmt[1])))
    return out
```

### Milestone 5 — Codegen (AST → stack bytecode, lesson 03)

```python
def codegen(ast):
    code = []
    def emit_expr(node):                     # post-order → operands before the operator (stack machine)
        if node[0] == "num":  code.append(("PUSH", node[1]))
        elif node[0] == "var": code.append(("LOAD", node[1]))
        else:
            op, a, b = node
            emit_expr(a); emit_expr(b)
            code.append({"+":("ADD",),"-":("SUB",),"*":("MUL",),"/":("DIV",)}[op])
    for stmt in ast:
        if stmt[0] == "let":
            emit_expr(stmt[2]); code.append(("STORE", stmt[1]))
        elif stmt[0] == "print":
            emit_expr(stmt[1]); code.append(("PRINT",))
    code.append(("HALT",))
    return code
```

### Milestone 6 — Run it (a tiny stack VM — previews Module 12)

```python
def run(code):
    stack, vars = [], {}
    for instr in code:
        op, *arg = instr
        if op == "PUSH":  stack.append(arg[0])
        elif op == "LOAD": stack.append(vars[arg[0]])
        elif op == "STORE": vars[arg[0]] = stack.pop()
        elif op == "ADD": b,a = stack.pop(), stack.pop(); stack.append(a+b)
        elif op == "SUB": b,a = stack.pop(), stack.pop(); stack.append(a-b)
        elif op == "MUL": b,a = stack.pop(), stack.pop(); stack.append(a*b)
        elif op == "DIV": b,a = stack.pop(), stack.pop(); stack.append(a//b)
        elif op == "PRINT": print("OUTPUT:", stack[-1])
        elif op == "HALT": break
    return vars
```

---

# 7. Reference Implementation (the full compiler)

```python
def compile_and_run(source):
    tokens = tokenize(source)                 # 1. LEX
    ast = Parser(tokens).parse()              # 2. PARSE → AST
    semantic_check(ast)                       # 3. SEMANTIC check (symbol table)
    ast = optimize(ast)                       # 4. OPTIMIZE (constant folding)
    code = codegen(ast)                       # 5. CODEGEN → bytecode
    return run(code)                          # 6. RUN on the stack VM

if __name__ == "__main__":
    src = """
        let a = 3 + 4 * 2;      // parses as 3 + (4*2); folds to 11
        let b = (a - 1) * 2;
        print b;                // 20
    """
    compile_and_run(src)
    # Inspect the pipeline stages:
    toks = tokenize("let x = 2*3+4; print x;")
    ast = Parser(toks).parse()
    print("AST:", ast)                        # precedence encoded in the tree
    print("optimized:", optimize(ast))        # 2*3+4 folded → 10
    print("bytecode:", codegen(optimize(ast)))
```

---

# 8. Testing / Verification

```python
def test():
    # precedence: 3 + 4*2 = 11, not (3+4)*2 = 14
    assert compile_and_run("let x = 3 + 4 * 2; print x;")["x"] == 11
    # parentheses override precedence
    assert compile_and_run("let x = (3 + 4) * 2;")["x"] == 14
    # variables and dependencies
    r = compile_and_run("let a = 5; let b = a * 3;")
    assert r["a"] == 5 and r["b"] == 15
    # constant folding produces a single PUSH (no runtime arithmetic)
    code = codegen(optimize(Parser(tokenize("let x = 2*3+4;")).parse()))
    assert code[0] == ("PUSH", 10)             # folded at compile time (lesson 03)
    # semantic error on undeclared variable
    try:
        compile_and_run("print y;"); assert False, "should have raised"
    except NameError: pass
    # syntax error on malformed input
    try:
        compile_and_run("let x = 3 +;"); assert False
    except SyntaxError: pass
    print("all tests passed")
test()
```

---

# 9. Stretch Goals

1. **Comparisons + `if`/`while`** (lesson 02): add `<`, `>`, `==`, and control flow → emit conditional/unconditional jumps (like the Module 5 MiniCPU) → a real little language.
2. **Target the Module 5 MiniCPU** instead of the toy VM: emit MiniCPU assembly and run it on your assembler+VM — connect the two projects.
3. **More optimizations** (lesson 03): dead-code elimination (remove unused `let`s), copy propagation, strength reduction (`x*2` → `x<<1`).
4. **Better errors:** track line/column in the lexer and report `SyntaxError at line 3, col 12` (real compiler UX — lesson 02).
5. **A REPL:** read a line, compile, run — an interactive interpreter loop (previews Module 12).
6. **Functions:** add `fn name(params) { ... }` and calls → emit CALL/RET using a stack (Module 5 l.03).

---

# 10. Common Pitfalls

- **Precedence lives in the grammar, not special cases (lesson 02):** because `term` (with `*`/`/`) is nested inside `expr` (with `+`/`-`), the AST gets precedence right automatically. Don't hand-code precedence.
- **Post-order codegen:** for a stack machine, emit **operands before the operator** (visit left, right, then emit the op) — otherwise the stack has values in the wrong order (lesson 03 / Module 12).
- **Consuming the closing token:** after parsing a parenthesized expr, you must `eat("RP")` — forgetting it leaves `)` in the stream → confusing later errors (lesson 02).
- **Syntax vs semantic errors (lesson 01):** a missing `;` is a *syntax* error (parser); using an undeclared variable is a *semantic* error (checker). They come from different phases.
- **Folding correctness:** only fold when *both* operands are constants; `x + 3` can't fold (`x` is unknown until runtime) — lesson 03.

---

# 11. What This Teaches (concept callbacks)

- **The compiler pipeline (lesson 01):** you built lex → parse → check → optimize → codegen → run, seeing each phase transform the program.
- **Lexing + recursive-descent parsing (lesson 02):** the lexer is an FSM (Module 4 l.03); the parser's grammar nesting encodes precedence; syntax errors come from unmet grammar rules.
- **Symbol table + semantic errors (lesson 01):** the checker catches undeclared variables *before* running — compile-time vs runtime.
- **Optimization + codegen (lesson 03):** constant folding computes `3 + 4*2` at compile time (→ a single `PUSH 11`); post-order codegen emits stack bytecode — which is why optimized output doesn't match source line-for-line.

---

# 12. Next Project Connection

Your compiler *emits* bytecode and you ran it on a toy VM. The next project builds a **real bytecode virtual machine** — with a proper instruction set, a call stack, and a **garbage collector** — the runtime that executes the bytecode your compiler produces (and that CPython/JVM use).

Next: **[Interpreters — Project: Bytecode VM + Garbage Collector](../12%20-%20Interpreters/04%20-%20Project%20-%20Bytecode%20VM%20and%20GC.md)** — build a stack-based bytecode VM (fetch-decode-execute over bytecode) with functions and a mark-and-sweep garbage collector.

> **You built the compiler that produces bytecode (here); next you build the VM + GC that runs it.** Together the two projects are a complete language implementation — the language layer, built by hand.

---

## Notes
All tests are **deterministic** (compilation is a pure function of the source) and pass reliably. The most instructive moves: print the **AST** (see precedence in the tree shape), print the **optimized AST** (watch constants fold), and print the **bytecode** (see post-order stack emission). Then wire the output to your **Module 5 MiniCPU** (stretch goal 2) to run it on a "real" CPU — connecting the compiler and architecture projects.
