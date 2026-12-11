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

## Lab at a glance

> [!info] From the official lab
> Summarized from the [course's Lab 3 pages](https://eecs151.org/asic/lab3/overview/). Commands and file names are as the course gives them; the wording is mine. Graded questions are on the course pages and aren't answered here.

**Goal.** Learn [[Placement & routing|place and route]]: turning a synthesized netlist into a physical layout with placed cells and macros, power and clock networks, and routed wires. Five parts: a divider, the Sky130 background, PAR of the Lab 2 GCD coprocessor, a dot-product unit with an SRAM, and PAR of that unit.

This lab's skeleton needs `git pull skeleton main --allow-unrelated-histories`.

### 1. Divider

A parameterized unsigned non-restoring divider ([[Divider & FSM style]]): `start` begins a division next cycle, `dividend` and `divisor` are registered while `start` is high, and `done` marks a valid result. No divide-by-zero handling.

```bash
make sim-rtl SIM_RTL_CONF=sim-rtl-divider.yml
make syn DESIGN_CONF=design-divider.yml OBJ_DIR=build-divider   # reports in build-divider/syn-rundir/reports
```

Synthesize at 4 and 32 bits, renaming `reports` to `report_4-bit` and `report_32-bit` so the second run doesn't overwrite the first.

### 2. What the process gives you

- The [[PDK]] is process data, primitives and DRC/LVS decks; the [[standard cell|standard cells]] may come separately.
- Every cell has four views: Verilog (simulation), [[Liberty]] `.lib` (timing, area, power), [[LEF]] (outline, pins, blockages, for PAR) and [[GDS]] (full geometry).
- The same function comes in several [[drive strength|drive strengths]]; PAR swaps between them.
- Cells share one height and abut in rows, sharing power rails. In this process metal 1 prefers horizontal routes and metal 2 vertical.
- [[Physical-only cells]] do no logic: antenna diodes, fill, decap, tie-high/low and well taps.

### 3. The PAR flow

Floorplan (die area, IO ring, core rows, power straps; hard constraints like fixed macros, soft ones like module regions) → place → pre-CTS optimization (ideal clock, setup only) → [[Clock tree synthesis|clock tree synthesis]] (buffer the clock to control [[skew]] and [[insertion delay]]) → post-CTS optimization (setup and hold together) → global then detailed routing → post-route optimization → fillers and decaps → GDS for [[DRC]] and [[LVS]]. If timing still fails after post-CTS optimization, fix that before going on.

### 4. Run it on the GCD coprocessor

Copy `gcd_coprocessor.sv`, `gcd_datapath.sv`, `gcd_control.sv`, `fifo.sv` and `gcd_coprocessor_testbench.sv` from Lab 2 into `src/` (not `EECS151.sv`). The placement constraint `gcd_coprocessor/GCDdpath0` in `design-gcd-coprocessor.yml` must match your datapath instance name.

```bash
make sim-rtl    SIM_RTL_CONF=sim-rtl-gcd-coprocessor.yml OBJ_DIR=build-gcd
make syn        DESIGN_CONF=design-gcd-coprocessor.yml  OBJ_DIR=build-gcd   # must meet timing first
make syn-to-par DESIGN_CONF=design-gcd-coprocessor.yml  OBJ_DIR=build-gcd
make par        DESIGN_CONF=design-gcd-coprocessor.yml  OBJ_DIR=build-gcd
```

In `build-gcd/par-rundir/`: `par.tcl` is the Innovus script Hammer generated, and `timingReports/` holds the pre- and post-CTS reports. Post-CTS violations under 1 ps are tolerable next to the 100 ps clock uncertainty, but look at them. Open the layout with `./generated-scripts/open_chip` (needs RDP); Clock → CCOpt Clock Tree Debugger shows the tree, Timing → Debug Timing the critical path.

### 5. SRAM as a hard macro

The PDK has no SRAMs, so the course uses SRAM22's `sram22_64x32m4w8`: 64 words × 32 bits, single port, synchronous read and write ([[SRAM & hard macros]]).

| Pin | Use |
| --- | --- |
| `ce` | tie to `1'b1` |
| `rstb` | `~reset` |
| `we`, `wmask[3:0]` | write enable and per-byte write mask |
| `addr[5:0]`, `din[31:0]`, `dout[31:0]` | address and data |

`make srams` generates the views (recorded in `build/sram_generator-output.json`). Never list the behavioral SRAM model as a synthesis source, or Genus builds the memory out of flip-flops. Because reads are synchronous, `dout` arrives a cycle late, so it can't replace the Lab 2 FIFO's combinational read directly.

### 6. Dot product

`src/dot_product.sv` takes vectors `a` and `b` element by element over [[ready-valid]] (up to 32 elements, `len` given), stores them in one SRAM (`a[i]` at address `i`, `b[i]` at `32+i`), then computes and returns the dot product. Use an FSM and include two [[SystemVerilog Assertions (SVA)|SVAs]].

```bash
make srams && make sim-rtl && make sim-gl-syn
cd build/sim-rundir && verdi -dbdir simv.daidir/ -ssf novas.fsdb
```

If post-synthesis tests fail, look for inferred latches: search `build/syn-rundir/genus.log` for `latch` or `constant`.

### 7. Dot product PAR

```bash
make par            # reruns synthesis if needed
make sim-gl-par     # set CLOCK_PERIOD in sim-gl-par.yml to match
make redo-par HAMMER_EXTRA_ARGS='-p build/sram_generator-output.json -p design.yml'
```

`design.yml` sets the die area, placement constraints (including a `hardmacro` entry for the SRAM) and `dot.clockPeriod`. An `IMPSP-157` warning in `build/par-rundir/innovus.log*` means the SRAM was left unplaced. Rows sit on a 2.72 µm grid, so macro positions should line up with it. Max frequency in MHz = 1000 / period in ns. See also [[Dot product & its PAR]] and [[Floorplanning]].

## My notes

### Innovus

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

### Commands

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

### Gotchas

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
