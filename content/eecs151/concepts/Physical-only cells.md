---
title: "Physical-only cells"
type: concept
tags:
  - type/concept
  - part/asic-flow
aliases:
  - phycells
---
*Source: ASIC Lab 3 "Introduction to SkyWater 130nm"*

> [!abstract] Core idea
> Some cells have no logic function. They exist so the chip can be manufactured and powered correctly.

| Cell | Problem it solves |
| --- | --- |
| Antenna diode | drains charge collected on long wires during fabrication |
| Fill | keeps rows and power rails continuous across gaps |
| Decap | fill that also adds decoupling capacitance on the supply |
| Tie | provides constant 0/1 instead of wiring a gate input straight to a rail |
| Tap | connects wells to supply, prevents latch-up |

![[antenna.webp|340]]
*[[Antenna effect|Antenna]] effect. Mid-fabrication, a long wire touches only the gate and collects charge until the thin oxide breaks down. A diode or a jumper to a higher layer fixes it.*

In Lab 3, some physical cells are missing from the rows; restore them with a [[Hammer]] hook.

---
**Builds on:** [[Standard cells & SkyWater 130 nm]]
**Leads to:** [[Placement & routing]]
