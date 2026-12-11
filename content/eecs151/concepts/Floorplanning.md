---
title: "Floorplanning"
type: concept
tags:
  - type/concept
  - part/asic-flow
aliases:
  - floorplan
---
*Source: ASIC Lab 3 "Place and Route"*

> [!abstract] Core idea
> Decide the die size, where the IO ring and core go, where macros sit, and lay down standard-cell rows and power before placing anything.

![[die.webp|320]]
*Die = IO ring (pads) + channel + core. Macros (RAM, PLL) sit in the core.*

![[rows.webp|280]]
*Core area is tiled with standard-cell rows of fixed height.*

- **Hard** constraints: exact macro locations. **Soft**: guidance for modules, may move during optimization.
- Coordinates: origin lower-left, x right, y up, in µm. Macro positions should sit on multiples of the 2.72 µm site height.

---
**Leads to:** [[Placement & routing]] · [[SRAM & hard macros]]
