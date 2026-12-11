---
title: "Clock tree synthesis"
type: concept
tags:
  - type/concept
  - part/asic-flow
  - status/unverified
aliases:
  - cts
---
*Source: ASIC Lab 3 "Clock Tree Synthesis"*

> [!abstract] Core idea
> [[Synthesis (term)|Synthesis]] pretends the clock reaches every flop at once. [[Clock tree synthesis (term)|CTS]] builds a real buffer tree and tries to make arrival times nearly equal.

| Term | Course definition |
| --- | --- |
| Insertion delay | delay from the clock root to the leaves |
| Skew | difference in insertion delay between leaves |
| Root / trunk / branch / leaf | clock pin / chain of buffers / buffer driving many loads / cluster of flops |

![[Pre-CTS vs post-CTS]]

[[skew|Skew]] in the [[Setup time|setup]] check: if the capture flop's clock arrives later, it effectively lengthens the period for that path; for [[Hold time|hold]] it does the opposite.  *(unverified)*

---
**Builds on:** [[Flip-flop timing]]
**Leads to:** [[Dot product & its PAR]]
