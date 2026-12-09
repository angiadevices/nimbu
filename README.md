# Nimbu: No-Input Mixing Board Utility

**Nimbu** (Hindi for *lemon*, and short for **N**o-**I**nput **M**ixing **B**oard **U**tility) is a pocket-sized, 9V battery-powered, 4-channel analog utility mixer and cableless No-Input Mixing Board (NIMB) built entirely from inexpensive, easy-to-source through-hole (THT) parts.

Using switched 3.5mm jacks, Nimbu internally cross-patches two complementary feedback loops (one routed through an active **2-band Baxandall EQ** and the other through an **LED soft-clipped summing bus**) so you can play generative drones, resonant sweeps, and chaotic rhythmic pulses with **zero patch cables**. Plugging external gear into the jacks automatically breaks the internal loops and turns it into a 4-channel utility mixer or dub-style FX feedback loop.

![Nimbu Signal Flow Diagram](1796821320734.png)


---

## Features

* **Three Modes in One Box:**
  1. **Cableless Pocket NIMB:** Zero cables required. Turn up Channel 1 and 2 Gain/Aux sends to ignite self-oscillation and sculpt pitch/timbre with the 2-band EQ.
  2. **External FX / Dub Feedback Loop:** Patch any guitar pedal or filter from `AUX SEND` back into `CH1 IN` (or any open channel) to inject external processing directly into the feedback path.
  3. **4-Channel Analog Mixer:** Plugging cables into `CH1-CH4` disconnects the internal feedback normals for clean utility mixing.
* **Playable Feedback Architecture:**
  * **+20.8 dB (11x) AC Gain per Channel** with 1x DC gain and `VREF`-referenced pots/mute switches for zero DC pot scratch or switch pops.
  * **Percussive Mute Switches (`SW1-SW4`):** Mute channels cleanly in mixer mode, or flick them in NIMB mode to "ping" and choke feedback oscillations.
  * **Anti-Parallel Red LED Soft Limiter (`D2`, `D3`):** Tames sudden rail-to-rail feedback spikes at ~1.5-1.8V peak while adding warm harmonic saturation and acting as a visual clip indicator.
* **DIY & Budget-PCB Friendly:**
  * Built around just **2x TL074** quad op-amps (14-pin DIP) and standard through-hole passives.
  * Designed to fit within **100 mm x 100 mm** on a standard 2-layer PCB for minimum prototype fabrication cost.
  * ~11 mA quiescent draw.

---

## Signal Flow & Circuit Architecture

Nimbu uses **3.5mm switched TS jacks** (`PJ398SM` / `AudioJack2_SwitchT`), where each jack's normalled tip pin (`TN`) disconnects automatically when a plug is inserted:

```text
  [CH1 IN] ──(Tip)─────────────────────► Ch1 Preamp (0°) ──┬──► Main Bus (U2B, 180°)
     ▲                                                     └──► Aux Bus  (U2C, 180°)
   [TN] ◄── 1kΩ ── 10µF ── EQ_OUT (U2D, 180°) ◄── Baxandall EQ ◄── EQ_IN ──┬──► 10µF ── 1kΩ ──► [AUX SEND]
                                                                          └──► (into U2D EQ)

  [CH2 IN] ──(Tip)─────────────────────► Ch2 Preamp (0°) ──┬──► Main Bus (U2B, 180° + Red LED Soft-Clip)
     ▲                                                     └──► Aux Bus  (U2C)
   [TN] ◄── 1kΩ ── 10µF ── (Pre-Master Main Bus)

  [CH3 IN] & [CH4 IN] : [TN] tied to GND (silent when unplugged)
```

### Op-Amp Allocation (`2x TL074`)

| IC Section | Function | Phase | Circuit Details |
| :--- | :--- | :---: | :--- |
| **`U1A`** | Virtual Ground (`VREF`) | N/A | Unity-gain buffer for 100k / 100k + 47µF divider (+4.5V bias rail) |
| **`U1B, U1C, U1D, U2A`** | Channels 1-4 Preamp | 0° | Non-inverting stages (100k feedback, 10k + 10µF series to GND; +20.8 dB AC gain) |
| **`U2B`** | Main Summer & Limiter | 180° | Inverting summer (22k || 100pF) + anti-parallel red LEDs; feeds `CH2 TN` & `MAIN OUT` |
| **`U2C`** | Aux / Feedback Summer | 180° | Inverting summer (100k || 47pF); splits pre-EQ to `AUX SEND` and into `U2D` |
| **`U2D`** | 2-Band Baxandall EQ | 180° | Active Bass (±17.7 dB) & Treble (±16.7 dB) shelves; feeds `CH1 TN` |

### Why Two Feedback Loops?
* **Loop 1 (`CH1 -> Aux -> U2C -> U2D Baxandall EQ -> CH1`):** Because `U2C` and `U2D` both invert, their net phase shift is **0° (in-phase)**, sustaining immediate tonal oscillation whose frequency shifts across the Bass and Treble controls.
* **Loop 2 (`CH2 -> Main Bus U2B -> CH2`):** Cross-couples a **180° inverted, LED-saturated** path into the mixer, creating sub-harmonics, rhythmic motorboating, and cross-modulated textures when blended with Channel 1.

---

## Bill of Materials (BOM)

### Semiconductors & ICs
| Qty | Reference | Part | Package / Footprint | Notes |
| :---: | :--- | :--- | :--- | :--- |
| 2 | `U1, U2` | **TL074** Quad JFET Op-Amp | `DIP-14_W7.62mm` | Use 14-pin sockets to audition pin-compatible quads (e.g., LM324 for lo-fi grit) |
| 1 | `D1` | **1N5819** (or `1N5817`) | `DO-41` THT | Reverse-polarity protection Schottky diode |
| 2 | `D2, D3` | **Red LED** (3mm or 5mm) | `LED_D3.0mm` / `D5.0mm` | Anti-parallel soft-clipping diodes on Main Bus |

