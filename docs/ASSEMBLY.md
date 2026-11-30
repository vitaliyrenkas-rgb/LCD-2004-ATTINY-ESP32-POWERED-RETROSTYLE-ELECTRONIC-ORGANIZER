# RT-008 PCB v1.0 — assembly and connections

These notes describe PCB **v1.0**. Firmware and hardware have separate version numbers; the supplied firmware is **v1.1.4**.

## Power and display

The protected TP4056 module supplies the main board through OUT+/OUT−. OUT+ feeds the MCP1703 input and DS3231SN VBAT; the regulator supplies the 3.3 V logic rail. Battery BAT− and protected OUT− are separate nets in this design.

| Connector | Pin | Signal |
| --- | ---: | --- |
| J1 — LCD | 1 | GND |
| | 2 | 3V3_SYS |
| | 3 | SDA |
| | 4 | SCL |
| J3 — battery | 1 | BAT+ |
| | 2 | BAT− |
| J4 — sensors | 1 | CHRG_N |
| | 2 | FULL_N |
| | 3 | BAT_SENSE |
| J7 — programming | 1 | 3V3_SYS |
| | 2 | UPDI |
| | 3 | GND |

Use the numbered pads in KiCad to determine orientation. Front and rear views reverse the apparent pin order.

## Buttons

| J2 pin | Function | MCU pin |
| ---: | --- | --- |
| 1 | GND | — |
| 2 | Centre / SET | PA3, physical 13 |
| 3 | Minus | PB3, physical 6 |
| 4 | Plus | PB2, physical 7 |
| 5 | Auxiliary button input | PA1, physical 11 |
| 6 | Auxiliary network connection | — |

The supplied firmware uses the three dedicated button inputs. Connect each momentary button between its input and GND. PA7 / J6 is reserved; v1.1.4 controls the backlight through the I²C backpack.

## PCB v1.0 build notes

**TP4056 footprint.** The BAT+/BAT− pads in this revision were found to be inconveniently close together during assembly. Check the actual charger module before choosing this revision for a new build. The hardware v1.1 branch contains subsequent mechanical and wiring changes.

**BAT_SENSE.** PCB v1.0 brings the top of its R1/R2 divider out to J4 pin 3. Connect BAT_SENSE to protected OUT+ before the MCP1703; the board already has the 10 kΩ / 10 kΩ divider. No additional series resistor is needed in that wire. PA2, physical MCU pin 12, receives approximately half the measured battery-side voltage.

**LCD contrast.** J1 supplies 3.3 V. Confirm that the particular LCD module has sufficient contrast at that voltage. Where a 7660 inverter is used, it is local to the LCD assembly and does not add a fifth wire to J1. Its typical flying and output capacitors are 10 µF each; suitable ceramic capacitors can replace polarised parts. The main PCB does not include this inverter.

**Charge status.** CHRG_N and FULL_N are active-low inputs with on-board pull-ups. The TP4056 module's status signals require separate wiring; the six module power pads do not carry them. Check the module's LED/status circuit before connecting its outputs to the 3.3 V inputs.

## Firmware setup

1. Extract `RT008_FIRMWARE_v1_1_4.zip`.
2. Open the sketch inside `RT008_FIRMWARE_v1_1_4/`, retaining all four `.h` files in that folder.
3. Select ATtiny1614 in megaTinyCore and the 10 MHz internal clock.
4. Connect a suitable UPDI programmer to J7, matching signal labels and 3.3 V logic levels.

The first setup sequence sets year, month, day and time. In normal operation, briefly press the centre button to switch screens; hold it for seven seconds to edit the current screen's date or time. −/+ change the selected value. The firmware recognises the latching switch's open/high state as ON.

The firmware supports calendar years **2026–2036**. The battery measurement uses a nominal internal 2.5 V reference and a divider factor of two.
