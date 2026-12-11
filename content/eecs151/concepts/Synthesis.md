---
title: "Synthesis"
type: concept
tags:
  - type/concept
  - part/asic-flow
  - status/unverified
  - status/confused
aliases:
  - synthesis
---
*Source: ASIC Lab 2 "Synthesis"*

> [!abstract] Core idea
> [[Synthesis (term)|Synthesis]] turns RTL into a [[netlist]] of [[standard cell|standard cells]] from the [[PDK]] while meeting the clock constraint.

1. Parse & elaborate (check errors, unroll `generate`)
2. Generic synthesis → technology-agnostic gates (`syn_generic`)
3. Technology mapping → PDK cells (`syn_map`)
4. Optimization (area, power, timing)
5. Outputs: netlist, `.sdc`, `.sdf` (`write_outputs`)

```yaml
vlsi.inputs.clocks: [{name: "clk", period: "20ns", uncertainty: "0.1ns"}]
```

> [!tip] Formula
> [[slack]] = required time − arrival time

Negative slack = violation. From one run, f<sub>max</sub> ≈ 1 / (T<sub>clk</sub> − slack) is a first estimate only; [[Genus]] re-optimizes when you tighten the period.  *(unverified)*

> [!failure] ⚠ Tripped me up
> Slack vs [[clock uncertainty]]: uncertainty is margin *you* subtract from the period up front; slack is what's left over after the tool's arrival time.

> [!failure] ⚠ Tripped me up
> `read_hdl` (parse files) vs `elaborate` (build the hierarchy, resolve parameters, unroll generates) are separate steps.

> [!failure] ⚠ Tripped me up
> Total vs per-instance leakage in `final_*` reports: read the column header before comparing.

> [!warning] Trap
> Dead logic gets removed. If 4-bit and 32-bit designs show the same slack and few cells, check that outputs are actually reachable.

---
**Builds on:** [[Flip-flop timing]]
**Leads to:** [[Post-synthesis- gate-level simulation]] · [[Placement & routing]]
