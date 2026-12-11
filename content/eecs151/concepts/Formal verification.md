---
title: "Formal verification"
type: concept
tags:
  - type/concept
  - part/verification
aliases:
  - formal
---
*Source: Lecture 12 (Tue Oct 6, guest lecture by Vigyan Singhal) · ASIC Lab 4 "Formal Verification" page*

> [!abstract] Core idea
> Instead of trying inputs, a formal tool proves a property holds for every input sequence from reset, or returns a [[counterexample]] trace. It answers "can this bad state ever be reached?"

Motivation in lecture: the 1994 Pentium FDIV division bug and its recall pushed industry toward formal tools.

## How it works under the hood

1. Design, checkers and constraints are synthesized (unoptimized) into a **sequential [[netlist]]**: combinational gates + flops.
2. That netlist implies a **state-transition graph (STG)** over all flop values.
3. **[[reachable states|Reachable states]]** lie on some path from reset; unreachable ones never matter for correctness.
4. Combinational question "can output p be 1?" → convert circuit to CNF (Tseitin transform) → SAT solver. Circuit-SAT is NP-complete.
5. Sequential version (can p be 1 at *any* time?) is PSPACE-complete.

## Bounded model checking (BMC)

> [!tip] Formula
> Unroll k times: SAT( C<sub>0</sub> ∧ … ∧ C<sub>k−1</sub> ∧ I<sub>0</sub> ∧ P<sub>k</sub> )

C<sub>i</sub> = one copy of the logic, I<sub>0</sub> = reset condition, P<sub>k</sub> = bad state at step k. SAT means a k-step counterexample; UNSAT means it can't fail within k steps (a **bounded pass**).

## Small example (lecture's 3-flop FSM)

State {st[1:0], b} has 2³ = 8 encodings. Reachability from reset grows {000,001} → {000,001,010} → {000,001,010,100,101} and then stops (fixed point). The other 3 are unreachable. Farthest reachable state is 2 steps away, so the **[[diameter]]** is 2: a bounded proof of depth 2 covers everything.

![[assert vs assume vs cover]]

| Jasper result | Meaning |
| --- | --- |
| Proven | holds for all reachable states |
| CEX | counterexample trace found |
| Unreachable | cover target can't happen |
| Undetermined / bounded | ran out of time; holds up to depth N only |

## Why it gets hard, and the fixes

- **State explosion:** N flops → 2<sup>N</sup> states.
- **Large [[cone of influence]] (COI):** more logic feeding the checker makes each step harder.
- **Deep states:** an n-bit counter needs about 2<sup>n</sup> cycles to max out; a deep FIFO takes many cycles to fill.
- **[[cut-point|Cut-point]]:** free a signal so it can take any value. Shrinks the COI; may cause false failures.
- **Abstraction model:** replace a block with a small model that allows a superset of its behavior; prove the model's assumptions separately on the small block.
- FV [[testbench]] "4 Cs": constraints, checkers, coverage, complexity.

> [!info] Connects to
> CS 152: the lecture's tag allocator (unique tags matching out-of-order memory responses) is the same idea as tags in out-of-order cores and non-blocking caches. Chipyard: FIFO / ready-valid queues are the classic formal target.

---
**Builds on:** [[SystemVerilog Assertions (SVA)]] · [[FSMs]] · [[Boolean algebra & K-maps]]

**Terms:** [[BMC]] · [[formal verification (term)]]
