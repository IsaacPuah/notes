---
title: "ASIC Lab 4"
type: lab
tags:
  - type/lab
  - part/lab-notes
aliases:
  - lab4notes
---
*Source: ASIC Lab 4 "Coverage", "Design Verification with UVM"*

## Lab at a glance

> [!info] From the official lab
> Summarized from the [course's Lab 4 pages](https://eecs151.org/asic/lab4/overview/). Commands and file names are as the course gives them; the wording is mine. Graded questions are on the course pages and aren't answered here.

**Goal.** Stop judging designs by eyeballing waveforms: measure how much of the design the tests exercise, prove properties for every input, and check the layout against foundry rules. Four parts: [[Coverage]], [[UVM]], [[Formal verification|formal verification]], and signoff with IO cells.

### 1. Coverage

Copy `fifo.sv` and `gcd_coprocessor.sv` (Lab 2) and `divider.sv` and `divider_testbench.sv` (Lab 3) into `src/`. The `sim-rtl-*.yml` files already pass VCS `-cm line+cond+fsm+tgl+branch+assert`.

```bash
make sim-rtl SIM_RTL_CONF=sim-rtl-gcd-coprocessor.yml   # writes build/sim-rundir/gcd_coprocessor.vdb
urg -dir build/sim-rundir/gcd_coprocessor.vdb           # writes urgReport/
firefox urgReport/dashboard.html &
```

The report has dashboard, hierarchy, modlist and tests pages; click an instance for line-by-line detail. Do the same for the divider (`sim-rtl-divider.yml`, `divider.vdb`). If the FSM column shows `--`, VCS couldn't recognize your state machine: restyle it per the Lab 3 FSM style guide.

For [[functional coverage]], `src/gcd_coprocessor_cov.sv` is attached to the design with a [[bind]] statement; uncomment it in `input_files`, rerun, and the groups and asserts pages fill in. You finish its TODOs. High code coverage only shows nothing went unexercised, not that the design is correct; a [[Vacuous pass|vacuous pass]] means an assertion's trigger never fired.

### 2. UVM

A ready-made UVM testbench drives, checks and measures the GCD coprocessor. You trace one request through it, then write constrained-random tests until coverage hits the targets.

```bash
make sim-uvm                       # runs gcd_smoke_test
make sim-uvm UVM_TEST=<your_test>  # your tests go in src/uvm/gcd_student_tests.svh
```

### 3. Formal verification

Cadence Jasper proves properties of `src/gcd.sv` for every possible input from reset, instead of the inputs a testbench happens to try.

```bash
make fv-gcd-gui    # from an RDP session: runs fv/gcd/gcd.tcl and keeps Jasper open
make fv-gcd        # same proofs, no GUI
```

Properties live in `fv/gcd/gcd_props.sv`, bound to `gcd`. Keep the eight staff assertions on; you add three of your own about how the datapath registers update.

| Jasper result | Meaning |
| --- | --- |
| proven | holds for all inputs |
| cex | counterexample found; double-click for the waveform |
| undetermined | ran out of time or depth |
| covered | the scenario is reachable (good) |
| unreachable | it can't happen: check your assumptions |

assert = must always hold, assume = constrains the inputs, cover = must be reachable. Big designs blow up the state space and slow proofs down.

### 4. Signoff and IO cells

RTL checks say nothing about the layout. Signoff [[DRC]] checks geometry against the foundry's rules; [[LVS]] extracts a circuit from the layout and compares it with the post-route netlist. Innovus's own DRV checks use only a subset of the rules, so they won't match Pegasus one for one.

The IO ring around the core gives each pin ESD protection, level shifting, drive strength and a bond pad, on separate supplies: VDDIO/VSSIO (IO, usually 3.3 V), VDDA/VSSA (analog) and VCCD/VSSD (core, 1.8 V).

```bash
make drc            # ~10 min, mostly PAR; checks build/par-rundir/gcd_coprocessor.gds
make drc-summary    # reprint the summary without rerunning
```

Read the real result in `build/drc-rundir/gcd_coprocessor.drc_results`: Hammer reports the DRC step as passing whatever Pegasus found. The errors `IMPLF-24`, `TECHLIB-9155`, `TECHLIB-281` and `IMPSP-9099` in the log are expected. If PAR dies after about a minute with `find_regs_cells.json not found`, your datapath instance isn't named `GCDdpath0`: fix the `path` in `design-gcd-coprocessor.yml` (the real error is `IMPTCM-162`).

## My notes

### Commands

```bash
# Coverage (rerun urg after every sim)
make sim-rtl SIM_RTL_CONF=sim-rtl-gcd-coprocessor.yml
urg -dir build/sim-rundir/gcd_coprocessor.vdb
firefox urgReport/dashboard.html &

make sim-rtl SIM_RTL_CONF=sim-rtl-divider.yml
urg -dir build/sim-rundir/divider.vdb

# VCS coverage flags already in the sim-rtl yml (compile + run):
#   -cm line+cond+fsm+tgl+branch+assert   -cm_dir <name>.vdb

# UVM (runs gcd_smoke_test by default)
make sim-uvm
make sim-uvm UVM_TEST=gcd_equal_test
urg -dir build/sim-rundir/gcd_uvm.vdb
(cd build/sim-rundir && verdi -cov -covdir gcd_uvm.vdb -dbdir simv.daidir -nologo) &
```

### Setup gotchas

- Copy Lab 2's `fifo.sv`, `gcd_coprocessor.sv` and Lab 3's `divider.sv`, `divider_testbench.sv` into `src/` first. [[functional coverage|Functional coverage]] only appears after you uncomment the cov file in `input_files` of `sim-rtl-gcd-coprocessor.yml`.
- [[UVM (term)|UVM]] coverage is merged across every test run into `gcd_uvm.vdb`. For the final report, start from an empty database and rerun only the tests you're counting. Don't edit `gcd_coverage.svh`.
- `urg` writes `urgReport/` wherever you run it; for line detail go to modlist and click the instance.

---
**Leads to:** ASIC Lab 5
**Related:** [[Coverage]] · [[UVM]] · [[Formal verification]]

## Concepts from this lab
- [[Coverage]]
- [[UVM]]
- [[Formal verification]]
