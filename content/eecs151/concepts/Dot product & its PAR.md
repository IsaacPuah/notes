---
title: "Dot product & its PAR"
type: concept
tags:
  - type/concept
  - part/asic-flow
aliases:
  - dotprod
---
*Source: ASIC Lab 3 "Dot product", "Dot Product Place and Route"*

> [!abstract] Core idea
> A ready-valid accelerator that loads two vectors into one SRAM, then multiplies and accumulates. Its [[critical path]] runs through the SRAM, so where you place the macro sets the clock.

- Up to 32 elements (`len` input); both vectors may arrive the same cycle.
- One SRAM only: `a[i]` at address `i` (0–31), `b[i]` at 32–63.
- All elements stored before computing. Include two SVAs.
- Critical path: SRAM clock pin → multiplier → `sum` register.

## Always constrain hard macros

```yaml
- path: "<top_module>/<instance_path>"
  type: hardmacro
  x: 40.8
  y: 952.0
  width: 360.32
  height: 191
  orientation: r180
  top_layer: met3
```

[[Innovus]] usually can't auto-place SRAMs legally.

| Q | Task |
| --- | --- |
| 6 | restore missing physical-only cells with a Hammer hook |
| 7 | add SRAM placement constraint; confirm it's placed there |
| 8 | move SRAM + shrink die ~50%, cut critical path, zero DRCs |
| 9 | compare critical paths: synthesis vs post-CTS vs post-route |
| 10 | verify at min period, cycle counts, SRAM power hookup |

> [!info] Connects to
> FPGA Lab 4 ready-valid and FIFOs; Chipyard RoCC accelerators expose the same Decoupled interface.

---
**Builds on:** [[SRAM & hard macros]] · [[SystemVerilog Assertions (SVA)]] · [[Floorplanning]]
