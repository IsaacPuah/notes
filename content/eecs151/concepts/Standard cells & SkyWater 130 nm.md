---
title: "Standard cells & SkyWater 130 nm"
type: concept
tags:
  - type/concept
  - part/asic-flow
  - status/unverified
aliases:
  - stdcells
---
*Source: ASIC Lab 3 "Introduction to SkyWater 130nm"*

> [!abstract] Core idea
> A [[standard cell]] is a pre-drawn gate with a fixed height and power rails at top and bottom, so cells snap into rows like bricks. [[Synthesis (term)|Synthesis]] picks them; PAR places them.

The [[PDK]] bundles process data, primitives, and [[DRC]]/LVS decks. Each cell ships in four views:

| View | Used by | Holds |
| --- | --- | --- |
| Verilog | synthesis, GLS | ports + behavior |
| [[Liberty]] `.lib` | synthesis, STA | timing, area, power |
| LEF | PAR | outline, pin shapes, routing layers, obstructions |
| GDS | final layout | full geometry |

![[and_sch.webp|700]]
*AND2X1: a NAND (series [[NMOS]] sized W<sub>n</sub>×2) followed by an inverter. Course figure.*

![[and_lay.webp|260]]
*sky130 AND2X1 layout. VDD rail top, VSS bottom; pins A, B, Y on local metal.*

![[inv_views.webp|500]]
*One cell, three views: symbol (`sky130_fd_sc_hd__inv_1`), schematic, layout.*

![[drive.webp|560]]
*[[drive strength|Drive strength]]: INVx2 has 2× wider transistors, takes more width, drives bigger loads faster.*

- Name suffix = drive strength (`_1`, `_2` …). Bigger = faster into a large load, more area and input capacitance.
- `sky130_fd_sc_hd`: foundry (fd), standard cell (sc), high density (hd).  *(unverified)*
- Metal stack: local interconnect, then met1 (prefers horizontal), met2 (prefers vertical), and up. Higher layers have lower R; see [[CMOS process#The metal stack why power and clock go up high|why power and clock go up high]].

![[rowplace.webp|760]]
*Cells abut in rows. Alternate rows flip so neighbors share a rail (VDD / GND / VDD). [[Filler cell|Filler]] closes gaps.*

> [!info] Connects to
> Lecture 2–3 Dennard table: "drive strength" is the W in I ∝ W. Chipyard: [[Hammer]] reads these same `.lib`/LEF views from the tech plugin.

---
**Builds on:** [[Moore & Dennard scaling]] · [[Synthesis]]
**Leads to:** [[Physical-only cells]] · [[Floorplanning]]
