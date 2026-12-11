---
title: "Coverage"
type: concept
tags:
  - type/concept
  - part/verification
  - status/unverified
aliases:
  - coverage
---
*Source: ASIC Lab 4 "Coverage" · [course page](https://eecs151.org/asic/lab4/docs/pg1-coverage/)*

> [!abstract] Core idea
> Coverage measures how much of the design your [[testbench]] actually exercised. "All tests passed" only means nothing failed in the parts you tested; coverage shows which parts you never tested at all.

![[Code vs functional coverage]]

## Code coverage metrics

| Metric | Flag | Asks |
| --- | --- | --- |
| Line | `line` | did each RTL line run? |
| Toggle | `tgl` | did each bit go 0→1 **and** 1→0? |
| Condition | `cond` | did each (sub)expression like `a && b` evaluate both true and false? |
| Branch | `branch` | did every `if`/`else`/`case` arm run? |
| FSM | `fsm` | was every state entered and every transition taken? |

> [!warning] Trap
> FSM coverage only works if [[VCS]] can **recognize** your state machine. If the FSM column shows `--`, VCS couldn't infer one, and the lab says to rewrite it in the [[Divider & FSM style|Lab 3 two-block style]]. That's also why FSM is blank for a datapath module: it has no state register.

## Functional coverage constructs

| Construct | Purpose |
| --- | --- |
| `coverpoint` | a signal or expression to watch, e.g. `{operands_val, operands_rdy}` |
| `bins` | buckets for its values; each bin is hit or not. Also `ignore_bins` (not counted) and `illegal_bins` (reported as errors) |
| `cross` | every combination of bins from 2+ coverpoints (4 bins × 4 bins = 16) |
| `covergroup` | holds coverpoints and [[cross\|crosses]], plus **when** to sample: `@(posedge clk iff (!reset))`. Needs `new()` |
| `cover property` | an SVA sequence that should happen at least once |

- `iff` restricts sampling, e.g. `iff (result_val && result_rdy)` counts only cycles where a result was actually accepted.
- Range [[bins]] exist because you can't hit every value of a 32-bit signal: 2<sup>32</sup> samples at one per ms is about 49.7 days.
- The lab's `cg_req_resp_flow` uses four [[ready-valid|ready/valid]] bins: idle, ready, valid, fire.

> [!example]- Example: every construct in one file
> A small coverage module for the GCD coprocessor's ports. Each construct is labeled in the comments; the lines in **bold** in the table below are copied from the course page, the rest is my example in the same style.
>
> ```systemverilog
> module gcd_cov_example #(parameter W = 16) (
>   input logic         clk, reset,
>   input logic         operands_val, operands_rdy,
>   input logic [W-1:0] operands_bits_A, operands_bits_B,
>   input logic         result_val, result_rdy,
>   input logic [W-1:0] result_bits
> );
>
>   // COVERGROUP: the container + WHEN to sample (every edge, not in reset)
>   covergroup cg_example @(posedge clk iff (!reset));
>
>     // COVERPOINT on an expression, with one BIN per handshake state
>     cp_req: coverpoint {operands_val, operands_rdy} {
>       bins idle  = {2'b00};
>       bins ready = {2'b01};
>       bins valid = {2'b10};
>       bins fire  = {2'b11};
>     }
>
>     // COVERPOINT with its own IFF: only count A on an accepted request
>     cp_a: coverpoint operands_bits_A iff (operands_val && operands_rdy) {
>       illegal_bins zero = {0};        // ILLEGAL_BINS: seeing this is an error
>       bins one          = {1};
>       bins small        = {[2:9]};    // range bin
>       bins large        = {[10:$]};   // $ = largest value
>     }
>
>     cp_b: coverpoint operands_bits_B iff (operands_val && operands_rdy) {
>       ignore_bins zero = {0};         // IGNORE_BINS: not counted either way
>       bins one         = {1};
>       bins small       = {[2:9]};
>       bins large       = {[10:$]};
>     }
>
>     // CROSS: every (cp_a bin, cp_b bin) pair
>     x_ab: cross cp_a, cp_b;
>   endgroup
>
>   // a covergroup does nothing until you NEW() it
>   cg_example cg_example_i = new();
>
>   // COVER PROPERTY: did a stalled response ever get accepted a cycle later?
>   c_rsp_stall: cover property (@(posedge clk) disable iff (reset)
>     (result_val && !result_rdy) ##1 (result_val && result_rdy));
>
> endmodule
>
> // BIND: put it inside every gcd_coprocessor without touching the RTL
> bind gcd_coprocessor gcd_cov_example #(.W(W)) gcd_cov_example_i (.*);
> ```
>
> | Construct | In the example | What it counts | Course's own version |
> | --- | --- | --- | --- |
> | `covergroup` | `cg_example` | samples every `posedge clk` out of reset | **`covergroup cg_req_resp_flow @(posedge clk iff (!reset));`** |
> | `coverpoint` + `bins` | `cp_req` | 4 bins: idle, ready, valid, fire | `cg_req_resp_flow` uses the same four ready/valid bins |
> | `iff` on a [[coverpoint]] | `cp_a`, `cp_b` | only cycles where a request is accepted | **`cp_result: coverpoint result_bits iff (result_val && result_rdy) {`** |
> | range `bins` | `small`, `large` | 3 counted bins each (one, small, large) | **`bins low = {[2:9]};`** |
> | `illegal_bins` | `cp_a.zero` | not counted; sampling A = 0 reports an error | prose only on the course page |
> | `ignore_bins` | `cp_b.zero` | not counted; B = 0 is silently skipped | "`ignore_bins` marks values you do not care about." |
> | `cross` | `x_ab` | 3 × 3 = 9 pairs (illegal/ignored bins drop out) | **`x_flow: cross cp_request_flow, cp_response_flow;`** |
> | `new()` | `cg_example_i` | nothing is collected without it | **`cg_req_resp_flow cg_req_resp_flow_i = new();`** |
> | `cover property` | `c_rsp_stall` | hit once the sequence ever happens | **`c_btb_requests: cover property (@(posedge clk) disable iff (reset)`** |
> | `bind` | last line | — | **`bind gcd_coprocessor gcd_coprocessor_cov #(.W(W)) gcd_coprocessor_cov_i (`** |
>
> *Example code is mine, not from the course; `illegal_bins`/`ignore_bins`/`[10:$]` syntax and the `(.*)` port shortcut are standard SystemVerilog but not shown on the course page  *(unverified)*. The course's own `bind` lists each port by name instead of `(.*)`.*
>
> > [!warning] Trap
> > Check yourself: with the [[UVM (term)|UVM]] lab's default stimulus, would `c_rsp_stall` ever be hit? Look at the `c_stall` default in [[UVM]]. (Same idea as Q6.4.)

## Open your coverage file: `bind`

Coverage code lives in its own file, `src/gcd_coprocessor_cov.sv`. At the bottom, a `bind` statement puts an instance of the coverage module inside every `gcd_coprocessor` without editing the RTL:

```systemverilog
bind gcd_coprocessor gcd_coprocessor_cov #(.W(W)) gcd_coprocessor_cov_i (
  .clk, .reset,
  .operands_val, .operands_bits_A, .operands_bits_B, .operands_rdy,
  .result_val, .result_rdy, .result_bits
);
```

*Port list from the course page; exact formatting  *(unverified)*. Check the bottom of your `gcd_coprocessor_cov.sv`.*

Why: keeping verification out of the RTL stops one from biasing the other, and the coverage module sees every port as if it were wired in.

> [!info] Connects to
> Chisel/Chipyard: this is the same idea as attaching a monitor without touching the [[DUT]]. Chisel's own `assert`/`cover` statements lower to SystemVerilog [[assertion|assertions]] and cover properties, and newer Chisel can put verification-only logic in separate bound modules.  *(unverified)*

## Vacuous passes

An `assert property (a |-> b)` "passes" every cycle where `a` is false, even if `a` is never true. The report shows this as zero real successes. Pair important assertions with a `cover property` on the antecedent to prove it actually happens.

## Worked example: your Lab 3 divider

The `$clog2` bug made `width_counter == WIDTH` unreachable, so `done` never rose. Coverage would have shown it right away: `done` at 0% toggle, the branch that sets it never taken, and the FSM's transition into DONE missing.

---
**Builds on:** [[Testbenches]] · [[Divider & FSM style]]
**Leads to:** [[SystemVerilog Assertions (SVA)]] · [[Formal verification]]

**Terms:** [[bind]]
