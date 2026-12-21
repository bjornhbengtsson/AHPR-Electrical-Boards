# Power Management and Controls Board (Rev 3) – Bill of Materials

Parts for one board, read from the five schematic sheets and [`AHPR_Power_Management_and_Controls_Board_Rev3.PcbDoc`](AHPR_Power_Management_and_Controls_Board_Rev3.PcbDoc) in Altium. The schematic and the board list the same 89 components. Rev 3 uses the same parts as Rev 2; only the bare board changed, from 2 to 4 layers. Every line was checked against the text on the schematic sheets and against the datasheet or product page from the manufacturer, or a distributor page where that would not load. Part numbers link to a Mouser search. A spreadsheet copy for ordering is in [`BOM.csv`](BOM.csv).

**Per board:** 84 placed parts, 47 part numbers, plus C29 left unfitted. J2 sits on the bottom side; every other part is on the top side.

## Parts to buy

| # | Qty | Designators | Value | Description | Package | Manufacturer | Part number |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | C1 | 220 µF | Aluminium electrolytic capacitor, 25 V, 20%, FK series, 5000 h, vibration-proof type, 0.16 Ω at 100 kHz | SMD can, 8 x 10.5 mm | Panasonic | [EEE-FK1E221GV](https://www.mouser.com/c/?q=EEE-FK1E221GV) |
| 2 | 1 | C2 | 10 µF | Ceramic capacitor, 25 V, X7R, 10% | 1206 | Murata | [GRM31CR71E106KA12L](https://www.mouser.com/c/?q=GRM31CR71E106KA12L) |
| 3 | 7 | C3, C27, C28, C30, C41, C42, C44 | 100 nF | Ceramic capacitor, 50 V, X7R, 10% | 0603 | Murata | [GRM188R71H104KA93D](https://www.mouser.com/c/?q=GRM188R71H104KA93D) |
| 4 | 2 | C4, C5 | 100 nF | Ceramic capacitor, 25 V, X7R, 10% | 0603 | Murata | [GRM188R71E104KA01D](https://www.mouser.com/c/?q=GRM188R71E104KA01D) |
| 5 | 2 | C6, C7 | 22 µF | Ceramic capacitor, 25 V, X7R, 10% | 1210 | Murata | [GRM32ER71E226KE15L](https://www.mouser.com/c/?q=GRM32ER71E226KE15L) |
| 6 | 2 | C8, C9 | 22 µF | Ceramic capacitor, 10 V, X7R, 10% | 1210 | Murata | [GRM32ER71A226KE20L](https://www.mouser.com/c/?q=GRM32ER71A226KE20L) |
| 7 | 2 | C10, C40 | 220 µF | Aluminium electrolytic capacitor, 6.3 V, FK series | SMD can | Panasonic | [EEE-FK0J221P](https://www.mouser.com/c/?q=EEE-FK0J221P) |
| 8 | 5 | C11, C12, C38, C45, C46 | 1 µF | Ceramic capacitor, 10 V, X7R, 10% | 0603 | Murata | [GRM188R71A105KA61D](https://www.mouser.com/c/?q=GRM188R71A105KA61D) |
| 9 | 1 | C13 | 330 µF | Aluminium electrolytic capacitor, 6.3 V, FK series | SMD can | Panasonic | [EEE-FK0J331P](https://www.mouser.com/c/?q=EEE-FK0J331P) |
| 10 | 2 | C26, C39 | 47 nF | Ceramic capacitor, 50 V, X7R, 10% | 0603 | Yageo | [CC0603KRX7R9BB473](https://www.mouser.com/c/?q=CC0603KRX7R9BB473) |
| 11 | 1 | C47 | 10 µF | Ceramic capacitor, 10 V, X7R, 10% | 0805 | Murata | [GRM21BR71A106KA73L](https://www.mouser.com/c/?q=GRM21BR71A106KA73L) |
| 12 | 1 | D1 | 9.0 V standoff | TVS diode, unidirectional, 600 W, 10 V min breakdown, 15.4 V clamp at 39 A | SMB | Littelfuse | [SMBJ9.0A](https://www.mouser.com/c/?q=SMBJ9.0A) |
| 13 | 1 | D2 | 12 V | Zener diode, 5%, 500 mW | SOD-123 | Diodes Inc. | [BZT52C12-7-F](https://www.mouser.com/c/?q=BZT52C12-7-F) |
| 14 | 1 | D3 | Green | LED, green | 0603 | Lite-On | [LTST-C191KGKT](https://www.mouser.com/c/?q=LTST-C191KGKT) |
| 15 | 1 | D5 | Orange | LED, orange, 605 nm | 0603 | Lite-On | [LTST-C191KFKT](https://www.mouser.com/c/?q=LTST-C191KFKT) |
| 16 | 1 | D9 | ESD diode | Bidirectional ESD protection diode | SOD-523 | Texas Instruments | [TPD1E10B06DYAR](https://www.mouser.com/c/?q=TPD1E10B06DYAR) |
| 17 | 1 | F1 | 5 A | Fuse, slow-blow, 125 V, Nano2 454 series, 300 A interrupt at 32 VDC | 2410 | Littelfuse | [0454005.MR](https://www.mouser.com/c/?q=0454005.MR) |
| 18 | 1 | FB1 | 600 Ω @ 100 MHz | Chip ferrite bead | 1206 | Murata | [BLM31KN601SN1L](https://www.mouser.com/c/?q=BLM31KN601SN1L) |
| 19 | 1 | J1 | XT60 male | Battery connector, right angle, through hole | Through hole | Amass | [XT60PW-M](https://www.mouser.com/c/?q=XT60PW-M) |
| 20 | 1 | J2 | 2x20 socket | Tall female header, 2.54 mm pitch, 13.5 mm body | Through hole | Adafruit | [1992](https://www.adafruit.com/product/1992) |
| 21 | 1 | J8 | 3-pin KK 254 | Header, 2.54 mm pitch, vertical, friction lock | Through hole | Molex | [22-23-2031](https://www.mouser.com/c/?q=22-23-2031) |
| 22 | 3 | J12, J13, J14 | 3-pin JST EH | Header, 2.5 mm pitch, vertical | Through hole | JST | [B3B-EH-A(LF)(SN)](https://www.mouser.com/c/?q=B3B-EH-A) |
| 23 | 2 | J15, J17 | 4-pin JST GH | Header, 1.25 mm pitch, right angle, SMD | SMD | JST | [SM04B-GHS-TB(LF)(SN)](https://www.mouser.com/c/?q=SM04B-GHS-TB) |
| 24 | 1 | Q1 | P-channel MOSFET | P-channel MOSFET, -30 V, 8.6 mΩ max at VGS -10 V, VGS ±25 V | PG-TSDSON-8 | Infineon | [BSZ086P03NS3GATMA1](https://www.mouser.com/c/?q=BSZ086P03NS3GATMA1) |
| 25 | 6 | R1, R6, R8, R35, R40, R57 | 10 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-0710KL](https://www.mouser.com/c/?q=RC0603FR-0710KL) |
| 26 | 1 | R2 | 10 mΩ | Current-sense resistor, 1%, 1 W | 2512 | Vishay | [WSL2512R0100FEA](https://www.mouser.com/c/?q=WSL2512R0100FEA) |
| 27 | 1 | R5 | 150 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-07150KL](https://www.mouser.com/c/?q=RC0603FR-07150KL) |
| 28 | 1 | R7 | 210 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-07210KL](https://www.mouser.com/c/?q=RC0603FR-07210KL) |
| 29 | 1 | R9 | 1.30 kΩ | Thin-film resistor, 0.1%, 25 ppm/°C, 0.1 W | 0603 | Yageo | [RT0603BRD071K3L](https://www.mouser.com/c/?q=RT0603BRD071K3L) |
| 30 | 1 | R10 | 2.2 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-072K2L](https://www.mouser.com/c/?q=RC0603FR-072K2L) |
| 31 | 2 | R33, R34 | 0 Ω | Thick-film jumper, 1 A | 0603 | Yageo | [RC0603JR-070RL](https://www.mouser.com/c/?q=RC0603JR-070RL) |
| 32 | 4 | R36, R54, R56, R62 | 100 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-07100KL](https://www.mouser.com/c/?q=RC0603FR-07100KL) |
| 33 | 1 | R41 | 1.5 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-071K5L](https://www.mouser.com/c/?q=RC0603FR-071K5L) |
| 34 | 1 | R45 | 100 Ω | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-07100RL](https://www.mouser.com/c/?q=RC0603FR-07100RL) |
| 35 | 1 | R52 | 20 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-0720KL](https://www.mouser.com/c/?q=RC0603FR-0720KL) |
| 36 | 1 | R53 | 2.2 MΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-072M2L](https://www.mouser.com/c/?q=RC0603FR-072M2L) |
| 37 | 1 | R55 | 562 Ω | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-07562RL](https://www.mouser.com/c/?q=RC0603FR-07562RL) |
| 38 | 2 | R58, R59 | 1 kΩ | Thick-film resistor, 1%, 0.1 W | 0603 | Yageo | [RC0603FR-071KL](https://www.mouser.com/c/?q=RC0603FR-071KL) |
| 39 | 9 | TP1, TP2, TP3, TP4, TP5, TP6, TP7, TP8, TP9 | Test point | SMD test point, micro-miniature | SMD, 3.4 x 1.8 mm pad | Keystone Electronics | [5015](https://www.mouser.com/c/?q=534-5015) |
| 40 | 1 | U1 | 5 V buck module | DC-DC module, 4.5-14 V in, 0.591-5.5 V adjustable out, 6 A, positive on/off logic | SMD module, 12.2 x 12.2 x 7.2 mm | Murata | [OKL-T/6-W12P-C](https://www.mouser.com/c/?q=OKL-T/6-W12P-C) |
| 41 | 2 | U2, U13 | 3.3 V LDO | Linear regulator, 3.3 V, 500 mA | SOT-23-5 | Texas Instruments | [TLV75533PDBVR](https://www.mouser.com/c/?q=TLV75533PDBVR) |
| 42 | 1 | U3 | INA226 | I2C voltage, current and power monitor | VSSOP-10 | Texas Instruments | [INA226AIDGSR](https://www.mouser.com/c/?q=INA226AIDGSR) |
| 43 | 1 | U4 | TPS3700 | Window comparator for under- and overvoltage | SOT-23-THIN-6 (DDC) | Texas Instruments | [TPS3700DDCR](https://www.mouser.com/c/?q=TPS3700DDCR) |
| 44 | 1 | U5 | TPS3808G33 | 3.3 V supply supervisor | SOT-23-6 | Texas Instruments | [TPS3808G33DBVR](https://www.mouser.com/c/?q=TPS3808G33DBVR) |
| 45 | 1 | U6 | TPS3430 | Window watchdog timer | VSON-10, 3 x 3 mm | Texas Instruments | [TPS3430WDRCR](https://www.mouser.com/c/?q=TPS3430WDRCR) |
| 46 | 1 | U7 | SN74LVC1G74 | D-type flip-flop | VSSOP-8 | Texas Instruments | [SN74LVC1G74DCUR](https://www.mouser.com/c/?q=SN74LVC1G74DCUR) |
| 47 | 1 | U12 | TPS259530 | eFuse, 2.7-18 V in, 5.7 V output clamp, current limit adjustable 0.5-4 A, latch-off | WSON-8, 2 x 2 mm | Texas Instruments | [TPS259530DSGR](https://www.mouser.com/c/?q=TPS259530DSGR) |
| 48 | 1 | – | PCB | Bare board, 65 x 56 mm, 4 layers, 1.6 mm FR-4, stackup JLC04161H-7628 | – | – | Fab from `AHPR_Power_Management_and_Controls_Board_Rev3.PcbDoc` |

## Do not place

| Qty | Designators | Value | Notes |
| --- | --- | --- | --- |
| 1 | C29 | 0603 footprint | U6 watchdog timing capacitor position. Left open (U6 CWD pin unconnected). |

## On the board, nothing to buy

| Qty | Designators | What | Notes |
| --- | --- | --- | --- |
| 4 | H1, H2, H3, H4 | M2.5 plated mounting holes | On the Pi 58 x 49 mm pattern. |

## Part numbers settled against the datasheets

- **Q1:** Reverse-polarity protection. BSZ086P03NS3GATMA1 is the orderable number for the schematic symbol BSZ086P03NS3 G and is now in its order-number field. BSZ086P03NS3EGATMA1 (named in the Rev 2 parts list) is the same part with gate ESD protection and also fits.
- **R41:** D5 current limit. The schematic description and the current calculation on the sheet say 1.5 kΩ, RC0603FR-071K5L; the part-number field in the schematic now says the same. The library symbol is still named RC0603FR-0715KL, which is a 15 kΩ number.
- **R52:** U4 OUTA pull-up. The schematic described a generic 20 kΩ, 1%, 0.1 W, 0603 part; this matching Yageo number is now in its part-number field.

## Supply status

Checked on the manufacturer and DigiKey pages on 2026-12-21.

- **C3, C27, C28, C30, C41, C42, C44** (GRM188R71H104KA93D): Murata lists this part as to be discontinued and DigiKey as obsolete. Any 0603 X7R 10% capacitor of the same value and voltage fits, for example Yageo CC0603KRX7R9BB104.
- **C4, C5** (GRM188R71E104KA01D): Murata lists this part as to be discontinued and DigiKey as obsolete. Any 0603 X7R 10% capacitor of the same value and voltage fits.
- **C8, C9** (GRM32ER71A226KE20L): Murata lists this part as not recommended for new designs; still stocked.
- **C11, C12, C38, C45, C46** (GRM188R71A105KA61D): Murata lists this part as to be discontinued and DigiKey as obsolete. Any 0603 X7R 10% capacitor of the same value and voltage fits, for example Yageo CC0603KRX7R6BB105.

## Footprint to check before ordering boards

- **C1:** the footprint on the board has two 2.0 x 2.0 mm pads, 6.0 mm centre to centre. The Panasonic FK datasheet (ABA0000C1181, page 2) gives 4.0 mm long pads for size F: 2.7 mm apart with side wings for the vibration-proof part on this line, or 3.1 mm apart and 2.0 mm wide for the standard part (EEE-FK1E221GP or EEE-FK1E221P). On the present pads each lead rests on about 2 mm of its 3.4 mm length, the lead tip overhangs the pad by about 0.9 mm, and the supportive terminals have no copper to solder to.

## What each line is for

| Designators | Use |
| --- | --- |
| C1 | Battery input bulk; its ESR damps hot-plug ringing |
| C2 | Battery input decoupling |
| C3, C27, C28, C30, C41, C42, C44 | Decoupling |
| C4, C5 | U3 and U4 supply decoupling |
| C6, C7 | Buck input |
| C8, C9 | Buck output |
| C10, C40 | +5V bulk at the Pi header (C10) and +5V_ACT bulk (C40) |
| C11, C12, C38, C45, C46 | LDO input and output (U2, U13) and U12 input |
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
| R1, R6, R8, R35, R40, R57 | R1 Q1 gate pulldown / R6 and R8 divider lower legs / R35 SAFE_OK pull-up / R40 status series / R57 fault pull-up |
| R2 | Battery current shunt for U3 |
| R5 | Undervoltage divider |
| R7 | Overvoltage divider |
| R9 | U1 output trim |
| R10 | D3 current limit |
| R33, R34 | U6 window select |
| R36, R54, R56, R62 | Pulldowns |
| R45 | Servo PWM series resistor |
| R53 | U4 hysteresis |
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
