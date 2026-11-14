# Fuscus Boards

These PCBs are breakout boards for Fuscus, a port of the BrewPi controller that runs directly on a Raspberry Pi. The boards plug into the Raspberry Pi's 40-pin GPIO header and break out the connections needed for a BrewPi build: temperature sensors & door switch, relays, an I2C LCD, and a rotary encoder.

**These designs are legacy and are provided as-is.** They were added in 2020 and have not been updated since.


## Variants

There are two versions of the board. Both share the same outline and the same relay, LCD, rotary encoder, and power connections - they differ only in how the temperature sensors and door switch are connected:

- **RJ-11** - Three RJ-11 jacks (wired in parallel) for use with the legacy [RJ-11 Sensor Breakout](../BrewPi%20Sensor%20Boards/legacy/RJ-11%20Sensor%20Breakout.md)
- **RJ-45** - A single RJ-45 jack for use with the [RJ-45 Sensor Breakout](../BrewPi%20Sensor%20Boards/RJ-45%20Sensor%20Breakout.md), plus a 3-pin header for connecting a DS18b20 sensor directly

As with the sensor breakout boards, new builds should use the RJ-45 version.


## Connections

| Connector | Pins                                                           |
| --------- | -------------------------------------------------------------- |
| RPI       | 2x20 (40-pin) Raspberry Pi GPIO header                         |
| X1        | +5V, GND (2-position terminal block)                           |
| RELAY     | GND, GPIO16, GPIO20, +5V                                       |
| I2C_LCD   | GND, +5V, SDA, SCL (level shifted to 5V by Q1/Q2)              |
| ROT_ENC   | GND, +3.3V, GPIO22, GPIO17, GPIO27                             |
| DS18B20   | +3.3V, DATA, GND (RJ-45 version only)                          |

The OneWire bus is connected to GPIO4 (with a pull-up to 3.3V) and the door switch to GPIO26. The RJ-11 jacks use pins 2 (+3.3V), 3 (OneWire), 4 (GND), and 5 (door), and the RJ-45 jack uses pins 3 (+3.3V), 4 (OneWire), 5 (GND), and 6 (door) - matching the corresponding sensor breakout boards.

Both boards are 69.85mm x 34.29mm with two 3mm mounting holes.


## Build Notes

### RJ-11 Version

- **Q1, Q2** - BSS138 N-channel SOT-23 MOSFET
- **R1, R2, R3, R4, R5** - 10k 1206 Resistor
- **J1, J2, J3** - RJ-11 Jack
- **I2C_LCD, RELAY** - 4 Position Male 2.54mm Pin Header
- **ROT_ENC** - 5 Position Male 2.54mm Pin Header
- **RPI** - 2x20 Position 2.54mm Header
- **X1** - 2 Position 5mm Terminal Block (WAGO 237-102)

### RJ-45 Version

- **Q1, Q2** - BSS138 N-channel SOT-23 MOSFET
- **R1, R2, R3, R4** - 10k 1206 Resistor
- **R5** - 4.7k 1206 Resistor
- **X2** - RJ-45 Jack
- **DS18B20** - 3 Position Male 2.54mm Pin Header
- **I2C_LCD, RELAY** - 4 Position Male 2.54mm Pin Header
- **ROT_ENC** - 5 Position Male 2.54mm Pin Header
- **RPI** - 2x20 Position 2.54mm Header
- **X1** - 2 Position 5mm Terminal Block (WAGO 237-102)

The intended part for Q1/Q2 is the BSS138 (as noted on the bottom silkscreen) - it is a pin-compatible SOT-23 MOSFET whose lower gate threshold voltage is better suited to the Raspberry Pi's 3.3V logic. The schematic shows Q1/Q2 as BSS123, as that is the symbol from Eagle's stock library.


## Files

### RJ-11 Version

- [Eagle Schematic](BrewPi%20Fuscus%20Board%20RJ-11.sch)
- [Eagle Board](BrewPi%20Fuscus%20Board%20RJ-11.brd)

### RJ-45 Version

- [Eagle Schematic](BrewPi%20Fuscus%20Board%20RJ-45.sch)
- [Eagle Board](BrewPi%20Fuscus%20Board%20RJ-45.brd)
