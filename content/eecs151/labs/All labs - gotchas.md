---
title: "All labs - gotchas"
type: lab
tags:
  - type/lab
  - part/lab-notes
  - status/unverified
aliases:
  - gotchas
---
*Source: Collected across labs; source lab not recorded*

- Double driver errors: never assign a [[DUT]] output from the [[testbench]].
- Size every constant inside a concatenation (`1'b0`, not `0`). An unsized literal is 32 bits and silently widens the result.
- Check time units before writing up timing. At the sky130 scale, clock periods are around 10 ns, so a reported "11" is 11 ns (≈ 90.9 MHz). 11 ps would be about 91 GHz. F<sub>max</sub> = 1/T<sub>min</sub>. Confirm the units in the report header.  *(unverified)*
- [[Innovus]] 23 uses the **Stylus** console (prompt `@innovus N>`, in the terminal that ran `open_chip`): query with `get_db`. The old `dbGet` gives "invalid command name." Wrap names that contain `[ ]` in braces: `{pin:frame/gpio[3]/IN}`.
- GUI tools (Verdi, Innovus, [[DRC]] viewer) need a desktop. The VS Code SSH terminal has none. Use the course's RDP site, [instrdp.eecs.berkeley.edu](https://instrdp.eecs.berkeley.edu/#/): log in with CalNet, pick the **same eda machine** your files are on, then log in with your instructional account. (from the course "Logging In" page)
- Waveforms (Lab 5): open the FSDB with `cd build/sim-rundir && verdi -ssf chip.vcd.fsdb &` from the RDP desktop.  *(unverified)* The fallback is to download `chip.vcd` and view it locally.
- Git on eda machines: use SSH remotes (`git@github.com:EECS-151/...`).
