ESP8266 - Through Hole /w LCD & Dupont PCB
==========================================

This PCB is designed to allow connecting an ESP8266 to the other hardware necessary to run the BrewPi firmware and 
control fermentation temperatures for your brewery. This specific board was designed to use a LoLin D1 Mini ESP8266 
microcontroller and integrate with a 2-channel relay board and a LCD2004 IIC LCD screen. This PCB supports the use of 
dupont connectors for connecting the relay and IIC LCD which allows for a much more compact design than if screw 
terminals were used. This PCB uses a "SparkFun"-style level shifter module for handling the level conversion necessary 
to drive the LCD display.

This board does not have terminals for directly connecting temperature sensors - it is intended to have an RJ-45 jack 
soldered on, and then be connected to a separate RJ-45 sensor board via an ethernet cable. 


Order Links
-----------

2 Layer Board - 1.82 x 1.97 in (46.3 x 50.0 mm)

| Vendor/Aggregator                                                                                        | Qty Included | Cost/Board | Total Cost | Est. Lead Time |
|----------------------------------------------------------------------------------------------------------| ------------ | ---------- | ---------- |----------------|
| [OshPark](https://oshpark.com/shared_projects/ZyUfectQ)                                                  | 3            | $5.98      | $17.95     | < 3 weeks      |
| [DirtyPCBs](https://dirtypcbs.com/store/designer/details/Thorrak/6448/brewpi-esp8266-lcd-th-dupont-v1-1) | +/-10        | $1.32      | $13.15*    | > 6 weeks      |

- Dirty PCBs does not include shipping

| Top View          | Bottom View          |
| ----------------- |:--------------------:|
| ![Board Top][top] | ![Board Bottom][bot] |

[top]: imgs/LCD%20TH%20Dupont%20Top.png "Board Top"
[bot]: imgs/LCD%20TH%20Dupont%20Bottom.png "Board Bottom"


Bill of Materials
------------------------------

| Part                                                                                                                   | Qty | Build Cost | Order Qty | Order Cost* |
|------------------------------------------------------------------------------------------------------------------------|-----|------------|-----------|-------------|
| [PCB](https://oshpark.com/shared_projects/ZyUfectQ)                                                                    | 1   | $5.98      | 3         | $17.95      |
| [RJ45 Modular Jack w/no shield](https://www.digikey.com/en/products/detail/stewart-connector/SS-90000-001/14548964)    | 1   | $0.74      | 1         | $0.74       |
| [2-terminal Screw Clamp](https://www.digikey.com/en/products/detail/w%C3%BCrth-elektronik/691137710002/6644051)        | 1   | $0.39      | 1         | $0.39       |
| [SparkFun Logic Level Converter](https://www.digikey.com/en/products/detail/sparkfun-electronics/BOB-12009/5673795)    | 1   | $3.50      | 1         | $3.50       |
| [1uF Capacitor](https://www.digikey.com/en/products/detail/tdk/FG28X7R1E105KRT06/5803197)                              | 2   | $0.70      | 2         | $0.70       |
| [0.1uF Capacitor](https://www.digikey.com/en/products/detail/tdk/FG28X7R1H104KNT06/5803202)                            | 2   | $0.54      | 2         | $0.54       |
| [4.7k Resistor](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/CF14JT4K70/1741428)               | 1   | $0.10      | 1         | $0.10       |
| [4-Pin Male Pin Header](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PRPC040SAAN-RC/2775214) | 2   | $0.22*     | 40*       | $0.66*      |
| [3-Pin Male Pin Header](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PRPC040SAAN-RC/2775214) | 1   | --         | --        | *           |
| [2-Pin Male Pin Header](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PRPC040SAAN-RC/2775214) | 1   | --         | --        | *           |
| [8-Pin Female Pin Header](https://www.digikey.com/en/products/detail/adam-tech/RS1-08-G/9832056)                       | 2   | **         | **        | **          |
| [2.54mm Jumper](https://www.digikey.com/en/products/detail/sullins-connector-solutions/STC02SYAN/76372)                | 1   | $0.10*     | 1         | $0.10*      |

* Total Build Cost (Individual): $12.27
* Total Build Cost (Min Order): $24.68
* Order cost is the cost to order the linked item, in its minimum quantity, excluding shipping/tax/tariffs.

- All parts except the PCB can be ordered from DigiKey via [this link](https://www.digikey.com/short/3413mw09), or by uploading the [BoM CSV](D1%20-%20LCD%20TH%20Dupont%20DigiKey%20BOM.csv) to their shopping cart page
- Male pin headers typically come in strips of 40 - one strip of which is more than enough for the 13 pins required for this project
- The SparkFun Logic Level Converter (BOB-12009) ships without headers, and needs 12 male header pins (two 6-pin rows) to attach it to this board. These are not included in the 13 pins above, but can be cut from the same 40-pin strip (25 pins total).
- The 2 8-Pin Female pin headers noted above are typically included with the D1 Mini, and thus are not included in the price
- The 2.54mm jumper is optional, as you can use the one that comes pre-attached to your relay board. Ordering a spare is cheap insurance, however.
- In addition to the parts list above a complete build requires a set of [Common Components](Common%20Components.md) and the appropriate [Sensor Board](../BrewPi%20Sensor%20Boards/README.md)

There are other vendors that sell "SparkFun"-style logic level converters -- If you order from one of them, please be sure that the pinout is the same (HV on one side, LV on the other side, with GND and HV/LV in the middle).




Build Notes
-----------

This board is intended to be used with an additional ["sensor breakout PCB"](../BrewPi%20Sensor%20Boards/README.md) to which the DS18b20 temperature sensors will need to be connected. 

This relay is intended to be connected to this board with two sets of dupont connectors: The first set (4 connectors) connect from the "RELAY" header to the 4-pin input-header on the relay. The second set (2 connectors) connects from the "PWR" header on the PCB. The +5v pin connects to the "JD-VCC" pin on the relay, and the GND pin connects to the GND pin next to the "JD-VCC" pin. **NOTE** - Save the jumper that previously connected the "VCC" and "JC-VCC" pins on the relay board (see below).

This board allows for selectable voltage to the DS18b20 temperature sensors via the "ONEWIRE_VSEL" header. In order for the temperature sensors to work, you will need to power them. Use the jumper you removed from the relay board to connect the "OW" pin to either 5V or 3v3. Generally 5v is the best choice but there are some sensors that require 3v3 to work. The recommendation is to start with 5v and switch to 3v3 if your sensors do not work with 5v.