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

## Lab at a glance

> [!info] From the official lab
> Summarized from the [course's Lab 2 pages](https://eecs151.org/asic/lab2/overview/). Commands and file names are as the course gives them; the wording is mine. Graded questions are on the course pages and aren't answered here.

**Goal.** Verify a design in simulation, synthesize it to standard cells, and simulate the synthesized netlist with real gate delays. Tools: Synopsys VCS and Verdi for simulation, Cadence Genus for [[Synthesis|synthesis]], all driven through [[Hammer]] on the SkyWater 130 nm PDK.

### Hammer config files

| File | Holds | Do you edit it? |
| --- | --- | --- |
| `inst-env.yml` | where the tools live on the lab machines | no |
| `sky130.yml` | technology (PDK) settings | no |
| `design-*.yml` | synthesis inputs: top module, sources, clock period | yes |
| `sim-rtl-*.yml`, `sim-gl-syn-*.yml` | simulation inputs: testbench, sources, delays | yes |

Before starting, `hammer-vlsi -h` should print a usage message. If it says "bad interpreter", delete `~/venv_151`, source the course bashrc again and retry.

### 1. RTL simulation (FIR filter)

The FIR computes y[n] = x[n] + 4x[n−1] + 16x[n−2] + 4x[n−3] + x[n−4] on a 4-bit signed input.

```bash
make sim-rtl                         # unit tests + waveform at build/sim-rundir/novas.fsdb
cd build/sim-rundir && verdi -ssf novas.fsdb
```

To use another testbench, change `input_files` and `tb_name` in `sim-rtl-fir.yml`. Debug in this order: read the RTL for an obvious bug, then the waveform.

### 2. GCD and the coprocessor

The provided `gcd` is a controller FSM (`gcd_control`, which runs the [[ready-valid]] handshake and the mux selects) plus a datapath (`gcd_datapath`, subtract and compare). It takes a data-dependent number of cycles, which is why it needs a handshake at all.

You write:
- `src/fifo.sv`: a parameterized FIFO, depth a power of two, read and write pointers that wrap, and a `full` register to tell "full" from "empty" when the pointers are equal.
- `src/gcd_coprocessor.sv`: structural only, one datapath, one controller, a request FIFO and a response FIFO, holding up to 4 outstanding requests. Pass `W` down to the submodules.

```bash
make sim-rtl SIM_RTL_CONF=sim-rtl-gcd.yml
make sim-rtl SIM_RTL_CONF=sim-rtl-gcd-coprocessor.yml
```

### 3. Synthesis

```bash
make clean
make buildfile DESIGN_CONF=design-gcd-coprocessor.yml     # first run builds a slow tech cache in build/
make syn DESIGN_CONF=design-gcd-coprocessor.yml
make redo-syn HAMMER_EXTRA_ARGS="--stop_after_step <step>"
```

Hammer turns the YAML into a Genus script at `build/syn-rundir/syn.tcl`, running `init_environment → syn_generic → syn_map → add_tieoffs → write_regs → generate_reports → write_outputs`. The clock is set in the design YAML (20 ns, 0.1 ns uncertainty by default); a tighter period makes Genus pick faster, larger, higher-power cells.

| Output (`build/syn-rundir/`) | Use |
| --- | --- |
| `<top>.mapped.v` | the netlist of PDK cells |
| `<top>.mapped.sdf` | cell and wire delays for gate-level sim |
| `reports/final_gates.rpt` | count of each cell type |
| `reports/final_area.rpt` | area by module |
| `reports/final_time_ss_100C_1v60.setup_view.rpt` | setup timing at the slow corner |

Minimum clock period = clock period − critical-path [[slack]].

### 4. Gate-level simulation

```bash
make sim-rtl SIM_RTL_CONF=sim-gl-syn-fir.yml                               # FIR, provided netlist + SDF
make sim-gl-syn DESIGN_CONF=design-gcd.yml SIM_GL_SYN_CONF=sim-gl-syn-gcd.yml  # your GCD
```

RTL simulation treats gates as instant; [[gate-level simulation]] back-annotates [[SDF]] delays, so outputs move a clk-to-q after the edge. SDF gives min:typ:max and the lab uses max. A setup problem goes away with a slower clock; a hold problem doesn't, because it doesn't depend on the period.

## My notes

### Commands

```bash
# Gate-level sim of the synthesized FIR
make sim-rtl SIM_RTL_CONF=sim-gl-syn-fir.yml
```

| File | What |
| --- | --- |
| `syn-rundir/reports/final_time_ss_100C_1v60.setup_view.rpt` | synthesis timing |

### Gotchas

- Don't edit provided lab configs to work around a GLS problem; confirm the [[SDF]] actually failed to annotate first.

---
**Related:** [[Synthesis]] · [[Post-synthesis- gate-level simulation]]

## Concepts from this lab
- [[Testbenches]]
- [[Synthesis]]
- [[Post-synthesis- gate-level simulation]]
- [[Design flow overview]]
