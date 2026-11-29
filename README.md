# UNCC Robotics: 4S → 12 V Buck Regulator, Fall 2026

A high-current synchronous buck converter for **49er Robotics**. It takes a 4S lithium pack straight off an XT90 and delivers a regulated **12 V** rail. It has ideal-diode reverse-polarity protection and a surge clamp on the input. Designed in KiCad 10 by **Tariq Khalaf**.

![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)
![KiCad 10](https://img.shields.io/badge/KiCad-10-314CB0.svg)
![DRC](https://img.shields.io/badge/DRC-0%20errors-2ea44f.svg)
![Layers](https://img.shields.io/badge/PCB-4%20layers-c83434.svg)

<p align="center">
  <img src="images/board-angled.png" alt="3D render of the buck regulator board" width="820">
</p>

## At a Glance

| | |
|---|---|
| **Input** | 4S Li-ion / LiPo, 12.8–16.8 V, through an XT90 (J2) |
| **Output** | 12.0 V through an XT90 (J1) |
| **Controller** | TI LM5145 synchronous buck controller (U1) |
| **Power stage** | 2 high-side + 2 low-side TI CSD18512Q5B MOSFETs, 1.0 µH Vishay IHLP-6767 inductor |
| **Input protection** | TI LM74700 ideal-diode controller driving 2 more CSD18512Q5B (reverse polarity), SMDJ20CA TVS (surge) |
| **Capacitance** | In: 10 × 10 µF ceramic + 2 × 220 µF electrolytic. Out: 10 × 22 µF ceramic + 2 × 330 µF electrolytic |
| **Extras** | Switch-node RC snubber, input undervoltage lockout, green (12 V) and red (battery) status LEDs |
| **Board** | 124.4 × 50.2 mm, 4 layers, 1.6 mm, 4 × M4 mounting holes |
| **Assembly** | Every SMD part on the top side, so one reflow pass. The XT90s are hand-soldered after. |

## How It Works

```mermaid
flowchart LR
    BAT["4S battery<br/>XT90 J2"] --> TVS["SMDJ20CA<br/>surge clamp"]
    TVS --> RP["Reverse-polarity<br/>LM74700 + Q5/Q6"]
    RP --> CIN["Input caps<br/>10×10 µF + 2×220 µF"]
    CIN --> HS["High side<br/>Q1 ∥ Q2"]
    HS --> SW(("SW node"))
    LS["Low side<br/>Q3 ∥ Q4"] --> SW
    SW --> L["1.0 µH<br/>IHLP-6767"]
    L --> COUT["Output caps<br/>10×22 µF + 2×330 µF"]
    COUT --> OUT["12 V out<br/>XT90 J1"]
    CTRL["LM5145<br/>controller"] -. HO .-> HS
    CTRL -. LO .-> LS
    COUT -. feedback .-> CTRL
```

The LM5145 switches the high-side and low-side MOSFET pairs, alternating between them, and chops the battery voltage into pulses. The inductor and output capacitors smooth those pulses into a steady 12 V. A divider (R9 / R14) feeds the output back to the controller, which adjusts the duty cycle to hold it at 12.0 V.

On the input, the LM74700 drives Q5/Q6 as an "ideal diode". A battery plugged in backwards is blocked, without the voltage drop a real diode would add.

## Schematic

| Sheet | What's on it |
|---|---|
| `Buck-Booster-Convertor.kicad_sch` | Top level: links to the converter sheet |
| `Buck_Converter.kicad_sch` | The whole circuit: input protection, LM5145 controller, power stage, output filter, status LEDs |

📄 **[Schematic PDF](docs/Buck-Booster-Convertor-schematic.pdf)**: readable without KiCad.

## Board

<table>
  <tr>
    <td align="center"><b>Front</b></td>
    <td align="center"><b>Back</b></td>
  </tr>
  <tr>
    <td><img src="images/board-front.png" alt="Front of the board, looking down its length toward the input XT90" width="420"></td>
    <td><img src="images/board-back.png" alt="Back of the board: team credits, 49er Robotics logo, Docs and GitHub QR codes" width="420"></td>
  </tr>
</table>

The back carries the team credits, the 49er Robotics logo, and QR codes to the docs and to this repo.

**Side profile.** The tallest parts are the XT90s and the electrolytic capacitors.

<p align="center">
  <img src="images/board-side-angle.png" alt="Side view of the board at an angle" width="820">
</p>

## PCB Layout

Four copper layers, each shown on its own. The bottom layer is mirrored so it reads as if you flipped the board over.

<p align="center">
  <img src="images/pcb-layers.png" alt="Each copper layer: top, inner 1, inner 2, bottom" width="900">
</p>

| Layer | Job |
|---|---|
| **Top (F.Cu)** | Wide copper pours carry the high current: battery input, 4S, switch node, 12 V output |
| **Inner 1 (In1.Cu)** | Unbroken ground plane right under the power stage, for a tight current loop and low noise |
| **Inner 2 (In2.Cu)** | Second ground plane, plus one short 4S jumper |
| **Bottom (B.Cu)** | Gate-drive traces from the controller to the MOSFETs, ground pour, team artwork |

All layers together, as shown in the KiCad PCB editor:

<p align="center">
  <img src="images/pcb-editor.png" alt="KiCad PCB editor view with all layers visible" width="900">
</p>

## Building It

- **Reflow:** every SMD part is on the top, so stencil, place and reflow once. Use a hot plate **longer than 125 mm**, or the ends won't reach temperature.
- **Thermal mass:** the 4 layers of solid planes and the big inductor soak up heat. Expect a longer preheat than a small board, and leaded or low-temperature paste is the most forgiving.
- **U1 (LM5145):** 0.5 mm pitch with a thermal-via center pad. Use a light paste layer on the pad, then check for bridges under magnification.
- **XT90s last:** hand-solder J1 and J2 after reflow with a large tip and plenty of heat. They tie into big copper pours.
- **Fuse:** there's no fuse on the board. Put an inline fuse in the battery lead.

## Status

- [x] Schematic complete: ERC 0 errors
- [x] PCB routed with power and ground planes: DRC 0 errors, 0 unconnected
- [ ] Boards ordered
- [ ] Assembled and bench tested

See [`FIXES.md`](FIXES.md) for the layout and schematic corrections made before release.

## Folder Layout

```
Buck-Booster-Convertor/
├── Buck-Booster-Convertor.kicad_pro   KiCad project (open this)
├── Buck-Booster-Convertor.kicad_sch   Top-level schematic
├── Buck_Converter.kicad_sch           Buck converter sub-sheet (the actual circuit)
├── Buck-Booster-Convertor.kicad_pcb   PCB layout
├── fp-lib-table                       Tells KiCad where the project's footprint libraries are
├── docs/
│   └── Buck-Booster-Convertor-schematic.pdf   Schematic PDF (no KiCad needed)
├── images/                            Renders and layer plots used in this README
├── lib/                               Parts made for this board (not in KiCad's stock libraries)
│   ├── Buck_Converter.pretty/         Footprints: CSD18512Q5B MOSFET, XT90 male/female, ATO fuse holder
│   ├── Logos.pretty/                  Board artwork: 49er Robotics logo, QR codes
│   └── 3d-models/                     3D models (.step/.wrl) used by the footprints above
├── FIXES.md                           Corrections made to the layout and schematic
├── LICENSE                            CC BY 4.0 license text
└── CITATION.cff                       How to cite this design
```

The KiCad design files must stay together in the top folder. Everything custom lives under `lib/`. Paths use `${KIPRJMOD}` (the project folder), so the project works wherever it is cloned.

### Modifying the Design

- **Circuit changes:** edit `Buck_Converter.kicad_sch`, then run *Update PCB from Schematic* in the PCB editor.
- **Adding a custom part:** put its footprint in `lib/Buck_Converter.pretty/` and its 3D model in `lib/3d-models/`, then reference the model as `${KIPRJMOD}/lib/3d-models/<file>`.
- **Updating the PDF:** in the schematic editor, *File → Plot* to `docs/` (or `kicad-cli sch export pdf`).

## Opening the Project

1. Install [KiCad](https://www.kicad.org/) 10 or newer.
2. Clone or download this repository.
3. Open `Buck-Booster-Convertor.kicad_pro` in KiCad.

## License

© 2026 Tariq Khalaf. This design is licensed under the [Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See [`LICENSE`](LICENSE) for the full text.

You are free to use, modify, build, share, and sell this design, including commercially, **as long as you give credit**.

### How to Credit

If you use, modify, or share this design (or anything derived from it), you must:

1. **Credit the author:** Tariq Khalaf
2. **Link to the original:** https://github.com/TariqKF/UNCC_ROBOTICS_BUCK_REG_FALL_2026
3. **Link to the license:** https://creativecommons.org/licenses/by/4.0/
4. **Say if you made changes**

Example attribution:

> Based on "Synchronous Buck Converter" by Tariq Khalaf (https://github.com/TariqKF/UNCC_ROBOTICS_BUCK_REG_FALL_2026), licensed under CC BY 4.0. Modified by [your name].

For physical boards, put the credit in your documentation, README, or product listing.

## Disclaimer

This design is provided as-is, without warranty of any kind. It handles high currents from lithium battery packs. Build and use it at your own risk.
