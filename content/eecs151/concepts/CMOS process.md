---
title: "CMOS process"
type: concept
tags:
  - type/concept
  - part/devices
  - status/unverified
  - status/my-notes
aliases:
  - cmosproc
---
*Source: Lecture 13, CMOS Process (Thu Oct 8) · "Semiconductor Manufacturing" and "CMOS Process Flow – Conventional Planar Process" slides*

> [!quote] My notes
> "[[CMOS]] is made of [[PMOS]] and [[NMOS]]."
>
> "The higher up the metal stack, the lower resistance since [[resistivity]] is rho l / area. Power and clock on high metal layers. Additionally, if we had power line down, very high amps will heat it up too much." [[CMOS process#The metal stack why power and clock go up high|→ metal stack]]

> [!abstract] Core idea
> CMOS is made of PMOS and NMOS transistors built side by side on one silicon wafer. The chip is built up one mask layer at a time: each layer repeats the same pattern-transfer loop, about 40–70 times per chip.

![[fab.webp|760]]
*Lecture 13 "Semiconductor Manufacturing" slide, modified from laplace.ucv.cl/Charlas/Semiconductors/Chip. Stage 1 runs once per wafer; stage 2 runs once per mask layer.*

## Stage 1: wafer manufacturing (once per wafer)

Polysilicon (purified Si) → crystal pulling (Czochralski) → wafer slicing → lapping & polishing → epitaxy & clean.

## Stage 2: pattern-transfer loop (once per mask layer)

| Step | What happens |
| --- | --- |
| Grow / deposit film | oxidation, CVD, PVD |
| Coat [[photoresist]] | spin-on, soft bake |
| Expose (patterning) | stepper / scanner shines light through the **mask** (reticle), one mask per layer |
| Develop & bake | exposed pattern is left in the resist |
| Process step | etch (wet / plasma), [[ion implant]], or deposit (CVD / PVD), only where the resist allows it |
| Strip resist | O<sub>2</sub> ashing + wet clean |
| Clean & inspect | spin-rinse-dry, metrology; then repeat for the next layer |

After the last layer: passivation → wafer test → dicing → packaging.

Zoom into a chip (video from the slide): [youtu.be/Fxv3JoS1uY8](https://youtu.be/Fxv3JoS1uY8)

## Conventional planar CMOS process flow (slide 10)

The ten steps below are what the loop above actually builds. Each step uses one or more trips around it (its own mask, then an etch, implant, or deposit).

![[xsec.webp|760]]
*NMOS (left, in a P-well) and PMOS (right, in an N-well) side by side. Lecture 13 slide 10, based on slides from Kaiko Minataka.*

| # | Step (slide) | What it makes in the picture |
| --- | --- | --- |
| 1 | Si substrate preparation | grey Si substrate (the wafer from stage 1) |
| 2 | Shallow trench isolation ([[STI]]) | SiO<sub>2</sub>-filled trenches that electrically separate neighboring transistors |
| 3 | Well formation | P-type well (for the NMOS) and N-type well (for the PMOS), low doping ≈10<sup>16</sup> cm<sup>-3</sup> |
| 4 | Gate formation | thin gate oxide + poly-Si gate |
| 5 | Lightly doped drain (LDD) | shallow, light N or P regions right next to the gate |
| 6 | Side wall | Si<sub>3</sub>N<sub>4</sub>/SiO<sub>2</sub> spacers on both sides of the gate |
| 7 | Source/drain | heavy N+ (NMOS) and P+ (PMOS) regions, ≈10<sup>20</sup> cm<sup>-3</sup> |
| 8 | Silicide | red silicide caps on gate and source/drain |
| 9 | Contact | tungsten plugs lined with TiN/Ti, down to silicide |
| 10 | Wire | Cu wires in low-k dielectric (the start of the metal stack) |

> [!warning] Trap
> Opposite letters. The **NMOS** sits in a **P**-type well and has **N**+ source/drain; the **PMOS** sits in an **N**-type well and has **P**+ source/drain. The well is the body; the transistor is named for its source/drain (channel carrier) type.

Why steps 5–7 come in that order: the side walls act as a built-in mask. The heavy source/drain implant (7) lands outside the spacers, so the light [[LDD]] implant from step 5 survives only under the spacers, next to the channel. That softens the electric field at the drain edge.  *(unverified)*

[[silicide|Silicide]] (8) lowers the resistance where contacts land; contacts (9) are the vertical plugs; wires (10) carry signals sideways. In the Lab 3 layouts, "local interconnect" and met1 sit right above this.  *(unverified)*

## The metal stack: why power and clock go up high

> [!quote] My notes
> "The higher up the metal stack, the lower resistance since resistivity is rho l / area. Power and clock on high metal layers. Additionally, if we had power line down, very high amps will heat it up too much."

> [!tip] Formula
> R = ρ · L / A   (A = width × thickness)

> [!warning] Trap
> **ρ (resistivity)** is a property of the material (Cu) and doesn't change with the layer. **R (resistance)** is what drops: upper layers are drawn wider and made thicker, so A is bigger and R is smaller for the same length.

|  | Low layers (met1, met2) | High layers |
| --- | --- | --- |
| Size | thin, narrow, tightly packed | thick, wide, spread out |
| R per length | high | low |
| Best for | short local hookups inside and between cells | long wires carrying lots of current: power grid, clock tree |

- **Power:** the supply wires carry the summed current of every cell they feed. Big I through big R gives I²R heating. It also gives a voltage drop V = IR, so cells far from the supply see less than V<sub>DD</sub> and run slower.  *(unverified)*
- **Clock:** it spans the whole chip and switches every cycle, so low R keeps the RC delay down. That makes it easier for [[Clock tree synthesis (term)|CTS]] to keep [[insertion delay]] and [[skew]] small.
- Too much current in a thin wire also wears it out over time ([[electromigration]]: the metal atoms slowly drift until the wire breaks).  *(unverified)*

> [!info] Connects to
> Lab 3: the power straps added during floorplanning sit on upper metal, with vias down to the met1 rails along the top and bottom of every standard-cell row. Signal pins went on met2 and met4 at the die edge. [[Clock tree synthesis|CTS]] buffers drive the clock on these low-R layers.  *(unverified)*

## Small example: a CMOS inverter

One PMOS (pull-up to V<sub>DD</sub>) and one NMOS (pull-down to GND) with shared gate and shared drain. In the Lab 3 inverter layout, the PMOS sits in the top half near the V<sub>DD</sub> rail and the NMOS in the bottom half near GND. Every colored shape in that layout is drawn on one mask layer, so each color is one trip around the loop above.

![[inv_views.webp|500]]
*Same inverter from [[Standard cells & SkyWater 130 nm|Standard cells]]: schematic (PMOS over NMOS) and layout.*

> [!warning] Trap
> "Mask" here is the physical [[reticle]] used in lithography. In Verilog, a "mask" means a bit mask (like the SRAM's `wmask`). Different things.

> [!info] Connects to
> Lab 3: the [[Physical-only cells|antenna effect]] is this process going wrong mid-loop. A metal layer is etched before the layer above connects it to a diode, so plasma charge piles onto a gate. [[Tap cell|Tap]] cells exist because of step 3: the P-well and N-well must be tied to GND and V<sub>DD</sub>. The [[Standard cells & SkyWater 130 nm|metal stack]] (met1, met2, …) is step 10 repeated.  *(unverified)*

---
**Builds on:** [[Moore & Dennard scaling]]
**Leads to:** [[Standard cells & SkyWater 130 nm]] · [[Physical-only cells]]