### Potentiometers (11 Total)
| Qty | Reference | Value | Taper | Role |
| :---: | :--- | :--- | :--- | :--- |
| 4 | `RV1, RV3, RV5, RV7` | **A50k** *(or **A10k**)* | Log | Channel 1-4 Input Gain |
| 4 | `RV2, RV4, RV6, RV8` | **A50k** *(or **A10k**)* | Log | Channel 1-4 Aux / Feedback Send |
| 1 | `RV9` | **A10k** | Log | Master Output Volume |
| 2 | `RV10, RV11` | **B100k** | Linear | Baxandall Bass (`RV10`) & Treble (`RV11`) |

> **Single-Value Pot Tip (All-10k BOM):**
> You can swap `RV1-RV8` from `A50k` to standard **`A10k`** (or `B10k`) with **zero resistor/capacitor changes**. If you also want `RV10` and `RV11` to be **`B10k`**, scale the Baxandall EQ passives by 10x: change `R31, R36` (`15k -> 1.5k`), `R32, R33` (`2.2k -> 330Ω`), `C17, C18` (`22nF -> 220nF`), and `C16` (`4.7nF -> 47nF`).

### Capacitors
| Qty | Reference | Value | Type / Footprint |
| :---: | :--- | :--- | :--- |
| 1 | `C1` | **100µF / 16V** | Polarized Electrolytic (`CP_Radial_D6.3mm_P2.50mm`) |
| 1 | `C2` | **47µF / 16V** | Polarized Electrolytic (`CP_Radial_D6.3mm_P2.50mm`) |
| 7 | `C5, C7, C9, C12, C14, C19, C20` | **10µF / 16V** | Polarized Electrolytic (`CP_Radial_D5.0mm_P2.00mm`) |
| 4 | `C4, C6, C8, C11` | **1µF** | Box Film (`C_Rect_L7.2mm_W2.5mm_P5.00mm`) |
| 2 | `C3, C10` | **100nF** | Ceramic / Film (`P5.00mm`), IC power decoupling |
| 2 | `C17, C18` | **22nF** | Film / Ceramic (`P5.00mm`), Baxandall Bass |
| 1 | `C16` | **4.7nF** | Film / Ceramic (`P5.00mm`), Baxandall Treble |
| 1 | `C13` | **100pF** | Ceramic (`P5.00mm`), Main Bus stability |
| 1 | `C15` | **47pF** | Ceramic (`P5.00mm`), Aux Bus stability |

### Resistors (1/4W Axial THT)
| Qty | Reference | Value | Role |
| :---: | :--- | :--- | :--- |
| 1 | `R29` | **470Ω** | Main Output short-circuit protection |
| 7 | `R4, R10, R16, R22, R28, R34, R37` | **1kΩ** | Op-amp input series resistors & jack output isolation |
| 2 | `R32, R33` | **2.2kΩ** | Baxandall Treble network |
| 4 | `R5, R11, R17, R23` | **10kΩ** | Channel gain divider bottom resistors |
| 2 | `R31, R36` | **15kΩ** | Baxandall Bass network |
| 5 | `R7, R13, R19, R25, R26` | **22kΩ** | Main summing resistors (4x) & Main Bus feedback |
| 4 | `R8, R14, R20, R24` | **47kΩ** | Aux summing resistors (4x) |
| 12 | `R1-R3, R6, R9, R12, R15, R18, R21, R27, R30, R35` | **100kΩ** | `VREF` divider (2x), input/output pulldowns (5x), channel & Aux feedback (5x) |

### Jacks, Switches & Hardware
| Qty | Reference | Part | Notes |
| :---: | :--- | :--- | :--- |
| 6 | `J1-J6` | **3.5mm Mono Switched TS Jack** | `PJ398SM` (`CH1-CH4 IN`, `AUX SEND`, `MAIN OUT`) |
| 4 | `SW1-SW4` | **SPST Toggle or Momentary Switch** | Channel 1-4 Mute / Ping (`2.54mm` 2-pin header for panel wiring) |
| 1 | `BT1` | **9V Battery Snap Clip** | With optional inline SPST power switch (`SW_PWR`) |
| 4 | `H1-H4` | **M3 Mounting Holes** | 3.2 mm corner mounting holes |

---

## Build & Tuning Notes

1. **First Power-Up Check:** Before inserting `U1` and `U2` into their sockets, connect a 9V battery and verify `+9V` on Pin 4 and `GND` on Pin 11 of both IC sockets. Install `U1` and confirm `VREF` measures **~4.5V**.
2. **Baxandall Pot Orientation:** Ensure `Pin 3` (CW) faces `EQ_IN` and `Pin 1` (CCW) faces `EQ_OUT` on both `RV10` and `RV11` so turning clockwise boosts Bass and Treble.
3. **Lowering the NIMB Pitch Range:** If you prefer deeper sub-bass drones and slower rhythmic clicks over high-pitched sine whistles, double the Baxandall EQ capacitors (`22nF -> 47nF` and `4.7nF -> 10nF`).
4. **Headphone Monitoring:** `MAIN OUT` is sized for line-level inputs (audio interfaces, mixers, guitar amps, portable speakers). Driving low-impedance (32Ω) headphones directly will be quiet unless followed by a small headphone buffer.

---

## License

This project is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)**. You are free to share, build, adapt, and remix this design for non-commercial purposes, provided you give appropriate credit and distribute your contributions under the same license.
````[cite: 2, 3, 4, 5]
