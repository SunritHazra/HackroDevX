# HackroDevX

An open-source development board based on the Raspberry Pi RP2040 SoC, with an ESP32-C3-MINI-1-H4X 2.4 GHz Wi-Fi and Bluetooth 5 module and USB-C connectivity. Built initially following Hack Club's ["Custom Devboard"](https://blueprint.hackclub.com/starter-projects/devboard) starter project guide, this project was added with several new features like circuit protection, LED indication, and WiFi/Bluetooth. The schematic was drawn, the PCB was routed, footprints were selected in KiCad. The components for the footprints were added using Device Standardization of EasyEDA Pro.

> Full day-by-day design log, decisions, and mistakes: [JOURNAL.md](https://github.com/SunritHazra/HackroDevX/blob/main/JOURNAL.md)

**On the name:** Follows the author's personal naming convention for electronics projects — "Hackro" as the base word, a short form of the project's defining trait ("Dev", for devboard), and a single trailing letter — giving **HackroDevX**.

---

## Renders

### Top View

![Top_View](Gallery/Top_View.png)

### 45° View

![45°_View](Gallery/45°_View.png)

### Bottom Corner View

![Bottom_Corner_View](Gallery/Bottom_Corner_View.png)

---

## Hardware Architecture

### 1. Electrical Schematic

![Schematic](Gallery/Schematic.png)

1. **Power Supply, ESD Protection & Regulation**
* **USB-C Input (`J1`):** A 16-pin USB Type-C receptacle (`TYPE-C-31-M-12`) delivers 5V `VBUS` power and USB 2.0 data. Dual `5.1kΩ` pull-down resistors (`R1`, `R2`) on the `CC1` and `CC2` lines configure the board as a standard USB sink.
* **USB ESD Protection (`U5`):** A `USBLC6-2SC6` TVS diode array protects `VBUS`, `USB_D+`, and `USB_D-` against electrostatic discharge transients.
* **3.3V Step-Down Regulation (`U2`):** An `AP63203WU-7` synchronous buck converter steps 5V `VBUS` down to a regulated `3.3V` rail capable of handling the peak current draws of both microcontrollers and Wi-Fi transmissions.
* **Input & Output Filtering:** Filtered by `10uF` (`C14`, `C17`, `C23`) and `22uF` (`C19`, `C21`) bulk MLCCs alongside a `3.9uH` shielded power inductor (`L1`, `ANR4030T3R9M`) and bootstrap/compensation passives.
* **Core & Pin Decoupling:** Distributed `100nF` (`C2`, `C3`, `C5`–`C13`, `C20`, `C22`) and `1uF` (`C1`, `C4`, `C18`) ceramic capacitors are placed close to all `IOVDD`, `DVDD`, `USB_VDD`, `ADC_AVDD`, and `3V3` supply pins to suppress high-frequency switching noise.

2. **Primary MCU & Clock Circuitry (RP2040)**
* **Microcontroller (`U1`):** Raspberry Pi `RP2040` dual-core ARM Cortex-M0+ MCU (`QFN-56`).
* **USB Series Termination:** `27Ω` inline damping resistors (`R4`, `R5`) match impedance on the differential `USB_D+` and `USB_D-` lines.
* **Crystal Oscillator (`Y1`):** A `12MHz` SMD crystal (`X322512MSB4SI`) paired with dual `33pF` load capacitors (`C15`, `C16`) provides a stable reference clock for the internal PLLs.

3. **Wireless Co-Processor (ESP32-C3-MINI-1)**
* **Wireless Module (`U4`):** An `ESP32-C3-MINI-1-H4X` module provides 2.4 GHz Wi-Fi and Bluetooth LE connectivity, communicating with the RP2040 over a crossed UART interface.
* **Boot Strapping & Reset Control:** `10kΩ` pull-up resistors (`R7`, `R9`–`R12`, `R14`, `R15`) stabilize the `EN` line, strapping pins (`GPIO2`, `GPIO8`, `GPIO9`), and reset nets for reliable boot modes.

4. **Non-Volatile Memory & User Controls**
* **QSPI Flash (`U3`):** A `16Mbit` (2MB) `W25Q16JVZPIQ` NOR flash chip (`USON-8`) interfaces with the RP2040 via dedicated QSPI pins (`QSPI_SS`, `QSPI_SCLK`, `QSPI_SD0`–`QSPI_SD3`).
* **Switches (`SW1`, `SW2`, `SW3`):** Three `SKRKAHE020` tactile pushbuttons handle RP2040 `BOOTSEL` (pulling `QSPI_SS` low through `1kΩ` series resistor `R3`), RP2040 `RUN` reset, and ESP32-C3 reset/boot control (`R6`, `R13`).
* **Status Indicators (`D1`, `D2`):** Two `0603` SMD LEDs (`19-217/BHC-ZL1M2RY/3T` blue and `KT-0603R` red) with current-limiting resistors (`R8` `470Ω`, plus `1kΩ` series limiting) indicate power and programmable status.

5. **I/O Breakout & Debug Interfaces**
* **Main GPIO Headers (`J2`, `J3`):** Two `1x20` `2.54mm`-pitch vertical headers expose `VBUS`, `VSYS`, `3V3`, `GND`, ADC channels, and digital GPIOs from both controllers.
* **SWD Debug Header (`J4`):** A dedicated `1x03` `2.54mm` header breaks out `SWCLK`, `GND`, and `SWDIO` for hardware debugging and flashing.

### 2. Footprints

- **RP2040 (`U1`):** `QFN-56-1EP_7x7mm_P0.4mm_EP3.2x3.2mm`, straight from the datasheet.
- **Wireless module (`U4`):** `ESP32-C3-MINI-1_HandSoldering` (`ESP32-C3-MINI-1-H4X`), added for 2.4GHz Wi-Fi/BLE connectivity.
- **Decoupling capacitors (`C1–C13`, `C15–C16`, `C18`, `C20`, `C22`):** `0402` (`C_0402_1005Metric`) for all small-signal and load capacitors (`100nF`, `1µF`, and `33pF`).
- **Bulk capacitors (`C14`, `C17`, `C19`, `C21`, `C23`):** `0603` (`C_0603_1608Metric`) for the `10µF` and `22µF` power/regulator capacitors, giving them the extra physical room they need.
- **Resistors (`R1–R15`):** `0402` (`R_0402_1005Metric`) for all current-limiting, damping, pull-up, and CC pull-down resistors (`27Ω`, `470Ω`, `1kΩ`, `5.1kΩ`, and `10kΩ`).
- **LEDs (`D1`, `D2`):** `0603` (`LED_0603_1608Metric`) for status indication (`19-217/BHC-ZL1M2RY/3T` and `KT-0603R`).
- **Buck converter (`U2`):** `TSOT-23-6` (`AP63203WU-7`), replacing the linear LDO for higher-efficiency 3.3V regulation.
- **Power inductor (`L1`):** `L_Taiyo-Yuden_NR-40xx_HandSoldering` (`3.9µH`, `ANR4030T3R9M`) paired with the AP63203 buck regulator.
- **USB ESD protection (`U5`):** `SOT-23-6` (`USBLC6-2SC6`) protecting the USB data lines.
- **USB-C receptacle (`J1`):** `USB_C_Receptacle_HRO_TYPE-C-31-M-12` — JLCPCB has no true basic-library USB-C part.
- **Header pins (`J2–J4`):** `PinHeader_1x20_P2.54mm_Vertical` (×2) and `PinHeader_1x03_P2.54mm_Vertical`.
- **Tactile switches (`SW1–SW3`):** `SW_Push_SPST_NO_Alps_SKRK` (×3, `SKRKAHE020`), a compact SMD footprint in JLCPCB's basic library.
- **Crystal (`Y1`):** `Crystal_SMD_3225-4Pin_3.2x2.5mm` (`12MHz`, `X322512MSB4SI`), also a JLCPCB basic part — pin 1/3 orientation double-checked against the datasheet.
- **Flash (`U3`):** `W25Q16JVZPIQ` in the `Winbond_USON-8-1EP_3x2mm_P0.5mm_EP0.2x1.6mm` package — the same flash chip used on the real Pi Pico, swapped from the datasheet's larger W25Q128JVS.

### 3. Printed Circuit Board Assembly

KiCad PCB Window

![KiCad_PCB_Window](Gallery/KiCad_PCB_Window.png)

- **Design files:** [`/PCBA`](./PCBA)

## Design Notes

**Board Size:** The board outline follows the guide's Pico-shaped form factor, sized **21mm × 51.5mm** (slightly longer than the guide's reference 21×51mm outline).

