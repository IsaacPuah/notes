---
title: "Transaction level vs pin level"
type: comparison
tags:
  - type/comparison
  - part/verification
---
Click each side to reveal it.

"A main distinction in UVM is the **two ways** of describing what happens to a design."

> [!question]- transaction level
> "At the **transaction** level, we look at what operation happened as a whole."
>
> "There are no clocks, no signals, no timing, **only information.**"
>
> **Example:** "Compute the GCD of 35 and 7". "The result was 7".

> [!question]- pin level
> "At the **pin** level, we look at how the operation shows up on the wires, cycle by cycle."
>
> **Example:** a valid signal rises, the testbench waits for ready, the data is held steady, and so on.


*"Almost all of a UVM testbench works at the transaction level. Only the drivers and monitors, which are explained below, work at the pin level. Because of this split, we can reuse the same testbench pieces across different designs."*
