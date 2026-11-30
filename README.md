# RENTECH RT-008

### Digital Electronic Organizer

**A custom ATtiny1614 clock and calendar PCB, built around a 20×4 character LCD.**

![RT-008 PCB v1.0 — component side, perspective view](LCD-2004-CLOCK-PCB/IMG/003.PNG)

RT-008 started as a handmade gift. Its circuit board brings together the microcontroller, real-time clock, 3.3 V supply, battery monitoring, charger-module connections and controls. The board is also part of the enclosure: its lettering and electronics remain visible through a clear acrylic stand.

Designed, soldered and assembled in Ukraine. By **Just V. & KIRA**.

[PCB design files](LCD-2004-CLOCK-PCB/) · [Schematic and routing](#schematic-and-routing) · [Components](BOM.md) · [Assembly and connections](docs/ASSEMBLY.md) · [Firmware v1.1.4](Firmware/RT008_FIRMWARE_v1_1_4.zip)

## The board

| Component side | Display side |
| :---: | :---: |
| ![PCB v1.0 component-side render](LCD-2004-CLOCK-PCB/IMG/001.PNG) | ![PCB v1.0 display-side render](LCD-2004-CLOCK-PCB/IMG/002.PNG) |

| Part of the design | Implementation |
| --- | --- |
| Controller | ATtiny1614, SOIC-14 |
| Timekeeping | DS3231SN, SOIC-16W, with integrated crystal |
| Logic supply | MCP1703T-3302E/MB, 3.3 V, SOT-89 |
| Display connection | LCD2004 through a PCF8574/A I²C backpack; GND, 3.3 V, SDA, SCL |
| Battery and charging | One Li-ion cell; protected TP4056 charger module |
| Battery measurement | On-board 10 kΩ / 10 kΩ divider to PA2 |
| Controls | Three momentary buttons and a latching display ON/OFF switch |
| Programming | Three-pin UPDI header |
| Passives | 1206 resistors and ceramic capacitors |
| Board | 98 × 75 mm, two copper layers |

The I²C bus serves both the LCD backpack and RTC. The charger is a separate module mounted to the main PCB. There is no 5 V boost converter on the main board.

## Schematic and routing

### PCB v1.0 schematic

![RT-008 PCB v1.0 schematic](LCD-2004-CLOCK-PCB/IMG/Schematics.PNG)

### PCB v1.0 routing

![RT-008 PCB v1.0 copper routing](LCD-2004-CLOCK-PCB/IMG/PCB%20Tracing.PNG)

The editable [KiCad schematic](LCD-2004-CLOCK-PCB/LCD-2004-CLOCK-PCB.kicad_sch) and [PCB layout](LCD-2004-CLOCK-PCB/LCD-2004-CLOCK-PCB.kicad_pcb) are included alongside the local footprint library and fabrication files.

## Built hardware

| | |
| :---: | :---: |
| ![Assembled RT-008, view 1](LCD-2004-CLOCK-PCB/IMG/Device%20Photos/20261130_214240.jpg) | ![Assembled RT-008, view 2](LCD-2004-CLOCK-PCB/IMG/Device%20Photos/20261130_214308.jpg) |
| ![Assembled RT-008, view 3](LCD-2004-CLOCK-PCB/IMG/Device%20Photos/20261130_214327.jpg) | ![Assembled RT-008, view 4](LCD-2004-CLOCK-PCB/IMG/Device%20Photos/20261130_214351.jpg) |

[View the complete build photo gallery](LCD-2004-CLOCK-PCB/IMG/Device%20Photos/).

The photographs show an assembled PCB v1.0 unit. The renders use a green solder-mask colour; the photographed board was manufactured in blue.

## Clock and calendar

The supplied **v1.1.4 firmware** provides a large-digit clock, a Ukrainian two-week calendar, battery and charge-status indication, and on-screen feedback for the −/+ buttons. The calendar returns to the clock after 30 seconds without input. Time and date are kept by the DS3231SN.

The centre button switches between clock and calendar. Hold it for seven seconds to enter the corresponding settings; −/+ adjust the value. The latching switch controls the display state. The firmware uses the backpack to control the LCD backlight.

Extract [RT008_FIRMWARE_v1_1_4.zip](Firmware/RT008_FIRMWARE_v1_1_4.zip) and open the `.ino` inside its matching folder. Build for **ATtiny1614 with megaTinyCore, 10 MHz internal**, and program through UPDI. Keep the four accompanying header files beside the sketch.

## Revisions and building

| Version | Contents |
| --- | --- |
| **PCB v1.0** | Built hardware documented on this branch, with KiCad sources and v1.0 fabrication files |
| **PCB v1.1** | [Separate hardware revision](../../tree/v.1.1), with changes to battery wiring, connector placement and silkscreen |
| **Firmware v1.1.4** | Software version supplied with this release; independent of the PCB revision number |

See [assembly notes](docs/ASSEMBLY.md) before reproducing PCB v1.0, especially the TP4056 BAT-pad spacing, external BAT_SENSE connection and LCD contrast requirements at 3.3 V. The fabrication archive in the repository is labelled **v1.0**.

## Licence and credits

This repository includes the [GNU GPL v3 licence](LICENSE).

**Just V. & KIRA · RENTECH · Ukraine · 2026**

*“Тому, що мали трохи натхнення та вільного часу…”*
