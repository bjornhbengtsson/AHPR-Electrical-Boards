# AHPR Lotus Power Management and Controls Board (Rev 3, 4 layers)

Raspberry Pi 3 A+ HAT that handles battery input and protection, 5 V / 3.3 V regulation, actuator power, the Dynamixel bus and safety control for AHPR Lotus. Designed in Altium Designer 26.

Rev 3 is the Rev 2 board moved from 2 layers to 4 layers. The schematic, parts, placement, outline and silkscreen are unchanged from Rev 2. Rev 2 stays in `AHPR_Power_Management_and_Controls_Board/`.

## Opening the project

Open `AHPR_Power_Management_and_Controls_Board_Rev3.PrjPcb` in Altium Designer. Component libraries are in `Libraries/`: schematic symbols in `SchLib/`, footprints in `PcbLib/` and STEP models in `3D_Models/`.

## Stackup

JLCPCB standard 4-layer build JLC04161H-7628, 1.6 mm, no extra charge.

| Layer | Use | Copper | Dielectric below |
| --- | --- | --- | --- |
| L1 Top | Parts, power pours, signals | 1 oz (0.035 mm) | 0.2104 mm 7628 prepreg, Dk 4.4 |
| L2 `GND L2` | Solid ground | 0.5 oz (0.0152 mm) | 1.065 mm core, Dk 4.6 |
| L3 `GND L3` | Solid ground | 0.5 oz (0.0152 mm) | 0.2104 mm 7628 prepreg, Dk 4.4 |
| L4 Bottom | Signals, ground pour, J2 | 1 oz (0.035 mm) | |

Every top and bottom trace now has a ground plane 0.21 mm away instead of a pour 1.5 mm away on the far side of the board.

![Top layer](images/rev3_L1_top.png)

![Inner layer 2, ground](images/rev3_L2_gnd.png)

![Inner layer 3, ground](images/rev3_L3_gnd.png)

Bottom layer, seen through the board from the top side.

![Bottom layer](images/rev3_L4_bottom.png)

The images are rendered from the Gerber files.

## What changed from Rev 2

- Two inner layers added, each with a ground polygon on the same outline as the top and bottom pours.
- Vias, and the thermal pads of U6 and U12, connect to the ground polygons directly instead of through thermal-relief spokes (rule `PolygonConnect_ViasDirect`).
- The six 0.2 mm thermal-pad holes under U6 and U12 are now 0.3 mm, and the minimum hole size rule is 0.3 mm. JLCPCB charges extra for smaller holes on 4-layer boards.
- VBAT_RAW pour between F1 and Q1 widened from 1.35 mm to 2.25 mm. The ground via and stub that fed U3 pin 2 were replaced by a short link to U3 pin 1. The pour still meets fuse pad F1-2 over 1.3 mm; an I2C_SDA track beside the pad blocks more.
- +5V_ACT feed into FB1 widened from 0.75 mm to about 1.05 mm. C40 and R45 limit it; going wider needs a part moved.
- Ground vias of U2 pin 2 and U13 pin 2 moved off the pad edge. The +5V track next to U13 was straightened to make room.
- 24 ground stitching vias added: 12 next to signal vias that had no ground via within 2 mm, 1 at C40, 11 along the board edge.

## Routing pass on the 4-layer board

The routing was audited against the two new ground planes. Result: nothing is routed on L2 or L3, and no signal was moved.

- Every top trace returns in L2 and every bottom trace in L3, so a trace on either inner layer would cut a slot under the outer-layer traces that cross it. No signal on the board is fast enough or short enough of room to need that.
- Inner copper is 0.5 oz. Carrying the 3.6 A actuator rail there would need a 6 to 9 mm wide strip, against under 2 mm on an outer layer.
- The slow-signal detours (SERVO_PWM, RF_TX, ACT_FAULT_n, PI_RXD) were left alone: over a solid plane 0.21 mm away, a shorter path gains nothing.

What was changed instead:

- Ground through-hole pins (battery negative J1-2, the servo connector grounds, the eight Pi header grounds, mounting holes) now connect to both inner planes through four spokes each. Before, they reached the planes only through spokes on the outer layers.
- The all-layer keep-outs between the pads of 31 parts were removed. They cut 66 mm2 of holes in L2, L3 and the bottom pour, including under the buck capacitors C6 to C9. Each part keeps its top-layer keep-out.
- The +5 V feed to the Pi has a second path on the bottom layer: a 2.5 mm track, 35 mm long, from the buck output pour at (44, 24) to the header feed at (19.6, 48), with five vias at one end and four at the other. The top path alone was 27.5 mOhm, 69 mV at 2.5 A. With the bottom track the estimate is about 13 mOhm, 33 mV. The C2 ground via was moved 2.3 mm to clear it.
- +5 V joint feeding the eFuse U12 widened from 0.72 mm to 1.41 mm (measured on the Gerbers). The last 1.3 mm into pins 3 and 4 is 0.92 mm, set by the pin width.
- +5V_ACT stubs into J13-2 and J14-2 widened from 1.0 mm to 1.3 mm.
- 14 more ground vias: four in the top ground island at J1-2, two each at J13-1 and J14-1, and six in top ground pieces that had a single via.

The board has 167 vias, 98 of them ground.

## Changes after the datasheet check

Four things changed after every BOM line was checked against its datasheet.

**C1 footprint.** C1 is Panasonic's vibration-proof EEE-FK1E221GV. Its pads were 2.0 x 2.0 mm, 6.0 mm centre to centre, which matches neither of Panasonic's land patterns. They are now the vibration-proof size F pattern from the FK datasheet (ABA0000C1181, page 2):

