---
title: "Code vs functional coverage"
type: comparison
tags:
  - type/comparison
  - part/verification
---
Click each side to reveal it.

> [!question]- code coverage
> Collected **automatically** by the simulator (VCS) from your RTL. Measures the **implementation**: did each line, branch, and bit get exercised?
>
> 100% code coverage does **not** mean the design is correct. A feature you forgot to write has no lines, so it can never show up as uncovered.

> [!question]- functional coverage
> Written **by you** (covergroups, coverpoints, cover properties). Measures the **intent**: did each feature and scenario from the spec happen?
>
> A missing feature shows up as a 0% coverpoint.


*Shared: both are stored in the same `.vdb` database and viewed in the same `urg` report.*
