D32 Pro - "Discrete Components" PCB
===================================

This PCB is designed to allow connecting an ESP32 to the other hardware necessary to run the BrewPi firmware and 
control fermentation temperatures for your brewery. This specific board was designed to use a LoLin D32 Pro ESP32 
microcontroller, connect to a 2-channel relay board, connect to an I2C LCD or TFT screen, and has selectable voltage
for the OneWire temperature sensors. This PCB supports the use of dupont connectors for connecting the relay which 
allows for a much more compact design than if screw terminals were used.

This board contrasts with my "all-in-one" design in that it is intended to be paired with a separate (discrete) relay PCB and power supply. The advantage to this design is that it simplifies replacing the relays/power supply if they happen to burn out. The disadvantage to this design is that the assembly is more complicated than the all-in-one design. 

This board does not have terminals for directly connecting temperature sensors - it is intended to have an RJ-45 jack 
soldered on, and then be connected to a separate RJ-45 sensor board via an ethernet cable. 


Order Links
-----------

2 Layer Board - 1.73 x 3.03 in (43.8 x 77.0 mm)

| Vendor/Aggregator                                                                                                                      | Qty Included | Cost/Board | Total Cost | Est. Lead Time |
|----------------------------------------------------------------------------------------------------------------------------------------|--------------|------------|------------|----------------|
| [OshPark](https://oshpark.com/shared_projects/iRLM23Fa)                                                                                | 3            | $8.70      | $26.10     | < 3 weeks      |
| [Tindie](https://www.tindie.com/products/27251/) - **Partially Assembled, Includes Components** | 1            | $16.95     | $16.95     | < 1 week       |

- The Tindie link above **includes** all SMD components pre-soldered to the board
- The Tindie link above also **includes** all TH components from the "Bill of Materials" below _except_ the 2.54mm jumper (which comes with the 2-channel relay board, purchased separately)



| Top View          | Bottom View          |
| ----------------- |:--------------------:|
| ![Board Top][top] | ![Board Bottom][bot] |

[top]: imgs/D32%20Pro%20-%20TFT%20OneSize%20Top.png "Board Top"
[bot]: imgs/D32%20Pro%20-%20TFT%20OneSize%20Bottom.png "Board Bottom"


Bill of Materials
------------------------------

| Part                                                                                                                           | Qty | Build Cost | Order Qty | Order Cost* |
|--------------------------------------------------------------------------------------------------------------------------------|-----|------------|-----------|-------------|
| [PCB](https://oshpark.com/shared_projects/iRLM23Fa)                                                                            | 1   | $8.70      | 3         | $26.10      |
| [10k 1206 Resistor](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RNCP1206FTD10K0/2240370)              | 4   | $0.40      | 4         | $0.40       |
| [4.7k 1206 Resistor](https://www.digikey.com/en/products/detail/bourns-inc/CR1206-FX-4701ELF/2563072)                          | 1   | $0.11      | 1         | $0.11       |
| [0.1uF (100nF) 1206 Capacitor](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL31B104KBCNNNC/3886675)   | 2   | $0.28      | 2         | $0.28       |
| [1.0uF 1206 Capacitor](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL31B105KAHNNNE/3886755)           | 2   | $0.30      | 2         | $0.30       |
| [BSS123 MOSFET](https://www.digikey.com/en/products/detail/onsemi/BSS123LT1G/918375)                                           | 2   | $0.64      | 2         | $0.64       |
| [RJ45 Modular Jack w/no shield](https://www.digikey.com/en/products/detail/stewart-connector/SS-90000-001/14548964)            | 1   | $0.74      | 1         | $0.74       |
| [2-terminal Screw Clamp](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/691137710002/6644051)                | 1   | $0.39      | 1         | $0.39       |
| [4-Pin Male Pin Header](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PRPC040SAAN-RC/2775214)         | 2   | $0.22*     | 40*       | $0.66*      |
| [3-Pin Male Pin Header](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PRPC040SAAN-RC/2775214)         | 1   | --         | --        | *           |
| [2-Pin Male Pin Header](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PRPC040SAAN-RC/2775214)         | 1   | --         | --        | *           |
| [16-Pin Female Pin Header](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PPTC161LFBN-RC/810154)       | 2   | $1.96      | 2         | $1.96       |
| [10-Pin (2x5) Box Header](https://www.digikey.com/en/products/detail/amphenol-cs-commercial-products/G821EU210AGM00Y/13683147) | 1   | $0.75      | 1         | $0.75       |
| [2.54mm Jumper](https://www.digikey.com/en/products/detail/sullins-connector-solutions/STC02SYAN/76372)                        | 1   | $0.10*     | 1         | $0.10*      |

* Total Build Cost (Individual): $14.59
* Total Build Cost (Min Order): $32.43
* Order cost is the cost to order the linked item, in its minimum quantity, excluding shipping/tax/tariffs.

- The SMD parts above use 1206 pads. The board also has through-hole alternates wired in parallel (R2 for R1, and
  C3/C4/C7/C8 for C1/C2/C5/C6) - populate either the SMD or the through-hole part in each position, not both. See
  [Through-Hole Alternative Parts](#through-hole-alternative-parts) below.
- Male pin headers typically come in strips of 40 - one strip of which is more than enough for the 13 pins required for this project
- The 2.54mm Jumper generally comes attached to the 5v 2-channel relay board included in the list of Common Components
- In addition to the parts list above a complete build requires a set of [Common Components](../ESP8266%20BrewPi%20Boards/Common%20Components.md) and the appropriate [Sensor Board](../BrewPi%20Sensor%20Boards/README.md)
- The 10-pin box header is only needed for a non-LOLIN TFT screen. If using an IIC screen, or the LOLIN TFT and its cable, it can be left off.


### Through-Hole Alternative Parts

Use these optional parts instead of all of the 1206 and MOSFET parts in the table above. You **do not** need them if you are
using the SMD parts, or if you purchased the partially-assembled PCB. This set leaves out the 10k resistors and MOSFETs, so
the LCD2004 (IIC) screen will **not** work with it.

| Alternative TH Part                                                                                      | Qty |
|----------------------------------------------------------------------------------------------------------|-----|
| [4.7k Resistor](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/CF14JT4K70/1741428) | 1   |
| [0.1uF (100nF) Capacitor](https://www.digikey.com/en/products/detail/kemet/C315C104M5U5TA/817927)        | 2   |
| [1.0uF Capacitor](https://www.digikey.com/en/products/detail/kemet/C320C105K5N5TA7301/12701373)          | 2   |


### Other Required Components

| Component | Qty |
|-----------|-----|
| [LOLIN D32 Pro](https://www.aliexpress.com/item/2251832696801305.html) | 1 |

The relay board, power supply, ethernet cable, and dupont cables are covered by the
[Common Components](../ESP8266%20BrewPi%20Boards/Common%20Components.md) list. The D1 Mini and S2 Mini on that list are not
used with this board.


Build Notes
-----------

This board is intended to be used with an additional ["sensor breakout PCB"](../BrewPi%20Sensor%20Boards/README.md) to 
which the DS18b20 temperature sensors will need to be connected. 

The relay is intended to be connected to this board with two sets of dupont connectors: The first set (4 connectors) 
connect from the "RELAY" header to the 4-pin input-header on the relay. The second set (2 connectors) connects from the 
"POWER" header on the PCB. The +5v pin connects to the "JD-VCC" pin on the relay, and the GND pin connects to the GND pin 
next to the "JD-VCC" pin. **NOTE** - Save the jumper that previously connected the "VCC" and "JC-VCC" pins on the relay 
board (see below).

This board allows for selectable voltage to the DS18b20 temperature sensors via the "OW_VSEL" header. In order for 
the temperature sensors to work, you will need to power them. Use the jumper you removed from the relay board to connect
the "OW" pin to either 5V or 3v3. Generally 5v is the best choice but there are some sensors that require 3v3 to work. 
The recommendation is to start with 5v and switch to 3v3 if your sensors do not work with 5v.

This board supports three screen types, though it is only recommended that one be used at a time. The board supports:
- LCD2004 screens connected via IIC to the 4-pin "LCD" header
- The matched D32 Pro LCD screen available through LoLin connected via their cable directly to the controller
- The use of an ILI9341-driven 240x320 TFT screen connected to the 10 pin box header



Changelog
---------

v0.1 - 2022-04-15

- Initial board design

Documentation update - 2026-11-14

- Corrected the Bill of Materials to match the design: SMD passives are 1206 (not 0805) and Q1/Q2 are BSS123 (not BSS138)
- Updated the schematic/board value of R1 (and its through-hole alternate R2) from 2.2k to 4.7k to match the assembled boards


