---
title: "ASIC Lab 1"
type: lab
tags:
  - type/lab
  - part/lab-notes
---
*Setup, SystemVerilog primer*

## Lab at a glance

> [!info] From the official lab
> Summarized from the [course's Lab 1 pages](https://eecs151.org/asic/lab1/overview/). Commands and file names are as the course gives them; the wording is mine. Graded questions are on the course pages and aren't answered here.

**Goal.** Get fluent with the command-line EDA environment every later lab runs in: Linux, git, Make, and simulating small SystemVerilog modules. Three parts: setup, Makefiles and `diff`, and a SystemVerilog primer (the longest part).

### Setup

Accept the Classroom50 assignment `asic-lab1`, clone your repo, then add the staff skeleton as a second remote. Later labs are released through that same remote.

```bash
cd <your_assignment_repo>
git remote add skeleton git@github.com:EECS-151/asic-lab1.git
git config pull.rebase false
git pull skeleton main
git remote -v                                   # check both remotes
source /home/ff/eecs151/asic/eecs151.bashrc     # every new shell, before any EDA tool
```

All labs and the project run on the instructional EDA machines, working out of `/home/tmp/<your_eecs_username>`.

### Makefiles and diff

Example in `lab/make_ex`.

| Idea | What to remember |
| --- | --- |
| Rule | `target: dependencies`, then the commands on lines indented with a **tab**, never spaces |
| Automatic variables | `$@` is the target, `$<` the first dependency |
| `$` inside a recipe | write `$$1` so awk sees `$1` |
| Override a variable | `make output_name=foo.txt` |
| When it rebuilds | only when a dependency is newer than the target, so `touch` the dependency to force it |

Compare outputs with `diff a b`, `diff -q` (just say whether files differ), `diff -r` (whole directories) or `vimdiff a b`.

### SystemVerilog primer

Each exercise is a module in `lab1/src/` with a ready-made testbench. Run it from `lab1/` with `make sim/<module>_tb.fsdb`; a pass prints **"All tests passed!"** (scroll up if it's buried).

| Exercise | Practises |
| --- | --- |
| `one_bit_comparator_structural`, `_behavioral`, `_always` | the same logic three ways: gates, `assign`, `always_comb` |
| `four_bit_comparator_always` | multi-bit `always_comb` |
| `shift_register_structural`, `_behavioral` | chaining `d_flip_flop`s vs. `always_ff` |
| `simple_counter` | 2-bit wrap-around counter with asynchronous reset |
| `decoder_4_to_16`, `line_decoder` | decoders, generate loops |

The rule to carry forward: in an `always_comb`, assign every signal on every path (set defaults at the top) or synthesis infers a [[latch]].

## Concepts from this lab
- [[Always blocks & assignment]]
- [[SystemVerilog toolkit]]
