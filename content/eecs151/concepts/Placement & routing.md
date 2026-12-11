---
title: "Placement & routing"
type: concept
tags:
  - type/concept
  - part/asic-flow
aliases:
  - par
---
*Source: ASIC Lab 3 "Place and Route"*

> [!abstract] Core idea
> Turn the [[netlist]] into geometry: give each cell a spot that keeps wires short and routable, build the clock tree, then draw every wire and via, re-checking timing at each step.

1. Init: MMMC timing setup, [[LEF|LEFs]], netlist, power intent
2. [[floorplan|Floorplan]]: core, rows, power straps
3. Place cells + pre-CTS optimization (ideal clock, setup only)
4. [[Clock tree synthesis (term)|Clock tree synthesis]]
5. Post-CTS optimization (setup + hold)
6. Global route (topology), then detailed route (actual wires, vias)
7. Post-route optimization
8. [[Filler cell|Fillers]] / [[Decap cell|decaps]] in empty space → write [[GDS]]

> [!warning] Trap
> [[placement|Placement]] trades three things against each other: wire delay, timing violations, routing congestion. Packing cells tighter shortens wires but can make the design unroutable.

---
**Builds on:** [[Floorplanning]] · [[Synthesis]]
**Leads to:** [[Clock tree synthesis]] · ASIC Lab 3
