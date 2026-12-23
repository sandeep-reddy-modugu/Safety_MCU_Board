# Changelog

All notable changes to this board are recorded here, following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and [semantic versioning](https://semver.org/).

## [Unreleased]

### Added

-   Project set up from the KDT_Hierarchical_KiBot template
-   Design spec, block diagram and design requirements
-   Power section: 24 V input protection, 5 V buck converter, 3.3 V regulator, rail sensing
-   MCU section: STM32G474, 8 MHz crystal, supply monitor with window watchdog, SWD and UART connectors
-   Outputs section: two TPS1H100 high-side switches with current limit, fault signal and voltage readback
-   Host link section: 2x5 connector to the Raspberry Pi with ESD protection and series resistors
-   Sensors and IO section: distance sensor port, CAN transceiver, two-channel reset input, fault buttons, status LEDs
-   4-layer, 100 x 80 mm board, placed and routed, with ground and power planes
-   Order files for PCBWay in `Manufacturing/`: Gerbers, drills, parts list, assembly drawing
-   Project library `lib/` for parts missing from the KiCad libraries (TPS3850, TPS1H100 and TCAN1042V symbols, TPS1H100 footprint)
-   Automated electrical rules check on every push and pull request

### Changed

-   Surge diode from SMBJ33A to SMBJ28A, to protect the output switches
-   I2C clock from PB8 to PA15, because PB8 is also BOOT0
-   Design rules set for a 4-layer, 1 oz board at PCBWay
