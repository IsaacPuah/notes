---
title: "Pre-CTS vs post-CTS"
type: comparison
tags:
  - type/comparison
  - part/asic-flow
---
Click each side to reveal it.

> [!question]- pre-CTS
> Ideal clock. STA checks setup only; hold is meaningless without real clock arrival. Cells move freely.

> [!question]- post-CTS
> Real tree. Setup and hold fixed together, iteratively; fixing one can break the other.
