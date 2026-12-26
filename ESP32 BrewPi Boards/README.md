# ESP32 BrewPi Controller Boards


# NOTE - This document is NOT complete/verified yet. 
## Please do not base a build on this doc without consulting Thorrak directly first!


Although the "heart" of a BrewPi controller is the microprocessor running the BrewPi-compatible firmware, without other
connected components that microcontroller cannot sense temperature, control power, or do any of the other things that
make a temperature controller useful. There are two current board designs for the ESP32, both built around the LOLIN D32
Pro:

| Board Design | Relays & Power Supply | Order Links |
|--------------|-----------------------|-------------|
| ["All-in-One"](https://github.com/thorrak/brewpi-aio-esp32-pcb) (separate repo) | Built into the board | [Tindie](https://www.tindie.com/products/36856/) |
| ["One Size Fits Most"](D32%20Pro%20-%20TFT%20OneSize.md) | Separate modules, purchased and wired separately | [Tindie](https://www.tindie.com/products/27251/) / [OSHPark](https://oshpark.com/shared_projects/iRLM23Fa) |


## Choosing a Board

**Choose the ["All-in-One"](https://github.com/thorrak/brewpi-aio-esp32-pcb) if** you want the simplest build. It
combines the main PCB, 2-channel relay board, and 5V power supply, which makes for easier assembly, much less wiring, and
a more compact result. The tradeoffs are a larger PCB, and that a failed relay or power supply means repairing or
replacing the whole board. It is not suitable for higher-amperage loads.

**Choose the ["One Size Fits Most"](D32%20Pro%20-%20TFT%20OneSize.md) if** you want to use separate, easily-replaced
modules, or an LCD2004 (IIC) screen. It supports:

- Both [LOLIN D32](https://www.wemos.cc/en/latest/d32/d32.html) and [LOLIN D32 Pro](https://www.wemos.cc/en/latest/d32/d32_pro.html) controllers
- IIC and TFT screens, including both the [LOLIN TFT](https://www.aliexpress.com/item/2251832733414978.html) and generic TFTs
- Selectable OneWire voltage
- Through-hole-only assembly, if you would rather not solder SMD parts (TFT screens only)


## What Else You Will Need

Each board's page has its full parts list. Every build also needs:

- A [sensor board](../BrewPi%20Sensor%20Boards/README.md), which connects to the controller with an ethernet cable
- An enclosure, such as one of my [3D-printable cases](../BrewPi%20Containers/Main%20PCB%20Container/README.md)


## Legacy All-in-One Boards

The original Eagle versions of the "All-in-One" board are no longer updated. They are kept for anyone who already has one:

- [IRM-10-5 version (v0.2)](Legacy%20All-in-One/Single%20PCB%20-%20IRM-10-5.md) - [OSHPark](https://oshpark.com/shared_projects/B6Dk3a2B)
- [PSK-10D-5 version (v0.1)](Legacy%20All-in-One/Single%20PCB%20-%20PSK-10D-5.md) - [OSHPark](https://oshpark.com/shared_projects/oSOuiQbp)

**Note** - The relays on these older boards are active-low, while the current version is active-high. If you are replacing
an older board, see the warning in the [new repo](https://github.com/thorrak/brewpi-aio-esp32-pcb#before-you-start) before connecting
anything to it.


## About Parts Links, Order Links, & Vendors

The parts links provided are examples of the parts needed, and are not the only place to source them. Generally speaking,
AliExpress is less expensive, but you may have to buy in larger quantities and wait longer for shipping. DigiKey, Mouser,
and other suppliers generally ship much faster, at a higher cost.

Bare PCBs can be ordered from OSHPark where a link is provided, or from your PCB vendor of choice using the design files. I
also sometimes have PCBs available on Tindie, including some partially- or fully-assembled boards. When you purchase
through Tindie, you are receiving a board or parts directly from me.