- Two lands 4.0 x 2.5 mm, 2.7 mm apart.
- A 1.3 x 4.7 mm wing across each land for the supportive terminals.

The change is on the board and in the footprint file `Libraries/PcbLib/CAP_EEEFK1E221GV.PcbLib`.

**Undervoltage cutoff.** Murata's voltage range graph for U1 needs about 6.5 V in for 5.14 V out. The buck used to run down to 5.94 V. R5 and R53 on U4 changed to move the cutoff above that:

| | Rev 2 and earlier Rev 3 | Now |
| --- | --- | --- |
| R5 | 150 kΩ | 169 kΩ (`RC0603FR-07169KL`) |
| R53 | 2.2 MΩ | 3.3 MΩ (`RC0603FR-073M3L`) |
| Buck turns off below | 5.94 V | 6.74 V (3.37 V per cell) |
| Buck turns back on above | 6.43 V | 7.18 V (3.59 V per cell) |

The thresholds are calculated from U4's 400 mV threshold and 5.5 mV hysteresis (TI TPS3700 datasheet), R6 = 10 kΩ and R52 = 20 kΩ. Both resistors keep their 0603 footprints, so the layout did not change. The notes on schematic sheets 01 and 02 carry the new values.

**Capacitor part numbers.** Murata is discontinuing three of the Rev 2 ceramic capacitors and no longer recommends a fourth. Each was replaced by a part with the same value, dielectric and case size and a higher voltage rating, so the layout did not change:

| Designators | Was | Now |
| --- | --- | --- |
| C3, C27 to C30, C41, C42, C44 | `GRM188R71H104KA93D`, 100 nF 50 V | `GRM188R72A104KA35D`, 100 nF 100 V |
| C4, C5 | `GRM188R71E104KA01D`, 100 nF 25 V | `GRM188R72A104KA35D`, 100 nF 100 V |
| C11, C12, C38, C45, C46 | `GRM188R71A105KA61D`, 1 µF 10 V | `GRT188R71C105KE13D`, 1 µF 16 V |
| C8, C9 | `GRM32ER71A226KE20L`, 22 µF 10 V | `GRM32ER71E226KE15L`, 22 µF 25 V (already on C6, C7) |

**Q1.** Infineon `BSZ086P03NS3GATMA1` was out of stock at every authorised distributor checked on 2026-12-21, with a 52-week lead time at DigiKey. Q1 is now Vishay `SI7625DN-T1-GE3`: P-channel, -30 V, 7.0 mΩ max at -10 V, same pinout, in stock at DigiKey. The footprint did not change. It was drawn for the Infineon package, and the Vishay drawing (PowerPAK 1212-8) puts every lead and the drain pad on the existing pads, nominally and at the tolerance limits no worse than the Infineon part. The Vishay gate is rated ±20 V instead of ±25 V; D2 holds it at 12 V. Neither maker states the two packages are interchangeable, so the fit rests on the two drawings.

## Board summary

- 65 x 56 mm, 3 mm corner radius, 4 layers, 1.6 mm
- Mounting holes H1-H4 at (3.5, 3.5), (61.5, 3.5), (3.5, 52.5), (61.5, 52.5) mm, matching the Pi
- J2 (2x20 header) on the bottom side, socket facing down onto the Pi; all other parts on top
- Camera ribbon slot 20 x 3 mm centred at (45, 11.5) mm
- Smallest hole 0.3 mm, vias 0.6 / 0.3 mm, tented

## Checks

- Altium batch design rule check: 0 violations.
- Drill report: 233 holes, smallest 0.3 mm.
- Ground through-hole pads checked on the Gerbers: all connect on all four layers.

## Files

| File | Contents |
| --- | --- |
| `AHPR_Power_Management_and_Controls_Board_Rev3.PcbDoc` | Routed 4-layer board |
| `AHPR_Power_Management_and_Controls_Board_Rev3.step` | 3D model |
| `*.SchDoc` | Schematic. Same circuit as Rev 2 except R5, R53 and the Q1 part; part numbers updated for R41, R52 and the ceramic capacitors above |
| Sheet JPGs | Pictures of the five schematic sheets |
| [`BOM.md`](BOM.md) | Rev 3 bill of materials with part links |
| [`BOM.csv`](BOM.csv) | Rev 3 bill of materials as a spreadsheet for ordering |
| `AHPR Lotus Power Management PCB - Rev 2 BOM & Board Definition.pdf` | Rev 2 parts list with the design notes; its board definition pages describe the 2-layer board |
| `Project Outputs for .../` | Gerbers (`.GTL`, `.G1`, `.G2`, `.GBL`, ...), NC drill and `AHPR_Power_Board_Rev3_Gerbers.zip`. Not tracked by git. |

## Not yet done

- 14 signal vias have no room for a ground via within 2 mm. They still have both ground planes around them.
- The inner ground layers keep the antenna keep-out at the left edge and the camera slot. Nothing else is cut out of them.
- The 33 mV figure for the Pi feed is an estimate from track lengths and widths, not a field solve.
- The U3 actuator undervoltage alert is 7.0 V (3.5 V per cell), which is 0.26 V above the 6.74 V hardware cutoff. It was 6.4 V. It is set in firmware, which is not in this repository, so the firmware still has to be given the new value.
- The STEP model was not regenerated after the C1 and R5/R53 changes. It is unaffected: no part moved.
- No pick-and-place files (boards are hand-assembled).
- Not ordered or built.
