# Sequential Circuits & State Machines — How the CPU Remembers and Sequences

> **Deep-dive 03 of Module 4 ([Digital Logic](./01%20-%20Digital%20Logic.md)).** Lesson 01 introduced flip-flops; lesson 02 built the (memoryless) ALU. Here we build the *stateful* half — registers, counters, and **finite state machines** that give the CPU memory and let it *sequence* through operations. Prerequisites: lessons 01–02, and Module 1 lesson 03 (the clock).

---

# 1. Definition

### What is a sequential circuit?

A **sequential circuit** is a digital circuit whose output depends on **both the current inputs and its stored past state** — unlike a **combinational** circuit (gates, the ALU) whose output depends only on current inputs.

> **The two halves of all digital logic (lesson 01):**
> - **Combinational:** no memory. Output = f(inputs now). Example: the ALU (lesson 02).
> - **Sequential:** has memory. Output = f(inputs now, stored state). Example: registers, counters, the control unit.
>
> A CPU needs *both*: combinational logic to compute, sequential logic to **remember** and **sequence**.

### Why do sequential circuits exist? Why does the CPU need state?

The ALU (lesson 02) can add `5+3`, but it instantly forgets — it holds nothing. A real computer must:
- **Remember values** between operations (registers hold operands and results).
- **Know where it is** in a program (the program counter remembers the next instruction).
- **Step through stages in order** (fetch → decode → execute must happen *in sequence*, not all at once).

None of this is possible with memoryless gates. **Sequential circuits — built by adding feedback + a clock (lesson 01) — give the machine memory and a sense of time/order.** Without them, a CPU couldn't run a program; it could only compute one-shot answers.

> **Why a Software Engineer needs this:** this is the final piece that turns "a calculator" (the ALU) into "a computer" (a machine that sequences through instructions). It explains what a register, the program counter, and the control unit *physically are*, and it's the direct hardware basis of the fetch-decode-execute cycle (Module 5) — and even of the state machines you write in software.

---

# 2. Real-world Analogy

### The "board game with a turn tracker" analogy

Playing a board game:
- **The board's current layout (state):** where all pieces are right now — this is *remembered* between turns (sequential memory).
- **The rulebook (combinational logic):** given the current board + your move, it computes the next board. The rules themselves have no memory; they just transform.
- **The turn marker / dice roll signal (the clock):** everyone acts on the same beat — you don't move mid-someone-else's-turn. The clock edge is "everyone, take your synchronized step now."
- **The game's phases (state machine):** roll → move → resolve → next player. The game **sequences** through defined phases in order; you can't skip or overlap them.

A CPU is this game: the ALU is the rulebook (computes next values), registers are the board (remember state), the clock is the turn signal, and the **control unit is a state machine** cycling through fetch → decode → execute, turn after turn.

---

# 3. Internal Working

### From feedback to a stored bit (recap + depth of lesson 01)

A combinational circuit becomes sequential when you **feed an output back to an input**, creating a stable loop that "holds" a value:
```
   SR LATCH (simplest memory): cross-coupled NOR/NAND gates hold one bit.
        Set → output becomes 1 and STAYS 1 (feedback sustains it).
        Reset → output becomes 0 and STAYS 0.
   Problem: it changes the instant inputs change — hard to coordinate in a big system.
```

### The clock disciplines memory: the D flip-flop

Adding a clock makes updates happen only at a precise instant — the **clock edge** (Module 1 lesson 03):
```
   D FLIP-FLOP (edge-triggered 1-bit memory):
     input D ─▶┌────────┐─▶ Q (stored bit, held until next edge)
               │  D-FF  │
     clock  ─▶ │ (edge) │   "On each rising clock edge, Q ← D. Between edges, Q is FROZEN."
               └────────┘
   → This is THE building block of state. All CPU state lives in flip-flops updated on edges.
```
Why edge-triggered? So every stateful element in the machine updates **simultaneously** on the same edge — no element reads another's half-updated value (the synchronization guarantee of Module 1 lesson 03).

### Registers, counters, and the program counter

Compose flip-flops to build the CPU's stateful components:
```
   REGISTER: n D-flip-flops side by side → stores an n-bit value (a byte/word).
        This is what Module 1 & Module 5 call "registers" — physically, edge-clocked flip-flops.
   COUNTER: flip-flops + an adder (lesson 01) wired to add 1 each clock edge → counts up.
   PROGRAM COUNTER (PC): a special register/counter holding the address of the NEXT
        instruction; it increments each cycle (or loads a new value on a branch — Module 5).
   → The PC is literally a counter built from sequential logic. "Advance the PC" = clock a +1.
```

