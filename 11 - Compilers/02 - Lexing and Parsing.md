# Lexing & Parsing in Depth — Build a Parser

> **Deep-dive 02 of Module 11 ([Compilers](./01%20-%20Compilers.md)).** Lesson 01 surveyed the whole pipeline; here we go deep on the **front end** — turning raw text into tokens (lexing) and tokens into a structured tree (parsing) — and actually build one. Prerequisites: Module 11 lesson 01, Module 13 (basic language familiarity).

---

# 1. Definition

### What are lexing and parsing?

The compiler **front end** converts source *text* into a *structured representation* the rest of the compiler can work with, in two stages:
- **Lexing (tokenizing):** scan the character stream and group characters into **tokens** — the "words" of the language (`if`, `count`, `+`, `42`, `(`).
- **Parsing:** arrange the token stream into an **Abstract Syntax Tree (AST)** according to the language's **grammar** — capturing structure, nesting, and precedence.

> **Recall (lesson 01):** the pipeline is lex → parse → semantic analysis → IR → optimize → codegen. This lesson opens the first two. Syntax errors are caught here (parsing); type errors come later (semantic analysis).

> **New words:**
> - **Token:** the smallest meaningful unit (a keyword, identifier, literal, operator, punctuation) plus its type/value.
> - **Grammar:** the formal rules defining valid syntax (which token sequences are legal, and how they nest).
> - **AST (Abstract Syntax Tree):** a tree encoding the program's structure — the parser's output.
> - **Parser:** the component that builds the AST from tokens per the grammar.

### Why do lexing and parsing exist? Why two stages?

A compiler can't work directly on raw text — `"count = a + b*2"` is just characters. It needs to know the *words* (tokens) and their *structure* (which operations group with which, respecting precedence). Splitting into two stages is a **divide-and-conquer** simplification:
- **Lexing** handles the messy character-level details (whitespace, comments, multi-character operators, number formats) once, producing a clean token stream.
- **Parsing** then works on tokens (not characters), applying grammar rules to build structure — much simpler than doing both at once.

This separation makes compilers, interpreters (Module 12), linters, syntax highlighters, and formatters far easier to build and reason about.

> **Why a Software Engineer needs this:** parsing is *everywhere* — not just compilers, but JSON/config parsers, query languages (SQL — Module 15), regex engines, template engines, protocol decoders, and DSLs. Understanding lexing/parsing lets you build robust parsers, understand syntax errors precisely, and design small languages/formats. Building one cements how your code's structure is understood.

---

# 2. Real-world Analogy

### The "reading a sentence" analogy

When you read *"The quick fox jumps,"* your brain does lexing then parsing automatically:
- **Lexing = identifying words.** You segment the letter stream into words: `The`, `quick`, `fox`, `jumps`. You ignore spaces (whitespace) and recognize word boundaries. A stream of letters becomes a stream of words (tokens).
- **Parsing = understanding grammar/structure.** You group words into phrases: `[The quick fox]` (subject) `[jumps]` (verb), building a mental sentence structure (a parse tree). This is how you know *what modifies what* — "quick" describes "fox," not "jumps."

A garbled word order (*"jumps fox the quick"*) is a **syntax error** — grammatically invalid, caught at the parsing stage, before you even consider meaning. Compilers read your code exactly this way.

---

# 3. Internal Working

### The lexer: a finite state machine over characters (ties to Module 4 lesson 03)

A lexer scans left-to-right, and at each character decides what kind of token it's building — this is literally a **finite state machine** (Module 4 lesson 03):
```
   Reading "count = 42 + x":
   • letter → start/continue an IDENTIFIER (state: reading identifier) → "count"
   • whitespace → emit the token, reset
   • '=' → OPERATOR token
   • digit → start/continue a NUMBER (state: reading number) → "42"
   • '+' → OPERATOR ; letters → IDENTIFIER → "x"
   Output token stream: [ID:count][OP:=][NUM:42][OP:+][ID:x]
   → The lexer is an FSM: current state + next char → next state + maybe emit a token.
```
It also handles multi-character tokens (`==`, `>=`, `//` comments), string/number literal formats, and keyword-vs-identifier distinction (is `if` a keyword or a variable name? — usually lex as identifier, then check a keyword table).

### Grammars and precedence (the parser's rulebook)

