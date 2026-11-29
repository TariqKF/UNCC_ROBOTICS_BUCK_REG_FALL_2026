# Fixes (2026-11-29)

These corrections were made to the layout and schematic before release. Later, the board was also trimmed from 130 to 124 mm long, the mounting holes were moved in, and the ground-plane outlines were squared to the board edge.

**Result:** DRC 0 errors, 0 unconnected; ERC 0 errors. Only cosmetic silkscreen warnings remain, plus "extra footprint" notes for the 4 board-only mounting holes.

## Schematic (`Buck_Converter.kicad_sch`)
- **U2 (LM74700) had been rotated and mirrored by accident.** None of its pins touched their wires, and GATE and GND were swapped. Restored to its original orientation.
- **Red LED D4 could never light.** Its cathode and its resistor both went to VBAT_F. The cathode now goes to GND (new GNDREF symbol `#PWR031`).

## PCB (`Buck-Booster-Convertor.kicad_pcb`)
- **Zone priorities.** The full-board GND pour on F.Cu outranked every power pour, so 4S, 12V, VBAT_F and SW were starved. GND is now the lowest priority.
- **Isolated ground pads (would not have worked).** The GND pads of all input caps (C8–C19, C31), all output caps (C20–C29), the Q4 source, D2 (TVS) and U2 GND were trapped inside power pours with no path to ground.
  - 4S was cut back above the input-cap row and 12V below the output-cap row.
  - A 4S strip was added under the input caps' 4S pads.
  - GND vias were added for D2, U2 and Q4.
- **Battery input split.** A 4S trace looped through the VBAT_F pour, and the LM74700 gate trace walled off Q6. Only Q5 was carrying battery current. The 4S feed for U2 now runs on In2 and the gate trace on B.Cu.
- **Ground planes.**
  - Added a GND plane on In2 (it was empty).
  - Removed a duplicate In1 GND zone.
  - Added stitching vias wherever all four layers are ground.
- **Gate-drive routing at U1.** HO, LO and BST were too wide for the 0.5 mm pin pitch (one gap was 0.05 mm to C4). They were narrowed to 0.25–0.3 mm next to the IC, and LO was rerouted.
- **Small fixes.**
  - Connected U1 pin 12 (PGND) to the exposed pad.
  - Added the missing R4–C3 and D3–R17 connections.
  - Moved R12 0.25 mm (courtyard overlap with R16).
  - Removed a dangling via.
  - Min hole is now 0.2 mm (U1's thermal vias; standard for 4-layer fabs).

## Still worth your attention
- **Q4 source to ground.** It goes through 4 vias, because the HO trace on B.Cu blocks a direct pour to Q3. That's fine for moderate current. For 20 A+ consider moving HO so Q3/Q4 sources share one pour.
- **No fuse on the board.** Use an inline fuse in the battery lead.
- **Current limit.** R12 = 196 Ω gives roughly a 30 A valley limit. Check it in TI's LM5145 calculator.
- **Silkscreen.** Reference text overlaps pads. Fabs clip this automatically, but tidy it if you want a clean board.
