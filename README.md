# HackroDevX

An open-source development board based on the Raspberry Pi RP2040 SoC, with an ESP32-C3-MINI-1-H4X 2.4 GHz Wi-Fi and Bluetooth 5 module and USB-C connectivity. Built initially following Hack Club's ["Custom Devboard"](https://blueprint.hackclub.com/starter-projects/devboard) starter project guide, this project added several new features, including circuit protection, LED indication, and WiFi/Bluetooth. The schematic was drawn, the PCB was routed, and footprints were selected in KiCad. The components for the footprints were added using Device Standardization of EasyEDA Pro.

> Full day-by-day design log, decisions, and mistakes: [JOURNAL.md](https://github.com/SunritHazra/HackroDevX/blob/main/JOURNAL.md)

**On the name:** It follows my personal naming convention: "Hackro" as the base word, a short form of the project's defining trait ("Dev" for devboard), and a single trailing letter, resulting in **HackroDevX**.

---

## Renders

### 45° View

![45°_View](Gallery/45°_View.png)

### Top View

![Top_View](Gallery/Top_View.png)

### Bottom Corner View

![Bottom_Corner_View](Gallery/Bottom_Corner_View.png)

---

## Hardware Architecture

### 1. Electrical Schematic

![Schematic](Gallery/Schematic.png)

The schematic is based on the RP2040 reference design. It includes an ESP32-C3 module for connectivity and a few other changes.

**Decoupling:** The RP2040 uses 100nF decoupling capacitors at each of its power pins. There are also 1uF capacitors for filtering. The 1.1V and 3.3V power rails each have capacitors. The 3.3V supply comes from USB VBUS, using a *AP63203WU-7 buck converter*. This replaces the LDO used in the design. The buck converter uses a 3.9uH inductor, 10uF input capacitance and 22uF output capacitance. There is also 100nF filtering added. This setup gives the board a power supply for the added ESP32 module.

**USB-C & circuit protection:** A USB-C receptacle is used. The SHIELD and GND lines are connected to ground. CC1 and CC2 are pulled down with 5.1KΩ resistors to detect USB-C power sinks. The D+ and D− lines are routed through 27Ω resistors into the RP2040s USB_DP and USB_DM pins. A **USBLC6-2SC6 ESD protection IC** is added on the USB data lines to guard against discharge. VBUS powers the buck converter, which steps down 5V to 3.3V for the board.

**Crystal oscillator:** A 12MHz crystal (Y1) is used with two 33pF load capacitors connected to its clock pins. Pins 2 and 4 are tied to ground. The capacitor values were changed from the guide’s 15pF to match the crystal selected. A 1KΩ resistor is connected to XOUT.

**QSPI flash:** Since the RP2040 does not have onboard flash, a **W25Q16JVZPIQ 16Mbit QSPI flash IC** is connected using labels that match the RP2040’s QSPI pins. There is a 100nF decoupling capacitor on VCC. A 10KΩ pull-up resistor is connected to the chip-select (CS) line. A BOOTSEL push button is tied to the flash chip’s chip- line. This allows the RP2040 to enter BOOTSEL or mass-storage mode when the button is pressed at power-on.

**ESP32-C3 & wireless connectivity:** An **ESP32-C3-MINI-1-H4X** module has been added for 2.4GHz WiFi and Bluetooth 5. It communicates with the RP2040 via GPIO connections. Each signal has its label. The EN pin has a 10KΩ pull-up resistor and a push button for reset. GPIO9 is connected to another push button for boot control. Additional 10KΩ pull-ups are used on GPIO pins. The antenna is placed at the bottom of the PCB. A dedicated antenna area is kept free of copper and other components.

**I/O breakout:** TESTEN is connected to ground. The GPIO pins, along with SWCLK and SWDIO, are brought out through two 1x20 headers and one 1x3 header. The layout follows the Raspberry Pi Pico pinout closely as possible. VSYS, 3V3_EN and ADC_VREF are not included since there is no battery support. This frees up pins for GPIOs, such as GPIO29, which's ADC-capable and replaces the unused GPIO25. The ESP32’s GPIO connections are also brought out where needed.

**LED indication:** Two LEDs are added to the board. One is connected to an RP2040 GPIO through a 470Ω limiting resistor. The other is connected to the 3.3V rail through a 1KΩ resistor. These LEDs provide feedback.

### 2. Footprints

- **1uF (C1, C4, C18)** `C_0402_1005Metric`
- **100nF (C2, C3, C5, C6, C7, C8, C9, C10, C11, C12, C13, C20, C22)** `C_0402_1005Metric`
- **10uF (C14, C17, C23)** `C_0603_1608Metric`
- **33pF (C15, C16)** `C_0402_1005Metric`
- **22uF (C19, C21)** `C_0603_1608Metric`
- **19-217/BHC-ZL1M2RY/3T (D1)** `LED_0603_1608Metric`
- **KT-0603R (D2)** `LED_0603_1608Metric`
- **TYPE-C-31-M-12 (J1)** `USB_C_Receptacle_HRO_TYPE-C-31-M-12`
- **2.54-1\*20 (J2, J3)** `PinHeader_1x20_P2.54mm_Vertical`
- **2.54-1\*3P针 (J4)** `PinHeader_1x03_P2.54mm_Vertical`
- **3.9uH (L1)** `L_Taiyo-Yuden_NR-40xx_HandSoldering`
- **5.1kΩ (R1, R2)** `R_0402_1005Metric`
- **1kΩ (R3, R6, R13)** `R_0402_1005Metric`
- **27Ω (R4, R5)** `R_0402_1005Metric`
- **10kΩ (R7, R9, R10, R11, R12, R14, R15)** `R_0402_1005Metric`
- **470Ω (R8)** `R_0402_1005Metric`
- **SKRKAHE020 (SW1, SW2, SW3)** `SW_Push_SPST_NO_Alps_SKRK`
- **RP2040 (U1)** `QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm`
- **AP63203WU-7 (U2)** `TSOT-23-6`
- **W25Q16JVZPIQ (U3)** `Winbond_USON-8-1EP_3x2mm_P0.5mm_EP0.2x1.6mm`
- **ESP32-C3-MINI-1-H4X (U4)** `ESP32-C3-MINI-1_HandSoldering`
- **USBLC6-2SC6 (U5)** `SOT-23-6`
- **12MHz (Y1)** `Crystal_SMD_3225-4Pin_3.2x2.5mm`

### 3. Printed Circuit Board Assembly

KiCad PCB Window

![KiCad_PCB_Window](Gallery/KiCad_PCB_Window.png)

- **Design files:** [`/PCBA`](./PCBA)

## Design Notes

**Board Size:** The board outline initially followed the guide's Pico-shaped form factor, but was later changed to **25 x 51 mm**.

**Platform:** The schematic was drawn; the PCB was routed entirely; and the footprints were selected entirely in KiCad, but the components were added through Device Standardization of EasyEDA.

**Silkscreen:** Reference designators and values were batch-moved from the `F.Fab` layer to `F.Silkscreen` using KiCad's footprint text field batch update. Bottom-side GPIO labels were checked for correct mirroring/orientation. Board name, author's name (my name), and the month with year were added.

---

## Fabrication

- **Electrical Rule Check (ERC)** was run several times after the schematic was completed to ensure electrical sanity.
- **Design Rule Check (DRC)** was run after routing and ground pour, obviously because I needed it to proceed to fabrication outputs.
- **Gerber export:** full fabrication output (gerbers, drill files, footprint position files) exported initially from KiCad, but later from EasEDA Pro.
- **CPL/BOM formatting for JLCPCB:** initially the CPL (`top-pos`) file headers were renamed `Ref → Designator`, `PosX → Mid X`, `PosY → Mid Y`, `Rot → Rotation`, `Side → Layer`, and the BOM's `Designation` column was renamed to `Comment`, per JLCPCB's expected format, even though I later directly ordered from EasyEDA Pro as it was easy.

Design files: [`/PCBA`](https://github.com/SunritHazra/HackroDevX/tree/main/PCBA)

---

## Bill of Materials (BOM)

JLCPCB Cart

![JLCPCB_Cart](Gallery/JLCPCB_Cart.png)

LCSC Cart

![LCSC_Cart](Gallery/LCSC_Cart.png)

Full sourcing sheet: [`/Bill of Materials`](https://github.com/SunritHazra/HackroDevX/tree/main/Bill%20of%20Materials)

| No. | Quantity | Comment               | Designator                                   | Footprint                                                   | Value  | Manufacturer Part     | Manufacturer        | Supplier Part | Supplier | LCSC Price | Category                                                         |
|-----|----------|-----------------------|----------------------------------------------|-------------------------------------------------------------|--------|-----------------------|---------------------|---------------|----------|------------|------------------------------------------------------------------|
| 1   | 3        | 1uF                   | C1,C4,C18                                    | Capacitor_SMD:C_0402_1005Metric                             | 1uF    | CL05A105KA5NQNC       | SAMSUNG(三星)         | C52923        | LCSC     |            | Capacitors:Multilayer Ceramic Capacitors MLCC - SMD/SMT          |
| 2   | 13       | 100nF                 | C2,C3,C5,C6,C7,C8,C9,C10,C11,C12,C13,C20,C22 | Capacitor_SMD:C_0402_1005Metric                             | 100nF  | CL05B104KO5NNNC       | SAMSUNG(三星)         | C1525         | LCSC     |            | Capacitors:Multilayer Ceramic Capacitors MLCC - SMD/SMT          |
| 3   | 3        | 10uF                  | C14,C17,C23                                  | Capacitor_SMD:C_0603_1608Metric                             | 10uF   | CC0603MRX5R7BB106     | YAGEO(国巨)           | C109457       | LCSC     |            | Capacitors:Multilayer Ceramic Capacitors MLCC - SMD/SMT          |
| 4   | 2        | 33pF                  | C15,C16                                      | Capacitor_SMD:C_0402_1005Metric                             | 33pF   | 0402CG330J500NT       | FH(风华)              | C1562         | LCSC     |            | Capacitors:Multilayer Ceramic Capacitors MLCC - SMD/SMT          |
| 5   | 2        | 22uF                  | C19,C21                                      | Capacitor_SMD:C_0603_1608Metric                             | 22uF   | CL10A226MQ8NRNC       | SAMSUNG(三星)         | C59461        | LCSC     |            | Capacitors:Multilayer Ceramic Capacitors MLCC - SMD/SMT          |
| 6   | 1        | 19-217/BHC-ZL1M2RY/3T | D1                                           | LED_SMD:LED_0603_1608Metric                                 |        | 19-217/BHC-ZL1M2RY/3T | EVERLIGHT(亿光)       | C72041        | LCSC     |            | Optoelectronics:LED Indication - Discrete                        |
| 7   | 1        | KT-0603R              | D2                                           | LED_SMD:LED_0603_1608Metric                                 |        | KT-0603R              | KENTO               | C2286         | LCSC     |            | Optoelectronics:LED Indication - Discrete                        |
| 8   | 1        | TYPE-C-31-M-12        | J1                                           | Connector_USB:USB_C_Receptacle_HRO_TYPE-C-31-M-12           |        | TYPE-C-31-M-12        | 韩国韩荣                | C165948       | LCSC     |            | Connectors:USB Connectors                                        |
| 9   | 2        | 2.54-1*20             | J2,J3                                        | Connector_PinHeader_2.54mm:PinHeader_1x20_P2.54mm_Vertical  |        | 2.54-1*20             | ZHOURI(洲日)          | C5156618      | LCSC     |            | Connectors:Pin Headers                                           |
| 10  | 1        | 2.54-1*3P针            | J4                                           | Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical  |        | 2.54-1*3P针            | BOOMELE(博穆精密)       | C49257        | LCSC     |            | Connectors:Pin Headers                                           |
| 11  | 1        | 3.9uH                 | L1                                           | Inductor_SMD:L_Taiyo-Yuden_NR-40xx_HandSoldering            | 3.9uH  | ANR4030T3R9M          | APV(爱普微)            | C6808101      | LCSC     |            | Inductors, Coils, Chokes:Power Inductors                         |
| 12  | 2        | 5.1kΩ                 | R1,R2                                        | Resistor_SMD:R_0402_1005Metric                              | 5.1kΩ  | 0402WGF5101TCE        | UNI-ROYAL(厚声)       | C25905        | LCSC     |            | Resistors:Chip Resistor - Surface Mount                          |
| 13  | 3        | 1kΩ                   | R3,R6,R13                                    | Resistor_SMD:R_0402_1005Metric                              | 1kΩ    | 0402WGF1001TCE        | UNI-ROYAL(厚声)       | C11702        | LCSC     |            | Resistors:Chip Resistor - Surface Mount                          |
| 14  | 2        | 27Ω                   | R4,R5                                        | Resistor_SMD:R_0402_1005Metric                              | 27Ω    | 0402WGF270JTCE        | UNI-ROYAL(厚声)       | C25100        | LCSC     |            | Resistors:Chip Resistor - Surface Mount                          |
| 15  | 7        | 10kΩ                  | R7,R9,R10,R11,R12,R14,R15                    | Resistor_SMD:R_0402_1005Metric                              | 10kΩ   | 0402WGF1002TCE        | UNI-ROYAL(厚声)       | C25744        | LCSC     |            | Resistors:Chip Resistor - Surface Mount                          |
| 16  | 1        | 470Ω                  | R8                                           | Resistor_SMD:R_0402_1005Metric                              | 470Ω   | 0402WGF4700TCE        | UNI-ROYAL(厚声)       | C25117        | LCSC     |            | Resistors:Chip Resistor - Surface Mount                          |
| 17  | 3        | SKRKAHE020            | SW1,SW2,SW3                                  | Button_Switch_SMD:SW_Push_SPST_NO_Alps_SKRK                 |        | SKRKAHE020            | ALPSALPINE(阿尔卑斯阿尔派) | C202388       | LCSC     |            | Switches:Tactile Switches                                        |
| 18  | 1        | RP2040                | U1                                           | Package_DFN_QFN:QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm         |        | RP2040                | Raspberry Pi(树莓派)   | C2040         | LCSC     |            | Embedded Processors & Controllers:Microcontrollers (MCU/MPU/SOC) |
| 19  | 1        | AP63203WU-7           | U2                                           | Package_TO_SOT_SMD:TSOT-23-6                                |        | AP63203WU-7           | DIODES(美台)          | C780769       | LCSC     |            | Power Management (PMIC):DC-DC Converters                         |
| 20  | 1        | W25Q16JVZPIQ          | U3                                           | Package_SON:Winbond_USON-8-1EP_3x2mm_P0.5mm_EP0.2x1.6mm     |        | W25Q16JVZPIQ          | Winbond(华邦)         | C2456208      | LCSC     |            | Memory:NOR FLASH                                                 |
| 21  | 1        | 2.4GHz                | U4                                           | ESP32-C3-MINI-1_HandSoldering:ESP32-C3-MINI-1_HandSoldering | 2.4GHz | ESP32-C3-MINI-1-H4X   | ESPRESSIF(乐鑫)       | C41349510     | LCSC     |            | IoT/Communication Modules:WiFi Modules                           |
| 22  | 1        | USBLC6-2SC6           | U5                                           | Package_TO_SOT_SMD:SOT-23-6                                 |        | USBLC6-2SC6           | TECH PUBLIC(台舟)     | C2827654      | LCSC     |            | Circuit Protection:ESD and Surge Protection (TVS/ESD)            |
| 23  | 1        | 12MHz                 | Y1                                           | Crystal:Crystal_SMD_3225-4Pin_3.2x2.5mm                     | 12MHz  | X322512MSB4SI         | YXC(扬兴晶振)           | C9002         | LCSC     |            | Crystals, Oscillators, Resonators:Crystals                       |

---

## AI Usage

The schematic, footprint selection, PCB layout, routing, and all fabrication decisions were done manually by following the Hack Club guide and several datasheets and online materials. AI tools were used only in a supporting role, to eliminate errors, search for the right online guides/datasheets, search for components (and selection), check the sanity of the schematic and routing, and explain to me what on earth I was even about to make. I openly declare that I have used AI to convert all the designators and footprint names to be enclosed in backticks like `this`.

---

## License

This project is licensed under the MIT License — see the [LICENSE](https://github.com/SunritHazra/HackroDevX/blob/main/LICENSE) file for details.

---
