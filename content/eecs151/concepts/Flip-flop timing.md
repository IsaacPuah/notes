---
title: "Flip-flop timing"
type: concept
tags:
  - type/concept
  - part/foundations
  - status/unverified
aliases:
  - fftiming
---
*Source: Lecture 6, Discussion 3*

> [!abstract] Core idea
> A register path works only if data arrives early enough for the next edge ([[Setup time|setup]]) and doesn't change too soon after the current edge ([[Hold time|hold]]).

| Param | Definition |
| --- | --- |
| t<sub>setup</sub> | D stable **before** rising edge |
| t<sub>hold</sub> | D stable **after** rising edge |
| t<sub>clk2q</sub> | edge → new Q appears |

> [!tip] Formula
> Setup: T<sub>clk</sub> ≥ t<sub>clk2q</sub> + t<sub>logic,max</sub> + t<sub>setup</sub>

> [!tip] Formula
> Hold: t<sub>clk2q</sub> + t<sub>logic,min</sub> ≥ t<sub>hold</sub>  *(unverified)*

Disc 3: T=1.0, [[clk2q]]=0.3, AND=0.35, OR=0.3 → 1.0 − 0.95 = 0.05 < t<sub>setup</sub> = 0.2, so setup fails.

![[Setup vs hold]]

---
**Leads to:** [[Synthesis]] · [[Clock tree synthesis]] · [[Pipelining & hazards]]
