---
title: "Post-synthesis- gate-level simulation"
type: concept
tags:
  - type/concept
  - part/asic-flow
aliases:
  - postsyn
---
*Source: ASIC Lab 2 "Gate-Level Simulation"*

> [!abstract] Core idea
> Simulate the synthesized [[netlist]] with real cell delays to catch what zero-delay RTL sim hides: clk-to-q, path delays, timing violations.

![[RTL sim vs gate-level sim]]

- [[SDF]] entries are `min:typ:max`, ps by default. Lab example: a CLKINVX2 at 157 ps vs 128 ps depending on edge direction.

---
**Leads to:** [[Dot product & its PAR]]

**Terms:** [[gate-level simulation]]
