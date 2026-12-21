# Power Management and Controls Board (Rev 3) – Bill of Materials

Parts for one board, read from the five schematic sheets and [`AHPR_Power_Management_and_Controls_Board_Rev3.PcbDoc`](AHPR_Power_Management_and_Controls_Board_Rev3.PcbDoc) in Altium. The schematic and the board list the same 89 components. Rev 3 differs from Rev 2 in R5 and R53, which changed value to raise the undervoltage cutoff, in Q1, now Vishay SI7625DN-T1-GE3, and in three ceramic capacitor lines whose Rev 2 part numbers are being discontinued; the bare board changed from 2 to 4 layers. Every line was checked against the text on the schematic sheets and against the datasheet or product page from the manufacturer, or a distributor page where that would not load. Part numbers link to a Mouser search. A spreadsheet copy for ordering is in [`BOM.csv`](BOM.csv).

**Per board:** 84 placed parts, 45 part numbers, plus C29 left unfitted. J2 sits on the bottom side; every other part is on the top side.

## Parts to buy

| # | Qty | Designators | Value | Description | Package | Manufacturer | Part number |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | C1 | 220 µF | Aluminium electrolytic capacitor, 25 V, 20%, FK series, 5000 h, vibration-proof type, 0.16 Ω at 100 kHz | SMD can, 8 x 10.5 mm | Panasonic | [EEE-FK1E221GV](https://www.mouser.com/c/?q=EEE-FK1E221GV) |
| 2 | 1 | C2 | 10 µF | Ceramic capacitor, 25 V, X7R, 10% | 1206 | Murata | [GRM31CR71E106KA12L](https://www.mouser.com/c/?q=GRM31CR71E106KA12L) |
| 3 | 9 | C3, C4, C5, C27, C28, C30, C41, C42, C44 | 100 nF | Ceramic capacitor, 100 V, X7R, 10% | 0603 | Murata | [GRM188R72A104KA35D](https://www.mouser.com/c/?q=GRM188R72A104KA35D) |
| 4 | 4 | C6, C7, C8, C9 | 22 µF | Ceramic capacitor, 25 V, X7R, 10% | 1210 | Murata | [GRM32ER71E226KE15L](https://www.mouser.com/c/?q=GRM32ER71E226KE15L) |
| 5 | 2 | C10, C40 | 220 µF | Aluminium electrolytic capacitor, 6.3 V, FK series | SMD can | Panasonic | [EEE-FK0J221P](https://www.mouser.com/c/?q=EEE-FK0J221P) |
| 6 | 5 | C11, C12, C38, C45, C46 | 1 µF | Ceramic capacitor, 16 V, X7R, 10%, AEC-Q200 grade | 0603 | Murata | [GRT188R71C105KE13D](https://www.mouser.com/c/?q=GRT188R71C105KE13D) |
| 7 | 1 | C13 | 330 µF | Aluminium electrolytic capacitor, 6.3 V, FK series | SMD can | Panasonic | [EEE-FK0J331P](https://www.mouser.com/c/?q=EEE-FK0J331P) |
| 8 | 2 | C26, C39 | 47 nF | Ceramic capacitor, 50 V, X7R, 10% | 0603 | Yageo | [CC0603KRX7R9BB473](https://www.mouser.com/c/?q=CC0603KRX7R9BB473) |
| 9 | 1 | C47 | 10 µF | Ceramic capacitor, 10 V, X7R, 10% | 0805 | Murata | [GRM21BR71A106KA73L](https://www.mouser.com/c/?q=GRM21BR71A106KA73L) |
| 10 | 1 | D1 | 9.0 V standoff | TVS diode, unidirectional, 600 W, 10 V min breakdown, 15.4 V clamp at 39 A | SMB | Littelfuse | [SMBJ9.0A](https://www.mouser.com/c/?q=SMBJ9.0A) |
| 11 | 1 | D2 | 12 V | Zener diode, 5%, 500 mW | SOD-123 | Diodes Inc. | [BZT52C12-7-F](https://www.mouser.com/c/?q=BZT52C12-7-F) |
| 12 | 1 | D3 | Green | LED, green | 0603 | Lite-On | [LTST-C191KGKT](https://www.mouser.com/c/?q=LTST-C191KGKT) |
| 13 | 1 | D5 | Orange | LED, orange, 605 nm | 0603 | Lite-On | [LTST-C191KFKT](https://www.mouser.com/c/?q=LTST-C191KFKT) |
| 14 | 1 | D9 | ESD diode | Bidirectional ESD protection diode | SOD-523 | Texas Instruments | [TPD1E10B06DYAR](https://www.mouser.com/c/?q=TPD1E10B06DYAR) |
| 15 | 1 | F1 | 5 A | Fuse, slow-blow, 125 V, Nano2 454 series, 300 A interrupt at 32 VDC | 2410 | Littelfuse | [0454005.MR](https://www.mouser.com/c/?q=0454005.MR) |
| 16 | 1 | FB1 | 600 Ω @ 100 MHz | Chip ferrite bead | 1206 | Murata | [BLM31KN601SN1L](https://www.mouser.com/c/?q=BLM31KN601SN1L) |
| 17 | 1 | J1 | XT60 male | Battery connector, right angle, through hole | Through hole | Amass | [XT60PW-M](https://www.mouser.com/c/?q=XT60PW-M) |
| 18 | 1 | J2 | 2x20 socket | Tall female header, 2.54 mm pitch, 13.5 mm body | Through hole | Adafruit | [1992](https://www.adafruit.com/product/1992) |
| 19 | 1 | J8 | 3-pin KK 254 | Header, 2.54 mm pitch, vertical, friction lock | Through hole | Molex | [22-23-2031](https://www.mouser.com/c/?q=22-23-2031) |
| 20 | 3 | J12, J13, J14 | 3-pin JST EH | Header, 2.5 mm pitch, vertical | Through hole | JST | [B3B-EH-A(LF)(SN)](https://www.mouser.com/c/?q=B3B-EH-A) |
| 21 | 2 | J15, J17 | 4-pin JST GH | Header, 1.25 mm pitch, right angle, SMD | SMD | JST | [SM04B-GHS-TB(LF)(SN)](https://www.mouser.com/c/?q=SM04B-GHS-TB) |
| 22 | 1 | Q1 | P-channel MOSFET | P-channel MOSFET, -30 V, 7.0 mΩ max at VGS -10 V, VGS ±20 V | PowerPAK 1212-8 | Vishay | [SI7625DN-T1-GE3](https://www.mouser.com/c/?q=SI7625DN-T1-GE3) |
| 23 | 6 | R1, R6, R8, R35, R40, R57 | 10 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-0710KL](https://www.mouser.com/c/?q=RC0603FR-0710KL) |
| 24 | 1 | R2 | 10 mΩ | Current-sense resistor, 1%, 1 W | 2512 | Vishay | [WSL2512R0100FEA](https://www.mouser.com/c/?q=WSL2512R0100FEA) |
| 25 | 1 | R5 | 169 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-07169KL](https://www.mouser.com/c/?q=RC0603FR-07169KL) |
| 26 | 1 | R7 | 210 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-07210KL](https://www.mouser.com/c/?q=RC0603FR-07210KL) |
| 27 | 1 | R9 | 1.30 kΩ | Thin-film resistor, 0.1%, 25 ppm/°C, 0.1 W | 0603 | Yageo | [RT0603BRD071K3L](https://www.mouser.com/c/?q=RT0603BRD071K3L) |
| 28 | 1 | R10 | 2.2 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-072K2L](https://www.mouser.com/c/?q=RC0603FR-072K2L) |
| 29 | 2 | R33, R34 | 0 Ω | Thick-film jumper, 1 A | 0603 | Yageo | [RC0603JR-070RL](https://www.mouser.com/c/?q=RC0603JR-070RL) |
| 30 | 4 | R36, R54, R56, R62 | 100 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-07100KL](https://www.mouser.com/c/?q=RC0603FR-07100KL) |
| 31 | 1 | R41 | 1.5 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-071K5L](https://www.mouser.com/c/?q=RC0603FR-071K5L) |
| 32 | 1 | R45 | 100 Ω | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-07100RL](https://www.mouser.com/c/?q=RC0603FR-07100RL) |
| 33 | 1 | R52 | 20 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-0720KL](https://www.mouser.com/c/?q=RC0603FR-0720KL) |
| 34 | 1 | R53 | 3.3 MΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-073M3L](https://www.mouser.com/c/?q=RC0603FR-073M3L) |
| 35 | 1 | R55 | 562 Ω | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-07562RL](https://www.mouser.com/c/?q=RC0603FR-07562RL) |
| 36 | 2 | R58, R59 | 1 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-071KL](https://www.mouser.com/c/?q=RC0603FR-071KL) |
| 37 | 9 | TP1, TP2, TP3, TP4, TP5, TP6, TP7, TP8, TP9 | Test point | SMD test point, micro-miniature | SMD, 3.4 x 1.8 mm pad | Keystone Electronics | [5015](https://www.mouser.com/c/?q=534-5015) |
| 38 | 1 | U1 | 5 V buck module | DC-DC module, 4.5-14 V in, 0.591-5.5 V adjustable out, 6 A, positive on/off logic | SMD module, 12.2 x 12.2 x 7.2 mm | Murata | [OKL-T/6-W12P-C](https://www.mouser.com/c/?q=OKL-T/6-W12P-C) |
| 39 | 2 | U2, U13 | 3.3 V LDO | Linear regulator, 3.3 V, 500 mA | SOT-23-5 | Texas Instruments | [TLV75533PDBVR](https://www.mouser.com/c/?q=TLV75533PDBVR) |
| 40 | 1 | U3 | INA226 | I2C voltage, current and power monitor | VSSOP-10 | Texas Instruments | [INA226AIDGSR](https://www.mouser.com/c/?q=INA226AIDGSR) |
| 41 | 1 | U4 | TPS3700 | Window comparator for under- and overvoltage | SOT-23-THIN-6 (DDC) | Texas Instruments | [TPS3700DDCR](https://www.mouser.com/c/?q=TPS3700DDCR) |
| 42 | 1 | U5 | TPS3808G33 | 3.3 V supply supervisor | SOT-23-6 | Texas Instruments | [TPS3808G33DBVR](https://www.mouser.com/c/?q=TPS3808G33DBVR) |
| 43 | 1 | U6 | TPS3430 | Window watchdog timer | VSON-10, 3 x 3 mm | Texas Instruments | [TPS3430WDRCR](https://www.mouser.com/c/?q=TPS3430WDRCR) |
| 44 | 1 | U7 | SN74LVC1G74 | D-type flip-flop | VSSOP-8 | Texas Instruments | [SN74LVC1G74DCUR](https://www.mouser.com/c/?q=SN74LVC1G74DCUR) |
| 45 | 1 | U12 | TPS259530 | eFuse, 2.7-18 V in, 5.7 V output clamp, current limit adjustable 0.5-4 A, latch-off | WSON-8, 2 x 2 mm | Texas Instruments | [TPS259530DSGR](https://www.mouser.com/c/?q=TPS259530DSGR) |
| 46 | 1 | – | PCB | Bare board, 65 x 56 mm, 4 layers, 1.6 mm FR-4, stackup JLC04161H-7628 | – | – | Fab from `AHPR_Power_Management_and_Controls_Board_Rev3.PcbDoc` |

## Do not place

| Qty | Designators | Value | Notes |
| --- | --- | --- | --- |
| 1 | C29 | 0603 footprint | U6 watchdog timing capacitor position. Left open (U6 CWD pin unconnected). |

## On the board, nothing to buy

| Qty | Designators | What | Notes |
| --- | --- | --- | --- |
| 4 | H1, H2, H3, H4 | M2.5 plated mounting holes | On the Pi 58 x 49 mm pattern. Connected to ground. |

## Part numbers settled against the datasheets

- **Q1:** Reverse-polarity protection. Changed from Infineon BSZ086P03NS3GATMA1, which no authorised distributor had in stock on 2026-12-21 (DigiKey quotes 52 weeks). The Vishay part has the same pinout and sits on the unchanged Q1 footprint, which was drawn for the Infineon package. D2 holds the gate at 12 V, inside its ±20 V rating. The Infineon part still fits if it comes back into stock.
- **R41:** D5 current limit. The sheet and its current calculation say 1.5 kΩ. The part-number field and symbol name used to say RC0603FR-0715KL, a 15 kΩ part, and now both say RC0603FR-071K5L.
- **R52:** U4 OUTA pull-up. The schematic described a generic 20 kΩ, 1%, 0.1 W, 0603 part; this matching Yageo number is now in its part-number field.

## Supply status

Checked on the manufacturer and distributor pages on 2026-12-21.

- **Q1:** Infineon BSZ086P03NS3GATMA1 and BSZ086P03NS3EGATMA1 show no stock at DigiKey (52 weeks), Newark, Avnet or TME; Mouser, Arrow and RS could not be checked, and only brokers list stock. Q1 is now Vishay SI7625DN-T1-GE3, which DigiKey had in stock (59,901).
- **100 nF and 1 µF capacitors:** the Rev 2 part numbers (GRM188R71H104KA93D, GRM188R71E104KA01D, GRM188R71A105KA61D) are marked "To Be Discontinued" by Murata and were replaced with parts Murata lists as in production. Murata has no general-purpose (GRM) 1 µF X7R 0603 left in production, so that line is the GRT grade.
- **22 µF capacitors:** GRM32ER71A226KE20L (10 V) is not recommended for new designs, so C8 and C9 now use the 25 V part already on C6 and C7. Murata lists it as in production and DigiKey had stock; Mouser marks it end of life. If it becomes hard to get, Taiyo Yuden EMK325B7226KM-PR or Yageo CC1210KFX7R7BB226 (22 µF, 16 V, X7R, 1210) fit C8 and C9 only; C6 and C7 sit on the battery side and need the 25 V rating.

## What each line is for

| Designators | Use |
| --- | --- |
| C1 | Battery input bulk; its ESR damps hot-plug ringing. The board footprint is the Panasonic land pattern for this vibration-proof type |
| C2 | Battery input decoupling |
| C3, C4, C5, C27, C28, C30, C41, C42, C44 | Decoupling, including the U3 and U4 supplies. Replaces GRM188R71H104KA93D (50 V) and GRM188R71E104KA01D (25 V) |
| C6, C7, C8, C9 | Buck input (C6, C7) and buck output (C8, C9). On C8 and C9 it replaces GRM32ER71A226KE20L (10 V) |
| C10, C40 | +5V bulk at the Pi header (C10) and +5V_ACT bulk (C40) |
| C11, C12, C38, C45, C46 | LDO input and output (U2, U13) and U12 input. Replaces GRM188R71A105KA61D (10 V) |
| C13 | Servo bulk at J8 |
| C26, C39 | U5 reset delay (C26) and U12 output ramp (C39) |
| C47 | Rangefinder bulk at J17 |
| D1 | Clamp on the protected battery rail |
| D2 | Q1 gate-source clamp |
| D3 | +5V indicator |
| D5 | Actuator rail live indicator; the schematic calls it amber |
| D9 | DXL_DATA line |
| F1 | Battery fuse |
| FB1 | Isolates the servo branch |
| J1 | Battery input |
| J2 | Mates with the Pi 40-pin header; fitted on the bottom side |
| J8 | Pitch servo |
| J12, J13, J14 | J12 from the U2D2 adapter, J13 and J14 to the XL330 motors |
| J15, J17 | J15 sensor board, J17 rangefinder |
| Q1 | Reverse-polarity protection |
| R1, R6, R8, R35, R40, R57 | R1 Q1 gate pulldown / R6 and R8 divider lower legs / R35 SAFE_OK pull-up / R40 status series / R57 fault pull-up |
| R2 | Battery current shunt for U3 |
| R5 | Undervoltage divider; was 150 kΩ. With R53 it sets the buck to turn off at 6.74 V and on at 7.18 V |
| R7 | Overvoltage divider |
| R9 | U1 output trim |
| R10 | D3 current limit |
| R33, R34 | U6 window select |
| R36, R54, R56, R62 | Pulldowns |
| R41 | D5 current limit |
| R45 | Servo PWM series resistor |
| R52 | U4 OUTA pull-up |
| R53 | U4 hysteresis; was 2.2 MΩ |
| R55 | U12 current limit set |
| R58, R59 | Rangefinder UART series resistors |
| TP1, TP2, TP3, TP4, TP5, TP6, TP7, TP8, TP9 | TP1 VBAT_RAW / TP2 VBAT_PROTECTED / TP3 GND / TP4 +5V / TP5 +3V3_LOGIC / TP6 +5V_ACT / TP7 SAFE_OK / TP8 MOTOR_SAFE_EN / TP9 HEARTBEAT |
| U1 | +5V for the Pi and the actuators |
| U2, U13 | U2 +3V3_LOGIC, U13 +3V3_RF |
| U3 | Battery telemetry |
| U4 | Battery under- and overvoltage |
| U5 | Holds SAFE_OK low through power-up |
| U6 | Pi heartbeat watchdog |
| U7 | Fault latch |
| U12 | Actuator rail switch |
