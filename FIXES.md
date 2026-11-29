# Revision Notes

Changes made to the schematic and layout before release.

**Status:** DRC 0 errors, 0 unconnected. ERC 0 errors.

## Schematic (`Buck_Converter.kicad_sch`)
- **U2 (LM74700):** symbol orientation corrected so all pins land on their nets. GATE and GND are now on the correct pins.
- **D4 (red LED):** cathode moved from VBAT_F to GND so the LED indicates battery power.

## PCB (`Buck-Booster-Convertor.kicad_pcb`)
- **Zone priorities.** GND is set to the lowest priority on F.Cu so the 4S, 12V, VBAT_F and SW pours fill fully.
- **Ground returns.** The input caps (C8–C19, C31), output caps (C20–C29), Q4 source, D2 and U2 all have direct ground connections.
  - The 4S pour sits below the input-cap row and the 12V pour above the output-cap row, so ground reaches the cap returns.
  - Dedicated GND vias were added at D2, U2 and the Q4 source.
- **Battery input.** The VBAT_F pour connects J2 to both Q5 and Q6. The U2 4S sense line runs on In2 and the LM74700 gate trace on B.Cu.
- **Ground planes.** Solid GND on In1 and In2, with stitching vias wherever all four layers are ground.
- **Gate drive at U1.** HO, LO and BST are narrowed to 0.25–0.3 mm at the 0.5 mm-pitch pins, and LO is rerouted for clearance.
- **Detail fixes.**
  - U1 pin 12 (PGND) is tied to the exposed pad.
  - The R4–C3 and D3–R17 connections are completed.
  - R12 is offset 0.25 mm for courtyard clearance.
  - Min hole is set to 0.2 mm for U1's thermal vias.
- **Board outline.** The board is 124.4 × 50.2 mm with the XT90s overhanging the edge about 3 mm. The mounting holes are inset to match, and the ground-plane outlines are squared to the board edge.