**Crystal load capacitance:** swapping to a different crystal part than the guide's reference meant the load capacitors had to be bumped from 15pF to 33pF to match its datasheet load capacitance.

**ERC net conflict:** an early wiring mistake merged the LDO's output and the RP2040's VREG_VOUT onto the same net (both flagged as power outputs), caused by using a slightly different LDO symbol than the guide's. Fixed by re-tracing the actual intended connections.

**Silkscreen:** reference designators and values were batch-moved from the `F.Fab` layer to `F.Silkscreen` using KiCad's footprint text field batch update (filtered by layer, applied to functional text items). Less-useful `C#`/`R#` labels on small passives were deleted for a cleaner look, and bottom-side GPIO labels were checked for correct mirroring/orientation. The Hack Club "Orpheus" flag logo was thresholded through KiCad's Image Converter and placed on the silkscreen next to a `HackroDevX` text label and the author's name.**Silkscreen:** reference designators and values were batch-moved from the `F.Fab` layer to `F.Silkscreen` using KiCad's footprint text field batch update (filtered by layer, applied to functional text items). Less-useful `C#`/`R#` labels on small passives were deleted for a cleaner look, and bottom-side GPIO labels were checked for correct mirroring/orientation. The Hack Club "Orpheus" flag logo was thresholded through KiCad's Image Converter and placed on the silkscreen next to a `HackroDevX` text label and the author's name.

**Platform:** The schematic was drawn; the PCB was routed entirely; and the footprints were selected entirely in KiCad, but the components were added through Device Standardization of EasyEDA.

---

## Fabrication

- **Electrical Rule Check (ERC)** run after the schematic was completed.
- **Design Rule Check (DRC)** run after routing and ground pour, with thermal-relief/clearance errors resolved before export.
- **Gerber export:** full fabrication output (gerbers, drill files, footprint position files) exported from KiCad `9.0.7`.
- **CPL/BOM formatting for JLCPCB:** the CPL (`top-pos`) file headers were renamed `Ref → Designator`, `PosX → Mid X`, `PosY → Mid Y`, `Rot → Rotation`, `Side → Layer`, and the BOM's `Designation` column renamed to `Comment`, per JLCPCB's expected format.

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

The schematic, footprint selection, PCB layout, routing, and all fabrication decisions were done manually by following the Hack Club guide and the RP2040 datasheet. AI tools were used only in a supporting role — for example, researching general approaches to fixing a stubborn DRC thermal-relief/clearance error, and for helping structure and write up this documentation.

---

## License

This project is licensed under the MIT License — see the [LICENSE](https://github.com/SunritHazra/HackroDevX/blob/main/LICENSE) file for details.

---
