---
title: "SystemVerilog Assertions (SVA)"
type: concept
tags:
  - type/concept
  - part/verification
  - status/confused
---
*Source: Lecture 6, Lecture 12, ASIC Lab 4 formal page*

> [!abstract] Core idea
> [[assertion|Assertions]] state a rule about the design once, so every simulation (or a formal tool) checks it on every cycle instead of at hand-picked points.

![[Immediate vs concurrent assertions]]

![[Overlapping vs non-overlapping implication]]

| Syntax              | Meaning                                                   |
| ------------------- | --------------------------------------------------------- |
| `##n`               | wait n **clock cycles**                                   |
| `#n`                | wait n **time units** (from `` `timescale ``), not cycles |
| `$past(x)`          | value of x one cycle earlier                              |
| `$stable(x)`        | x unchanged from last cycle                               |
| `s_eventually b`    | b must happen at some future cycle                        |
| `disable iff (rst)` | don't check while rst is true                             |
| `[*N]`              | holds for N consecutive cycles                            |

> [!failure] ⚠ Tripped me up
> `##2` vs `#2`: neither is seconds. `##` counts clock cycles; `#` counts timescale units.

## Example from Lecture 12

Valid-ready rule: once valid is high without ready, it must stay high next cycle.

```systemverilog
ValidReadyHandshake: assert property (
  @(posedge clk) disable iff (rst)
  (valid && !ready) |-> ##1 valid
);
```

Parts: property name, clocking event, disabling condition, antecedent, implication, consequent.

> [!warning] Trap
> Active-high vs active-low reset: `disable iff (rst)` assumes rst is active-high. With the SRAM's `rstb` (active-low) you'd write `disable iff (!rstb)`.

---
**Builds on:** [[Testbenches]]
**Leads to:** [[Formal verification]] · [[Dot product & its PAR]]
