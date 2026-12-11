---
title: "ASIC Lab 5"
type: lab
tags:
  - type/lab
  - part/lab-notes
  - status/unverified
  - status/confused
  - status/my-notes
aliases:
  - lab5notes
---
*Source: ASIC Lab 5 "From a GCD block to a chip": GCD coprocessor in a Sky130 padframe, simulated through the pads*

## Lab at a glance

> [!info] From the official lab
> Summarized from the [course's Lab 5 pages](https://eecs151.org/asic/lab5/overview/). Commands and file names are as the course gives them; the wording is mine. Graded questions are on the course pages and aren't answered here.

**Goal.** Turn the GCD coprocessor into a whole chip: widen it to 12 bits, put it inside a supplied Sky130 padframe, simulate it through the pads, place and route the chip, then trace its signal and power wiring and run [[DRC]] and [[LVS]] with Pegasus. After cloning, run `make setup` once to download the IO library views the starter uses.

| Step | Do | Commands and files |
| --- | --- | --- |
| 1. Core | Copy in your GCD sources; check the source lists in `design.yml`, `chip.yml`, `sim-rtl.yml` and `sim-chip.yml`; set `W=12` in `src/gcd_core.sv`; add `check_one(a, b)` cases to `src/gcd_test_driver.sv` (equal, coprime, common factor both ways, a bit-11 case) | `make sim-core`, then `build/core/sim-rundir/sim.log` |
| 2. Chip sim | Read `src/chip_top.sv`, `src/padframe.sv` and `src/chip_tb.sv` (GPIO cell `sky130_ef_io__gpiov2_pad_wrapped`); keep the supplied pad settings and reset sequence; add a stall test `check_one(12'd35, 12'd7, 5);` | `make sim-rtl`, then `build/sim-rundir/sim.log` and `chip.vcd` |
| 3. PAR | Place and route the chip, then find the clock, reset and data pads | `make par`; `io/pin-map.yaml`; GPIOs under `frame/gpio[...]`; `placement.rpt`, `routing-drc.rpt`, `final-markers.rpt` |
| 4. Power | Follow the supply nets from the power intent to the rows | `io/power.cpf`; `power-pins.tsv`, `power-vias.tsv`, `power-rows.tsv`; M1 rails, met2/met3 stripes and the vias between |
| 5. DRC | Run Pegasus and understand one violation (no need to fix it) | `make drc`; `build/drc-rundir/chip_top.drc_results`; `bash build/drc-rundir/generated-scripts/view_drc` |
| 6. LVS | Compare the layout with `chip_top.lvs.v` | `make lvs`; `build/lvs-rundir/chip_top.lvs_results.cls` (Run Result, Cell Match Summary). A mismatch is fine here, but the run must produce a report |

Things to know going in:
- The interface needs two W-bit operands, a W-bit result, four ready/valid signals, a clock and a reset. The frame has 44 GPIO sites plus one dedicated reset pad.
- Supplies: VDD (core, 1.8 V), VDDIO (IO, 3.3 V), a separate VDDA for analog, and VSS.
- Simulation checks the logic, DRC the geometry, LVS that the geometry is wired like the netlist. Passing one says nothing about the others.

## My notes

> [!quote] My notes
> "what is automatic keyword?"
>
> "what is a task"
>
> "Drive on falling edges; sample handshakes on rising edges."
>
> "what is a signal pad"
>
> "what is electrostatic discharfge"
>
> "what does it mean by connect it to a pacakge? isnt a package like a library of cells? What is an IO cell?"
>
> "what does it mean to "enable a driver" and "release the pad""
>
> "what is x vs z unknown value"
>
> "is z or x worse"
>
> "what actually is esd?"

> [!abstract] Core idea
> Lab 5 wraps the working GCD coprocessor in a supplied Sky130 padframe and simulates it through the pads. The overview also says you will trace signal and power connections in [[Innovus]] and run [[DRC]] and [[LVS]] with Pegasus.

### Signal pads & IO cells

*ASIC Lab 5 "From a GCD block to a chip" (your screenshot) · related: Lab 4 "Signoff & IO Cells"*

![[img18.webp|1100]]
*Course page, Lab 5: What is an IO cell? (your screenshot)*

> [!abstract] Core idea
> A pad is a metal contact that connects the chip to its package. An IO cell receives or drives signals at that pad. It converts between the 1.8 V core supply and the 3.3 V IO supply and protects the core against electrostatic discharge (ESD).

> [!failure] ⚠ Tripped me up
> Asked whether a "package" is a library of cells. It isn't. Here, the package is the physical plastic or ceramic housing with pins or balls that solder to a PCB. The cell library is part of the [[PDK]].

| Term | What it is |
| --- | --- |
| Die | The silicon chip itself: core logic plus the IO ring |
| Pad | A large metal contact on the die's top layer |
| Bond wire | Thin wire from a die pad to a package lead  *(unverified)* |
| Package | Housing whose pins connect to the board |
| IO cell | Circuit at a pad: buffers, level shifting, ESD protection |
| Signal pad | An IO cell for one port bit, instantiated in the netlist |
| Power pad | Brings a supply onto the die; several per supply because bond wires have inductance |

GPIO cell in this lab: `sky130_ef_io__gpiov2_pad_wrapped`. It contains Sky130's `sky130_fd_io__top_gpiov2` circuit and the pad geometry, and the course page rates it up to 66 MHz.

| Pin | Direction | Meaning |
| --- | --- | --- |
| `PAD` | outside world | The shared physical contact |
| `OUT` | core → pad | Value the tri-state output buffer drives onto PAD |
| `IN` | pad → core | Value the input buffer reads from PAD |
| `OE_N` | control | 0 = driver on; 1 = released (Z) |
| `INP_DIS` | control | 0 = receiver on; 1 = receiver off, IN held at 0 |
| `DM` | control | Drive mode |

Settings the supplied wrapper in `src/padframe.sv` uses after startup:

| Pad use | DM | OE_N | INP_DIS | Behavior |
| --- | --- | --- | --- | --- |
| Input | 001 | 1 | 0 | External circuit drives PAD; core reads IN |
| Output | 110 | 0 | 1 | Core's OUT drives PAD; receiver disabled |
| Unused | 000 | 1 | 1 | Driver and receiver disabled |

### GCD pad map

> [!quote] My note
> "directio at chip boundary is dtermined by the table just now with DM oe_n and inp_dis"

*Course table (your screenshot), with an added column linking each direction to its row in the settings table above.*

| External port | Core signal | Direction at chip boundary | Pad setting (DM / OE_N / INP_DIS) |
| --- | --- | --- | --- |
| `pad[0]` | `clk` | Input | Input: 001 / 1 / 0 |
| `pad[1]` | `operands_val` | Input | Input: 001 / 1 / 0 |
| `pad[2]` | `result_rdy` | Input | Input: 001 / 1 / 0 |
| `pad[14:3]` | `operands_bits_A[11:0]` | Input | Input: 001 / 1 / 0 |
| `pad[26:15]` | `operands_bits_B[11:0]` | Input | Input: 001 / 1 / 0 |
| `pad[27]` | `operands_rdy` | Output | Output: 110 / 0 / 1 |
| `pad[28]` | `result_val` | Output | Output: 110 / 0 / 1 |
| `pad[40:29]` | `result_bits[11:0]` | Output | Output: 110 / 0 / 1 |
| `pad[43:41]` | Unused | Driver and receiver disabled | Unused: 000 / 1 / 1 |
| `reset_pad` | External active-low reset | Input through supplied reset circuitry | Dedicated position, not a GPIO row |

**Finding pads in the layout**: open with `cd build/par-rundir && ./generated-scripts/open_chip` (from the RDP desktop). GPIO instances are under `frame/gpio[...]`. `io/pin-map.yaml` gives each pad's physical site: **clock at `S3`, reset at `S2`** (lab page). The supplied `.io` file fixes pad, supply-cell and corner positions. Die and core boxes: `get_db current_design .bbox` and `get_db current_design .core_bbox`.  *(unverified)*

**Following a route**: `pad[3]` carries `operands_bits_A[0]` (lab page), at instance `frame/gpio[3]`. Lab page method: select the pad's core-facing pin, read its net in the object properties, highlight that net, hide unrelated layers, and follow it to the first receiving core cell. "[[Synthesis (term)|Synthesis]] can rename nets or insert buffers, so use the database connections to follow the path." Console shortcut: `get_db {inst:frame/gpio[3]} .pins.name` lists the pad's pins.  *(unverified)*

> [!quote] My note
> "this is the net name chip topframetielo. why woud it rename it if its still operand b it 0? i tseems to end at xlampn6vssio"

> [!failure] ⚠ Tripped me up
> Clicked the pad and got `tie_lo`. That isn't a renamed A[0]. It's a different net. A GPIO cell has many pins: `IN`, `OUT`, `OE_N`, `INP_DIS`, `DM`, and more. `tie_lo` is a constant-0 net that hard-wires some of those config pins, and it leads into the IO ring's ESD and supply structures, not into the core. Select the pad's `IN` pin specifically: `get_db {pin:frame/gpio[3]/IN} .net.name`.  *(unverified)*

> [!quote] My note
> "what should i be ooking for the wire to the core endpoint?"

**Finding the core endpoint**: ask the database before you trust your eyes. `get_db {pin:frame/gpio[3]/IN} .net.loads.name` lists the receiving pins directly; the nearest one is the endpoint.  *(unverified)* On screen, look for a thin highlighted signal wire (not a wide power stripe). It turns a corner at each via (layer change) and stops on a small pin of a [[standard cell]] in a row. The cell type tells you what it is: `buf` = buffer added by the tools; `mux` / `dfxtp` = the A-register input logic or flop.

**Result** (your run): `get_db {pin:frame/gpio[3]/IN} .net.name` → `io_in[3]`. `.net.loads.name` → `core/core/A_fifo/FE_OFC303_io_in_3/A`, a single load. The `FE_` prefix marks a cell that Innovus (not synthesis) inserted during optimization, probably a buffer. Pin `A` is its input. The pad feeds the operand-A FIFO from Lab 2.  *(unverified)* More queries: cell type with `get_db {inst:core/core/A_fifo/FE_OFC303_io_in_3} .base_cell.name`; layers used with `get_db {net:io_in[3]} .wires.layer.name`; vias with `get_db {net:io_in[3]} .vias.via_def.name`.  *(unverified)*

> [!quote] My note
> "whats porb h and whats tie lo"

**Reading IO signal names**. Each piece of a name carries meaning.  *(unverified)*

| Piece | Means | Example |
| --- | --- | --- |
| `POR` | Power-on reset: held active while the supplies ramp up, until they're stable | `porb_h` |
| `B` / `_N` | "bar" / "not": **active-low** | `porb_h`, `OE_N`, `reset_pad` |
| `_H` | Lives in the **high-voltage** (3.3 V IO) domain, not the 1.8 V core | `porb_h`, `ENABLE_H` |
| `tie_lo` / `tie_hi` | Constant 0 / 1, driven through a transistor instead of a direct rail connection | `frame/tie_lo` |

`porb_h` = 0 while power is coming up. That holds the pads in a safe, disabled state so a half-powered chip can't drive garbage onto the board. Once it goes to 1, the wrapper's settings take effect, which is why the course's DM table says "after startup."

> [!warning] Trap
> `pad[3]` is operand **A** bit 0. Operand B bit 0 is `pad[15]`.

Why tie nets exist: a gate that needs a constant 0 isn't wired straight to VSS. A tie cell drives it through a transistor, so a supply spike can't reach the thin gate oxide directly. It's the same oxide-protection idea as ESD and [[Antenna effect|antenna]].  *(unverified)*

Rule of thumb: the **valid** that goes with data travels the same way as that data. The **ready** travels the opposite way. `operands_val` comes in with A and B, so `operands_rdy` goes out. `result_val` goes out with `result_bits`, so `result_rdy` comes in.

> [!warning] Trap
> `reset_pad` is **active-low**: pulling it to 0 resets the chip. Your RTL's `reset` (as in `disable iff (reset)`) is active-high. The supplied reset circuitry sits between the two, so don't wire one directly to the other.

> [!warning] Trap
> `OE_N` is **active-low**: the `_N` means 0 enables the driver. `INP_DIS` is active-high but it's a **disable**, so 1 turns the receiver off. In the Input row, both controls are set to "let the outside in": OE_N=1 releases the driver and INP_DIS=0 enables the receiver.

### Enable vs release (tri-state)

> [!failure] ⚠ Tripped me up
> Asked what "enable a driver" and "release the pad" mean. Releasing a pad doesn't drive it to 0. It disconnects the driver from the pad completely.

The output driver is a pull-up ([[PMOS]] to VDD) and a pull-down ([[NMOS]] to GND), the same pair as a [[CMOS]] inverter.  *(unverified)*

| OE_N | State | Pull-up | Pull-down | PAD |
| --- | --- | --- | --- | --- |
| 0 | Enabled, OUT=1 | on | off | Driven to 1 |
| 0 | Enabled, OUT=0 | off | on | Driven to 0 |
| 1 | Released | off | off | Z: whoever else is on the wire sets it |

```systemverilog
assign PAD = (OE_N == 1'b0) ? OUT : 1'bz;  // behavioral model of the driver
```

Why the release has to exist: PAD is one wire shared with the outside world. In input mode the external chip drives it, so this cell must let go. If both sides drove at once (one to 1, the other to 0), that's contention: a short from VDD to GND through two transistors, and in simulation the wire shows X. It is the same failure as the "double driver" gotcha in All labs.

> [!warning] Trap
> `Z` ≠ `0` ≠ `X`. Z means nobody is driving the wire. 0 means something is actively pulling it low. X means the simulator can't tell, often because of contention or an uninitialized value.

### X vs Z

> [!failure] ⚠ Tripped me up
> Asked "what is x vs z unknown value." Only X means unknown. Z isn't unknown: it is a definite state meaning nobody is driving the wire.

![[X vs Z]]

| Two drivers on one wire | Wire resolves to |
| --- | --- |
| 0 + Z | 0 |
| 1 + Z | 1 |
| Z + Z | Z |
| 0 + 1 | **X** (contention) |

| Expression | Result | Why |
| --- | --- | --- |
| `X & 0` | 0 | 0 forces AND regardless |
| `X \| 1` | 1 | 1 forces OR regardless |
| `X & 1` | X | Result depends on the unknown |
| `Z & 1` | X | The gate reads a floating input |
| `X == 1` | X | Logical equality can't decide |
| `X === 1'bx` | 1 | Case equality compares the literal symbols |

**Which is worse?** It depends on the cause, not on the letter. Ask what the silicon is really doing.  *(unverified)*

| Situation | In real silicon | Severity |
| --- | --- | --- |
| X from contention (0 vs 1) | VDD shorted to GND through two drivers: high current, possible damage | Worst |
| Z on a gate input (floating) | Input drifts near mid-rail: both transistors partly on, static current, random noisy value | Bad |
| X from a flop with no reset | A real but random 0 or 1 at power-up | Bad if logic depends on it; fine for datapath regs that are written before being read |
| Z on a bus another driver controls | Nothing wrong; this is how tri-state sharing works | Fine |

> [!warning] Trap
> `if (x_value)` treats X as **false** and takes the else branch. A [[testbench]] check written with `==` can therefore silently pass on an X. Use `!==`/`===` or `$isunknown()`, as in your `a_ctrl_known` and `a_result_known` [[assertion|assertions]].  *(unverified)*

> [!warning] Trap
> 2-state types (`bit`, `int`) can't hold X or Z. Assigning X to one gives 0, which can hide a bug. Use `logic` for anything the [[DUT]] drives.  *(unverified)*

> [!warning] Trap
> `IN`/`OUT` are named from the **core's** point of view. `OUT` carries data from the core to the pad, even though the pad is an input pin on the cell.

### Electrostatic discharge (ESD)

ESD is a sudden dump of static charge, for example from a person charged to kilovolts touching a pin. It arrives in nanoseconds, and a thin gate oxide is destroyed by a few volts beyond its limit.  *(unverified)* The IO cell's clamps steer that current into the rails instead of through the core. Core cells don't need clamps, because nothing outside the chip touches internal nodes.

**From basics**: your body acts like a capacitor (~100 pF) to ground. Walking on carpet rubs electrons off and charges it to kilovolts. That's very little charge (Q = CV ≈ 0.3 µC at 3 kV) and very little energy (½CV² ≈ 0.5 mJ). The damage comes from **where it goes**: all of it flows through one pin in nanoseconds, giving amps of current and kilovolts across an oxide only nanometers thick. The doorknob spark you feel is ESD. You feel it from about 3 kV, but a chip can die from a discharge too small to notice.  *(unverified)*

| Protection | Turns on when |
| --- | --- |
| Diode, pad → VDD | PAD > VDD + one diode drop |
| Diode, VSS → pad | PAD < VSS − one diode drop |
| VDD–VSS clamp | A spike reaches the rails |

*Structure of the protection: general knowledge,  *(unverified)* against the course page.*

> [!info] Connects to
> [[Physical-only cells|antenna]]: the same failure (charge breaking a thin gate oxide) and the same fix (give the charge a diode path). Antenna damage happens during fabrication on long wires; ESD happens after packaging, through the pins.

### Power delivery: ring → stripes → rails

> [!quote] My note
> "what are stripes vs power rail"

| Level | What it is | In your Innovus screenshot |
| --- | --- | --- |
| Power pads | Bring VDD/VSS onto the die | Pad cells in the IO ring |
| Core ring | Wide loop around the core that the pads feed | Wide horizontal VDD/VSS bands at the core edge |
| **Stripes** (straps) | Wide wires on upper metal crossing the whole core at a fixed pitch; together they form the grid | Hatched vertical bars labeled VDD/VSS |
| **Rails** | Thin wires on the lowest metal along the top and bottom of *every* cell row; cells touch them directly | Thin blue horizontal lines repeating every row |

Rails are thin and long, so on their own they'd drop too much voltage ([[IR drop]]). Stripes cross over them every so often, connected by via stacks, so no cell is far from a low-resistance feed. A denser grid means more stripes: less IR drop, but more routing tracks used up.  *(unverified)*

### DRC & LVS

> [!abstract] Core idea
> Three checks, three questions. Simulation asks "does it compute the right answer?" DRC asks "can the fab build these shapes?" LVS asks "are the built shapes wired the way the netlist says?" Passing one says nothing about the other two.

| Check | Compares | Catches | Misses |
| --- | --- | --- | --- |
| Simulation | DUT outputs vs. reference model | Wrong results, protocol bugs | Geometry, physical wiring |
| DRC | GDS shapes vs. foundry rule deck | Too narrow, too close, bad density | Whether wiring is logically right |
| LVS | Circuit extracted from GDS vs. `chip_top.lvs.v` | Opens, shorts, missing pins or devices | A correctly connected wire that's too narrow (that's DRC) |

