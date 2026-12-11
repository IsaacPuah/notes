---
title: "UVM"
type: concept
tags:
  - type/concept
  - part/verification
  - status/unverified
  - status/confused
  - status/my-notes
---
*Source: ASIC Lab 4 "Design Verification with UVM" · [course page](https://eecs151.org/asic/lab4/docs/pg2-uvm/)*

> [!quote] My notes
> "the request [[monitor]] samples on rising edges" [[UVM#Life of one request|→ life of one request]]
>
> "the request [[driver|drivers]] receives the item through seq _item_port.getnextitem(req). after any requested idle cycles, it drives the operands on a falling clock edge" [[UVM#Life of one request|→ life of one request]]
>
> Spelling in code: `seq_item_port.get_next_item(req)` (no space, underscores between words).

> [!abstract] Core idea
> "[[UVM (term)|UVM]] is a **library of SystemVerilog classes**, standardized as IEEE 1800.2, that almost every chip verification team uses." It splits a [[testbench]] into reusable pieces so the stimulus, the pin wiggling and the checking are written separately.

## The two levels

![[Transaction level vs pin level]]

*Quoted word for word from the course page.*

## The building blocks

| Component | Level | Its job |
| --- | --- | --- |
| **Sequence** | transaction | Decides what to test by generating a series of transactions (e.g. very large operands, or equal operands). |
| **Sequencer** | transaction | Hands transactions from a sequence to the driver, one at a time, when the driver is ready. |
| **Driver** | pin | Turns each transaction into pin activity on the DUT, following the interface's protocol. |
| **Monitor** | pin | Only watches the pins. When a handshake completes, it builds a transaction describing it and broadcasts it through its analysis port. |
| **Scoreboard** | transaction | Computes the correct answer with its own reference model and reports a failure if the DUT's result differs. |
| **Coverage subscriber** | transaction | Records which scenarios have been exercised. |
| **Interface** | — | A named bundle of the DUT's pins; drivers and monitors reach the pins only through it. |
| **Protocol** | — | Rules the interface's signals must follow to transfer data. In the GCD coprocessor this is ready/valid: data moves only on a cycle where both `val` and `rdy` are high, and the sender must hold its data steady until then. |

## The containers

> [!cite] From the course page
> The **[[agent]]** bundles the **[[sequencer]]**, **driver** and **monitor** to serve only one interface. Therefore, a chip with 50 interfaces will have 50 agents. Agents are reusable: an agent written once for a standard protocol (such as AXI) works on any design with that port. An agent can be **active** (drives and watches its interface) or **passive** (monitor only, only watches).
>
> The **environment** contain agents, [[scoreboard]], and coverage connecting them together. The **test** is a container for the environment and **builds the environment**; the environment builds its agents, scoreboard and coverage, and each **agent** builds its own sequencer, driver, and monitor.
>
> Finally, the **testbench top** is an ordinary SystemVerilog module and the outermost container of the testbench. It generates the clock and reset, instantiates the **[[DUT]]** and the **interface**, and starts the test.

![[uvmtb.webp|760]]
*A generic UVM testbench. Layout adapted from VLSI Verify.*

*Quoted word for word from the course page. In the lab, tests extend `gcd_base_test`.*

```mermaid
flowchart LR
  subgraph STIM[Test → Environment]
    S[Sequence<br/>makes items] --> Q[Sequencer<br/>hands them out] --> DR[Driver<br/>wiggles pins]
  end
  DR -- pin level --> IF[interface ⇄ DUT<br/>gcd_coprocessor]
  IF -- pin level --> MO[Monitor<br/>pins → transaction]
  subgraph CHK[Checking side]
    MO --> SB[Scoreboard<br/>reference model check] --> CV[Coverage<br/>gcd_txn_cg]
  end
```

[[transaction|Transaction]] level until the driver, **pin level** at the DUT boundary (driver and monitor), transaction level again from the monitor on. Each agent (request side, response side) has its own sequencer, driver and monitor.  *(unverified)*

## Life of one request

1. The sequence creates a `gcd_txn` with `request = gcd_txn::type_id::create("request");` Then "`start_item(request)` requests access to the sequencer."
2. Request driver: "The request driver receives the item through `seq_item_port.get_next_item(req)`." "After any requested idle cycles, it drives the operands on a falling clock edge:"

   ```systemverilog
   vif.operands_val    <= 1'b1;
   vif.operands_bits_A <= req.a;
   vif.operands_bits_B <= req.b;
   do @(posedge vif.clk); while (!vif.operands_rdy);
   ```

   …then it "calls `seq_item_port.item_done()`."

   > [!quote] My note
   > "the request drivers receives the item through seq _item_port.getnextitem(req). after any requested idle cycles, it drives the operands on a falling clock edge"
3. Request monitor: "The request monitor samples on rising edges." "When both `operands_val` and `operands_rdy` are high, it creates a new `gcd_txn` containing the observed operands". "Its call to `ap.write(t)` sends this transaction through an **[[analysis port]]**" "to the scoreboard's `write_req()` method, which queues it."

   > [!quote] My note
   > "the request monitor samples on rising edges"
4. Scoreboard: "Because the coprocessor answers in order, the scoreboard pairs that result with the oldest pending request", then "calls `checked_ap.write(done)`."
5. Coverage hangs off the scoreboard: "Connecting coverage here ensures that it sees both operands and their checked result."

> [!warning] Trap
> Driver on the **falling** edge, monitor on the **rising** edge. Same reason as your Lab 2 testbenches driving on negedge: inputs change half a cycle away from the edge where the DUT and the monitor sample them, so nothing races.

## Names in the lab code

| Name | Short for | What it is |
| --- | --- | --- |
| `gcd_txn` | **transaction** | The class holding one GCD operation's data (operands, result, timing). "`gcd_txn` extends `uvm_sequence_item` and registers with `` `uvm_object_utils(gcd_txn) ``." The page never spells out "[[txn]]"; it's the standard abbreviation for transaction. |
| `ap` | **analysis port** | The monitor's broadcast output. `ap.write(t)` hands transaction `t` to every connected receiver (here, the scoreboard's `write_req()`). "Analysis ports call every connected receiver and pass the same object handle; they do not copy it." |
| `checked_ap` | checked analysis port | The scoreboard's own analysis port; sends each checked request+result to coverage. |
| `t`, `req`, `done` | — | Local handles to a `gcd_txn`: the monitor's new transaction, the driver's current request, the scoreboard's checked result. |
| `vif` | virtual interface | The class's handle to the interface instance, so the driver/monitor can touch pins. |
| `seq_item_port` | [[sequence item]] port | The driver's connection to its sequencer. `get_next_item(req)` waits for the next item; `item_done()` says it's finished. |

*Declaration pattern, e.g. `uvm_analysis_port #(gcd_txn) ap;`, isn't shown on the course page  *(unverified)*. Check your `gcd_req_monitor` source.*

## UVM setup and execution

> [!cite] From the course page
> The `` `uvm_object_utils `` and `` `uvm_component_utils `` macros register classes with UVM's [[factory]]. `type_id::create()` uses the factory to construct objects, allowing class substitutions. Follow the registration and constructor patterns in the worked example below; you do not need factory overrides for this lab.
>
> Use `` `uvm_component_utils `` for classes in the testbench hierarchy, such as drivers and tests, and `` `uvm_object_utils `` for items and sequences. For example, `gcd_txn` extends `uvm_sequence_item` and registers with `` `uvm_object_utils(gcd_txn) ``. That registration provides the `type_id` used in `gcd_txn::type_id::create("request")` above.
>
> UVM calls component methods in phases:

![[uvmphases.webp|700]]
*UVM phases, from the course page.*

> [!example]- Example: passing the interface with uvm_config_db
> ```systemverilog
> // gcd_tb_top.sv: publish the interface for components below the test
> uvm_config_db#(gcd_vif)::set(null, "uvm_test_top.*", "vif", gcd_if_i);
>
> // gcd_req_driver.svh: retrieve it into this driver's vif handle
> if (!uvm_config_db#(gcd_vif)::get(this, "", "vif", vif))
>   `uvm_fatal("NOVIF", "gcd_req_driver: no virtual interface set for 'vif'")
> ```
>
> | Piece | Meaning |
> | --- | --- |
> | `#(gcd_vif)` | type of thing being stored: the [[virtual interface]] type |
> | `set(null, "uvm_test_top.*", ...)` | top module has no component handle, so `null`; `"uvm_test_top.*"` = visible to everything under the test |
> | `"vif"` | the name (key) both sides agree on |
> | `gcd_if_i` | the actual interface instance in `gcd_tb_top` |
> | `get(this, "", "vif", vif)` | look up "vif" from this driver's own place in the hierarchy and store it in its `vif` handle; returns 0 if not found |
> | `` `uvm_fatal("NOVIF", ...) `` | stop the simulation immediately with that ID and message |
>
> Timing: the top module calls `set` before the test starts; the driver calls `get` in its `build_phase` (first row of the phases table above).  *(unverified)*

> [!failure] ⚠ Tripped me up
> Mixed up three things here. **Interface** (`gcd_if_i`) = the actual bundle of pins, created once in `gcd_tb_top`. **`vif`** = a handle that points at that interface, not a request. **`uvm_config_db`** = a lookup table that hands the `vif` handle from the top module to the driver/monitor; it creates nothing. **Requests** are `gcd_txn` objects (`req`); the driver uses `vif` to put them on the pins: `vif.operands_bits_A <= req.a;`

| Thing | What it is | Analogy | Lab name |
| --- | --- | --- | --- |
| Interface | the pins, real hardware-side object | a mailbox bolted to the DUT | `gcd_if_i` |
| Virtual interface | a handle (pointer) to that interface | the mailbox's address | `vif` |
| `uvm_config_db` | global key → value lookup | a notice board where top pins up the address under the key "vif" | `set(...)` / `get(...)` |
| Transaction | one request's data | the letter | `gcd_txn req` |
| Driver | puts the letter's contents on the pins | the person posting the letter at that address | `vif.operands_bits_A <= req.a;` |

## Protocol assertions

![[protoassert.webp|700]]
*Protocol [[assertion|assertions]], from the course page.*

> [!warning] Trap
> Q6.4 hint: `a_rsp_hold` only has something to check while the DUT is *waiting* for `result_rdy`. Compare that with the `c_stall` default below. ([[Coverage|Vacuous passes]].)

## SystemVerilog classes you need

- **Handles:** "Assigning `q = p` does not copy the packet." Both handles point at one object.
- **Virtual methods:** "A subclass can override a `virtual` method to change its behavior", even when called through a parent-typed handle.
- **Randomization:** `rand` fields plus constraints. "Inline constraints add to the class constraints; they do not replace them." Always check `randomize()`'s return value.
- **Virtual interface** (`vif`): a class's handle to the interface instance, passed through `uvm_config_db`. Unrelated to virtual methods.
- **Factory:** `` `uvm_object_utils `` / `` `uvm_component_utils `` register a class; `type_id::create()` builds it.
- **Analysis port:** sends the same object handle to every connected receiver; it does not copy it.

## Constraints syntax

**From the course page** (code and quotes exact):

```systemverilog
class packet;
  rand bit [7:0] addr;
  constraint c_addr { addr inside {[0:15]}; }
endclass

// Inside a procedural block:
packet p = new();
if (!p.randomize() with { addr > 7; }) $error("randomize failed"); // 8..15
p.c_addr.constraint_mode(0);                                    // disable default
if (!p.randomize() with { addr == 200; }) $error("randomize failed");
```

> [!cite] From the course page
> "Fields marked `rand` are randomized by `randomize()`." "A `constraint` restricts their legal values, and `randomize() with { ... }` adds constraints for one call."
>
> "Inline constraints add to the class constraints; they do not replace them." "Without disabling `c_addr`, the second call would require `addr` to be both at most 15 and equal to 200."
>
> "`randomize()` returns 1 on success and 0 on failure." "Disable a default with `constraint_mode(0)` before adding an inline constraint that conflicts with it."

Lab version (worked example):

```systemverilog
request.c_small_operands.constraint_mode(0);   // replace the 1..255 default
if (!request.randomize() with { a == b; a inside {[1:1000]}; })
  `uvm_error("RAND", "gcd_equal_seq: randomize() failed")
```

## Constraint syntax cheat sheet

| Want | Syntax | Source |
| --- | --- | --- |
| randomizable field | `rand bit [7:0] addr;` | Course |
| cycle through all values before repeating | `randc bit [3:0] opcode;` | ChipVerify |
| named constraint in the class | `constraint c_addr { addr inside {[0:15]}; }` | Course |
| several rules in one block (all must hold) | `constraint valid_burst { burst_len >= 1; burst_len <= 4; }` | ChipVerify |
| range | `a inside {[1:1000]}` | Course |
| list of values | `opcode inside {READ, WRITE, IDLE}` | ChipVerify |
| exclude values | `!(opcode inside {RESERVED_1, RESERVED_2})` | ChipVerify |
| relation between fields | `a == b` | Course |
| weighted: each value | `cmd dist { READ := 70, WRITE := 30 };` | ChipVerify |
| weighted: split over a range | `priority dist { [0:7] :/ 10, 8 := 50 };` | ChipVerify |
| if X then Y | `(cmd == READ) -> (data == 0);` | ChipVerify |
| extra rules for one call | `obj.randomize() with { addr > 7; }` | Course |
| turn a class constraint off / on | `obj.c_addr.constraint_mode(0);` / `(1)` | Course / ChipVerify |
| catch impossible constraints | `` if (!obj.randomize() ...) `uvm_error(...) `` | Course |

> [!warning] Trap
> `:=` vs `:/`: `[0:7] := 10` gives **each** of the 8 values weight 10 (80 total); `[0:7] :/ 10` splits 10 **across** the range (1.25 each). Only matters for ranges.

> [!warning] Trap
> Inline `with { }` constraints are ANDed with the class ones. If they conflict, `randomize()` returns 0 and nothing is randomized. That's why the worked example turns `c_small_operands` off before asking for `a` up to 1000.

*ChipVerify rows from [ChipVerify: SystemVerilog Constraints](https://www.chipverify.com/systemverilog/systemverilog-constraints); not shown on the course page. ChipVerify also has pages on `foreach`, `solve … before` and `soft` constraints if you need them.*

## Default constraints

| Class | Constraint | Default |
| --- | --- | --- |
| `gcd_txn` | `c_small_operands` | `a` and `b` between 1 and 255 |
| `gcd_txn` | `c_idle` | 1 to 4 idle cycles before each request (never back-to-back) |
| `gcd_rdy_item` | `c_stall` | `stall_cycles == 0`: never apply backpressure |

Worked example: `gcd_equal_seq` sends requests with `a == b` (turning off `c_small_operands`); `gcd_equal_vseq` runs it in parallel with a ready sequence, because "Running them one after the other could deadlock a test that needs result acceptance to make room for more requests"; `gcd_equal_test` overrides `make_vseq()`. Your tests go in `src/uvm/gcd_student_tests.svh`.

> [!example]- Example: template for your own test (sequence → virtual sequence → test)
> ```systemverilog
> // 1. A request sequence: which operands to send.
> class my_req_seq extends uvm_sequence #(gcd_txn);
>   `uvm_object_utils(my_req_seq)
>
>   int unsigned num_items = 20;
>
>   function new(string name = "my_req_seq");
>     super.new(name);
>   endfunction
>
>   virtual task body();
>     gcd_txn request;
>     repeat (num_items) begin
>       request = gcd_txn::type_id::create("request");
>       start_item(request);
>       // TODO: turn off any default constraint you need to go beyond, e.g.
>       //   request.c_small_operands.constraint_mode(0);
>       if (!request.randomize() with { /* TODO: your constraints */ })
>         `uvm_error("RAND", "my_req_seq: randomize() failed")
>       finish_item(request);
>     end
>   endtask
> endclass
>
> // 2. A virtual sequence: runs a request sequence and a response sequence
> //    at the same time. Use gcd_rdy_seq for no backpressure, or write your
> //    own sequence of gcd_rdy_items to stall results. Never start more
> //    ready items than requests: an extra one waits forever for a result.
> class my_vseq extends gcd_base_vseq;
>   `uvm_object_utils(my_vseq)
>
>   function new(string name = "my_vseq");
>     super.new(name);
>   endfunction
>
>   virtual task body();
>     my_req_seq  req_seq = my_req_seq::type_id::create("req_seq");
>     gcd_rdy_seq rdy_seq = gcd_rdy_seq::type_id::create("rdy_seq");
>     rdy_seq.num_items = req_seq.num_items;   // one ready item per result
>     fork
>       req_seq.start(req_sqr);
>       rdy_seq.start(rsp_sqr);
>     join
>   endtask
> endclass
>
> // 3. The test: only chooses the virtual sequence.
> class my_test extends gcd_base_test;
>   `uvm_component_utils(my_test)
>
>   function new(string name, uvm_component parent);
>     super.new(name, parent);
>   endfunction
>
>   virtual function gcd_base_vseq make_vseq();
>     my_vseq vseq = my_vseq::type_id::create("vseq");
>     return vseq;
>   endfunction
> endclass
> ```
>
> | Part | Extends | Registers with | Its job | What you change |
> | --- | --- | --- | --- | --- |
> | `my_req_seq` | `uvm_sequence #(gcd_txn)` | `` `uvm_object_utils `` | makes `num_items` requests: create → `start_item` → randomize → `finish_item` | `num_items`, which default constraints to turn off, the `with { }` constraints |
> | `my_vseq` | `gcd_base_vseq` | `` `uvm_object_utils `` | runs the request sequence and the ready sequence in parallel (`fork … join`) on `req_sqr` and `rsp_sqr` | swap `gcd_rdy_seq` for your own stalling ready sequence |
> | `my_test` | `gcd_base_test` | `` `uvm_component_utils `` | only picks the virtual sequence by overriding `make_vseq()` | usually nothing but the names |
>
> - Sequences and items use `` `uvm_object_utils `` and `new(string name)`; the test is a component, so `` `uvm_component_utils `` and `new(string name, uvm_component parent)`. Matches the course rule quoted under [[UVM|UVM setup and execution]].
> - `fork … join` runs both sequences at once. Running them one after the other can deadlock (the course's own warning).
> - "Never start more ready items than requests: an extra one waits forever for a result." That's why `rdy_seq.num_items = req_seq.num_items`.
> - Run it with `make sim-uvm UVM_TEST=my_test`.
>

## Closing coverage (checkoff targets)

| Metric | Where to read it | Target |
| --- | --- | --- |
| [[covergroup\|Covergroup]] `gcd_txn_cg` | GROUP column, **groups** page | **≥ 95%** |
| Your `gcd_control` instance: LINE, COND, BRANCH | **hierarchy** page | **100%** each |
| Your `gcd_datapath` instance: TOGGLE | **hierarchy** page | **≥ 99%** |
| Scoreboard and assertions | the log of **every** test | **0** `UVM_ERROR` / `UVM_FATAL` |

Default timeout is 10 ms of simulated time; hitting it gives `UVM_FATAL` `PH_TIMEOUT`.

> [!info] Connects to
> chiseltest/ChiselSim: `poke` is a hand-written driver, `expect` a hand-written scoreboard. Chipyard's TileLink and Decoupled interfaces are exactly the "protocol" row; the same monitor/scoreboard split is how TileLink monitors check bus traffic.  *(unverified)*

---
**Builds on:** [[Testbenches]] · [[Coverage]] · [[SystemVerilog Assertions (SVA)]]
**Leads to:** [[Formal verification]]

**Terms:** [[uvm_config_db]] · [[constraint_mode]]
