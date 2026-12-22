# AHPR Lotus connector and GPIO map

Every connector on the Rev 3 power board and the sensor board, with its pinout and the Raspberry Pi 3 A+ pin each signal uses. GPIO numbers are BCM; the physical header pin is given next to each one. Back to the [board README](README.md).

## Power board connectors

| Ref | Part | Pins | Type and mounting | Connects to | Mating part (cable side) |
| --- | --- | --- | --- | --- | --- |
| J1 | Amass XT60PW-M | 2 | Male, right angle, through hole | Battery (2S LiPo) | The pack's XT60 female |
| J2 | Adafruit 1992 (tall 2x20 female) | 40 | Through hole, bottom side, 13.5 mm body | Pi 3 A+ 40-pin header | Plugs onto the Pi's pins |
| J8 | Molex 22-23-2031 (KK 254) | 3 | Vertical, through hole, friction lock | Pitch servo | Standard servo plug |
| J12 | JST B3B-EH-A | 3 | EH 2.5 mm, vertical, through hole | U2D2 TTL port | EHR-3 housing with SEH-001T-P0.6 crimps, or a ROBOTIS 3-pin cable |
| J13 | JST B3B-EH-A | 3 | EH 2.5 mm, vertical, through hole | Leg (deployment) motor, XL330 ID 1 | Same as J12, or the XL330's cable |
| J14 | JST B3B-EH-A | 3 | EH 2.5 mm, vertical, through hole | Sensor package motor, XL330 ID 2 | Same as J13 |
| J15 | JST SM04B-GHS-TB | 4 | GH 1.25 mm, right angle, SMD | Sensor board J1 | GHR-04V-S housing with SSHL-002T-P0.2 crimps |
| J17 | JST SM04B-GHS-TB | 4 | GH 1.25 mm, right angle, SMD | JRT PTGL-12X rangefinder, through the adapter cable below | GHR-04V-S housing with SSHL-002T-P0.2 crimps |

The camera has no connector on this board. Its ribbon goes from the Pi's CSI connector through the slot in the board. The U2D2 plugs into the Pi's USB port, not into the board.

## Power board pinouts

| Connector | Pin 1 | Pin 2 | Pin 3 | Pin 4 |
| --- | --- | --- | --- | --- |
| J1 battery | Battery + | Battery − | | |
| J8 servo | GND | `+5V_SERVO` | `SERVO_PWM` (through 100 Ω) | |
| J12 from the U2D2 | GND | Not connected | `DXL_DATA` | |
| J13 leg motor | GND | `+5V_ACT` | `DXL_DATA` | |
| J14 sensor package motor | GND | `+5V_ACT` | `DXL_DATA` | |
| J15 sensor board | `+3V3_PI` | GND | `I2C_SDA` | `I2C_SCL` |
| J17 rangefinder | `+3V3_RF` | GND | `RF_TX` (rangefinder transmit, to the Pi's RXD through 1 kΩ) | `RF_RX` (rangefinder receive, from the Pi's TXD through 1 kΩ) |

`+5V_ACT` is the switched actuator rail behind the eFuse, and `+5V_SERVO` is the same rail after a ferrite bead. `+3V3_RF` is the rangefinder's own 3.3 V rail, on only while `RF_POWER_EN` is high.

## Pi pins used (J2)

| Signal | Header pin | GPIO (BCM) | Goes to |
| --- | --- | --- | --- |
| 5 V | 2, 4 | | The board powers the Pi here |
| 3.3 V | 1, 17 | | From the Pi, as `+3V3_PI`: sensor board (J15) and the `ACT_FAULT_n` pull-up |
| GND | 6, 9, 14, 20, 25, 30, 34, 39 | | Ground |
| `I2C_SDA`, `I2C_SCL` | 3, 5 | 2, 3 | INA226 (0x40) on this board; J15 to the sensor board: BMI270 0x68, BMP390 0x76, SAM-M10Q 0x42 |
| `PI_TXD`, `PI_RXD` | 8, 10 | 14, 15 | Rangefinder UART on J17 |
| `SERVO_PWM` | 12 | 18 | Pitch servo on J8 (hardware PWM0) |
| `ACT_FAULT_n` | 13 | 27 | eFuse fault, low = tripped |
| `RF_POWER_EN` | 22 | 25 | Rangefinder 3.3 V rail enable |
| `MOTOR_SAFE_EN_STAT` | 37 | 26 | Actuator rail status, high = enabled |
| `MOTOR_ARM` | 38 | 20 | Arms the actuators on a rising edge |
| `HEARTBEAT` | 40 | 21 | Watchdog input |

Not connected: GPIO 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 16, 17, 19, 22, 23 and 24. GPIO 0 and 1 (pins 27 and 28) are reserved by the Pi for HAT identification and are also not connected.

## Sensor board connectors

| Ref | Part | Pins | Type and mounting | Connects to | Mating part |
| --- | --- | --- | --- | --- | --- |
| J1 | JST SM04B-GHS-TB | 4 | GH 1.25 mm, right angle, SMD | Power board J15 | GHR-04V-S housing with SSHL-002T-P0.2 crimps |
| J2 | Samtec TSW-102-07-G-S | 2 | 2.54 mm pin header | GPS reset jumper: short the two pins to reset the receiver | 2.54 mm shunt |

Sensor board J1 has the same pinout as power board J15: pin 1 `+3V3`, pin 2 GND, pin 3 `I2C_SDA`, pin 4 `I2C_SCL`. The GPS serial lines are on test pads TP3 and TP4 only; they do not reach the connector.

## Cables to make

| Cable | Ends | Quantity |
| --- | --- | --- |
| Sensor link | GH 4-pin to GH 4-pin (J15 to sensor board J1), pin 1 to pin 1 | 1 |
| Rangefinder adapter | GH 4-pin (J17) to the rangefinder's own 6-pin cable, wired as in the table below | 1 |
| Dynamixel | EH 3-pin to EH 3-pin, straight: U2D2 to J12, J13 to the leg motor, J14 to the sensor package motor | 3 |

### Rangefinder adapter cable

The PTGL-12X has a 6-pin A1002WV-S-6P connector and ships with a cable for it. That connector does not fit J17, so the free end of the cable is crimped into a GH 4-pin housing:

| Rangefinder pin | Signal | Goes to |
| --- | --- | --- |
| 1 | GND | J17 pin 2 (GND) |
| 2 | VCC, 3.3 V to 5 V | J17 pin 1 (`+3V3_RF`) |
| 3 | Not connected | Leave unconnected |
| 4 | TXD | J17 pin 3 (`RF_TX`) |
| 5 | RXD | J17 pin 4 (`RF_RX`) |
| 6 | EN | Join to GND at J17 pin 2 |

EN low is normal operation and EN high is the module's low-power mode. J17 has no enable signal, so EN is tied to ground in the cable; the board turns the rangefinder off by switching its supply with `RF_POWER_EN`. The UART is 3.3 V, 115200 baud by default.

## Notes

- GH crimps (SSHL-002T-P0.2, 26 to 30 AWG) need a fine crimper such as the Engineer PA-09. Pre-crimped GH leads are easier.
- EH crimps (SEH-001T-P0.6) use a standard JST-style crimper.
- For flight, stake every mated EH, KK and GH connector with RTV.
