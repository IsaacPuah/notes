---
title: "Setup vs hold"
type: comparison
tags:
  - type/comparison
  - part/foundations
---
Click each side to reveal it.

> [!question]- setup
> Checks the **longest** path against the **next** edge. Depends on T<sub>clk</sub>.
>
> Fix: slow the clock, shorten logic, pipeline.

> [!question]- hold
> Checks the **shortest** path against the **same** edge. Independent of T<sub>clk</sub>.
>
> Fix: add delay (buffers). Slowing the clock does nothing.


*Shared: both become real (not ideal) once the clock tree exists; see CTS.*
