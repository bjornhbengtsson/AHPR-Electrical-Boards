# Mission, constraints and requirements

Background for the boards in this repository. Back to the [README](README.md).

## Mission

The boards fly in **Lotus**, the payload for Team Leviathan's entry in the 2027 NASA Student Launch (Advanced High Powered Rocketry team, Sun Devil Rocketry Club, Arizona State University). Lotus rides in a 3D-printed coupler between the upper and lower body tubes of a 64 in long, 4.1 in diameter fiberglass rocket (AeroTech K535W, about 4,790 ft predicted apogee). Fiberglass was chosen partly because it is RF-transparent, so the GPS can see the sky. The recovery avionics (Blue Jay primary, EasyMini backup) are a separate system; nothing on these boards fires a recovery charge.

### Payload objectives

| # | Objective | What the electronics do |
| --- | --- | --- |
| 01 | Upright: self-right after landing | Pi drives the leg-extension motor (XL330 on J13) |
| 02 | Locate: find the NASA target | Camera image processing while the sensor-package motor (XL330 on J14) pans the head |
| 03 | Image: clear, time-stamped capture | Pi camera on the CSI connector; pitch servo on J8 aims it |
| 04 | Distance: computed without GPS | Laser rangefinder on J17 (UART) |
| 05 | Log: keep the result and metadata | Image saved on the Pi with range and GPS position (SAM-M10Q) encoded |
| 06 | Time: finish within 15 minutes of landing | Battery sized for a 3 h pad wait plus 15 min of active operation (R-8) |

### Concept of operations

1. **Pad wait and flight.** After power-up the Pi watches the accelerometer (BMI270) and barometer (BMP390) to detect launch.
2. **Touchdown.** Landing is detected as constant altitude with no rotation.
3. **Self-right.** The leg motor turns until enough steps are counted; the four legs extend and stand the payload up.
4. **Extend the sensor package.** The sensor-package motor raises the head until it is fully extended and free to rotate.
5. **Scan.** The head pans ±180° (so the cables do not wind up) while the camera looks for target candidates.
6. **Pick the target.** The candidate with the highest target pixel count that is within rangefinder range is chosen.
7. **Save.** A final picture is taken and ranged, and the image is saved with the range and GPS data encoded.

## Design Constraints

Fixed limits the design had to work within.

| ID | Constraint | Source | Design impact |
| --- | --- | --- | --- |
| C-1 | Rocket diameter: 4.1 in (104 mm); the payload rides inside the coupler between the body tubes | Rocket airframe (PDR) | Boards had to be kept small to fit inside the coupler alongside the leg and sensor-package mechanisms |
| C-2 | Low budget: about $400 for the payload avionics | Team funding | Boards had to be easy and cheap to manufacture: standard JLCPCB specs and stackups (4 layers on the power board, 2 on the sensor board), common stocked parts, hand assembly in the club lab |
| C-3 | Controller is a Raspberry Pi 3 A+ | Team decision | Power board is a 65 x 56 mm HAT on M2.5 x 16 mm standoffs |
| C-4 | Power from one 2S 3000 mAh LiPo with an XT60 connector | Team decision | All rails derived from 6.74–8.4 V input |
| C-5 | Boards must be assembled by hand in the club lab (no reflow oven or pick-and-place) | Team resources | 0603 minimum passives, leaded ICs where available, stencil + hotplate only for LGA/WSON/VSON parts |
| C-6 | 1.6 mm FR-4 on the fab's standard stackups, with no paid options | Fab cost | Power board: JLCPCB's free 4-layer stackup with two inner ground layers, 0.3 mm minimum hole. Sensor board: 2 layers with ground pours on both sides and stitching vias |
| C-7 | Launch day: Saturday, April 10, 2027, Huntsville, AL. April normals 11–24 °C, records −4 to 35 °C; payload bay operating range 0–50 °C | NASA SL; NWS Huntsville normals and extremes | Battery reserve checked down to the −4 °C record low; pack kept warm and foam-wrapped until launch |

## Requirements

What the electrical system shall do.

| ID | Requirement | Implemented by |
| --- | --- | --- |
| R-1 | The power board shall supply regulated 5 V to the Pi above its 4.63 V undervoltage warning under full actuator load | U1 buck, trimmed above 5 V |
| R-2 | The power board shall supply 3.3 V and I2C to the sensor board | Pi 3.3 V rail (+3V3_PI) and the Pi I2C bus, through J15 |
| R-3 | The power board shall power two XL330 actuators and one PWM servo from a switched, current-limited rail (about 3.6 A) | U12 eFuse, +5V_ACT |
| R-4 | The system shall de-energize all actuators if the Pi stops responding | U6 window watchdog, U7 fault latch |
| R-5 | The system shall disable actuators on battery overvoltage (about 8.8 V) or undervoltage (about 7.0 V), and shut the 5 V rail off before the pack is over-discharged | U4 comparator (overvoltage trips SAFE_OK; buck off below 6.74 V, back on above 7.18 V), U3 INA226 alert at 7.0 V |
| R-6 | The system shall report battery voltage, current and power to the Pi | U3 INA226 at 0x40 |
| R-7 | The sensor board shall measure attitude rates, acceleration, pressure altitude and GNSS position over one I2C bus | BMI270 (0x68), BMP390 (0x76), SAM-M10Q (0x42) |
| R-8 | The battery shall power the full mission (about 1.07 Ah: 3 h pad wait plus 15 min active) with margin | 2S 3000 mAh pack: 2.40 Ah usable at 80 % depth of discharge, about 55 % reserve at 25 °C, 49 % at 11 °C and 38 % at the −4 °C record low. Worked out in the [Lotus payload power budget calculator](https://claude.ai/artifact/U78X7o9XM8UJ6nfnANC6oN) |
| R-9 | Reverse polarity, short circuits and transients on the battery input shall not damage the boards | Q1 P-FET (reverse polarity), F1 5 A fuse, D1 TVS |
| R-10 | The system shall detect launch and landing on its own | BMI270 accelerometer and BMP390 barometer on the sensor board |
| R-11 | The system shall save a time-stamped image of the target with its range and GPS position | Pi camera (CSI), rangefinder on J17, SAM-M10Q GPS, Pi storage |