### The finite state machine (FSM) — sequencing

> **New word — "finite state machine (FSM)":** a circuit that has a finite set of **states**, and on each clock edge **transitions** to a next state based on the current state + inputs, producing outputs. It's how hardware *sequences* through steps.
```
   FSM = STATE REGISTER (flip-flops, remembers current state)
       + NEXT-STATE LOGIC (combinational gates: current state + inputs → next state)
       + OUTPUT LOGIC (combinational: current state → control outputs)
   On each clock edge: state register ← next state. → the machine "steps" forward.
```

### The control unit *is* an FSM (the punchline)

The CPU's **control unit** (Module 1, Module 5) is a finite state machine whose states are the stages of instruction processing:
```
   States:  FETCH → DECODE → EXECUTE → (back to FETCH) ...
   Each state's OUTPUT LOGIC drives the control lines that steer the datapath:
     FETCH state   → asserts "put PC on address bus, read, load IR" (Module 1 lesson 03)
     DECODE state  → asserts "decode opcode → set ALU op-select" (lesson 02)
     EXECUTE state → asserts "ALU compute, write result to register, update flags"
   → The fetch-decode-execute CYCLE (Module 5) is this FSM looping, one state per (few) clock edges.
```
> **This is the grand synthesis:** the ALU (combinational, lesson 02) computes; registers (sequential) remember; and an **FSM control unit** (sequential) sequences the whole thing through fetch-decode-execute — *that's a CPU.*

---

# 4. Step-by-Step Explanation

### Step 1 — Latch vs flip-flop (level vs edge)

```
   LATCH:      transparent while the control signal is high (changes continuously then).
   FLIP-FLOP:  captures its input only at the clock EDGE, then holds (frozen between edges).
   → CPUs use edge-triggered flip-flops so all state updates at one instant → predictable timing.
```

### Step 2 — Build a register

```
   8 D-flip-flops sharing one clock line = an 8-bit register.
   On each rising edge: all 8 bits load their D inputs at once → the register "remembers" a byte.
   A "load-enable" input (via a MUX, lesson 01) lets it hold its value when you DON'T want to update.
```

### Step 3 — Build the program counter (a counter)

```
   PC = a register whose input is (its current value + 1) via an adder (lesson 01/02).
   Each clock edge: PC ← PC + 1  → points to the next instruction.
   On a BRANCH (Module 5): a MUX feeds a NEW address into the PC instead of +1 → the PC jumps.
   → "if"/"loop" changing the PC (Module 5) is a MUX selecting branch-target vs PC+1.
```

### Step 4 — Design a tiny FSM (a traffic light)

A concrete FSM before we apply it to the CPU:
```
   States: GREEN → YELLOW → RED → GREEN ...
   State register: 2 flip-flops (encode 3 states).
   Next-state logic: GREEN→YELLOW, YELLOW→RED, RED→GREEN (combinational).
   On each clock edge: advance to the next state. Output logic lights the right lamp.
   → Same skeleton (state register + next-state logic + output logic) as the control unit.
```

### Step 5 — The control-unit FSM drives the datapath

Now apply the FSM skeleton to the CPU (combining lessons 01–02 and Module 1 lesson 03):
```
   FETCH state:
     outputs: PC → address bus; assert READ; load instruction → IR; PC ← PC + 1
     next state: DECODE
   DECODE state:
     outputs: decode IR's opcode → set ALU op-select (lesson 02), select registers
     next state: EXECUTE
   EXECUTE state:
     outputs: ALU computes (lesson 02); result → destination register; update FLAGS;
              if branch, load PC with target
     next state: FETCH
   → This FSM, clocked, IS the fetch-decode-execute engine (Module 5). Round and round.
```

### Step 6 — Why timing matters (setup/hold, clock speed)

```
   Combinational logic between flip-flops takes TIME to settle (propagation delay, lesson 01).
   The clock period must be LONG ENOUGH for signals to settle before the next edge, else a
   flip-flop captures a wrong (unsettled) value → a bug.
   → This is WHY there's a maximum clock speed (Module 1 lesson 03): the slowest path between
     flip-flops sets the fastest safe clock. PIPELINING (Module 6) shortens these paths to allow
     higher clocks.
```

---

# 5. Visual Diagrams

### Combinational vs sequential

