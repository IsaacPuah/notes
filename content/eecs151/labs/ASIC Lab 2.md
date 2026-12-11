---
title: "ASIC Lab 2"
type: lab
tags:
  - type/lab
  - part/lab-notes
aliases:
  - lab2notes
---
*Source: ASIC Lab 2 "Synthesis", "Gate-Level Simulation"*

## Commands

```bash
# Gate-level sim of the synthesized FIR
make sim-rtl SIM_RTL_CONF=sim-gl-syn-fir.yml
```

| File | What |
| --- | --- |
| `syn-rundir/reports/final_time_ss_100C_1v60.setup_view.rpt` | synthesis timing |

## Gotchas

- Don't edit provided lab configs to work around a GLS problem; confirm the [[SDF]] actually failed to annotate first.

---
**Related:** [[Synthesis]] · [[Post-synthesis- gate-level simulation]]

## Concepts from this lab
- [[Testbenches]]
- [[Synthesis]]
- [[Post-synthesis- gate-level simulation]]
- [[Design flow overview]]
