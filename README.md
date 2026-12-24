# 4ch-Active-Mixer

A compact, low-noise **4-channel active audio mixer** designed and simulated in **KiCad 10**, built around a single **TL072** dual JFET-input operational amplifier powered from a **±15 V** dual supply.

> **Hardware Status:** Rev 1 — electrically simulated in KiCad/Ngspice and ERC/DRC-verified; not yet fabricated or bench-tested.

- **Stage 1 (`U1A`)**: 4-channel inverting summing amplifier (`100 kΩ` summing & feedback resistors, `A10k` logarithmic channel level pots, `2.2 µF` WIMA MKS2 film input coupling caps).
- **Stage 2 (`U1B`)**: Unity-gain inverting amplifier (`R12 = R10 = 10 kΩ`) that restores non-inverting output polarity while keeping Stage 2 thermal noise low.
- **Output stage**: `1 kΩ` build-out resistor (`R11`), `47 µF` bipolar (non-polarized) coupling capacitor (`C9`), and `100 kΩ` output bleed resistor (`R13`).
- **Power supply protection**: `1N5819` Schottky reverse-polarity protection diodes (`D1`, `D2`), `10 µF` bulk electrolytics (`C7`, `C8`), and `100 nF` local ceramic decoupling (`C5`, `C6`).
- **PCB**: `100 × 80 mm` 2-layer through-hole board with `4 × M3` corner mounting holes and a continuous bottom-layer (`B.Cu`) ground plane, passing KiCad ERC and DRC with **0 errors, 0 warnings, and 0 unconnected items**.

---

## Verified Electrical Performance (KiCad / Ngspice)

Simulated with `1N5819` diode models, a datasheet-matched `TL072` dual op-amp macromodel (`Aol = 106 dB`, `GBW = 3 MHz`, `18 nV/√Hz`, `1.4 mA/amp`), and a `10 kΩ` downstream line load (`R14`):

| Parameter | Measured (Sim) | Notes |
|---|---|---|
| Supply Rails (post-diode) | **+14.81 V / −14.81 V** | From ±15 V input through `1N5819` (~0.19 V drop) |
| Quiescent Supply Current | **2.80 mA / rail** | `2 × 1.4 mA` per TL072 section |
| DC Output Offset (`VOUT`) | **0.00 V** | Zero DC leakage into load |
| Op-Amp Stage Gain (`U1B_OUT`, 1 kHz) | **−0.0006 dB** | Exact unity gain, `0°` phase (non-inverting) |
| Loaded Output Gain (`VOUT`, 1 kHz, 10 kΩ load) | **−0.907 dB** | Expected `R11` / `(R13 ∥ 10 kΩ)` divider |
| −3 dB Bandwidth (`VOUT`) | **7.9 Hz – 581 kHz** | Verified on AC sweep |
| 20 Hz – 20 kHz Flatness (`VOUT`) | **0.635 dB** | `−1.55 dB` @ 20 Hz to `−0.912 dB` @ 20 kHz |
| Integrated Output Noise (20 Hz – 20 kHz) | **17.1 µV rms** | Reduced by using `10 kΩ` on Stage 2 (`R12`/`R10`) |
| 4-Channel Transient Summing | **Clean ±2.9 Vpk @ `VOUT`** | `4 × 1 Vpk` (`440 / 880 / 1320 / 1760 Hz`), zero clipping |

---

## Repository Structure

```text
.
├── 4ch-Active-Mixer/                           # Main KiCad 10 hardware project (schematic + routed PCB)
│   ├── 4ch-Active-Mixer.kicad_pro
│   ├── 4ch-Active-Mixer.kicad_sch              # 0 ERC errors / 0 warnings
│   ├── 4ch-Active-Mixer.kicad_pcb              # 0 DRC errors / 0 warnings / 0 unconnected
│   └── 3dmodels/                               # Local 3D STEP models (WQP-PJ398SM jacks & ALPS RK09K pots)
├── 4ch-Active-Mixer-Simulation/                # Standalone KiCad 10 SPICE simulation project
│   ├── 4ch-Active-Mixer-Simulation.kicad_pro
│   ├── 4ch-Active-Mixer-Simulation.kicad_sch
│   ├── 4ch-Active-Mixer-Simulation.wbk         # Saved OP, AC, and TRAN simulator analyses
│   ├── models.lib                              # Local TL072_DUAL & 1N5819 SPICE models (relative path)
│   └── Values/                                 # KiCad simulator verification screenshots
├── manufacturing/
│   ├── 4ch-Active-Mixer-gerbers.zip            # Ready-to-order 2-layer fabrication ZIP (Gerbers + PTH/NPTH drills)
│   ├── 4ch-Active-Mixer-BOM.csv                # Grouped Bill of Materials
│   └── 4ch-Active-Mixer.step                   # Full 3D populated PCB STEP assembly export
├── docs/images/                                # Exported schematic & PCB renders
├── LICENSE
└── README.md
```

---

## Schematic & PCB Layout

### Schematic
![Schematic](docs/images/schematic.png)

