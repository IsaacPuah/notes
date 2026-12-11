---
title: "CMOS inverter"
type: concept
tags:
  - type/concept
  - part/devices
  - status/unverified
  - status/confused
  - status/my-notes
aliases:
  - inverter
---
*Source: Lecture 14, CMOS Inverter (Tue Oct 13) · slides from your Drive (`Lecture14-Inverter.pdf`)*

> [!quote] My notes
> "We increase the positive charges on VG so that negative charges on the other side are attracted and the current starts flowing from the drain to the source." [[CMOS inverter#An n-channel MOS transistor|→ n-channel MOS]]
>
> "When Vd = 0 or when drain is empty, no leak but when Vd > 0, leakage." [[CMOS inverter#An n-channel MOS transistor|→ n-channel MOS]]

> [!failure] ⚠ Tripped me up
> Thought "[[NMOS]] is wider and more stable (less leakage)". Flipped: **NMOS is the stronger one** (more current per µm), so it's the **[[PMOS]] that gets drawn wider** (~2.6× in sky130) to keep up. Leakage isn't the difference between them. The real difference: NMOS turns on when its gate is **high** and pulls the output to **GND**; PMOS turns on when its gate is **low** and pulls the output to **VDD**.

|  | NMOS | PMOS |
| --- | --- | --- |
| Switch closes when gate is | **1** (high) | **0** (low): the bubble on its symbol |
| Sits between output and | GND (pull-down) | VDD (pull-up) |
| Good at passing | 0 | 1 |
| Carriers | electrons (fast) | holes (slow) |
| Strength per µm (sky130) | stronger: 480 µA | weaker: 180 µA |
| So it's drawn | narrower | **wider** (~2.6×) |

> [!abstract] Core idea
> A MOS transistor acts as a switch with some series resistance. One PMOS pulling up plus one NMOS pulling down makes an almost ideal inverter, and the same series/parallel trick builds every static [[CMOS]] gate.

**Recap from L13 (slide):** planar bulk process used up to the 28nm node; finFET below 22nm; also FDSOI.

## Layout vs cross-section

![[invxsec.webp|760]]
*Layout (top) and the cut along A–A′ (bottom). NMOS in the p-well, PMOS in the n-well; both gates tied to **In**, both drains to **Out**. Lecture 14 slide 4.*

![[invcolor.webp|760]]
*Layout coloring conventions. Lecture 14 slide 5.*

*Each color is one mask from the [[CMOS process]] loop, and the cross-section uses the same material colors as slide 10 of L13.*

## Layout design rules

"Contract between the designer and the fab."

![[invrules.webp|760]]
*The 11 rules, numbered on the layout. Lecture 14 slide 6.*

*Breaking any of these is a [[DRC]] violation, the same "zero DRCs" you needed in Lab 3 Q8.*

## An n-channel MOS transistor

![[nmosch.webp|700]]
*Top: V<sub>GS</sub> < V<sub>Th</sub>, off. Bottom: V<sub>G</sub> > V<sub>Th</sub>, channel forms, on. Lecture 14 slide 9.*

> [!quote] My note
> "We increase the positive charges on VG so that negative charges on the other side are attracted and the current starts flowing from the drain to the source."

> [!quote] My note
> "When Vd = 0 or when drain is empty, no leak but when Vd > 0, leakage."

Both match the slides. Slide 9: "V<sub>G</sub> > V<sub>Th</sub>, small region near the surface turns from p-type to n-type. nFet is on." Slide 8: with V<sub>G</sub> = 0 and V<sub>DS</sub> > 0, "transistor leaks I<sub>DS</sub> ~ nA."

> [!warning] Trap
> Direction words: the **electrons** (the negative charges you attracted) move source → drain; the **current** (conventional) flows drain → source. Same event, opposite arrows. And "drain is empty" really means no voltage across it: with V<sub>DS</sub> = 0 there's nothing pushing charge, so I = 0 even if the gate were on.

> [!failure] ⚠ Tripped me up
> **V<sub>Th</sub> = threshold voltage**, not Thevenin. It's the gate-to-source voltage at which enough electrons gather under the gate to form the channel. Below it the transistor is off (only nA leakage); above it, on.

| Condition | Region | What happens (slides 8–10) |
| --- | --- | --- |
| V<sub>GS</sub> < V<sub>Th</sub> | off | I = 0 if V<sub>DS</sub> = 0; leaks ~nA if V<sub>DS</sub> > 0 |
| V<sub>GS</sub> > V<sub>Th</sub>, small V<sub>DS</sub> | on, linear | "Current is proportional to V<sub>DS</sub>": a variable resistor |
| V<sub>GD</sub> < V<sub>Th</sub> (V<sub>DS</sub> > V<sub>GS</sub> − V<sub>Th</sub>) | saturation | "transistor saturates"; current levels off |

> [!failure] ⚠ Tripped me up
> Asked if saturation happens because the channel under the dielectric has limited space. Not quite: the channel doesn't fill up. Saturation is the channel **pinching off at the drain end**. The gate attracts electrons using the voltage between gate and silicon, and near the drain that voltage is only V<sub>GD</sub>. Once V<sub>GD</sub> < V<sub>Th</sub> (same as V<sub>DS</sub> > V<sub>GS</sub> − V<sub>Th</sub>), the channel vanishes right at the drain, extra V<sub>DS</sub> drops across that pinched gap, and the current stops growing. In short-channel transistors like sky130, carriers also hit a top speed first (velocity saturation, next bullet).  *(unverified)*

- **Velocity saturation:** v = μE until v ≅ 10<sup>5</sup> m/s. "All submicron transistors are velocity saturated." Drain-induced barrier lowering makes I<sub>DS</sub> keep rising a little in saturation.
- "Most of the time, we will treat MOS transistor as a switch with series resistance." The more realistic version: "It is a dimmer!" (R<sub>on</sub> when on, R<sub>off</sub> when off).

## Resistance and sizing

> [!tip] Formula
> R = ρ · L / (T · W)    R<sub>on</sub> ~ L / W

- "In a planar process, designer controls W and L." Two in series = 2R = "doubling length"; two in parallel = R/2 = "doubling width".
- Same formula as your [[CMOS process#The metal stack why power and clock go up high|metal stack note]]: wider = lower R, whether it's a wire or a transistor channel.

| sky130, W = 1µm, L = 150nm | R<sub>on</sub> |
| --- | --- |
| NMOS | 1.8V / 480µA = **3.75kΩ** |
| PMOS | 1.8V / 180µA = **10kΩ** |
| PMOS, W = 2.6µm | ≈ 3.75kΩ (matches NMOS) |

- "Electron mobility is 3.5 larger than the hole mobility", "But PMOS is less velocity saturated". So "In planar processes, PMOS is 2–3x 'weaker' than NMOS"; strain reduces the gap; "In finFET processes, NMOS and PMOS are nearly identical."
- "PMOS-to-NMOS width ratio of 2.6 roughly matches currents @1.8V."

> [!example]- Mobility (optional deep dive)
> 1. **What it is.** Put a field E across silicon and carriers drift: $v = \mu E$ (slide 16). μ is how fast a carrier drifts per unit of field.
> 2. **Why there's a limit.** Carriers keep colliding with the vibrating lattice, dopant atoms, and (in a MOSFET) the rough surface under the gate oxide. Mobility ≈ how far they get between collisions.
> 3. **Electrons beat holes.** An electron moves freely and acts "light"; a hole is a missing electron that "moves" as neighbours hop into it, so it acts "heavier". "Electron mobility is 3.5 larger than the hole mobility" (slide 15). NMOS uses electrons, PMOS uses holes.
> 4. **Mobility → current.** Current = charge in the channel × how fast it moves. Charge is set by (V<sub>GS</sub> − V<sub>Th</sub>) and W; speed by μ and V<sub>DS</sub>/L. So current ∝ μ·(W/L)·(V<sub>GS</sub> − V<sub>Th</sub>); the slides fold μ into K in "I<sub>DS</sub> ~ K(V<sub>GS</sub> − V<sub>Th</sub>)". Textbook linear-region form: I ≈ μC<sub>ox</sub>(W/L)(V<sub>GS</sub> − V<sub>Th</sub>)V<sub>DS</sub>  *(unverified)*. Lower μ is made up with bigger W.
> 5. **Why only 2–3× weaker, not 3.5×.** At high fields velocity caps near 10<sup>5</sup> m/s regardless of μ ("All submicron transistors are velocity saturated"). Electrons hit the cap sooner and waste part of their advantage; "PMOS is less velocity saturated" (slide 15). sky130: 480µA vs 180µA ≈ 2.7×, so Wp/Wn ≈ 2.6.
> 6. **Closing the gap.** "Strain reduces the difference" (slide 14): stretching or squeezing the crystal changes how heavy carriers act. In finFETs "NMOS and PMOS are nearly identical"  *(unverified: reason (fin orientation and strain favour holes) is general knowledge)*.
>
> > [!tip] Formula
> > holes heavier → lower μ → less current per µm → PMOS ~2–3× weaker (planar) → PMOS ~2.6× wider in sky130
>
> Check yourself: in a finFET process where NMOS ≈ PMOS, what Wp/Wn gives a balanced inverter?

## The inverter

- Switch model: V<sub>in</sub> = VDD → NMOS on → V<sub>OL</sub> = 0. V<sub>in</sub> = 0 → PMOS on → V<sub>OH</sub> = VDD.
- **[[VTC]]** (voltage transfer characteristic): V<sub>out</sub> vs V<sub>in</sub>. Found where I<sub>DS,n</sub> = I<sub>SD,p</sub>.
- **Switching point V<sub>M</sub>**: the input where V<sub>out</sub> = VDD/2.

| Wp/Wn (L = 150nm, VDD = 1.8V) | V<sub>M</sub> |
| --- | --- |
| 2 | 0.88V (V<sub>IL</sub> 0.75V, V<sub>IH</sub> 1.0V) |
| ~3 | 0.9V |
| 1 → 4 | "Change in Wp/Wn by a factor of 4 moves V<sub>M</sub> by <100mV" |

- **Libraries:** one logic function, many cells: sizes INVX1, X2, X3, X4…; track height (more tracks = faster but larger); threshold flavors LVT (faster, higher power), RVT, HVT (slower, lower power).

## Logic from switches

|  | Passes a good | Passes a weak |
| --- | --- | --- |
| NMOS | 0 | 1 (only reaches VDD − V<sub>Tn</sub>) |
| PMOS | 1 | 0 (only reaches \|V<sub>Tp</sub>\|) |

- Series switches = AND, parallel = OR. With inverting switches (PMOS): series → Ā·B̄ = NOR, parallel → Ā+B̄ = NAND.
- **Static complementary CMOS:** PMOS pull-up network (PUN) + NMOS pull-down network (PDN). "PUN and PDN are dual logic networks"; their functions are complementary.
- "Static CMOS gates are always inverting": AND = NAND + INV. That's your Lab 3 [[Standard cells & SkyWater 130 nm|AND2X1]] picture.
- Slide 36 quiz: which stored inputs R1–R4 implement F = AB? Try it before checking the lecture video.

> [!info] Connects to
> Lab 3: the AND2X1's two series NMOS are drawn W<sub>n</sub>×2. With "Rseries = 2R", doubling each width brings the pair back to one transistor's R<sub>on</sub>. INVX1 vs INVX2 [[drive strength]] is the same L/W idea.

## Doping, holes, and why a channel has to form


> [!quote] My notes
> "what are n type and p type"
>
> "are holes protons?"
>
> "my professor says that wjhen yhe gate voltage is positive and strong enough, eventualy enough electron pil eup so that a channel is formed. didn we already have a channel but just p type"

|  | [[n-type]] | [[p-type]] |
| --- | --- | --- |
| Dopant | group V (phosphorus): one extra electron | group III (boron): one missing electron |
| Majority carrier | electrons | [[hole\|holes]] (act as +) |
| Mobility | higher | 2–3× lower |

> [!warning] Trap
> Same symbols, different meanings: **n+ / p−** = doping level (heavy / light); **+++ / −−−** on the slide's gate = actual charge. Doped silicon is still neutral.

> [!failure] ⚠ Tripped me up
> Asked if holes are protons. A hole is the **absence** of an electron in a bond. Neighbours hop into it, so the gap moves the opposite way and acts like a + charge. Protons never move.

> [!failure] ⚠ Tripped me up
> Thought the p-region was already "a channel, just p-type". A channel is a continuous path of the **same carrier** from source to drain. n+ → p− → n+ is two back-to-back diodes: one is always reverse-biased, so I = 0. Inversion turns the surface n-type, giving n+ → n → n+ with no junction to cross. That's the [[inversion layer]].

## PMOS I–V notation

> [!quote] My note
> "in this case does vgs determine the slope"

|  | NMOS | PMOS |
| --- | --- | --- |
| Control | V<sub>GS</sub> | **V<sub>SG</sub>** |
| Across channel | V<sub>DS</sub> | V<sub>SD</sub> |
| Current | I<sub>DS</sub> | I<sub>SD</sub> (source → drain) |
| On when | V<sub>GS</sub> > V<sub>Th</sub> | V<sub>SG</sub> > \|V<sub>Th</sub>\| |

Subscripts are flipped so every PMOS quantity is positive and its curves look like NMOS curves. **V<sub>SG</sub> picks the curve** (steeper initial slope = lower R<sub>eq</sub>, higher plateau); **V<sub>SD</sub> moves along it** (linear, then bends into saturation).

## Non-complementary gates

| PUN | PDN | Out | Verilog |
| --- | --- | --- | --- |
| on | off | VDD | 1 |
| off | on | GND | 0 |
| off | off | floating | **z** |
| on | on | VDD–GND fight | **x** |

Complementary CMOS (dual PUN/PDN) can only reach the first two rows. Without duality, z gives an undefined, leaky, noise-sensitive output and x burns static current at an intermediate voltage. Same X/Z semantics as [[X vs Z]] in Lab 5.

---
**Builds on:** [[CMOS process]]
**Leads to:** [[Standard cells & SkyWater 130 nm]], noise margins, gate delay (RC model)
