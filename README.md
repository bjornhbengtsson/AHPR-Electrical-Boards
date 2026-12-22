# AHPR Electrical Boards for NASA Launch Competition. Designed by Bjorn Bengtsson.

Altium Designer projects for the two AHPR Lotus electrical boards. Open the `.PrjPcb` inside a board's folder to load that project.

<p align="center">
  <img src="images/power_board_3d.gif" width="55%" alt="Power Management and Controls Board in Altium 3D: top, tilted views and bottom">
  <img src="images/sensor_board_3d.gif" width="42%" alt="Sensor Board in Altium 3D: top and tilted views">
</p>

| Board | Size | Folder |
| --- | --- | --- |
| [Power Management and Controls Board](#power-management-and-controls-board-rev-3) | 65 x 56 mm, 4 layers | [`AHPR_Power_Management_and_Controls_Board_Rev3/`](AHPR_Power_Management_and_Controls_Board_Rev3) |
| [Sensor Board](#sensor-board-rev-2) | 50 x 50 mm, 2 layers | [`AHPR_Sensor_Board/`](AHPR_Sensor_Board) |

## System Overview

![AHPR Lotus system block diagram](images/system_block_diagram.png)

The Raspberry Pi 3 A+ is the only controller. The power board sits on it as a HAT, takes the 2S LiPo, and feeds the sensor board (barometer, IMU, GPS over I2C), the pitch servo (PWM), the rangefinder (UART) and the two Dynamixel XL330 motors (TTL bus from the U2D2, with motor power from the board). The camera plugs straight into the Pi's CSI connector; its ribbon passes through a slot in the power board.

[Mission, design constraints and requirements](MISSION_AND_REQUIREMENTS.md)

## Power Management and Controls Board (Rev 3)

Raspberry Pi 3 A+ HAT that takes the battery input and protects it, regulates 5 V and 3.3 V, powers the actuators, drives the Dynamixel bus and handles safety control. It supplies 3.3 V and the I2C bus to the sensor board through J15.

**Bill of materials:** [BOM](AHPR_Power_Management_and_Controls_Board_Rev3/BOM.md) ([CSV for ordering](AHPR_Power_Management_and_Controls_Board_Rev3/BOM.csv))

The firmware that runs on the Pi is in [SunDevilRocketry/leviathan](https://github.com/SunDevilRocketry/leviathan) (private to the team). What this board requires of it, with the Pi pin table and reference code, is in [What the firmware has to do for this board](AHPR_Power_Management_and_Controls_Board_Rev3/README.md#what-the-firmware-has-to-do-for-this-board).

### Schematic

![Power board schematic, sheet 1: Battery Input and Protection](images/power_board_schematic_1.jpg)

![Power board schematic, sheet 2: 5 V and 3.3 V Regulation](images/power_board_schematic_2.jpg)

![Power board schematic, sheet 3: Actuator Power and Dynamixel Bus](images/power_board_schematic_3.jpg)

![Power board schematic, sheet 4: Safety Control](images/power_board_schematic_4.jpg)

![Power board schematic, sheet 5: Pi Interface and I/O](images/power_board_schematic_5.jpg)

### Stackup

JLCPCB standard 4-layer build JLC04161H-7628, 1.6 mm, ENIG finish.

| Layer | Use | Copper | Dielectric below |
| --- | --- | --- | --- |
| L1 Top | Parts, power pours, signals | 1 oz (0.035 mm) | 0.2104 mm 7628 prepreg |
| L2 | Solid ground | 0.5 oz (0.0152 mm) | 1.065 mm core |
| L3 | Solid ground | 0.5 oz (0.0152 mm) | 0.2104 mm 7628 prepreg |
| L4 Bottom | Signals, ground pour, J2 | 1 oz (0.035 mm) | |

Every top and bottom trace has a ground plane 0.21 mm away. Nothing is routed on the two inner layers: a trace there would cut a slot in the plane under the outer-layer traces, and no signal on this board needs it. Check [board README](AHPR_Power_Management_and_Controls_Board_Rev3/README.md) for more details.

### 2D layout

Top layer in Altium, with the component pads, power pours and signal routing.

![Power board 2D layout, top layer](images/power_board_2d_top.png)

Bottom layer in Altium, showing the ground pour, the ground vias and the bottom-side routes, including the second +5 V path to the Pi header.

![Power board 2D layout, bottom layer](images/power_board_2d.png)

The four copper layers on their own, rendered from the Gerber files.

Layer 1, top: component pads, power pours and signal routing.

![Power board copper, layer 1 (top)](AHPR_Power_Management_and_Controls_Board_Rev3/images/rev3_L1_top.png)

Layer 2: ground.

![Power board copper, layer 2 (ground)](AHPR_Power_Management_and_Controls_Board_Rev3/images/rev3_L2_gnd.png)

Layer 3: ground.

![Power board copper, layer 3 (ground)](AHPR_Power_Management_and_Controls_Board_Rev3/images/rev3_L3_gnd.png)

Layer 4, bottom, seen through the board from the top side: ground pour and bottom-side signal routes.

![Power board copper, layer 4 (bottom)](AHPR_Power_Management_and_Controls_Board_Rev3/images/rev3_L4_bottom.png)

### 3D model

![Power board 3D model, front view from the battery connector](images/power_board_3d_front.png)

![Power board 3D model, sensor and rangefinder connector side](images/power_board_3d_left.png)

![Power board 3D model, connector side](images/power_board_3d_side.png)

![Power board 3D model, actuator connector side](images/power_board_3d_right.png)

![Power board 3D model, top view](images/power_board_3d_top.png)

![Power board 3D model, bottom view](images/power_board_3d_bottom.png)

### Dimensions

Full 3D model: [`AHPR_Power_Management_and_Controls_Board_Rev3.step`](AHPR_Power_Management_and_Controls_Board_Rev3/AHPR_Power_Management_and_Controls_Board_Rev3.step) (board with all component models, exported from Altium).

| Side | Dimensions |
| --- | --- |
| Outline | 65 x 56 mm, 3 mm corner radius (Raspberry Pi HAT size) |
| Board thickness | 1.6 mm, 4 copper layers |
| Mounting holes | 4 x M2.5 (H1-H4), centres 3.5 mm in from each edge, 58 x 49 mm apart to match the Pi |
| Top side | All components except J2. Tallest parts are the XT60 battery connector (J1), the buck module (U1) and the electrolytic capacitors |
| Bottom side | J2, the 2x20 female socket that plugs onto the Pi header |
| Top edge | J2 Pi header row, spanning between H3 and H4 |
| Left edge | J15 (SENS, sensor board) and J17 (RF, rangefinder) 4-pin JST GH connectors, opening outward |
| Bottom edge | J1 XT60 battery input (BATT 2S) and U1 buck module, both sitting at the edge |
| Right edge | J14 (SENSOR, sensor-package motor), J13 (DEPLOY, leg motor) and J12 (DXL IN, from the U2D2) 3-pin JST EH headers, and J8 servo header near H2 |
| Board cut-out | 20 x 3 mm slot centred at (45, 11.5) mm for the Pi camera ribbon |

### Files

| File | Contents |
| --- | --- |
| [`AHPR_Power_Management_and_Controls_Board_Rev3.PrjPcb`](AHPR_Power_Management_and_Controls_Board_Rev3/AHPR_Power_Management_and_Controls_Board_Rev3.PrjPcb) | Altium project |
| [`AHPR_Power_Management_and_Controls_Board_Rev3.PcbDoc`](AHPR_Power_Management_and_Controls_Board_Rev3/AHPR_Power_Management_and_Controls_Board_Rev3.PcbDoc) | Routed 4-layer board |
| [`AHPR_Power_Management_and_Controls_Board_Rev3.step`](AHPR_Power_Management_and_Controls_Board_Rev3/AHPR_Power_Management_and_Controls_Board_Rev3.step) | 3D model of the assembled board |
| [`Battery_Input_and_Protection.SchDoc`](AHPR_Power_Management_and_Controls_Board_Rev3/Battery_Input_and_Protection.SchDoc) | Schematic sheet 1 |
| [`5V_and_3V3_Regulation.SchDoc`](AHPR_Power_Management_and_Controls_Board_Rev3/5V_and_3V3_Regulation.SchDoc) | Schematic sheet 2 |
| [`Actuator_Power_and_Dynamixel_Bus.SchDoc`](AHPR_Power_Management_and_Controls_Board_Rev3/Actuator_Power_and_Dynamixel_Bus.SchDoc) | Schematic sheet 3 |
| [`Safety_Control.SchDoc`](AHPR_Power_Management_and_Controls_Board_Rev3/Safety_Control.SchDoc) | Schematic sheet 4 |
| [`Pi_Interface_and_IO.SchDoc`](AHPR_Power_Management_and_Controls_Board_Rev3/Pi_Interface_and_IO.SchDoc) | Schematic sheet 5 |
| [`BOM.md`](AHPR_Power_Management_and_Controls_Board_Rev3/BOM.md) | Rev 3 bill of materials with part links |
| [`BOM.csv`](AHPR_Power_Management_and_Controls_Board_Rev3/BOM.csv) | Rev 3 bill of materials as a spreadsheet for ordering |
| [Connector and GPIO map](AHPR_Power_Management_and_Controls_Board_Rev3/CONNECTORS_AND_GPIO.md) | Connector pinouts and Pi GPIO assignments |
| [`Libraries/`](AHPR_Power_Management_and_Controls_Board_Rev3/Libraries) | Schematic symbols, footprints and 3D models |
| [Board README](AHPR_Power_Management_and_Controls_Board_Rev3/README.md) | Stackup, firmware requirements, checks, open items and revision notes |
| [`Archive/`](Archive/AHPR_Power_Management_and_Controls_Board) | Rev 2, the superseded 2-layer version, kept for reference |

## Sensor Board (Rev 2)

Carries the flight sensors on one I2C bus: a Bosch BMI270 IMU, a Bosch BMP390 barometer and a u-blox SAM-M10Q GPS receiver with its patch antenna at the centre of the board. A 4-pin JST GH connector (J1) brings in 3.3 V, ground, SDA and SCL from power board J15.

**Bill of materials:** [BOM](AHPR_Sensor_Board/BOM.md) ([CSV for ordering](AHPR_Sensor_Board/BOM.csv))

### Schematic

![Sensor board schematic](images/sensor_board_schematic.png)

### 2D layout

Top layer in Altium, with the component pads, signal and power routing and the top ground pour.

![Sensor board 2D layout, top layer](images/sensor_board_2d_top.png)

Bottom layer in Altium, showing the ground pour, tented ground vias and the bottom-side I2C and GPS supply routes.

![Sensor board 2D layout, bottom layer](images/sensor_board_2d.png)

The two copper layers on their own, rendered from the Gerber files.

Layer 1, top: component pads, signal and power routing and the top ground pour.

![Sensor board copper, layer 1 (top)](images/sensor_board_copper_L1_top.png)

Layer 2, bottom, seen through the board from the top side: ground pour and the bottom-side I2C and GPS supply routes.

![Sensor board copper, layer 2 (bottom)](images/sensor_board_copper_L2_bottom.png)

### 3D model

![Sensor board 3D model](images/sensor_board_3d.png)

![Sensor board 3D model, top view](images/sensor_board_3d_top.png)

![Sensor board 3D model, bottom view](images/sensor_board_3d_bottom.png)

### Dimensions

Full 3D model: [`AHPR_Sensor_Board.step`](AHPR_Sensor_Board/AHPR_Sensor_Board.step) (board with all component models, exported from Altium).

| Side | Dimensions |
| --- | --- |
| Outline | 50 x 50 mm, square corners |
| Board thickness | 1.6 mm, 2 copper layers |
| Mounting holes | 4 x M2.5 (2.75 mm hole, 6 mm plated pad), centres 3.5 mm in from each edge, 43 x 43 mm apart |
| Top side | All components. GPS module (U3) 15.5 x 15.5 mm at the board centre, 6.8 mm tall. J1 connector 4.25 mm tall. J2 header pins are the tallest point at about 8.4 mm. Everything else is under 1.6 mm |
| Bottom side | No components. Pen-and-ink painting on the bottom silkscreen. J2 pin tails stick out about 0.9 mm |
| Bottom edge (J1) | J1 opens toward this edge, housing 0.55 mm inside it. Leave room beyond the edge for the cable plug |
| Top edge | J2 reset header, centred 3.7 mm in from the edge |
| Left and right edges | Test pads only, nothing overhangs |

### Files

| File | Contents |
| --- | --- |
| [`AHPR_Sensor_Board.PrjPcb`](AHPR_Sensor_Board/AHPR_Sensor_Board.PrjPcb) | Altium project |
| [`AHPR_Sensor_Board.SchDoc`](AHPR_Sensor_Board/AHPR_Sensor_Board.SchDoc) | Schematic (one sheet) |
| [`AHPR_Sensor_Board.PcbDoc`](AHPR_Sensor_Board/AHPR_Sensor_Board.PcbDoc) | Routed board: placement, routing, ground pours, silkscreen |
| [`AHPR_Sensor_Board.step`](AHPR_Sensor_Board/AHPR_Sensor_Board.step) | 3D model of the assembled board |
| [`BOM.md`](AHPR_Sensor_Board/BOM.md) | Bill of materials with part links and assembly notes |
| [`BOM.csv`](AHPR_Sensor_Board/BOM.csv) | Bill of materials as a spreadsheet for ordering |
| [`Libraries/`](AHPR_Sensor_Board/Libraries) | Schematic symbols, footprints and 3D models |
| [`Backup_35x40_edge_GPS/`](AHPR_Sensor_Board/Backup_35x40_edge_GPS) | Earlier 35 x 40 mm layout with the GPS at the board edge |

## License

Copyright 2026 Bjorn Bengtsson.

The board designs in this repository are released under the [CERN Open Hardware Licence Version 2 - Permissive](LICENSE) (CERN-OHL-P-2.0). You may use, modify, manufacture and distribute them, provided you keep this notice and the licence with the design files.