### 2-Layer PCB Layout (`100 × 80 mm`)
![2D PCB Layout](docs/images/pcb_layout_2d.png)

| Top Side (3D) | Bottom Side (3D — Solid GND Plane) |
|---|---|
| ![PCB 3D Top](docs/images/pcb_3d_top.png) | ![PCB 3D Bottom](docs/images/pcb_3d_bottom.png) |

---

## Simulation Results

| DC Operating Point | 20 Hz – 20 kHz Flatness (`0.635 dB`) |
|---|---|
| ![DC Operating Point](4ch-Active-Mixer-Simulation/Values/Dc-point.png) | ![20 Hz - 20 kHz Flatness](4ch-Active-Mixer-Simulation/Values/Flatness.png) |

| −3 dB Bandwidth (`7.88 Hz – 581 kHz`) | 4-Channel Transient Summing |
|---|---|
| ![Bandwidth](4ch-Active-Mixer-Simulation/Values/Flatness%20and%20bw.png) | ![Transient Summing](4ch-Active-Mixer-Simulation/Values/Trans.png) |

### Running the Simulation Locally
1. Open `4ch-Active-Mixer-Simulation/4ch-Active-Mixer-Simulation.kicad_pro` in **KiCad 10**.
2. Open the schematic (`4ch-Active-Mixer-Simulation.kicad_sch`) and click **Inspect → Simulator**.
3. `models.lib` is referenced by relative path and `4ch-Active-Mixer-Simulation.wbk` contains the saved **OP**, **AC**, and **TRAN** analyses — just press **Run**.

---

## Bill of Materials

Full CSV available at [`manufacturing/4ch-Active-Mixer-BOM.csv`](manufacturing/4ch-Active-Mixer-BOM.csv):

| Designator | Value | Qty | Footprint | Notes |
|---|---|---:|---|---|
| `U1` | `TL072` | 1 | `DIP-8_W7.62mm` | Dual low-noise JFET op-amp (socket optional) |
| `D1, D2` | `1N5819` | 2 | `D_DO-41_P10.16mm` | 40 V 1 A Schottky reverse-polarity protection |
| `C1–C4` | `2.2 uF` | 4 | `C_Rect_L7.2mm_W4.5mm_P5.00mm` | WIMA MKS2 film input coupling caps |
| `C5, C6` | `100 nF` | 2 | `C_Disc_D5.0mm_P5.00mm` | Local supply decoupling |
| `C7, C8` | `10 uF` | 2 | `CP_Radial_D5.0mm_P2.00mm` | Supply bulk electrolytic (≥25 V) |
| `C9` | `47 uF BP` | 1 | `C_Radial_D8.0mm_P3.50mm` | Bipolar (non-polarized) electrolytic (≥25 V) |
| `R1–R3, R8, R9, R13` | `100k` | 6 | `R_Axial_DIN0207_P10.16mm` | 1% metal film recommended |
| `R10, R12` | `10k` | 2 | `R_Axial_DIN0207_P10.16mm` | 1% metal film (Stage 2 unity inverter) |
| `R11` | `1k` | 1 | `R_Axial_DIN0207_P10.16mm` | Output isolation / build-out resistor |
| `R4–R7` | `A10k` | 4 | `Potentiometer_Alps_RK09K_Single_Vertical` | 10 kΩ audio (log) taper channel pots |
| `J1–J5` | `AudioJack2` | 5 | `Jack_3.5mm_QingPu_WQP-PJ398SM_Vertical` | 3.5 mm mono TS jacks (`J1–J4` in, `J5` out) |
| `J6` | `Conn_01x03_Pin` | 1 | `TerminalBlock_Phoenix_MKDS-1,5-3-5.08` | 3-pin 5.08 mm power header (`+15V / GND / -15V`) |

---

## Fabrication Files

Download from the [**v1.0.0** Release](https://github.com/Deyasax/4ch-Active-Mixer/releases/tag/v1.0.0) or directly from [`manufacturing/`](manufacturing/):
- [`manufacturing/4ch-Active-Mixer-gerbers.zip`](manufacturing/4ch-Active-Mixer-gerbers.zip) — 2-layer PCB files (`100 × 80 mm`, `1.6 mm` FR-4, 1 oz copper, HASL or ENIG)
- [`manufacturing/4ch-Active-Mixer-BOM.csv`](manufacturing/4ch-Active-Mixer-BOM.csv) — Grouped Bill of Materials
- [`manufacturing/4ch-Active-Mixer.step`](manufacturing/4ch-Active-Mixer.step) — 3D PCB STEP model

---

## License & Credits

* **Circuit, PCB, Simulation & Documentation:** Released under the [MIT License](LICENSE).
* **Bundled 3D STEP Models** (retain their original upstream licenses):
  * `WQP-PJ398SM.step` (3.5 mm vertical jack) — from [4ms/4ms-kicad-lib](https://github.com/4ms/4ms-kicad-lib) (Unlicense)
  * `ALPS-RK09K.step` (Alps RK09K vertical potentiometer) — from [dhaillant/kicad-3dmodels](https://github.com/dhaillant/kicad-3dmodels) (GPL-3.0)
