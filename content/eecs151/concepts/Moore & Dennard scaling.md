---
title: "Moore & Dennard scaling"
type: concept
tags:
  - type/concept
  - part/foundations
aliases:
  - scaling
---
*Source: Lectures 1–3*

> [!abstract] Core idea
> Shrinking dimensions by 1/κ used to make transistors faster and cheaper at constant power density; that stopped when voltage stopped scaling.

| Quantity | Scale | Why |
| --- | --- | --- |
| L, W, t<sub>ox</sub>, V, I | 1/κ | given |
| Area/device | 1/κ² | L·W |
| C | 1/κ | εWL/t<sub>ox</sub> |
| Delay | 1/κ | CV/I |
| f | κ | 1/delay |
| Power/device | 1/κ² | V·I |
| Power density | 1 | (1/κ²)/(1/κ²) |

> [!warning] Trap
> Derive each row from C, V, I, f rather than memorizing the table.

---
**Leads to:** [[Standard cells & SkyWater 130 nm]]

**Terms:** [[Dennard scaling]]
