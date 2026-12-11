---
title: "Pipelining & hazards"
type: concept
tags:
  - type/concept
  - part/foundations
aliases:
  - pipeline
---
*Source: Lectures 10–11, Discussion 5*

> [!abstract] Core idea
> Pipeline registers cut the [[critical path]] so the clock can run faster; [[hazard|hazards]] are the cost.

| Hazard | Cause | Fix |
| --- | --- | --- |
| Structural | two instrs need one resource | add hardware |
| Data (RAW) | source not written yet | forward; else [[stall]] |
| Control | branch known late | predict, flush |

- X→D [[forwarding]] only helps if the producer is in X the same cycle the consumer is in D. A stalled instr re-reads operands every cycle.

> [!info] Connects to
> CS 152: capturing a forwarded value early needs per-operand ready bits, which is what reservation stations do.
