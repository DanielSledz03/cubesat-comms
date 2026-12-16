# SilesiaSat-1 COMMS

COMMS is the communications card design for the SilesiaSat-1 1U CubeSat laboratory demonstrator. An STM32G0B1CET6 interfaces with an E22-900M22S LoRa radio module. The schematic includes a W25Q32 SPI flash buffer, a TCAN334 CAN transceiver, watchdog supervision and a StackBus interface.

Open the [KiCad project](hardware/kicad/comms.kicad_pro). The [root schematic](hardware/kicad/comms.kicad_sch) opens seven sheets, including the root. The [BOM](documentation/bom.csv) records the assignments from the schematic. The radio symbol is included in a project-local library recovered from the schematic. The radio footprint `E22-900M22S:E22-900M22S` remains an external dependency.

## Interfaces and design status

The card receives power via the `COMMS_3V3_SW` net in its StackBus design. The CAN pin numbers in this schematic differ from those in the archived EPS design. See the [integration notes](https://github.com/DanielSledz03/cubesat-obc/blob/main/documentation/system-interfaces.md) before wiring the cards together. OBC laboratory tests used an external CAN-to-USB gateway with bench emulation of COMMS functions.

KiCad 10.0.6 opened the design and exported the BOM and netlist. ERC reported 2 errors and 35 warnings, including sheet-pin mismatches, off-grid endpoints and the missing radio footprint. The layout file is an empty KiCad board. Board routing, flight firmware and RF performance have no verification evidence in this repository.

## Related repositories

- [OBC](https://github.com/DanielSledz03/cubesat-obc) contains mission control, CAN and imaging transport.
- [EPS](https://github.com/DanielSledz03/cubesat-eps) contains power switching, regulation and CAN.
- [Solar PCB](https://github.com/DanielSledz03/cubesat-solar-pcb) contains the solar conversion and measurement design.