**What GDS is**: GDSII is the binary file of the final layout. It holds every polygon on every numbered layer (metal, via, implant, …), organized as a hierarchy of cells. It's the file sent to the fab, which is where "tapeout" comes from. Innovus works with simplified **LEF** views (cell outlines, pins and blockages), so its GDS references cells by name. The **merged GDS** pastes in each library cell's full internal layout. That's why Pegasus can find violations inside cells (like your `psd.1a` implant sliver) that Innovus never sees.  *(unverified)*

| View | Contains | Used by |
| --- | --- | --- |
| LEF | Outline, pins, blockages only | Innovus place & route |
| GDS | Every shape on every layer | Pegasus DRC/LVS, the fab |
| Netlist (`.lvs.v`, CDL) | Instances and connections, no geometry | LVS reference (Source) |

> [!warning] Trap
> "Pass LVS, fail DRC" is possible and so is the reverse. A correctly connected but too-narrow wire passes LVS and fails DRC. Two wires touching (a short) can be perfectly legal geometry but fail LVS.

### Drive on falling edges, sample on rising edges

> [!abstract] Core idea
> The DUT's flops sample on the rising edge. If the testbench changes inputs on that same edge, simulation becomes a race. Changing them on the falling edge puts half a clock period of stable data on each side of the sampling edge.

