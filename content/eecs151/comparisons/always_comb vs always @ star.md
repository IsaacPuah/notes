---
title: "always_comb vs always @ star"
type: comparison
tags:
  - type/comparison
  - part/foundations
---
Click each side to reveal it.

> [!question]- always_comb
> SystemVerilog. Tools warn or error if the block infers a latch or a variable is driven elsewhere. Runs once at time 0.

> [!question]- always @(*)
> Verilog-2001. Same intended hardware, but no latch check and no single-driver check.


*Shared: both describe combinational logic with an inferred sensitivity list.*
