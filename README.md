# Embedded Systems Simulation Projects (Proteus)

Proteus simulation projects for learning microcontroller interfacing without physical hardware. The C drivers used with these circuits are in [EmbeddedInterfacing](https://github.com/MohamedAyman23/EmbeddedInterfacing).

## Projects

| Folder | What it simulates |
| --- | --- |
| `LED` | GPIO output: LED on, off and toggle |
| `Push_Button` | Digital input from a push button |
| `Interrupt/LED_Toggle` | External interrupt that toggles an LED |
| `Relay` | Switching a load through a relay |
| `Dc_Motor` | DC motor direction and speed control |
| `7_Segment` | Single 7-segment display |
| `7_Segment_2Digit` | Two-digit 7-segment display |
| `7_Segment_with_Decoder` | 7-segment display driven through a decoder |
| `7_Seven_Segment_Driver` | 7-segment display driver |
| `7_Segment_Multiplexing` | Multiplexed 7-segment displays |
| `Chr_LCD` | 16x2 character LCD |
| `KeyPad` | Matrix keypad input |
| `EEPROM` | Reading and writing an external EEPROM |

Each folder holds a Proteus project file (`.pdsprj`) and a `Project Backups` folder with earlier saves. A few folders also include the C code as `code.txt`.

## Tools

- Proteus 8 or later
- C for the microcontroller firmware (AVR / PIC, for example ATmega32)

## Running a simulation

1. Open the folder's `.pdsprj` file in Proteus.
2. Build the matching driver code from [EmbeddedInterfacing](https://github.com/MohamedAyman23/EmbeddedInterfacing), or use the folder's `code.txt`, and load the compiled `.hex` file into the microcontroller.
3. Run the simulation.
