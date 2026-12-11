---
title: "Divider & FSM style"
type: concept
tags:
  - type/concept
  - part/asic-flow
  - status/unverified
aliases:
  - divider
---
*Source: ASIC Lab 3 "Build Your Divider", "FSM Style Guide"*

> [!abstract] Core idea
> Build an unsigned non-restoring divider with a start/done handshake, then synthesize it at 4 and 32 bits to see how width changes delay and area.

## Interface

- `start` begins on the next edge; `dividend`, `divisor` must be registered when start is high. `done` marks valid output.
- Divide-by-zero handling not required.

## Algorithm (each of WIDTH iterations)

1. Shift {R, Q} left 1: Q's MSB enters R's LSB.
2. If previous R ≥ 0: R = R − D. Else: R = R + D.  *(unverified)*
3. Q[0] = 1 if new R ≥ 0, else 0.
4. After the loop, if R < 0, R = R + D (correction).

## Worked: 4-bit 7 ÷ 2

| Step | R after shift | Op | R | Q |
| --- | --- | --- | --- | --- |
| init |  |  | 0 | 0111 |
| 1 | 0 | −2 | −2 | 1110 |
| 2 | −3 | +2 | −1 | 1100 |
| 3 | −1 | +2 | 1 | 1001 |
| 4 | 3 | −2 | 1 | 0011 |

Q = 0011 = 3, R = 1. No correction needed.

## Course FSM style (required for TA help)

```systemverilog
always_ff @(posedge clk) begin
  state    <= next_state;
  data_reg <= next_data;
end

always_comb begin
  next_state = state;  next_data = data_reg;   // defaults: no latch
  unique case (state)
    IDLE:  if (start) next_state = COUNT;
    COUNT: ...
    DONE:  ...
  endcase
end
assign out = data_reg;
```

> [!warning] Trap
> The style guide's own example leaves some paths unassigned. Keep the defaults line so you don't copy a [[latch]].

> [!info] Connects to
> CS 152: iterative dividers are why `div` is multi-cycle and stalls the pipeline. Rocket's `MulDiv` unit is this datapath in Chisel.

---
**Builds on:** [[FSMs]] · [[Always blocks & assignment]] · [[Testbenches]]
**Leads to:** [[Synthesis]]