```
   COMBINATIONAL (ALU, lesson 02):   inputs ─▶[ gates ]─▶ output   (no memory, no clock)

   SEQUENTIAL:   inputs ─▶[ next-state logic ]─▶┌──────────┐─▶ outputs
                                ▲                │  STATE   │
                                └── feedback ────│ REGISTER │◀── clock (updates on edge)
                                                 └──────────┘
```

### The FSM skeleton (and the control unit is one)

```
   ┌───────────── NEXT-STATE LOGIC (combinational) ─────────────┐
   inputs ─▶│  (current state + inputs) → next state             │
            └───────────────┬────────────────────────────────────┘
                            ▼  (on clock edge)
                    ┌───────────────┐
                    │ STATE REGISTER │──▶ current state ──▶ OUTPUT LOGIC ──▶ control signals
                    │  (flip-flops)  │        │
                    └───────▲────────┘        └──(feeds back to next-state logic)
                        clock edge
```

### The control-unit FSM = fetch-decode-execute

```
        ┌────────┐   ┌────────┐   ┌─────────┐
   ────▶│ FETCH  │──▶│ DECODE │──▶│ EXECUTE │──┐
        └────────┘   └────────┘   └─────────┘  │
             ▲                                  │
             └──────────────────────────────────┘
   Each box is an FSM state; its outputs drive the datapath (buses, ALU, registers).
```

---

# 6. Examples

