# AHPR Lotus Power Management and Controls Board (Rev 3)

Raspberry Pi 3 A+ HAT that handles battery input and protection, 5 V / 3.3 V regulation, actuator power, the Dynamixel bus and safety control for AHPR Lotus. Designed in Altium Designer 26.

Rev 3 is the most up to date design of the Power Management and Controls Board. 

All revision notes are found in [Revision notes](#revision-notes). 

Rev 2 is kept in [`Archive/`](../Archive/AHPR_Power_Management_and_Controls_Board).

## Opening the project

Open `AHPR_Power_Management_and_Controls_Board_Rev3.PrjPcb` in Altium Designer. Component libraries are in `Libraries/`: schematic symbols in `SchLib/`, footprints in `PcbLib/` and STEP models in `3D_Models/`.

## Stackup

JLCPCB standard 4-layer build JLC04161H-7628, 1.6 mm, no extra charge. Surface finish is ENIG: its flat pads suit the leadless parts (U1, U6, U12, Q1), which are soldered by hand.

| Layer | Use | Copper | Dielectric below |
| --- | --- | --- | --- |
| L1 Top | Parts, power pours, signals | 1 oz (0.035 mm) | 0.2104 mm 7628 prepreg, Dk 4.4 |
| L2 `GND L2` | Solid ground | 0.5 oz (0.0152 mm) | 1.065 mm core, Dk 4.6 |
| L3 `GND L3` | Solid ground | 0.5 oz (0.0152 mm) | 0.2104 mm 7628 prepreg, Dk 4.4 |
| L4 Bottom | Signals, ground pour, J2 | 1 oz (0.035 mm) | |

Every top and bottom trace has a ground plane 0.21 mm away. Nothing is routed on the two inner layers.

![Top layer](images/rev3_L1_top.png)

![Inner layer 2, ground](images/rev3_L2_gnd.png)

![Inner layer 3, ground](images/rev3_L3_gnd.png)

Bottom layer, seen through the board from the top side.

![Bottom layer](images/rev3_L4_bottom.png)

The images are rendered from the Gerber files.

## Board summary

- 65 x 56 mm, 3 mm corner radius, 4 layers, 1.6 mm
- Mounting holes H1-H4 at (3.5, 3.5), (61.5, 3.5), (3.5, 52.5), (61.5, 52.5) mm, matching the Pi. They are plated and connected to ground, so metal standoffs join this board's ground to the Pi's; use nylon standoffs if the two ever need to be isolated
- J2 (2x20 header) on the bottom side, socket facing down onto the Pi; all other parts on top
- Camera ribbon slot 20 x 3 mm centred at (45, 11.5) mm
- Smallest hole 0.3 mm, vias 0.6 / 0.3 mm, tented

## What the firmware has to do for this board

The firmware lives in [SunDevilRocketry/leviathan](https://github.com/SunDevilRocketry/leviathan) (Python, on the Pi; the repository is private to the team). This section records the decisions the board makes for it, so they stay with the hardware. Signal names are the net names on the schematic.

### Pi pins

| Net | Header pin | GPIO (BCM) | Direction at the Pi | Notes |
| --- | --- | --- | --- | --- |
| `I2C_SDA`, `I2C_SCL` | 3, 5 | 2, 3 | I2C bus 1 | U3 INA226 at 0x40 on this board; BMI270 0x68, BMP390 0x76 and SAM-M10Q 0x42 on the sensor board |
| `PI_TXD`, `PI_RXD` | 8, 10 | 14, 15 | UART | Rangefinder on J17, through 1 kΩ series resistors |
| `SERVO_PWM` | 12 | 18 | Output, PWM | Pitch servo on J8, through 100 Ω |
| `ACT_FAULT_n` | 13 | 27 | Input | Low = eFuse U12 has tripped. Pulled up to 3.3 V on the board |
| `RF_POWER_EN` | 22 | 25 | Output | High = rangefinder 3.3 V rail on. Held low by R62 until driven |
| `MOTOR_SAFE_EN_STAT` | 37 | 26 | Input | High = actuator rail is enabled |
| `MOTOR_ARM` | 38 | 20 | Output | Rising edge arms the actuators. Held low by R36 until driven |
| `HEARTBEAT` | 40 | 21 | Output | Watchdog input. Held low by R54 until driven |

### Decisions

1. **Feed the watchdog.** U6 expects one falling edge on `HEARTBEAT` every 1.15 s. The window is 0.8 s to 1.6 s: an edge that comes later or earlier pulls `SAFE_OK` low for 200 ms and the actuators lose power. The heartbeat must come from the same loop that does the real work, so a hung loop stops it. A frozen Pi cannot stop its own motors. The watchdog does it instead, so a software crash costs the payload a few seconds, not its battery or its mechanism.
2. **Program the battery alert at every boot.** U3 powers up with its alert off. Until the firmware writes the limit, only the hardware cutoff protects the pack. The limit is 7.0 V (3.5 V per cell), above the 6.74 V at which U4 turns the 5 V buck, and the Pi, off. Without the alert the firmware gets no warning: the first sign of a low battery would be the Pi losing power in the middle of a task.
3. **Treat the alert as the last warning.** Below 6.74 V the Pi loses power with no further notice. When the battery reads under the alert limit the firmware should close its log files and stop starting new actuator moves. A clean stop keeps the saved image and its data intact, and a move started on a nearly empty battery may never finish.
4. **Arm on purpose, and check that it took.** A rising edge on `MOTOR_ARM` turns the actuator rail on only while `SAFE_OK` is high. The Pi cannot read `SAFE_OK` directly, so after arming it reads `MOTOR_SAFE_EN_STAT`. If that is still low, a fault is holding the rail off: battery over or under voltage, the 5 V rail out of range, the 3.3 V supervisor, or the watchdog. A payload that thinks it is armed when it is not would command motors that have no power and spend its 15 minutes waiting on them.
5. **A fault never re-arms itself.** After any fault clears, the rail stays off until the firmware sends a new rising edge on `MOTOR_ARM`. It should do that only after deciding the cause is gone. Otherwise a fault that comes and goes, such as a sagging battery, would switch the motors on and off by itself in the middle of a move.
6. **Disarm by breaking the heartbeat.** `MOTOR_ARM` can only turn the rail on. The one way software can turn it off is to send two heartbeat edges close together, so the second is too early, or to stop the heartbeat. (This follows from the schematic: `MOTOR_ARM` drives only the latch clock.) The firmware needs a sure way to take power off the motors, for example when a move goes wrong, and this is the only one it has.
7. **Recover from an eFuse trip by disarming and re-arming.** When U12 trips on overload it stays off until its enable is cycled, and `ACT_FAULT_n` goes low. It does not clear the latch by itself, so the firmware has to disarm (item 6) and arm again. One stalled motor should not end the mission: this is how the payload gets its motors back after an overload.
8. **Set the Dynamixel current limits.** The eFuse limits the actuator rail to about 3.6 A. That budget assumes each XL330 has its current limit set to 1.2 A, with the servo taking the rest. The actuators are IDs 1 (deployment) and 2 (sensor package), reached through the U2D2 on the Pi's USB port. With higher limits the two motors and the servo together can pass 3.6 A, trip the eFuse and cut power to all three.
9. **Turn the rangefinder on after boot.** `RF_POWER_EN` stays low through boot and the pad wait, so the laser draws nothing until the firmware raises it. Left on, the rangefinder would drain the battery through a pad wait that can last 3 hours.
10. **Scale the current reading for the 10 mΩ shunt.** With R2 = 10 mΩ the INA226 calibration value 2048 gives 0.25 mA per count of current and 6.25 mW per count of power, up to 8.19 A. With the wrong value every current and power reading is off by a fixed factor, so the battery log would be wrong.

The Pi must never be powered from its own micro-USB port while it sits on this board: both supplies would drive the same 5 V rail. That port carries power only, so nothing used for programming needs it: Wi-Fi, the SD card, HDMI and the Pi's USB port all work with the Pi on the board. For bench work, power the board through J1 from the battery or a current-limited bench supply set between 7.2 V and 8.4 V. The 5 V rail turns on above 7.18 V, and the actuators will not arm above about 8.8 V.

### Reference code

This is a starting point for the firmware repository. It has not been run on hardware. The register addresses and bit values are from the TI INA226 datasheet and should be checked against it.

```python
import threading
import time

from gpiozero import DigitalInputDevice, DigitalOutputDevice
from smbus2 import SMBus

# Pi pins (BCM numbers), from schematic sheet 05
PIN_HEARTBEAT = 21
PIN_MOTOR_ARM = 20
PIN_MOTOR_SAFE_EN_STAT = 26
PIN_ACT_FAULT_N = 27
PIN_RF_POWER_EN = 25

# U3 INA226
INA226_ADDR = 0x40
REG_CONFIG, REG_BUS_V, REG_CURRENT, REG_CAL = 0x00, 0x02, 0x04, 0x05
REG_MASK_ENABLE, REG_ALERT_LIMIT = 0x06, 0x07
CONFIG_AVG16 = 0x4527        # 16 averages, 1.1 ms conversions, continuous
CAL_10_MOHM = 2048           # 0.25 mA per count with the 10 mOhm shunt (R2)
ALERT_BUS_UNDERVOLTAGE = 0x1000
BUS_V_PER_COUNT = 0.00125
AMPS_PER_COUNT = 0.00025

BATTERY_ALERT_V = 7.0        # above the 6.74 V hardware cutoff
HEARTBEAT_PERIOD_S = 1.15    # watchdog window is 0.8 s to 1.6 s


def _swap(word):
    """INA226 registers are big-endian; SMBus words are little-endian."""
    return ((word & 0xFF) << 8) | (word >> 8)


class PowerBoard:
    def __init__(self, bus=1):
        self.bus = SMBus(bus)
        self.heartbeat = DigitalOutputDevice(PIN_HEARTBEAT, initial_value=False)
        self.motor_arm = DigitalOutputDevice(PIN_MOTOR_ARM, initial_value=False)
        self.rf_power = DigitalOutputDevice(PIN_RF_POWER_EN, initial_value=False)
        self.rail_enabled = DigitalInputDevice(PIN_MOTOR_SAFE_EN_STAT)
        self.efuse_ok = DigitalInputDevice(PIN_ACT_FAULT_N)   # low = tripped
        self._last_beat = 0.0
        self._write(REG_CONFIG, CONFIG_AVG16)
        self._write(REG_CAL, CAL_10_MOHM)
        self._write(REG_ALERT_LIMIT, round(BATTERY_ALERT_V / BUS_V_PER_COUNT))
        self._write(REG_MASK_ENABLE, ALERT_BUS_UNDERVOLTAGE)

    def _write(self, reg, value):
        self.bus.write_word_data(INA226_ADDR, reg, _swap(value))

    def _read(self, reg):
        return _swap(self.bus.read_word_data(INA226_ADDR, reg))

    def battery_volts(self):
        return self._read(REG_BUS_V) * BUS_V_PER_COUNT

    def battery_amps(self):
        raw = self._read(REG_CURRENT)
        return (raw - 0x10000 if raw & 0x8000 else raw) * AMPS_PER_COUNT

    def battery_low(self):
        return self.battery_volts() < BATTERY_ALERT_V

    def beat(self):
        """Call from the main loop. Sends one falling edge per period."""
        now = time.monotonic()
        if now - self._last_beat >= HEARTBEAT_PERIOD_S:
            self.heartbeat.on()
            time.sleep(0.01)
            self.heartbeat.off()
            self._last_beat = now

    def arm(self):
        """Rising edge on MOTOR_ARM. Returns True if the actuator rail came on."""
        self.motor_arm.off()
        time.sleep(0.01)
        self.motor_arm.on()
        time.sleep(0.05)
        return self.rail_enabled.value == 1

    def disarm(self):
        """Two edges 50 ms apart: the second is early, so the watchdog trips
        and clears the latch."""
        self.motor_arm.off()
        for _ in range(2):
            self.heartbeat.on()
            time.sleep(0.01)
            self.heartbeat.off()
            time.sleep(0.05)
        self._last_beat = time.monotonic()

    def efuse_tripped(self):
        return self.efuse_ok.value == 0
```

Three things this code does not settle and a bench test should:

- How long after power-up the watchdog starts timing, and so when the first heartbeat edge is due.
- Whether 7.0 V is clear of the dip when both actuators and the servo start together.
- Whether a 10 ms heartbeat pulse and a 50 ms wait after arming are long enough.

## Checks

- Altium batch design rule check: 0 violations.
- Drill report: 233 holes, smallest 0.3 mm.
- Ground through-hole pads checked on the Gerbers: all connect on all four layers.

## Files

| File | Contents |
| --- | --- |
| `AHPR_Power_Management_and_Controls_Board_Rev3.PcbDoc` | Routed 4-layer board |
| `AHPR_Power_Management_and_Controls_Board_Rev3.step` | 3D model |
| `*.SchDoc` | Schematic, five sheets |
| Sheet JPGs | Pictures of the five schematic sheets |
| [`BOM.md`](BOM.md) | Rev 3 bill of materials with part links |
| [`BOM.csv`](BOM.csv) | Rev 3 bill of materials as a spreadsheet for ordering |
| `Project Outputs for .../` | Gerbers (`.GTL`, `.G1`, `.G2`, `.GBL`, ...), NC drill and `AHPR_Power_Board_Rev3_Gerbers.zip`. Not tracked by git. |

## Not yet done

- 14 signal vias have no room for a ground via within 2 mm. They still have both ground planes around them.
- The inner ground layers keep the antenna keep-out at the left edge and the camera slot. Nothing else is cut out of them.
- The 33 mV figure for the Pi feed is an estimate from track lengths and widths, not a field solve.
- The U3 actuator undervoltage alert is 7.0 V (3.5 V per cell), 0.26 V above the 6.74 V hardware cutoff. The firmware is not written yet; the section above says what it has to do, and its reference code has not been run on hardware.
- The STEP model was not regenerated after the last pad and part-number changes. It is unaffected: no part moved.
- No pick-and-place files (boards are hand-assembled).
- Not ordered or built.

## Revision notes

All changes between revisions of this board are listed here.

### Rev 3 (from Rev 2)

Rev 3 moves the board from 2 layers to 4. Part placement, outline and silkscreen are the same as Rev 2.

#### Layers and copper

- Two inner layers added, each with a ground polygon on the same outline as the top and bottom pours. Every top and bottom trace now has a ground plane 0.21 mm away instead of a pour 1.5 mm away on the far side of the board.
- Vias, and the thermal pads of U6 and U12, connect to the ground polygons directly instead of through thermal-relief spokes (rule `PolygonConnect_ViasDirect`).
- The six 0.2 mm thermal-pad holes under U6 and U12 are now 0.3 mm, and the minimum hole size rule is 0.3 mm. JLCPCB charges extra for smaller holes on 4-layer boards.
- VBAT_RAW pour between F1 and Q1 widened from 1.35 mm to 2.25 mm. The ground via and stub that fed U3 pin 2 were replaced by a short link to U3 pin 1. The pour still meets fuse pad F1-2 over 1.3 mm; an I2C_SDA track beside the pad blocks more.
- +5V_ACT feed into FB1 widened from 0.75 mm to about 1.05 mm. C40 and R45 limit it; going wider needs a part moved.
- Ground vias of U2 pin 2 and U13 pin 2 moved off the pad edge. The +5V track next to U13 was straightened to make room.
- 24 ground stitching vias added: 12 next to signal vias that had no ground via within 2 mm, 1 at C40, 11 along the board edge.

#### Routing on the 4-layer board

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

#### Circuit and parts

Every BOM line was checked against its datasheet. Six things changed as a result.

**C1 footprint.** C1 is Panasonic's vibration-proof EEE-FK1E221GV. Its pads were 2.0 x 2.0 mm, 6.0 mm centre to centre, which matches neither of Panasonic's land patterns. They are now the vibration-proof size F pattern from the FK datasheet (ABA0000C1181, page 2):

- Two lands 4.0 x 2.5 mm, 2.7 mm apart.
- A 1.3 x 4.7 mm wing across each land for the supportive terminals.

The change is on the board and in the footprint file `Libraries/PcbLib/CAP_EEEFK1E221GV.PcbLib`.

**Undervoltage cutoff.** Murata's voltage range graph for U1 needs about 6.5 V in for 5.14 V out. The buck used to run down to 5.94 V. R5 and R53 on U4 changed to move the cutoff above that:

| | Rev 2 | Rev 3 |
| --- | --- | --- |
| R5 | 150 kΩ | 169 kΩ (`RC0603FR-07169KL`) |
| R53 | 2.2 MΩ | 3.3 MΩ (`RC0603FR-073M3L`) |
| Buck turns off below | 5.94 V | 6.74 V (3.37 V per cell) |
| Buck turns back on above | 6.43 V | 7.18 V (3.59 V per cell) |

The thresholds are calculated from U4's 400 mV threshold and 5.5 mV hysteresis (TI TPS3700 datasheet), R6 = 10 kΩ and R52 = 20 kΩ. Both resistors keep their 0603 footprints, so the layout did not change. The notes on schematic sheets 01 and 02 carry the new values.

**Capacitor part numbers.** Murata is discontinuing three of the Rev 2 ceramic capacitors and no longer recommends a fourth. Each was replaced by a part with the same value, dielectric and case size and a higher voltage rating, so the layout did not change:

| Designators | Rev 2 | Rev 3 |
| --- | --- | --- |
| C3, C27 to C30, C41, C42, C44 | `GRM188R71H104KA93D`, 100 nF 50 V | `GRM188R72A104KA35D`, 100 nF 100 V |
| C4, C5 | `GRM188R71E104KA01D`, 100 nF 25 V | `GRM188R72A104KA35D`, 100 nF 100 V |
| C11, C12, C38, C45, C46 | `GRM188R71A105KA61D`, 1 µF 10 V | `GRT188R71C105KE13D`, 1 µF 16 V |
| C8, C9 | `GRM32ER71A226KE20L`, 22 µF 10 V | `GRM32ER71E226KE15L`, 22 µF 25 V (already on C6, C7) |

**Q1.** Infineon `BSZ086P03NS3GATMA1` was out of stock at every authorised distributor checked on 2026-12-21, with a 52-week lead time at DigiKey. Q1 is now Vishay `SI7625DN-T1-GE3`: P-channel, -30 V, 7.0 mΩ max at -10 V, same pinout, in stock at DigiKey. The footprint did not change. It was drawn for the Infineon package, and the Vishay drawing (PowerPAK 1212-8) puts every lead and the drain pad on the existing pads, nominally and at the tolerance limits no worse than the Infineon part. The Vishay gate is rated ±20 V instead of ±25 V; D2 holds it at 12 V. Neither maker states the two packages are interchangeable, so the fit rests on the two drawings.

**R41 and R52 part numbers.** R41's part-number field and symbol name said `RC0603FR-0715KL`, a 15 kΩ part, while the sheet and its current calculation say 1.5 kΩ. Both now say `RC0603FR-071K5L`. R52 was described as a generic 20 kΩ, 1%, 0.1 W, 0603 part and now carries `RC0603FR-0720KL`.

**Undervoltage alert.** The U3 alert that the firmware sets moved from 6.4 V to 7.0 V (3.5 V per cell), so it still comes before the higher hardware cutoff.

### Rev 2 (from Rev 1)

Rev 2 is the first revision with a board layout: 2 layers, published as the [Rev 2 (PDR) release](https://github.com/bjornhbengtsson/AHPR-Electrical-Boards/releases/tag/v2.0-pdr). Its files are in [`Archive/`](../Archive/AHPR_Power_Management_and_Controls_Board). The changes below are taken from the [Rev 2 BOM and board definition](../Archive/AHPR_Power_Management_and_Controls_Board/AHPR%20Lotus%20Power%20Management%20PCB%20-%20Rev%202%20BOM%20%26%20Board%20Definition.pdf), dated 2026-11-07.

- **Motors.** Rev 1 drove a NEMA 11 stepper (DRV8849) and a DC gearmotor (DRV8876 H-bridge) straight from the battery. Rev 2 replaced both drivers with two Dynamixel XL330-M288-T actuators on a half-duplex TTL bus, run from the Pi's USB port through a ROBOTIS U2D2.
- **Actuator power.** The battery-level motor rail and its P-FET switch (Q2, Q3) were removed. The two actuators and the pitch servo share one switched 5 V rail, +5V_ACT, behind the TPS259530 eFuse (U12). The servo branch moved onto that rail, so it is switched with the actuators.
- **Safety chain.** The fault latch, watchdog and supervisor are the same as Rev 1. Only what the latch controls changed: it drives the eFuse enable pin, where in Rev 1 it drove the motor-rail switch and each driver's sleep pin.
- **Form factor.** Rev 2 became a Raspberry Pi HAT: 65 x 56 mm, plugged onto the 40-pin header, on the Pi's four mounting holes, with a slot for the camera ribbon.
- **Sensors and I/O.** The encoder RS-422 receiver, the limit switches and the pull switch were dropped; the legs home against their end stop using the actuator's current reading. Connectors for the sensor board (J15) and the rangefinder (J17) were added, with a switched 3.3 V regulator (U13) for the rangefinder.
- **Sheets.** Six sheets became five: the stepper driver and DC motor driver sheets were replaced by one actuator power and Dynamixel bus sheet. Sheet 01, battery input and protection, did not change.
- **Designators.** Parts carried over kept their Rev 1 designators; new parts start at U12, R55, C38, D9, J12 and TP11. Removed: U8 to U11, Q2, Q3, D4, D6 to D8, J3 to J7, J9 to J11, C14 to C25, C31 to C37, R11 to R32, R37 to R39, R42 to R44, R46 to R51 and TP10.

### Rev 1

A schematic only, with no board layout, defined on 2026-10-29. Its driver schematics and definition document are in [`Archive/.../Rev1(drivers)/`](../Archive/AHPR_Power_Management_and_Controls_Board/Rev1%28drivers%29). There is no record of an earlier revision.
