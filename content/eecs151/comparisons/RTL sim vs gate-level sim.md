---
title: "RTL sim vs gate-level sim"
type: comparison
tags:
  - type/comparison
  - part/asic-flow
---
Click each side to reveal it.

> [!question]- RTL sim
> Outputs change instantly. Flags `+notimingcheck`, `+delay_mode_zero`.

> [!question]- gate-level sim
> Netlist + SDF delays. Flags `+sdfverbose`, `-sdf max:...`, `+neg_tchk`, `-negdelay`. Config needs `level: "syn"` and `timing_annotated: true`.