This is the same convention as [[Testbenches]] (Lectures 6–7, Discussion 3) and the Lab 4 [[UVM (term)|UVM]] driver and monitor in [[UVM]]. Your `gcd_test_driver` follows it.

| Edge | `check_one(35, 7)` does | Why on this edge |
| --- | --- | --- |
| negedge | `A=35, B=7, operands_val=1` | Settles T/2 = 10 ns before the next rising edge (20 ns clock in this file) |
| posedge ×n | Loop until `operands_rdy === 1` | The request transfers at the rising edge where val && rdy |
| negedge | `operands_val=0`; `result_rdy=1` if no stall | Drop val so the DUT doesn't see a second request |
| posedge ×n | Loop until `result_val === 1` | With rdy already high, this edge is the response handshake |
| (same edge) | Compare `result_bits` to `gcd_ref` | Reads the value that transferred |
| negedge | `result_rdy=0` | Ready for the next call |

> [!warning] Trap
> Code that runs right after `@(posedge clk)` sees the **pre-edge** values of registered outputs. [[nonblocking|Nonblocking]] updates land later in the same time step, so the testbench reads exactly what the flops captured.  *(unverified)*

> [!warning] Trap
> `!==` / `===` are 4-state compares: X or Z counts as a mismatch. `while (operands_rdy !== 1'b1)` keeps waiting while rdy is X. With `!=`, an X result would make the comparison itself X, and a failing check could slip through.

