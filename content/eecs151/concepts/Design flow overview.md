---
title: "Design flow overview"
type: concept
tags:
  - type/concept
  - part/asic-flow
aliases:
  - flow
---
*Source: ASIC Lab 3 overview*

> [!abstract] Core idea
> RTL describes behavior; [[Synthesis (term)|synthesis]] picks real cells; place and route gives every cell a location and every net real metal; post-PAR simulation re-checks with the physical delays.

```mermaid
flowchart LR
  subgraph FE[Front end · what it should do]
    A[Spec<br/>plain text] --> B[Model<br/>golden reference] --> C[Write RTL<br/>SystemVerilog] --> D[Simulate RTL<br/>VCS, zero delay]
  end
  subgraph BE[Back end · how it's built]
    E[Synthesize<br/>Genus → cells] --> F[Post-syn sim<br/>netlist + SDF]
    subgraph PR[Place & route · Innovus]
      G[Place] --> H[CTS] --> I[Route]
    end
    F --> G
  end
  D --> E
  D -. fails .-> C
  F -. negative slack .-> C
```

↺ A failing sim or negative [[slack]] sends you back to **Write RTL**. The model is what the RTL sim's checker compares against.

> [!warning] Trap
> [[Clock tree synthesis (term)|CTS]] happens *inside* place and route, between [[placement]] and routing (Lab 3: place → pre-CTS opt → CTS → post-CTS opt → route). It isn't a separate step after PAR finishes.

| Stage | Tool | Output | Timing realism |
| --- | --- | --- | --- |
| RTL sim | VCS | waveform | zero delay |
| Synthesis | Genus | gate netlist, .sdc, .sdf | cell delays + wireload estimate |
| Post-syn sim | VCS + SDF | waveform | synthesized delays |
| Place & route | Innovus | layout, GDS | real wires, real clock tree |
| Post-PAR sim | VCS + SDF | waveform | extracted delays |

> [!info] Connects to
> Chipyard's VLSI flow drives the same Cadence tools through [[Hammer]], so the yml files and `make syn`/`make par` pattern are what you'd use to tape out a Chipyard SoC.

**Terms:** [[golden reference]]
