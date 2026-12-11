---
title: "SRAM & hard macros"
type: concept
tags:
  - type/concept
  - part/asic-flow
  - status/unverified
aliases:
  - sram
---
*Source: ASIC Lab 3 "SRAM and Hard Macros"*

> [!abstract] Core idea
> An SRAM comes as a [[hard macro]]: a finished block with fixed size and pins that the tool places as one piece but never changes inside.

![[Soft vs hard macro]]

## sram22_64x32m4w8

| Field | Meaning |
| --- | --- |
| 64x32 | 64 words × 32 bits |
| m4 | column mux ratio 4 |
| w8 | write granularity 8 bits (byte mask) |
| port | single-port 1RW, synchronous |

Pins: `ce`, `rstb`, `we`, `wmask`, `addr` (6 bits), `din`/`dout` (32 bits). `wmask = 4'b1001` writes only the top and bottom bytes.

> [!warning] Trap
> `rstb` is active-low (the trailing b). Hold it high for normal operation.

Run `make srams`; [[Hammer]] records the views in `build/sram_generator-output.json`.

> [!info] Connects to
> CS 152 caches are built from exactly these single-port synchronous arrays (read data arrives the cycle after the address). Chipyard maps Chisel `SyncReadMem` to SRAM macros through Barstools' MacroCompiler.  *(unverified)*

---
**Builds on:** [[Standard cells & SkyWater 130 nm]]
**Leads to:** [[Dot product & its PAR]]
