A custom **ATtiny1614 clock and calendar PCB**, designed, soldered and assembled in Ukraine.

![RENTECH RT-008 PCB v1.0](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/blob/v1.0/LCD-2004-CLOCK-PCB/IMG/003.PNG?raw=true)

## The board

A two-layer **98 × 75 mm PCB** brings together the ATtiny1614, DS3231SN real-time clock, MCP1703 3.3 V supply, battery divider, charger-module connections and controls. A four-pin I²C connector connects an LCD2004 backpack. The electronics and lettering remain visible through the acrylic stand.

- ATtiny1614 in SOIC-14, programmed over UPDI.
- DS3231SN timekeeping with its integrated crystal.
- Protected TP4056 charger-module footprint and one-cell Li-ion power.
- Three button inputs, a latching display switch and battery/status monitoring.
- KiCad schematic and PCB, local footprint library and v1.0 fabrication files.
- PCB renders, schematic, routing screenshot, component list and assembled-device photographs.

[Explore the board, schematic and gallery](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/tree/v1.0#readme) · [Components](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/blob/v1.0/BOM.md) · [Assembly notes](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/blob/v1.0/docs/ASSEMBLY.md)

## Firmware v1.1.4

The supplied firmware provides a large-digit clock, a Ukrainian two-week calendar, battery/charge indication and on-screen −/+ feedback. Build for **ATtiny1614, megaTinyCore, 10 MHz internal**, then program through UPDI.

[Download firmware source archive](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/raw/refs/heads/v1.0/Firmware/RT008_FIRMWARE_v1_1_4.zip)

**PCB v1.0 and firmware v1.1.4 have independent version numbers.** Hardware v1.1 is maintained in its [separate branch](https://github.com/vitaliyrenkas-rgb/LCD-2004-ATTINY-ESP32-POWERED-RETROSTYLE-ELECTRONIC-ORGANIZER/tree/v.1.1).

The assembly notes document the PCB v1.0 BAT-pad spacing, external BAT_SENSE wiring and the LCD's 3.3 V contrast requirements.

**Just V. & KIRA · RENTECH · Ukraine · 2026**

*“Тому, що мали трохи натхнення та вільного часу…”*
