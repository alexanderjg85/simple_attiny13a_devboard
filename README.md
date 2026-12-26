# simple_attiny13a_devboard
A simple development board with an LED and GPIOs on Pin header, includes also ISP Header, Power supply with screw terminal. All parts are SMD except the connectors.
The project also comes with several firmware examples. 

## Project Structure
- **/Datasheets**: Contains the relevant datasheets of the project.
- **/Hardware**: Contains the KiCad schematic and PCB layout files.
- **/Firmware**: Contains the Microchip Studio 7 C/ASM source code.
- **/Pictures**: Contains photos of the manufactured and soldered PCB.

## Programming Notes
- Designed for the **ATtiny13A** microcontroller.
- Programmed using **Atmel Studio 7** and an **AVRISP mkII** programmer.
- *Note:* The board requires an external power supply (e.g., 5V) during programming, as the AVRISP mkII does not supply power to the target VCC.
- Possible other Options to program the board: Atmel-ICE, Atmel STK500, PicKit4, PicKit5, MPLAB SNAP, Arduino as ISP

## Technical Data
- Input Voltage Range:
- Power Sources:
- MCU:
- LEDs:
- Connections:

## Hardware Description
The goal of the project was to create a very simple development board for the **ATtiny13A**. Therefore all unnecessary features were left out on purpose.
The board is powered external by a screw terminal, to provide reverse polarity protection a SS14 Schottky Diode was added after the Screw Terminal and also
a 10uF capacitor to buffer current spikes. \
The board comes with a reset switch and a status LED connected to PB4. J2 is the ISP-6 connection to program the MCU. The Port Pins PB0 to PB3 are connected 
to the Pin Header J3 and can be used freely. This Pin Header also has a GND Pin and a VCC Pin, so it can either power external components or can be powered by 
an external voltage source via the Pin Header. \
Furthermore the MCU has a 100 nF decoupling capacitor and some testpoints to measure the voltages across the board.

## Firmware Description

## Possible Enhancements
- Add EMC protection
- ...

## License

This project is dual-licensed:

* **Hardware (Schematic, PCB Layout):** Licensed under the [CERN Open Hardware Licence Version 2 - Permissive (CERN-OHL-P)](LICENSE_HARDWARE.md).
* **Software (Firmware, Example Code):** Licensed under the [MIT License](LICENSE).
