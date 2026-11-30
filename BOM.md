# RT-008 PCB v1.0 — components

Values and packages below are taken from the PCB v1.0 source files. Connector footprints use 2.54 mm pitch unless stated otherwise.

| Reference | Qty | Part / value | Package or role |
| --- | ---: | --- | --- |
| U1 | 1 | ATtiny1614-SS | SOIC-14, 1.27 mm pitch |
| U2 | 1 | DS3231SN | SOIC-16W, 1.27 mm pitch |
| U3 | 1 | MCP1703T-3302E/MB | 3.3 V regulator, SOT-89-3 |
| C1, C2 | 2 | 100 nF | 1206 ceramic |
| C3, C4 | 2 | 10 µF | 1206 ceramic; select adequate voltage rating for the supply |
| R1, R2 | 2 | 10 kΩ | 1206; battery divider |
| R3, R4 | 2 | 10 kΩ | 1206; charge-status pull-ups |
| R5, R6 | 2 | 68 kΩ | 1206; auxiliary button-input network |
| J1 | 1 | 1×4 connector | LCD backpack: GND, 3.3 V, SDA, SCL |
| J2 | 1 | 1×6 connector | Button connections; horizontal footprint |
| J3 | 1 | 1×2 connector | Battery |
| J4 | 1 | 1×3 connector | Charge status and BAT_SENSE |
| J5 | 1 | Protected TP4056 module | Module with BAT+/BAT− and OUT+/OUT− terminals |
| J6 | 1 | 1×2 connector, optional | Reserved PA7 output and GND |
| J7 | 1 | 1×3 connector | UPDI; horizontal footprint |
| SW1 | 1 | PBS-128-style latching switch | Use the supplied local footprint and check mechanical fit |

## Display and assembly parts

- LCD2004 with PCF8574/A I²C backpack, suitable for the board's 3.3 V interface.
- Three momentary buttons, wired to GND and the corresponding control inputs.
- One Li-ion cell, sized to the enclosure; the cell is not included in the PCB design.
- Stand, spacers, fasteners and wiring to suit the physical assembly.

LCD modules differ in contrast circuitry. A 5 V-rated LCD2004 may need a local negative-contrast supply to work acceptably at 3.3 V. The 7660 and its capacitors belong to the LCD assembly, not the RT-008 main PCB.

For connector pin numbers and the PCB v1.0 wiring requirements, see [ASSEMBLY.md](docs/ASSEMBLY.md).
