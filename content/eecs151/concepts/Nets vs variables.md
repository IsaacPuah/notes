---
title: "Nets vs variables"
type: concept
tags:
  - type/concept
  - part/foundations
aliases:
  - nets
---
*Source: Lecture 4, Discussion 3*

> [!abstract] Core idea
> A net models a physical wire (can have several drivers); a variable holds a value assigned procedurally. The keyword does not decide whether you get a [[flip-flop]].

|  | Net | Variable |
| --- | --- | --- |
| Represents | physical wire | storage / variable |
| Driven by | `assign` | procedural or `assign` |
| Multi-driver | yes | no |
| Keyword | `wire` | `logic` (SV), `reg` (Verilog) |

> [!warning] Trap
> `logic` ≠ flip-flop. The block driving it decides.

---
**Leads to:** [[Always blocks & assignment]]
