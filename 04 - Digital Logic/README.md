# Digital Logic (Module 4)

Where the abstract "CPU" and "ALU" boxes from earlier modules **open up into real circuits.** This module shows how two-state signals (0/1) combine through **logic gates** to compute and remember — the atoms from which every processor is built.

## Lessons

| # | Lesson | What You'll Understand |
|---|--------|------------------------|
| 01 | [Digital Logic](./01%20-%20Digital%20Logic.md) | Logic gates, boolean algebra, De Morgan, half/full adders, multiplexers, flip-flops & registers — and how arithmetic *emerges* from logic |
| 02 | [Building an ALU from Gates](./02%20-%20Building%20an%20ALU%20from%20Gates.md) | The compute-everything-then-MUX ALU, subtraction via two's complement, status flags (Zero/Carry/Sign/Overflow) and how they drive your `if`, the barrel shifter |
| 03 | [Sequential Circuits & State Machines](./03%20-%20Sequential%20Circuits%20and%20State%20Machines.md) | Combinational vs sequential logic, D flip-flops & registers, the program counter, finite state machines, and how the control unit's FSM *is* fetch-decode-execute |
| 04 | 🛠️ [Project — Logic Simulator (Gates → ALU → Flip-Flop)](./04%20-%20Project%20-%20Logic%20Simulator.md) | **Build it:** gates from booleans, NAND universality, half/full adder → N-bit ALU with status flags, subtraction via two's complement, and a D flip-flop → register |

## Where this sits in the roadmap

```
   Binary (done) → Data Rep (done)
   →  MODULE 4: Digital Logic   ← you are here
      MODULE 5: Computer Architecture ...
```

> **The one idea to carry forward:** *Everything the CPU does reduces to logic gates.* Add, compare, branch, and remember are all gate arrangements — arithmetic is XOR+AND, memory is a feedback loop gated by a clock. NAND alone can build the whole machine.