> **New word — "grammar rule (production):** defines how a construct is built from smaller ones. Written in BNF-like form:
```
   expr   → term (('+' | '-') term)*        an expression is terms separated by + or -
   term   → factor (('*' | '/') factor)*    a term is factors separated by * or /
   factor → NUMBER | ID | '(' expr ')'       a factor is a literal, name, or parenthesized expr
   → The NESTING of these rules encodes PRECEDENCE: because `term` (with * /) sits INSIDE
     `expr` (with + -), multiplication binds tighter than addition — automatically.
```

### Recursive-descent parsing (the parser you'll build)

> **New word — "recursive-descent parser":** a parser where each grammar rule becomes a function that calls the functions for its sub-rules — recursion mirroring the grammar's nesting. It's the most intuitive parsing technique and widely used in real compilers (e.g., GCC's C++ front end, many hand-written parsers).
```
   parse_expr()  → calls parse_term(), then while it sees + or -, calls parse_term() again
   parse_term()  → calls parse_factor(), then while it sees * or /, calls parse_factor() again
   parse_factor()→ a number/id, or '(' then parse_expr() then ')'  (recursion!)
   → The call structure builds the AST with correct precedence and nesting.
```

### Associativity and the AST shape

```
   `a - b - c` should mean (a - b) - c (LEFT-associative): parse_expr's LOOP naturally builds
        a left-leaning tree — each new operator takes the accumulated left side.
   `2 + 3 * 4` → the `*` is parsed inside parse_term (deeper) → tree: +(2, *(3,4)) → evaluates 14.
   → The AST's shape encodes both precedence (who's deeper) and associativity (how it leans).
```

---

# 4. Step-by-Step Explanation

### Step 1 — Lex the input into tokens

```
   Source:  "3 + 4 * (2 - 1)"
   Lexer scans char-by-char (FSM), skipping whitespace:
   → [NUM:3][OP:+][NUM:4][OP:*][LP:(][NUM:2][OP:-][NUM:1][RP:)][EOF]
```

### Step 2 — Define the grammar (precedence via nesting)

```
   expr   → term (('+'|'-') term)*
   term   → factor (('*'|'/') factor)*
   factor → NUMBER | '(' expr ')'
   → '*'/'/' are one level deeper than '+'/'-', so they bind tighter (precedence). Parentheses
     force a nested expr regardless of precedence.
```

### Step 3 — Parse tokens into an AST (recursive descent)

Parsing `3 + 4 * (2 - 1)`:
```
   parse_expr:
     parse_term → parse_factor → 3        (left = 3)
     sees '+' → parse_term:
       parse_factor → 4                    (left = 4)
       sees '*' → parse_factor → '(' → parse_expr(2 - 1) → 1    → *(4, -(2,1))
   Result AST:
            +
           / \
          3   *
             / \
            4   -
               / \
              2   1
```

### Step 4 — Walk the AST (evaluate or generate code)

Once you have the AST, the back end (lesson 01/03) or an interpreter (Module 12) walks it:
```
   evaluate(+) = evaluate(3) + evaluate(*)
   evaluate(*) = evaluate(4) * evaluate(-)
   evaluate(-) = evaluate(2) - evaluate(1) = 1
   → 4 * 1 = 4 ; 3 + 4 = 7. Correct precedence, from the tree structure.
```

### Step 5 — Error handling (where syntax errors come from)

```
   If the parser expects a token it doesn't find, it reports a SYNTAX ERROR with position:
     "3 + * 4"  → parse_factor after '+' expects NUMBER/'(' but sees '*' → error at that token.
     "(3 + 4"   → parse_factor consumes '(', parse_expr, then expects ')' but hits EOF → error.
   → Good parsers report WHERE and WHAT was expected. This is exactly the compiler syntax
     errors you see (lesson 01) — a rule couldn't be satisfied by the token stream.
```

### Step 6 — Beyond arithmetic (real languages)

```
   Real grammars add: statements (if/while/return), blocks {...}, function definitions/calls,
   assignment, operator precedence for many operators, etc. — but the SAME recursive-descent
   technique scales: one function per rule, recursion for nesting.
   Parser GENERATORS (yacc/bison, ANTLR) can auto-build parsers from a grammar spec, but
   hand-written recursive-descent is common for good error messages and control.
```

---

# 5. Visual Diagrams

### The front-end pipeline (text → tokens → AST)

```
   "3 + 4 * (2-1)"   ──LEXER (FSM over chars)──▶   [NUM:3][+][NUM:4][*][(][NUM:2][-][NUM:1][)]
                                                          │  PARSER (recursive descent)
                                                          ▼
                                                    AST:   +
                                                          / \
                                                         3   *
                                                            / \
                                                           4   -
                                                              / \
                                                             2   1
```

### Grammar nesting = precedence

```
   expr  (+ -)   ← lowest precedence (outermost)
    └─ term (* /) ← higher precedence (nested inside expr)
        └─ factor (numbers, parentheses) ← highest (innermost)
   Deeper in the grammar = binds tighter = deeper in the AST.
```

### Left-associativity from the parse loop

```
   a - b - c:  parse_expr builds left→right:  (( a - b ) - c )
        left = a; see '-', right = b → node -(a,b) becomes new left; see '-', right = c → -(-(a,b), c)
```

---

# 6. Examples

**Tokenizing:** `if (x >= 10) y = 0;` → `[IF][(][ID:x][>=][NUM:10][)][ID:y][=][NUM:0][;]`. The lexer recognized the two-char `>=` as one token and separated `if` (keyword) from `x`,`y` (identifiers).

**Precedence in the tree:** `2 + 3 * 4` parses to `+(2, *(3,4))` → 14, not `*(+(2,3),4)` → 20. The grammar's nesting (term inside expr) guaranteed it — no special-case code needed.

**Syntax error:** `y = (3 + )` → the parser, after `+`, calls `parse_factor` and finds `)` instead of a number/`(` → reports "expected expression, got ')'" at that position (Step 5) — exactly a compiler syntax error (lesson 01).

**Real-world parsers:** JSON parsers, SQL query parsers (Module 15), regex compilers, and config-file readers all use this same lex-then-parse structure.

---

# 7. Programming Connection

### Build a complete lexer + recursive-descent parser + evaluator (Python)
```python
import re

# --- LEXER (FSM via regex alternation) ---
def tokenize(s):
    spec = [('NUM', r'\d+'), ('OP', r'[+\-*/]'), ('LP', r'\('), ('RP', r'\)'), ('WS', r'\s+')]
    regex = '|'.join(f'(?P<{n}>{p})' for n, p in spec)
    toks = []
    for m in re.finditer(regex, s):
        if m.lastgroup != 'WS':
            toks.append((m.lastgroup, m.group()))
    toks.append(('EOF', ''))
    return toks

# --- PARSER (recursive descent) → builds an AST as nested tuples ---
class Parser:
    def __init__(self, toks): self.toks = toks; self.i = 0
    def peek(self): return self.toks[self.i]
    def eat(self, kind=None):
        tok = self.toks[self.i]
        if kind and tok[0] != kind:
            raise SyntaxError(f"expected {kind}, got {tok}")
        self.i += 1; return tok
    def factor(self):
        kind, val = self.peek()
        if kind == 'NUM': self.eat(); return ('num', int(val))
        if kind == 'LP':
            self.eat('LP'); node = self.expr(); self.eat('RP'); return node
        raise SyntaxError(f"unexpected {self.peek()}")
    def term(self):
        node = self.factor()
        while self.peek()[1] in ('*', '/'):
            op = self.eat()[1]; node = (op, node, self.factor())   # left-associative
        return node
    def expr(self):
        node = self.term()
        while self.peek()[1] in ('+', '-'):
            op = self.eat()[1]; node = (op, node, self.term())
        return node

# --- EVALUATOR (walk the AST) ---
def evaluate(node):
    if node[0] == 'num': return node[1]
    op, a, b = node
    a, b = evaluate(a), evaluate(b)
    return {'+':a+b, '-':a-b, '*':a*b, '/':a//b}[op]

toks = tokenize("3 + 4 * (2 - 1)")
ast = Parser(toks).expr()
print(ast)            # ('+', ('num', 3), ('*', ('num', 4), ('-', ('num', 2), ('num', 1))))
print(evaluate(ast))  # 7  ← correct precedence from the tree
```

### Python's own parser is available
```python
import ast
tree = ast.parse("x = 3 + 4 * 2")     # Python LEXES + PARSES your source into an AST
print(ast.dump(tree))                   # inspect the tree Python built (lesson 01)
```

### Parsing is everywhere
```python
import json
json.loads('{"a": [1, 2]}')   # a lexer + parser for JSON (same lex-then-parse structure)
```

> **Unifying idea:** lexing (FSM over characters, Module 4 lesson 03) + recursive-descent parsing (functions mirroring grammar rules) turns flat text into a structured **AST** — the universal front-end pattern behind compilers, interpreters (Module 12), JSON/SQL parsers, and every tool that reads a structured language.

---

# 8. Representation

The token stream and AST for `3 + 4 * 2`, side by side with what each captures:
```
   Source text:   "3 + 4 * 2"           ← flat characters (no structure)
   Tokens:        [NUM:3][+][NUM:4][*][NUM:2]   ← words (no structure yet, just a sequence)
   AST:                +                 ← STRUCTURE: precedence + nesting captured
                      / \
                     3   *
                        / \
                       4   2
   Evaluation walks the tree: *(4,2)=8, then +(3,8)=11.
   → Text → tokens (lexer) → tree (parser). Each stage adds meaning: words, then structure.
```

---

# 9. Common Misconceptions

**❌ "Lexing and parsing are the same step."**
✅ Lexing produces **tokens** from characters (handling whitespace/comments/literals); parsing produces an **AST** from tokens (applying grammar/precedence). Separating them simplifies both (Section 1).

**❌ "The parser handles precedence with special-case code."**
✅ Precedence is **built into the grammar's nesting** (term inside expr). Recursive-descent functions mirroring that grammar produce correct precedence automatically (Steps 2–3).

**❌ "A syntax error means my logic is wrong."**
✅ A syntax error means the **token sequence doesn't fit the grammar** (a rule couldn't be satisfied) — caught at parsing, *before* any meaning/type analysis (lesson 01). It's about form, not logic.

