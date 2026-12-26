# MBR Smart Switch

A mains switch built around the ESP32-WROOM-32, designed to be controlled over Wi-Fi, by infrared remote or by an ordinary wall switch. Designed in KiCad 9.

**Status:** hardware design only (rev 1.0). The board has not yet been fabricated or tested, and the firmware is not written.

> **Warning: this board carries 220 V AC, which can be fatal.** The design has not been verified or certified. Review it, including mains clearance and creepage, before building, and have a qualified person check any mains wiring. Never program or probe the board while it is connected to mains.

## Hardware

- ESP32-WROOM-32 module
- HLK-5M05 AC to 5 V supply, with a 500 mA time-delay fuse and a varistor
- LM1117-3.3 regulator
- Relay output, driven by a 2N7000
- PC817 optocoupler to sense the wall switch
- TSOP4838 infrared receiver

## Connectors

| Ref | Purpose |
|-----|---------|
| J1 | 220 V AC supply input |
| J2 | TSOP4838 IR receiver |
| J3 | 220 V AC sense input from the wall switch |
| J4 | Relay contact output (the schematic shows no internal mains feed) |
| J5 | Serial programming: 1 GND, 2 3V3, 3 RXD0, 4 TXD0 |

## ESP32 pins

| Signal | GPIO |
|--------|------|
| AC_DET (wall switch sense) | IO18 |
| RELAY | IO22 |
| IR | IO32 |

SW1 is BOOT and SW2 is EN (reset).

## Schematic

![Schematic](docs/Schematic.png)

## Repository layout

| Folder | Contents |
|--------|----------|
| `hardware/` | KiCad project, schematic and board (open `MBR_Smart_Switch.kicad_pro`) |
| `fabrication/` | Gerber and drill files (16 January 2026) |
| `docs/` | Schematic, PCB and Simulation |
| `firmware/` | ESP32 firmware (not started) |

## To check before ordering

- The 2N7000 is driven from 3.3 V, while its gate threshold can be up to 3 V. Confirm it can switch the relay reliably, or use a logic-level MOSFET.
- Confirm the Gerbers match the current board file.
