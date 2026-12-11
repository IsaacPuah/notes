---
title: "Boolean algebra & K-maps"
type: concept
tags:
  - type/concept
  - part/foundations
  - status/confused
aliases:
  - boolean
---
*Source: Lecture 8, Discussion 4*

- Gray order 00 01 11 10; edges wrap. Groups of 1, 2, 4, 8; as large and as few as possible.
- [[SOP]]: group 1s. [[POS]]: group 0s; each group is an OR of complemented-by-position literals.
- De Morgan: `~(ab) = ~a + ~b`. Distribute both ways: `a(b+c)=ab+ac`, `a+bc=(a+b)(a+c)`.
- SOP → NAND-NAND; POS → NOR-NOR. Bubble pushing swaps AND↔OR.

> [!failure] ⚠ Tripped me up
> Distributing a sum as if it were a product (`ĀC + ABC̄` is not `ĀC·(A+B+C̄)`), and missing wraparound groups in POS maps.

---
**Leads to:** [[Synthesis]] · [[Formal verification]]

**Terms:** [[K-map]]
