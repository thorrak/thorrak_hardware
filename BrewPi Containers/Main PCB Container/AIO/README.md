# US Outlet Case Base for the ESP32 "All-in-One" PCB

This is the case design I use for all of my builds involving the ESP32 "all-in-one" PCB (where the PCB includes the relays and power supply). It incorporates a 
standard [US duplex outlet](https://www.homedepot.com/p/Leviton-15-Amp-Residential-Grade-Grounding-Duplex-Outlet-White-R52-05320-00W/202066670) and [IEC-320 C14](https://www.aliexpress.com/item/32815198325.html) power inlet.


## Ordering

If you do not have a 3D printer, and would like to order this design to be printed for you, I offer these through my [Tindie store](https://www.tindie.com/products/38070/). 


## Bill of Materials

* 8x M3x6mm screws (Lid to Case & PCB to Case)
* 8x M3x4.2mm (dia)x6mm (length) Heat Set Inserts
* 4x M3x12mm screws (Power Inlet to Case & Power Outlet to Case) (Lengths up to 20mm are acceptable)
* 4x M3 Nuts

## Files

This case base was designed in OpenSCAD and has been rendered to an STL file for printing. The OpenSCAD source is available as well.

* [STL File (v0.5)](Case%20Base%20-%20US%20Outlet%20AIO%20v0.5%20heatset.stl)
* [OpenSCAD Source (v0.5)](Case%20Base%20-%20US%20Outlet%20AIO%20v0.5%20heatset.scad)

The previous v0.4 design ([STL](Case%20Base%20-%20US%20Outlet%20AIO%20v0.4%20heatset.stl), 
[Filleted STL](Case%20Base%20-%20US%20Outlet%20AIO%20v0.4%20heatset%20filleted.stl), 
[OpenSCAD Source](Case%20Base%20-%20US%20Outlet%20AIO%20v0.4%20heatset.scad)) remains available, but v0.5 is recommended 
for new prints.


## Lids

There are three lid designs available, depending on the type of screen you use:

* Lolin D32 Pro 2.4" TFT - [STL](Case%20Lid%20-%20AIO%20Lolin%20LCD%20v0.1.stl) / [OpenSCAD Source](Case%20Lid%20-%20AIO%20Lolin%20LCD%20v0.1.scad)
* 2.8" LCD - [STL](Case%20Lid%20-%20AIO%202.8in%20LCD%20v0.4.stl) / [OpenSCAD Source](Case%20Lid%20-%20AIO%202.8in%20LCD%20v0.4.scad)
* 3.2" LCD - [STL](Case%20Lid%20-%20AIO%203.2in%20LCD%20v0.1.stl) / [OpenSCAD Source](Case%20Lid%20-%20AIO%203.2in%20LCD%20v0.1.scad)

All lids are compatible with both the v0.4 and v0.5 case bases.

The D32 Pro TFT is assumed to connect to the All-in-One PCB using LoLin's TFT cable. The 2.8" and 3.2" LCDs are assumed to connect to the PCB using the "backpack" PCB and a ribbon cable.


## Assembly

I have created a video which covers the assembly of the base case and posted on YouTube. The video is available here:

[![AIO Case Assembly Video](https://img.youtube.com/vi/D0J5y-Nb4vk/0.jpg)](https://www.youtube.com/watch?v=D0J5y-Nb4vk)


## Changelog

v0.5

- Thickened the front (outlet/inlet) wall from 2.5mm to 4mm to add material around the outlet-side screw holes. The 
  extra thickness extends into the case, so the exterior dimensions are unchanged.

v0.4

- Heat set insert version of the case base
