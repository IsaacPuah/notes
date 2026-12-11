---
title: "X vs Z"
type: comparison
tags:
  - type/comparison
  - part/lab-notes
---
Click each side to reveal it.

SystemVerilog `logic` has four values: 0, 1, and two that aren't a logic level.

> [!question]- X · unknown
> **The simulator can't tell** whether the value is 0 or 1. It's a simulation abstraction. Real silicon is always some voltage, but X marks a spot where it could be either.
>
> Comes from: a flop with no reset before its first load; two drivers fighting (0 vs 1); a Z read by a gate input; X propagating through logic; an out-of-range array index.
>
> **Example:** `logic [11:0] q;` with no reset reads `12'hxxx` until it is written.

> [!question]- Z · undriven
> **No driver is connected.** This is a real physical state (high impedance), and it is what a released tri-state driver outputs.
>
> Comes from: `OE_N=1` on the GPIO driver; `assign y = en ? d : 1'bz;` with `en=0`; an input port left unconnected.
>
> **Example:** the pad in input mode, before the external chip drives it.


*Z is harmless on a wire that another driver controls. Once a **gate reads** a Z, the gate's output is X, because a floating input could look like either value.*
