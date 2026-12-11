---
title: "SystemVerilog toolkit"
type: concept
tags:
  - type/concept
  - part/foundations
  - status/confused
aliases:
  - toolkit
---
*Source: Lectures 4–5, ASIC Lab 1 primer, MT1 review*

- Reduction: `|v`, `&v`, `^v` → 1 bit.
- Literals: `4'b0110`, `16'hcead`, `2'd0`; `'0`/`'1` fill any width. `WIDTH'b0` is illegal.
- Ranges are `[MSB:LSB]`; `[0:1]` is reversed.
- `a + b` into an N-bit target drops the carry. Widen to N+1 to keep it.
- `generate for` needs a `genvar` and static bounds. Procedural `for` with `int` works inside `always_*`.
- Parameter override: `mod #(.N(8)) u0 (.a(a), ...);` Don't mix positional and named ports.
- `$clog2(N)` = bits to index N items.

> [!failure] ⚠ Tripped me up
> `$clog2` sizing for a counter that must *reach* WIDTH: `$clog2(WIDTH)` bits only count to WIDTH−1 when WIDTH is a power of 2. In the Lab 3 divider this made `width_counter == WIDTH` unreachable, so `done` never rose and [[Genus]] deleted the logic.

```systemverilog
genvar i;
wire [N-M:0] match_found;
generate for (i = 0; i < N-M+1; i += 1) begin
  assign match_found[i] = (data[i+M-1:i] == pattern);
end endgenerate
assign found = |match_found;
```
