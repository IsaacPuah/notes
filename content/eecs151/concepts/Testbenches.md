---
title: "Testbenches"
type: concept
tags:
  - type/concept
  - part/verification
  - status/confused
aliases:
  - tb
---
*Source: Lectures 6–7, Discussion 3, ASIC Lab 2*

> [!abstract] Core idea
> A self-checking [[testbench]] has five parts: stimulus, driver, [[DUT]], [[reference model]], checker. Printing values isn't checking them.

```systemverilog
initial clk = 0;
always #(`CLOCK_PERIOD/2) clk = ~clk;

task run_test(input [W-1:0] a, b);
  @(negedge clk) begin dividend = a; divisor = b; start = 1; end
  @(negedge clk) start = 0;
  wait (done);
  assert (quotient == a / b && remainder == a % b)
    else $error("%0d/%0d wrong", a, b);
endtask
```

- Drive inputs on the negedge so they don't race the sampling posedge (hold-side safety).
- Combine directed edge cases, exhaustive at small WIDTH, random at large WIDTH.

> [!failure] ⚠ Tripped me up
> Lab 3 divider "passed" a print-only testbench while `done` never asserted. Only a checker that waits on `done` and compares against `/` and `%` catches that.

> [!info] Connects to
> chiseltest's `poke` / `step` / `expect` is the same driver/checker split.

---
**Leads to:** ASIC Lab 5 · [[SystemVerilog Assertions (SVA)]] · [[Formal verification]]
