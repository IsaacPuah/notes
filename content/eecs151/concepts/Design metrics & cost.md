---
title: "Design metrics & cost"
type: concept
tags:
  - type/concept
  - part/foundations
aliases:
  - metrics
---
*Source: Lectures 1–3*

> [!abstract] Core idea
> Every design is a trade between performance, power/energy and cost, and the right platform (ASIC vs FPGA) depends on volume.

| Term | Meaning |
| --- | --- |
| Throughput | work per time (TFLOPS, ops/s) |
| Latency | time for one op, input → output |
| Power | energy/time → sets **cooling**, heat sink, supply |
| Energy | per op/task → sets **battery life** |
| NRE | one-time: design, verification, masks |
| Recurring | per unit: processed wafer, die, package, test |

> [!tip] Formula
> Total cost = [[NRE]] + (recurring/unit) × volume

- ASIC: high NRE, low per-unit → wins at high volume. FPGA: ~no NRE, high per-unit → wins at low volume.
- [[Pareto-optimal]]: no other design is better in every metric at once.
- f<sub>max</sub> is set by the critical (longest) path.

---
**Leads to:** [[Flip-flop timing]] · [[FPGA basics]] · [[Design flow overview]]
