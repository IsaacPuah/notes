---
title: "RISC-V single-cycle control"
type: concept
tags:
  - type/concept
  - part/foundations
  - status/unverified
  - status/confused
  - status/my-notes
aliases:
  - riscv
---
*Source: Lectures 8–9, Discussion 4*

| Signal | Selects |
| --- | --- |
| PCSel | PC+4 (0) vs ALU (1) |
| ImmSel | I/S/B/U/J format |
| RegWEn | write rd |
| BrUn | unsigned compare |
| BrEq / BrLT | comparator outputs to control |
| ASel / BSel | A: rs1 (0) / PC (1); B: rs2 (0) / imm (1) |
| MemRW | read / write DMEM |
| WBSel | Mem / ALU / PC+4 → rd |

*sw/lh/blt control rows were my own derivations on the MT1 sheet  *(unverified)**

## Immediate generator (ImmSel)

> [!quote] My note
> "for gap a, i dont supported signed, but does inst 31:20 not settle this by having the sign bit in 31?"

> [!abstract] Core idea
> An instruction scatters its immediate bits across fixed fields so that rs1/rs2/rd never move. The immediate generator reassembles those bits into a 32-bit operand for the format `ImmSel` picks, and sign-extends it so negative offsets stay negative.

| Format | immediate = | Field width | Copies of inst[31] |
| --- | --- | --- | --- |
| I | `{{20{inst[31]}}, inst[31:20]}` | 12 | 20 |
| S | `{{20{inst[31]}}, inst[31:25], inst[11:7]}` | 12 | 20 |
| B | `{{20{inst[31]}}, inst[7], inst[30:25], inst[11:8], 1'b0}` | 13 (imm[12:0]) | 20 (19 extension + imm[12]) |
| U | `{inst[31:12], 12'b0}` | 32 | 0, already full width |
| J | `{{12{inst[31]}}, inst[19:12], inst[20], inst[30:21], 1'b0}` | 21 (imm[20:0]) | 12 (11 extension + imm[20]) |

`inst[31]` is the sign bit in **every** format. Keeping it fixed means the hardware can start sign-extending before it knows the format. B and J offsets are always even, so offset bit 0 is never encoded, and the generator appends `1'b0`.

## Why replicate the sign bit

In n-bit two's complement, the MSB has weight −2<sup>n−1</sup> and every other bit has its usual positive weight. Widening by one bit and copying the MSB keeps the value: the old MSB goes from −2<sup>n−1</sup> to +2<sup>n−1</sup>, and the new copy adds −2<sup>n</sup>. The two changes cancel.

| Bits | Weights | Value |
| --- | --- | --- |
| `1011` | −8 +0 +2 +1 | −5 |
| `11011` (sign copied) | −16 +8 +0 +2 +1 | −5 ✓ |
| `01011` (zero-padded) | 0 +8 +0 +2 +1 | +11 ✗ |

> [!tip] Formula
> {a, b} concatenation · {N{x}} [[replication]] · {{N{x}}, y} = N copies of x, then y

> [!failure] ⚠ Tripped me up
> Assumed that having `inst[31]` inside `inst[31:20]` already made the value signed. Assigning a 12-bit unsigned expression to a 32-bit `logic` pads the upper bits with **zeros**, so −1 (`12'hFFF`) becomes +4095. The sign bit has to be copied into every new upper bit.

> [!failure] ⚠ Tripped me up
> Left out the implicit `1'b0` on B and J. Every field then lands one bit too low. B still totals 32 bits if you use 21 sign copies, so a width check alone doesn't catch it. Track one bit instead: `inst[7]` must land at imm[11].

> [!warning] Trap
> Unsized literals are 32 bits. `{19{0}}` is 608 bits, not 19. Inside a concatenation, size every constant: `1'b0`, `12'b0`.

> [!warning] Trap
> Replication needs its own braces: `{{20{inst[31]}}, …}`, not `{20{inst[31]}, …}`.

> [!warning] Trap
> Whether a value is zero- or sign-extended depends on the signedness of the **right-hand-side expression**, not on the target. `$signed(inst[31:20])` would also work. Explicit replication is the usual idiom.  *(unverified)*

> [!info] Connects to
> CS 152 / Chipyard: Rocket's decode has an `ImmGen` that does the same job in Chisel  *(unverified)*. Chisel spells replication as `Fill(20, inst(31))` and concatenation as `##` or `Cat(...)`.

---
**Builds on:** [[SystemVerilog toolkit]]
**Leads to:** [[Pipelining & hazards]]