**❌ "Parsing is only relevant to compiler writers."**
✅ You parse constantly: JSON, SQL, regex, config files, CSV, protocols, DSLs. The lex-then-parse pattern is a core, reusable engineering skill.

**❌ "The AST is the same as the source text/tokens."**
✅ The AST is a **tree encoding structure** (precedence, nesting) — it *discards* irrelevant surface details (whitespace, redundant parentheses) and captures what matters for meaning and code generation.

**❌ "Recursive descent can't handle real languages."**
✅ Hand-written recursive-descent parsers power major compilers (GCC/Clang C++, TypeScript, many others) — chosen for excellent error messages and control. It scales with one function per grammar rule.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. What is a token? What does a lexer do?
2. What is an AST and why build one?
3. What's the difference between a lexer and a parser?

**Intermediate**
4. How does a grammar encode operator precedence?
5. What is recursive-descent parsing?
6. Where do syntax errors come from, and how do they differ from type errors? (Lesson 01.)

**Advanced**
7. How does the parse-loop produce left-associativity, and how would you get right-associativity?
8. How is a lexer a finite state machine? (Module 4 lesson 03.)
9. Why separate lexing from parsing rather than parse characters directly?
10. When would you use a parser generator (yacc/ANTLR) vs hand-written recursive descent?

