---
title: "Always blocks & assignment"
type: concept
tags:
  - type/concept
  - part/foundations
aliases:
  - always
---
*Source: Lectures 5–6, ASIC Lab 1 primer*

> [!abstract] Core idea
> Which `always` flavor and which assignment operator you use decides the hardware: combinational logic, a [[flip-flop]], or an accidental [[latch]].

| Construct | Assign | Infers |
| --- | --- | --- |
| `always_comb` | [[blocking]] `=` | comb logic |
| `always_ff` | nonblocking `<=` | flip-flop (edge) |
| `always_latch` | nonblocking `<=` | latch (level) |
| `always @(*)` | `=` | comb, no tool checks |

![[Blocking vs nonblocking]]

![[always_comb vs always @ star]]

- Latch appears when some path through a comb block doesn't assign an output. Fix: default assignments at the top.

```systemverilog
always_ff @(posedge clk) begin
  b <= a;           // FF
  c <= b + 2'd1;    // adder feeding FF; c = old b + 1
end
```

> [!info] Connects to
> Chisel: `RegNext`/`Reg` lower to `always_ff` with `<=`; `Wire` + last-connect semantics lower to comb logic, and Chisel errors on unconnected wires instead of inferring a latch.

---
**Builds on:** [[Nets vs variables]]
**Leads to:** [[FSMs]] · [[Divider & FSM style]]
