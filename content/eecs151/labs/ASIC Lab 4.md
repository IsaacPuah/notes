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

## Commands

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

## Setup gotchas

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