**A register remembering:** load `01000001` (65) into an 8-bit register on a clock edge; it **holds** that byte across many cycles until the next load — this is what "R1 = 65" means physically (lesson 02's operands come from here).

**The PC counting:** each cycle the PC goes `0x0400 → 0x0404 → 0x0408...` (a counter incrementing by the instruction size), until a branch loads a new address — the physical basis of sequential execution and loops (Module 5).

**Traffic-light FSM:** GREEN→YELLOW→RED cycling on a clock — the same skeleton (state register + next-state logic) as a CPU control unit, just simpler.

**Why a clock has a max speed:** if the ALU's add takes 0.4 ns to settle but the clock ticks every 0.3 ns, the result register captures a half-computed value → wrong answer. The clock must wait for the slowest path — the reason for a max GHz (Module 1 lesson 03; pipelining fixes it in Module 6).

---

# 7. Programming Connection

### State machines appear directly in software
```python
# An FSM in code — same concept as the hardware control unit:
state = "FETCH"
while True:
    if state == "FETCH":   # do fetch work
        state = "DECODE"
    elif state == "DECODE":
        state = "EXECUTE"
    elif state == "EXECUTE":
        state = "FETCH"     # loop — exactly the CPU's cycle
```
> The Python CPU simulator you wrote in Module 5 (`run(program)`) is a **software FSM** mirroring the hardware control unit — the `while` loop is the clock, `pc` is the program counter register.

### The program counter, in a simulator
```python
pc = 0                       # the PC "register"
while pc < len(program):
    instr = program[pc]      # FETCH (PC on address bus, in hardware)
    pc += 1                  # the PC counter increments (a clocked +1)
    execute(instr)           # ...unless a branch sets pc = target (a MUX in hardware)
```

### Regex engines, protocol parsers, UI flows — all FSMs
```python
# Regex matching, TCP connection states (Module 14), UI wizards — all finite state machines.
# The same "state register + transition logic" pattern you see in the CPU control unit.
```

> **Unifying idea:** sequential logic and FSMs are everywhere — from the transistor-level control unit that runs your program, up to the state machines you write in software. Memory + clocked transitions is a universal pattern for "systems that step through states over time."

---

# 8. Memory/State Representation

The control unit's state register over a few clock edges (running one instruction):
```
   Clock edge │ STATE reg │ PC     │ IR          │ action driven this state
   ───────────┼───────────┼────────┼─────────────┼──────────────────────────────
      1        │ FETCH     │ 0x0400 │ (loading)   │ PC→addr bus, read, IR←mem, PC←0x0404
      2        │ DECODE    │ 0x0404 │ ADD R1,R2,R3│ opcode→ALU op-select (lesson 02)
      3        │ EXECUTE   │ 0x0404 │ ADD R1,R2,R3│ ALU adds R2+R3→R1, update flags
      4        │ FETCH     │ 0x0404 │ (loading)   │ next instruction... (cycle repeats)
   → Every value here lives in flip-flops, updated on clock edges. The STATE reg sequences it.
```
The PC, IR, general registers, and the control unit's state register are all **flip-flop groups** (Step 2) — the CPU's entire "current situation" is the contents of its sequential elements at a clock edge.

---

# 9. Common Misconceptions

**❌ "The ALU and registers are the same kind of circuit."**
✅ The ALU is **combinational** (no memory, lesson 02); registers are **sequential** (flip-flops, hold state). A CPU needs both — compute *and* remember.

**❌ "A flip-flop changes whenever its input changes."**
✅ An **edge-triggered** flip-flop captures its input only at the **clock edge** and holds it otherwise. This synchronized update is what makes reliable digital systems possible (Module 1 lesson 03).

**❌ "The control unit is a special magic part."**
✅ It's a **finite state machine** — the same state-register + next-state-logic skeleton as a traffic light — whose states are FETCH/DECODE/EXECUTE and whose outputs are control signals.

**❌ "The program counter is just a variable."**
✅ In hardware it's a **counter** (a register + adder) that increments each cycle or loads a branch target via a MUX. "Advancing the PC" and "jumping" are physical clocked operations (Module 5).

**❌ "Faster clocks are always safe."**
✅ The clock period must exceed the **slowest combinational path** between flip-flops (setup time) or state is captured wrong. This caps clock speed; pipelining (Module 6) shortens paths to allow higher clocks.

**❌ "Sequential logic is only in the CPU."**
✅ FSMs are everywhere: traffic lights, vending machines, regex engines, network protocols (TCP states, Module 14), UI flows. It's a universal "step through states over time" pattern.

---

# 10. Frequently Asked Interview Questions

**Beginner**
1. Combinational vs sequential logic — the difference?
2. What is a flip-flop and what does the clock do to it?
3. What is a register (in terms of flip-flops)?

**Intermediate**
4. What is a finite state machine? Name its three parts.
5. How is the program counter built and how does it "advance" and "jump"?
6. Why must all state update on the same clock edge?

**Advanced**
7. Explain how the control unit is an FSM driving fetch-decode-execute (Module 5).
8. Why does the slowest combinational path limit clock speed? How does pipelining help? (Module 6.)
9. Latch vs edge-triggered flip-flop — why do CPUs prefer edge-triggered?
10. Trace the state register, PC, and IR across the cycles of one instruction.

---

# 11. Practice Questions

**Conceptual**
1. Why can't a CPU be built from combinational logic (the ALU) alone?
2. Explain how feedback + clock turns gates into memory.

**Design**
3. Draw an FSM for a turnstile (states: LOCKED, UNLOCKED; inputs: coin, push).
4. Describe the three parts of the control-unit FSM and what each EXECUTE-state output does.

**Reasoning**
5. A design's slowest path between flip-flops is 0.5 ns. What's the max safe clock frequency? *(2 GHz)*
6. Why does "advance the PC" and "branch" both reduce to a MUX feeding the PC register?

**Trace**
7. List the state register value and action for each cycle of executing one ADD instruction.

*(Answers at bottom.)*

---

# 12. Mini Exercises (by hand)

1. Draw a D flip-flop and describe what happens on a clock edge vs between edges.
2. Draw the FSM skeleton (state register + next-state logic + output logic).
3. Design a 3-state FSM for a traffic light; give the state-transition table.
4. Explain, using setup time, why there is a maximum clock frequency.

---

# 13. Programming Exercises (Python)

**1 — Simulate a D flip-flop and a register (clocked):**
```python
class DFlipFlop:
    def __init__(self): self.q = 0
    def clock_edge(self, d): self.q = d          # capture D on the edge
class Register:
    def __init__(self, n): self.bits = [DFlipFlop() for _ in range(n)]
    def load(self, value):                        # on a clock edge, load all bits
        for i, ff in enumerate(self.bits): ff.clock_edge((value >> i) & 1)
    def read(self): return sum(ff.q << i for i, ff in enumerate(self.bits))
r = Register(8); r.load(65); print(r.read())      # 65 — the register "remembers"
```

**2 — A program-counter FSM with branching:**
```python
class CPU_FSM:
    def __init__(self, program):
        self.pc = 0; self.program = program; self.state = "FETCH"
    def step(self):                                # one "clock edge"
        if self.state == "FETCH":
            self.ir = self.program[self.pc]; self.pc += 1; self.state = "EXECUTE"
        elif self.state == "EXECUTE":
            op, *arg = self.ir
            if op == "JMP": self.pc = arg[0]        # branch = load PC (a MUX in hardware)
            elif op == "PRINT": print(arg[0])
            self.state = "FETCH"
cpu = CPU_FSM([("PRINT","hi"), ("JMP",0)])         # infinite loop via branch
for _ in range(6): cpu.step()                       # hi hi hi ...
```

**3 — A traffic-light FSM:**
```python
transitions = {"GREEN":"YELLOW", "YELLOW":"RED", "RED":"GREEN"}
state = "GREEN"
for _ in range(6):
    print(state)
    state = transitions[state]                     # advance on each "clock edge"
```

---

# 14. Debugging Exercises (conceptual)

**1 — Combinational feedback without a clock (a glitch/oscillation):**
```
# ❌ feeding an output back through gates with NO clocked flip-flop → unstable/racy value
# ✅ put an edge-triggered flip-flop in the loop so state updates only at clock edges
```

**2 — Reading a register mid-update:**
```
# ❌ assuming a register's new value is available in the SAME cycle you write it
# ✅ the new value appears AFTER the clock edge; downstream logic sees it next cycle
#    (this is why pipelines have data hazards — Module 6)
```

**3 — Overclocking past the settling time:**
```
# ❌ raising the clock so its period < slowest combinational path → captured garbage
# ✅ respect setup time; shorten paths (pipelining, Module 6) to safely raise the clock
```

---

# 15. Summary

- **Sequential circuits** depend on stored **state** + current inputs (vs **combinational** logic like the ALU, which depends only on inputs). A CPU needs both: compute *and* remember/sequence.
- **Feedback + a clock** turn gates into memory: a latch holds a bit; an edge-triggered **D flip-flop** captures its input only at the **clock edge** and holds it — the universal building block of state.
- Flip-flops compose into **registers** (n-bit storage), **counters**, and the **program counter** (a counter that increments or loads a branch target via a MUX — Module 5).
- A **finite state machine** = state register + next-state logic + output logic; on each clock edge it transitions. The CPU's **control unit is an FSM** whose states are **FETCH → DECODE → EXECUTE**, driving the datapath (buses/ALU/registers).
- **Timing:** the clock period must exceed the slowest combinational path (setup time) — the reason for a maximum clock speed (Module 1 lesson 03; pipelining shortens paths, Module 6).
- The grand synthesis: **combinational ALU (compute) + sequential registers (remember) + FSM control unit (sequence) = a CPU running fetch-decode-execute.**

---

# 16. Key Takeaways

1. **Sequential logic gives the machine memory and time** — the missing half that turns the ALU (a calculator) into a CPU (a computer).
2. **All CPU state lives in flip-flops updated on clock edges** — registers, the PC, and the control unit's state are edge-clocked memory.
3. **The control unit is a finite state machine** cycling FETCH→DECODE→EXECUTE — the hardware reality of Module 5's cycle.
4. **The clock's max speed is set by the slowest path between flip-flops** — the physical limit pipelining (Module 6) works around.
5. **FSMs are a universal pattern** — from the CPU control unit to regex engines, protocols, and UI flows you write in software.

---

# 17. Next Deep-Dive Connection

🎉 **Module 4 is now deep.** You've assembled the complete picture: gates (01) → the combinational **ALU** that computes (02) → the sequential **registers and FSM control unit** that remember and sequence (03). *That is a working processor.*

The natural next step is to see this processor from the programmer's side — its **instruction set**, and how a line of code becomes instructions that drive exactly the datapath and control FSM you just built.

Next: **Module 5 — [Computer Architecture](../05%20-%20Computer%20Architecture/)** and its deep-dives (assembly hands-on, the stack & function calls), where the ALU op-select lines (lesson 02) and control-unit states (this lesson) are commanded by real machine instructions.

> **The hardware foundation is complete in principle:** transistors → gates → ALU + registers + FSM = CPU. Everything above (architecture, OS, languages, systems) commands this machine. ⚙️

---

## Answers to Section 11
- **Q5:** max frequency = 1 / 0.5 ns = **2 GHz** (the clock period must be ≥ the slowest path).
- **Q6:** Both choose what value enters the PC register next cycle: normal flow selects `PC+1`, a branch selects the target address; a MUX (lesson 01) picks between them based on the branch condition/flags (lesson 02, Module 5).
- **Q7:** cycle1 FETCH (load IR, PC+1) → cycle2 DECODE (opcode→ALU op-select) → cycle3 EXECUTE (ALU adds, write register, set flags) → cycle4 back to FETCH.
