---
title: "Blocking vs nonblocking"
type: comparison
tags:
  - type/comparison
  - part/foundations
---
Click each side to reveal it.

> [!question]- blocking =
> Evaluates and updates immediately, in order. Later lines see the new value.
>
> Use in `always_comb`. `b = a; c = b;` makes c = a in the same step (one FF if clocked).

> [!question]- nonblocking <=
> All RHS sampled first, all LHS updated together at the end of the time step.
>
> Use in `always_ff`. `b <= a; c <= b;` gives a 2-stage shift register.


*Shared: both assign to variables inside procedural blocks; never use `assign` inside `always`.*
