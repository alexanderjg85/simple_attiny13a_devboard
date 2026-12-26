# simple_attiny13a_devboard
A simple development board with an LED and GPIOs on Pin header, includes also ISP Header, Power supply with screw terminal. The project also comes 
with several firmware examples. 

## Project Structure
- **/Datasheets**: Contains the relevant datasheets of the project.
- **/Hardware**: Contains the KiCad schematic and PCB layout files.
- **/Firmware**: Contains the Microchip Studio 7 C/ASM source code.
- **/Pictures**: Contains photos of the manufactured and soldered PCB.

## Programming Notes
- Designed for the **ATtiny13A** microcontroller.
- Programmed using **Atmel Studio 7** and an **AVRISP mkII** programmer.
- *Note:* The board requires an external power supply (e.g., 5V) during programming, as the AVRISP mkII does not supply power to the target VCC.

## Hardware Description

## Firmware Description

## License

This project is dual-licensed:

* **Hardware (Schematic, PCB Layout):** Licensed under the [CERN Open Hardware Licence Version 2 - Permissive (CERN-OHL-P)](LICENSE_HARDWARE.md).
* **Software (Firmware, Example Code):** Licensed under the [MIT License](LICENSE).
