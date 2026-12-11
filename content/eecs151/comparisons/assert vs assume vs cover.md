---
title: "assert vs assume vs cover"
type: comparison
tags:
  - type/comparison
  - part/verification
---
Click each side to reveal it.

> [!question]- assert
> "This property always holds." The tool tries to break it.

> [!question]- assume
> "Inputs obey this." Restricts what the tool may drive. An over-tight assume hides bugs; the lecture advised against leaning on it.

> [!question]- cover
> "This event can happen." Proves reachability, which catches over-constrained setups.
