---
title: "Immediate vs concurrent assertions"
type: comparison
tags:
  - type/comparison
  - part/verification
---
Click each side to reveal it.

> [!question]- immediate assert(...)
> Procedural; checked once when execution reaches it (like an `if`).

> [!question]- concurrent assert property
> Clocked; sampled on every `@(posedge clk)`, can span cycles with `##`, `|->`, `|=>`.
