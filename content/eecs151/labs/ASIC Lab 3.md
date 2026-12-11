---
title: "ASIC Lab 3"
type: lab
tags:
  - type/lab
  - part/lab-notes
aliases:
  - lab3notes
---
*Source: ASIC Lab 3 "Innovus", "Running the flow", "Build Your Divider", "Place and Route", "Dot product"*

## Innovus

| View | Shows |
| --- | --- |
| Floorplan | modules as pink rectangles sized by area |
| Amoeba | core only; modules as selectable blobs, can expand hierarchy |
| Physical | cells, metal layers, straps, blockages |

- View buttons: top right. Right panel: V = visible, S = selectable per layer/net type. Metal layers only show in Physical view.
- Open: `cd build-gcd/par-rundir && ./generated-scripts/open_chip`; press **f** to fit.

| Command | Step |
| --- | --- |
| `read_mmmc` | timing modes/corners |
| `read_physical` | LEFs |
| `read_netlist` | netlist |
| `init_design` | before floorplan |
| `place_opt_design` | place + pre-CTS opt |
| `ccopt_design` | CTS |
| `route_design` | routing |
| `add_fillers` | filler cells |

## Commands

```bash
# Divider
make sim-rtl SIM_RTL_CONF=sim-rtl-divider.yml
make syn DESIGN_CONF=design-divider.yml OBJ_DIR=build-divider

# GCD coprocessor through PAR
make sim-rtl    SIM_RTL_CONF=sim-rtl-gcd-coprocessor.yml OBJ_DIR=build-gcd
make syn        DESIGN_CONF=design-gcd-coprocessor.yml  OBJ_DIR=build-gcd
make syn-to-par DESIGN_CONF=design-gcd-coprocessor.yml  OBJ_DIR=build-gcd
make par        DESIGN_CONF=design-gcd-coprocessor.yml  OBJ_DIR=build-gcd

# Dot product
make srams
make par
make redo-par HAMMER_EXTRA_ARGS='-p build/sram_generator-output.json -p design.yml'
make sim-gl-par
```

| File | What |
| --- | --- |
| `par-rundir/par.tcl` | Innovus script Hammer generated |
| `timingReports/*_preCTS_all.tarpt.gz` | pre-CTS timing |
| `timingReports/*_postCTS_all.tarpt.gz` | post-CTS timing |

## Gotchas

- Copy Lab 2 GCD files into `src/`; instance names in the [[placement]] constraints (e.g. `GCDdpath0`) must match your RTL.
- Pass RTL sim and meet timing after [[Synthesis (term)|synthesis]] before running PAR.
- Post-CTS violations under 1 ps are acceptable (100 ps [[clock uncertainty]] margin).
- Same [[slack]] and suspiciously few cells at different widths → dead logic got optimized out.

*Figures not reproduced here (flow diagram, metal stack, divider block diagram, [[Innovus]] screenshots, [[Clock tree synthesis (term)|CTS]] debugger): see the [Lab 3 pages](https://eecs151.org/asic/lab3/overview/).*

---
**Related:** [[Divider & FSM style]] · [[Floorplanning]] · [[Placement & routing]] · [[Clock tree synthesis]] · [[SRAM & hard macros]] · [[Dot product & its PAR]]

## Concepts from this lab
- [[Divider & FSM style]]
- [[Standard cells & SkyWater 130 nm]]
- [[Physical-only cells]]
- [[Floorplanning]]
- [[Placement & routing]]
- [[Clock tree synthesis]]
- [[SRAM & hard macros]]
- [[Dot product & its PAR]]
