# MT6835 Magnetic Encoder Module

[简体中文](README.md) | **English**

A magnetic encoder module for a custom controller on the RM25 season engineering robot. It uses an MT6835 angle encoder and an STM32F103 MCU with an on-board CAN transceiver to report angle data to an external controller. The original project documentation specifies 5 V input, and the mounting holes match the DJI 3508 motor.

## 1. Main Functions and Hardware

| Item | Configuration / purpose |
| --- | --- |
| Angle sensing | MT6835 |
| MCU | STM32F103 |
| External communication | CAN |
| Supply | 5 V input as stated in the original project |

### Schematic Component and Connector Index

| Ref. | Project annotation |
| --- | --- |
| U12 | MT6835GT-STD, angle sensor |
| U13 | STM32F103C8T6, MCU |
| U8 | MAX3051EKA+T, CAN transceiver |
| U3 | AMS1117S-3.3, regulator |
| CN5, CN6 | GH125-S04DCA-00, 4-pin connector |
| CN12 | HDGC1251WR-S-4P, 4-pin connector |

CN5, CN6 and CN12 are all 4-pin connectors, but that does not mean their pinouts or functions are identical. Power, CAN, download and debug signals must be checked pin by pin against the schematic. Angle zero, direction, filtering and CAN messages are determined by firmware; the encoder code attachment from the original page is not included in this hardware repository.

## 2. Files

- [Full EasyEDA Pro project](hardware/MT6835%E7%A3%81%E7%BC%96%E7%A0%81%E5%99%A8.epro2): schematics, PCB and associated design resources.
- [Original open-source project](https://oshwhub.com/donnan/mt6835-ci-bian-ma-qi-2-1): original description and platform attachments.
- [Schematic component index](docs/hardware-guide.md): part numbers and hand-entered values by reference designator.
- [Component list CSV](hardware/component-list.csv): for filtering and checking purchasing information.
- [LICENSE](LICENSE): full CERN-OHL-S v2 license text.

The project was exported from EasyEDA Pro 4.1.97 in .epro2 format. Import the project file in the Pro edition to view the schematic and PCB. Web-page attachments are not part of the .epro2 export; they remain available from the original project link above.

## Repository Structure

```text
mt6835-magnetic-encoder/
├── README.md                       # Project documentation (Chinese)
├── README_EN.md                    # English README (this file)
├── LICENSE                         # CERN-OHL-S-2.0 license text
├── NOTICE                          # Copyright, license notice and sources
├── SHA256SUMS                      # Checksums for design files
├── docs/
│   └── hardware-guide.md           # Component index by ref (part no. / value / LCSC no.)
└── hardware/
    ├── component-list.csv          # Component list exported from EasyEDA
    └── MT6835磁编码器.epro2          # EasyEDA Pro project (schematic + PCB)
```

`docs/` holds reading material; `hardware/` holds the project and BOM that can be imported and ordered directly. Verify checksums with `sha256sum -c SHA256SUMS`.

## 3. Replication and Use

1. Import the project and check the schematic, PCB revision, part numbers and footprints.
2. Verify supply polarity, signal levels and connector orientation against schematic pin numbers; do not rely on wire colour or photos alone.
3. Run ERC and DRC before fabrication; review board outline, hole positions and manufacturing parameters.
4. After assembly, check for shorts and component orientation first; confirm the supply is correct before connecting external equipment and validating functions one by one.

Before mounting, verify the relative position of magnet, shaft and sensor. CAN communication requires firmware-level checks of baud rate, message format, node ID and termination resistors. A hardware project is not a configured control system.

### Recommended Debug Records

Record the PCB revision, actual MCU and oscillator, supply voltage, firmware version, wiring photos and test results. When reporting problems, include reference designators, reproduction steps and expected/observed behaviour.

### File and Verification Status

This release covers project archiving, component attribute cleanup and documentation. No standalone Gerbers, schematic PDF or full board test report is included; export manufacturing files from the EDA tool after reviewing the project. No physical power-up, accuracy, communication or protection testing was performed for this release.

## 4. Open Source License

Copyright (C) 2026 mnblzs（东南）

The original design files and accompanying documentation in this project that the author is entitled to license are released under the **CERN Open Hardware Licence Version 2 – Strongly Reciprocal (CERN-OHL-S-2.0)**. The full text is in [LICENSE](LICENSE). Source location: this repository and the original project link above.

Use, study, modification, manufacturing and commercial use are permitted under the license. When redistributing source files or related products, retain notices, provide the applicable complete source, and meet the modification-notice and strong-reciprocity requirements; the license text governs the exact conditions.

Third-party code, component libraries, footprints, models, markings and reference designs remain subject to their own licenses and are not automatically relicensed by this repository's adoption of CERN-OHL-S v2. Existing third-party notices must be preserved.

## 5. Project Notes and Scope of Use

This is an early personal learning and practice project, shared here mainly as hardware design files and functional documentation. Given the experience level at the time, the circuit design, component selection, file annotations and documentation may contain oversights; comments and corrections are welcome.

Functional descriptions explain hardware structure and design intent. They do not represent verification of whole-board performance, reliability or fitness for a particular application. Nominal device values and design settings are not measured specifications, and the released project does not imply production readiness. Before replicating, modifying or using it in a real product, verify it against the actual load and environment.

To the extent permitted by applicable law, the project is provided "as is"; warranty and liability limitations are governed by the CERN-OHL-S v2 text and applicable law.

## 6. Discussion and Acknowledgements

Design ideas drew on the work shared by 白牙QAQ and the Nanjing University of Science and Technology Alliance team: [original reference](https://bbs.robomaster.com/article/43610?source=4#head6). Thanks to the authors for sharing.

If a reference is missing, a statement is inappropriate, or ownership is in question, please point to the specific file and source so it can be checked and corrected promptly. Issues, suggestions and ideas for discussion are welcome via GitHub Issues.

## Related Repositories

Other hardware projects in the same series share the same structure, license and organization:

- [`gh125-cable-tester`](https://github.com/mnblzs/gh125-cable-tester) — GH125 harness continuity and pinout test fixture (TP4059 charging, GH125 connector matrix)
- [`stm32f4-dev-board`](https://github.com/mnblzs/stm32f4-dev-board) — 2025 season infantry robot STM32F407 development board (ME3121 / AMS1117 supply, SN65HVD232D CAN)
- [`usb3-redriver-pi3eqx7502`](https://github.com/mnblzs/usb3-redriver-pi3eqx7502) — USB 3.0 long-cable repeater board (PI3EQX7502, DIP-switch EQ / DE)
- [`solar-car-hardware`](https://github.com/mnblzs/solar-car-hardware) — 2024 solar car three-board solution (CN3305 charging / supercapacitor storage / TPS63070 + DRV8837 control board)
