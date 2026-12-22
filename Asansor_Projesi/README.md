# Elevator Floor Indicator

An elevator controller and floor indicator for eight floors (0 to 7), built with two DMC8 processors in the DEEDS simulator. Final project for Microprocessors and Microcontrollers.

- **KONTROL** reads the call buttons, decides where the elevator goes and handles the emergency stop.
- **GOSTERGE** shows the floor, direction, door state and emergency lamp.

The processors exchange one status byte with a DAV/ACK handshake. Buttons are read by polling, and the emergency stop uses an interrupt.

![Circuit during an emergency stop at floor 2](circuit.png)

## Files

| File | Content |
| --- | --- |
| `asama4_acil.pbs` | DEEDS circuit, with both programs already loaded |
| `kontrol4.mc8` | Assembly source of KONTROL |
| `gosterge4.mc8` | Assembly source of GOSTERGE |
| `circuit.png` | Screenshot of the circuit |
| `report.pdf` | Project report |

## How to run

You need DEEDS: https://www.digitalelectronicsdeeds.com

1. Open `asama4_acil.pbs` in the Digital Circuit Simulator (Deeds-DcS).
2. Start the simulation.
3. Drag the speed slider at the bottom left to the right end (24,000 Hz).
4. Switch on the clock animation with the button next to the speed value.
5. Hold a floor button (`Kat 0` to `Kat 7`) for a moment, then release it. A very quick click may not be registered correctly.

If the clock does not advance, close any other open Deeds-DcS window.

## Controls and indicators

| Name | Meaning |
| --- | --- |
| `Kat 0` to `Kat 7` | Call buttons for each floor |
| `ACIL` | Emergency stop |
| `DEVAM` | Continue after an emergency stop |
| `Reset` | Restart from floor 0 |
| `KAT` | Current floor |
| `YUKARI`, `ASAGI` | Going up, going down |
| `KAPI` | Door open |

The second `ACIL` label, at the right, is the emergency lamp. It blinks until `DEVAM` is pressed.

## Changing the programs

Edit a `.mc8` file in Deeds-McE. In the circuit, stop the simulation, double-click the processor and load the file again with Load Project. DEEDS assembles it while loading.
