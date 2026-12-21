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
- VBAT_RAW neck between F1 and Q1 widened from 1.35 mm to 2.25 mm. The ground via and stub that fed U3 pin 2 were replaced by a short link to U3 pin 1.
- +5V_ACT feed into FB1 widened from 0.75 mm to about 1.05 mm. C40 and R45 limit it; going wider needs a part moved.
- Ground vias of U2 pin 2 and U13 pin 2 moved off the pad edge. The +5V track next to U13 was straightened to make room.
- 24 ground stitching vias added: 12 next to signal vias that had no ground via within 2 mm, 1 at C40, 11 along the board edge. The board has 144 vias, 84 of them ground.

## Board summary

- 65 x 56 mm, 3 mm corner radius, 4 layers, 1.6 mm
- Mounting holes H1-H4 at (3.5, 3.5), (61.5, 3.5), (3.5, 52.5), (61.5, 52.5) mm, matching the Pi
- J2 (2x20 header) on the bottom side, socket facing down onto the Pi; all other parts on top
- Camera ribbon slot 20 x 3 mm centred at (45, 11.5) mm
- Smallest hole 0.3 mm, vias 0.6 / 0.3 mm, tented

## Checks

- Altium batch design rule check: 0 violations.
- Drill report: 210 holes, smallest 0.3 mm.

## Files

| File | Contents |
| --- | --- |
| `AHPR_Power_Management_and_Controls_Board_Rev3.PcbDoc` | Routed 4-layer board |
| `AHPR_Power_Management_and_Controls_Board_Rev3.step` | 3D model |
| `*.SchDoc`, sheet JPGs | Schematic, same as Rev 2 |
| `AHPR Lotus Power Management PCB - Rev 2 BOM & Board Definition.pdf` | BOM; still valid, no parts changed |
| `Project Outputs for .../` | Gerbers (`.GTL`, `.G1`, `.G2`, `.GBL`, ...), NC drill and `AHPR_Power_Board_Rev3_Gerbers.zip`. Not tracked by git. |

## Not yet done

- 14 signal vias have no room for a ground via within 2 mm. They still have both ground planes around them.
- The inner ground layers have the same cutouts as the Rev 2 bottom pour: the antenna keep-out at the left edge and small rectangles under some parts.
- No pick-and-place files (boards are hand-assembled).
- Not ordered or built.