---

# 11. Practice Questions

**Conceptual**
1. Explain why splitting the front end into lexing + parsing simplifies compiler construction.
2. How does grammar nesting give `*` higher precedence than `+`?

**Tracing**
3. Tokenize `total = (a + b) * 2;`.
4. Draw the AST for `a + b + c` (left-assoc) and for `2 * 3 + 4`.

**Reasoning**
5. Why is `3 + 4 * 2` = 11, not 14, given the grammar in Section 2?
6. What syntax error does `(1 + 2` produce, and at which point in parsing?

**Build**
7. Extend the Section 7 grammar/parser to support unary minus (e.g., `-3 + 4`). Sketch the change.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Tokenize `if x >= 10:` and label each token's type.
2. Write the grammar rules for `expr/term/factor` and mark where precedence lives.
3. Draw the AST for `1 - 2 - 3` and confirm it means `(1-2)-3`.
4. Trace which parser function reports the error for `3 * )`.

---

# 13. Programming Exercises (Python)

**1 — Extend the calculator with variables and comparison:**
```python
# Add to the Section 7 parser: a 'name' factor and a comparison level.
# grammar: cmp → expr (('=='|'<'|'>') expr)? ; factor → NUM | NAME | '(' cmp ')'
env = {"a": 3, "b": 4}
# factor(): if kind == 'NAME': self.eat(); return ('var', val)
# evaluate(): if node[0]=='var': return env[node[1]]
# Then evaluate "a + b * 2" → 11, "a < b" → True
```

**2 — Build a JSON-ish parser (lex-then-parse for a real format):**
```python
# Lex: numbers, strings, {, }, [, ], :, ,   Parse: value → object | array | number | string
# (A great exercise: implement parse_object / parse_array / parse_value recursively.)
import json
print(json.loads('{"nums":[1,2,3], "ok":true}'))   # reference behavior to reproduce
```

