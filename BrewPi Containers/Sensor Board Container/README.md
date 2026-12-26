# Sensor Box Container

Most of the "main" PCB designs intend for the temperature sensors to be connected via a "sensor breakout" PCB. This PCB can then be placed close to the fermenter, allowing for shorter temperature sensor cables. The box for this sensor PCB itself incorporates a zip tie which helps to reduce the strain on the temperature sensor cables themselves. While optional, this box is highly recommended. 

There are two versions of the sensor box, which differ in how the lid and PCB are secured. Both come in two parts - a base and a lid.

- [Heat Set Inserts](Sensor%20Box%20-%20Heat%20Set.md) - Uses screws and heat set inserts. This is the version I sell on Tindie.
- [Nuts](Sensor%20Box%20-%20Nuts.md) - Uses screws and nuts, so no soldering iron or heat set tool is needed.

The files, bill of materials, and assembly instructions below are for the **nuts** version. For the heat set version, see [its page](Sensor%20Box%20-%20Heat%20Set.md).



## Files

This case base was designed in OpenSCAD and has been rendered to an STL file for printing. The OpenSCAD source is available as well.

#### Base Files

- [STL File](Sensor%20Box%20-%20Nuts.stl)
- [OpenSCAD Source](Sensor%20Box%20-%20Nuts.scad)

#### Lid Files

- [STL File](Sensor%20Box%20Lid%20-%20Nuts.stl)
- [OpenSCAD Source](Sensor%20Box%20Lid%20-%20Nuts.scad)



## Order from Tindie

If you are interested in ordering a printed case, I make the heat set version [available through Tindie](https://www.tindie.com/products/thorrak/brewpi-esp-sensor-breakout-case/). Cases purchased through Tindie include the required screws and inserts.



## Bill of Materials

In order to assemble this case, you will need the following in addition to the fully assembled "sensor board" PCB (including attached temperature sensors):

| Part                                                         | Qty Needed |
| ------------------------------------------------------------ | ---------- |
| [M3 Screws](https://www.amazon.com/Machine-Finish-Phillips-M3-0-5-Threaded/dp/B00F33TR9O/ref=sr_1_1?dchild=1&keywords=m3+pan+philips+12mm&qid=1591136043&sr=8-1) (12mm recommended, up to 18mm OK) | 3          |
| [M3 Nuts](https://www.amazon.com/Shapenty-100PCS-Stainless-Female-Fastener/dp/B071NLDW56/ref=sr_1_2?crid=1K1Q8HP9NJHDT&dchild=1&keywords=m3+nuts&qid=1591135900&s=hi&sprefix=m3+nuts%2Ctools%2C158&sr=1-2) | 3          |
| [M3x12 Screws](https://www.amazon.com/Machine-Finish-Phillips-M3-0-5-Threaded/dp/B00F33TR9O/ref=sr_1_1?dchild=1&keywords=m3+pan+philips+12mm&qid=1591136043&sr=8-1) | 2          |
| [M3 Square Nuts](https://www.amazon.com/gp/product/B06XPFLNBS/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1) | 2          |
| [Small Zip-tie](https://www.amazon.com/100-Piece-Multi-Purpose-Nylon-Ties/dp/B07TB7QMSH/ref=sr_1_5?dchild=1&keywords=small+zip+tie&qid=1591141712&sr=8-5) (optional) | 1          |

- The M3 x 12mm screws and square M3 nuts are **required** for assembling this case
- These same M3 x 12mm screws and square nuts can be used for securing the PCB as well. You don't need to use two sets of screws/nuts.
- While optional, the small zip tie is *highly* recommended as it helps reduce the stress on the temperature sensor cables



## Assembly Instructions

Assembly for the case is fairly straightforward:

1. Insert the PCB into the case

2. Attach the PCB to the case base using the 3x M3 Screws/Nuts

3. Pass the temperature sensor cables through the hole in the back of the case

4. Thread the zip tie down through the hole in one side of the back of the case, through the channel underneath the base case, and back up through the hole in the other side. Wrap the zip tie around the temperature sensor cables, and zip to secure the cables to the base of the case (see below)

5. Insert the lid into the case, inserting the tabs into the holes in the case base

6. Insert the square nuts into the holes in the back of the case base

7. Secure the lid to the case base by screwing the M3 x 12 screws through the lid and into the square nuts inserted in the case

   

**Note** - depending on your display, the LCD may not be flush against the lid. You can either add additional nuts between the lid & display on the side that is closest as spacers in order to help "even" it out, or ignore it. 