In gate-level sim with [[SDF]] delays, the falling-edge drive gives each input path only T/2 to reach its flops. A failure there can be a testbench artifact.  *(unverified)*

### Task vs function

> [!failure] ⚠ Tripped me up
> Asked "what is a task." The key difference is that a task can consume simulation time and a function can't.

|  | `function` | `task` |
| --- | --- | --- |
| Timing (`#`, `@`, `wait`) | Not allowed. Zero time | Allowed. Can span cycles |
| Call | In an expression: `expected = gcd_ref(a, b);` | As a statement: `check_one(35, 7);` |
| Results | `return` value (or `void`) | `output`/`inout`/`ref` args, or side effects |
| Can call | Functions only | Functions and tasks |
| Synthesis | Yes, as combinational logic | Only without timing controls; mostly a testbench tool |

> [!warning] Trap
> A task's `output` args are copied back to the caller **only when it returns**. A signal the DUT must see mid-task (val, rdy) has to be a module-scope variable, as in `gcd_test_driver`, or a `ref` arg. Otherwise the handshake deadlocks.  *(unverified)*

### automatic vs static

> [!failure] ⚠ Tripped me up
> Asked "what is automatic keyword?" What makes this hard to spot: tasks and functions inside a module are **static** by default, with one shared copy of their variables.