**3 — Inspect Python's AST for your own code:**
```python
import ast
tree = ast.parse("y = (a + b) * 2\nif y > 10:\n    print(y)")
print(ast.dump(tree, indent=2))   # see how Python lexes+parses into a tree (lesson 01)
```

---

# 14. Debugging Exercises (conceptual)

**1 — Precedence bug from hand-rolled parsing:**
```python
# ❌ evaluating left-to-right ignoring precedence: "2 + 3 * 4" → (2+3)*4 = 20 (WRONG)
# ✅ use a grammar with term nested in expr (recursive descent) → 2 + (3*4) = 14
```

**2 — Not consuming the closing token:**
```python
def factor(self):
    if self.peek()[0] == 'LP':
        self.eat('LP'); node = self.expr()
        # ❌ forgot self.eat('RP') → the ')' is left in the stream → later parse errors
        return node
# ✅ always eat the matching ')' after parsing the inner expr
```

**3 — Treating a keyword as an identifier (or vice versa):**
```python
# ❌ lexing 'if' as an identifier and never checking a keyword table → parser mis-handles it
# ✅ lex as identifier, then classify against a KEYWORDS set (Section 3)
```

---

# 15. Summary

- The compiler **front end** turns text → structure in two stages: **lexing** (characters → **tokens**, via a finite-state machine — Module 4 lesson 03) and **parsing** (tokens → **AST**, via grammar rules).
- **Grammars** define valid syntax; **precedence and associativity are encoded in the grammar's nesting** (e.g., `term` with `*`/`/` nested inside `expr` with `+`/`-`), so the AST's shape automatically reflects them.
- **Recursive-descent parsing** turns each grammar rule into a function that calls its sub-rules — intuitive, widely used in real compilers, and it produces the AST with correct precedence/associativity.
- **Syntax errors** arise here when the token stream doesn't fit the grammar (distinct from type errors later — lesson 01). Good parsers report *what was expected* and *where*.
- The **lex-then-parse → AST** pattern is universal — powering compilers, interpreters (Module 12), and JSON/SQL/regex/config parsers.

---

# 16. Key Takeaways

1. **Lex then parse:** characters → tokens (words) → AST (structure) — each stage adds meaning.
2. **Precedence lives in the grammar's nesting**, not in special-case code — recursive descent gets it right for free.
3. **The AST is the compiler's understanding of your code's structure** — the input to semantic analysis, optimization, and codegen (lesson 01/03).
4. **Syntax errors = grammar violations**, caught before meaning/types — form, not logic.
5. **Parsing is a reusable superpower** — JSON, SQL, regex, config, DSLs all use the same technique you just built.

---

# 17. Next Deep-Dive Connection

You now have an AST — a clean, structured representation of the program. The compiler's *middle* and *back* end turn that tree into fast machine code (Module 5): it's translated to an intermediate representation, **optimized**, and then **code is generated** with registers allocated.

Next: **[03 - Optimization & Code Generation](./03%20-%20Optimization%20and%20Code%20Generation.md)** — how the AST becomes IR, the key optimizations (constant folding, inlining, dead-code elimination, register allocation), and how the assembly you read in Module 5 lesson 02 is actually *produced* — including why undefined behavior lets optimizers surprise you (lesson 01).

> **Lexing + parsing (here) build the AST; optimization + codegen (next) turn it into the machine instructions the whole hardware layer executes.** The Language layer's deep-dives continue.

---

## Answers to Section 11
- **Q3:** `[ID:total][=][(][ID:a][+][ID:b][)][*][NUM:2][;]`.
- **Q4:** `a+b+c` → `+(+(a,b),c)` (left-leaning). `2*3+4` → `+(*(2,3),4)` = 10.
- **Q5:** Because `term` (with `*`) is nested inside `expr` (with `+`), the parser builds `*(4,2)` deeper in the tree, so it evaluates first → `3 + 8 = 11`.
- **Q6:** After parsing `1 + 2`, `parse_factor` consumed `(` and expects a matching `)`, but hits `EOF` → "expected ')' , got EOF" — an unclosed-parenthesis syntax error.
- **Q7:** Add a `unary` rule: `factor → ('-')? primary`; in `factor()`, if the next token is `-`, eat it and wrap the parsed primary as `('neg', node)`; in `evaluate`, handle `'neg'` → `-evaluate(child)`.
