## PCB v1.0 · Firmware v1.1.4

**A custom ATtiny1614 clock and calendar board with a 20×4 LCD and a ’90s desktop-organizer feel.**

![RT-008 PCB v1.0 — perspective view](https://raw.githubusercontent.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/v1.0/LCD-2004-CLOCK-PCB/IMG/003.PNG)

RT-008 started as a handmade gift. We designed a dedicated PCB for the controller, real-time clock, power supply, battery monitoring and controls, then assembled it into a transparent acrylic stand. The board and its lettering are part of the finished device.

**Designed, soldered and assembled in Ukraine. By Just V. & KIRA.**

## Files and documentation

| Resource | Link |
| --- | --- |
| Editable hardware | [KiCad project, schematic, PCB and local library](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/tree/v1.0/LCD-2004-CLOCK-PCB) |
| Fabrication | [Download PCB v1.0 Gerbers ZIP](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/raw/refs/heads/v1.0/Gerbers/RT-008_V1.0.%20Fabrication%20Outputs.zip) |
| Firmware | [Download v1.1.4 source ZIP](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/raw/refs/heads/v1.0/Firmware/RT008_FIRMWARE_v1_1_4.zip) |
| Components | [Bill of materials](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/blob/v1.0/BOM.md) |
| Assembly | [Connectors, wiring and PCB v1.0 build notes](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/blob/v1.0/docs/ASSEMBLY.md) |
| Photographs | [Complete build gallery](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/tree/v1.0/LCD-2004-CLOCK-PCB/IMG/Device%20Photos) |

## The PCB

| Component side | Display side |
| :---: | :---: |
| ![Component side](https://raw.githubusercontent.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/v1.0/LCD-2004-CLOCK-PCB/IMG/001.PNG) | ![Display side](https://raw.githubusercontent.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/v1.0/LCD-2004-CLOCK-PCB/IMG/002.PNG) |

| Function | Hardware |
| --- | --- |
| Controller | ATtiny1614, SOIC-14 |
| Timekeeping | DS3231SN, SOIC-16W, integrated crystal |
| Logic supply | MCP1703T-3302E/MB, 3.3 V |
| Display | LCD2004 with a PCF8574/A I²C backpack |
| Power | One Li-ion cell and a protected TP4056 charger module |
| Battery measurement | On-board 10 kΩ / 10 kΩ divider |
| Controls | Three buttons and a latching display ON/OFF switch |
| Programming | Three-pin UPDI header |
| Board | 98 × 75 mm, two copper layers |

### Schematic

![RT-008 PCB v1.0 schematic](https://raw.githubusercontent.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/v1.0/LCD-2004-CLOCK-PCB/IMG/Schematics.PNG)

### Copper routing

![RT-008 PCB v1.0 copper routing](https://raw.githubusercontent.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/v1.0/LCD-2004-CLOCK-PCB/IMG/PCB%20Tracing.PNG)

## From PCB to working device

| Calendar | Assembled main PCB |
| :---: | :---: |
| ![Ukrainian two-week calendar](https://raw.githubusercontent.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/v1.0/docs/images/assembled-calendar.jpg) | ![Assembled blue main PCB](https://raw.githubusercontent.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/v1.0/docs/images/assembled-pcb.jpg) |

| Acrylic stand and electronics | Firmware v1.1.4 startup |
| :---: | :---: |
| ![Side view of the assembled device](https://raw.githubusercontent.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/v1.0/docs/images/assembled-side.jpg) | ![Firmware version on the startup screen](https://raw.githubusercontent.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/v1.0/docs/images/assembled-splash.jpg) |

The renders show a green board; the photographed unit was manufactured in blue. Both document PCB v1.0.

## Firmware v1.1.4

- Large-digit clock and Ukrainian two-week calendar.
- Battery and charge-status indication.
- On-screen −/+ button feedback and compact controls around [К].
- Date/time setup and calendar return to the clock after 30 seconds without input.
- Display switch and backpack-controlled LCD backlight.

Build for **ATtiny1614 with megaTinyCore, 10 MHz internal**, then program through UPDI. Keep the four header files beside the sketch after extracting the firmware archive.

## Revision notes

**PCB v1.0 and firmware v1.1.4 have independent version numbers.** This release documents the built v1.0 hardware. The [PCB v1.1 branch](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/tree/v.1.1) contains subsequent hardware changes.

The [assembly notes](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/blob/v1.0/docs/ASSEMBLY.md) cover the TP4056 BAT-pad spacing, external BAT_SENSE wiring and LCD contrast requirements at 3.3 V.

**RENTECH · Just V. & KIRA · Ukraine · 2026**

*“Тому, що мали трохи натхнення та вільного часу…”*