|  | static (module default) | `automatic` |
| --- | --- | --- |
| Storage | One copy for the whole sim | Fresh copy per call (a stack frame) |
| Concurrent calls / `fork` | Overwrite each other | Independent |
| Recursion | Breaks | Works |
| Local initializer `int n = 0;` | Runs once at time 0 | Runs every call |
| Uninitialized local | Keeps last call's value | X each call |
| Hierarchical ref / waveform dump | Yes | No |
| `<=` to the local | Legal | Illegal |

Example: if `check_one` were static and two processes called it, the second call would overwrite `expected` while the first was still waiting at `@(posedge clk)`. The first call would then check the wrong value and report a bogus DUT failure. Convention: write `automatic` on every testbench task and function.  *(unverified)*

> [!warning] Trap
> `static` on a **class property** means something else: one member shared by all instances. The lifetime meaning applies only to tasks, functions, and their variables.

> [!info] Connects to
> chiseltest: `poke` sets inputs between edges and `step` advances the clock, the same drive/sample split. Your UVM notes say the same thing: the driver drives on the falling edge and the monitor samples on rising edges.

---
**Builds on:** [[Standard cells & SkyWater 130 nm]] · [[CMOS process]] · [[Testbenches]] · [[Flip-flop timing]] · [[Always blocks & assignment]]
**Leads to:** [[Coverage]] · [[UVM]] · [[SystemVerilog Assertions (SVA)]]
