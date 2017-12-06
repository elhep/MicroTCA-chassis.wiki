This is design of simple Micro TCA chassis for single AMC + RTM boards.
It does not have MCH - board is supposed to work stand-alone. Simple MCH functionality can be built on Cortex M4F MCU with Ethernet connectivity.

It has 6 SFP cages routed to PORT0, PORT1 and FATPIPE1 and 2 LVDS/UART connectors. Clock routing is bare minimum - just 100MHz oscillator routed to FCLK and ufl connectors routed to CLKA and CLKB which can be extended to the panels using SMA pigtails.

Main purpose of the design is AMC development and usage of AMC+RTM boards connected to PC using Ethernet or PCIe over fibre.
The box was created as enclosure for [Sayma AMC boards](https://github.com/m-labs/sinara/wiki/Sayma)
More details are [here](https://github.com/m-labs/sinara/wiki/uTCA_Chassis).

Initial drawing:

![](https://user-images.githubusercontent.com/4325054/31855632-2f3694de-b6af-11e7-9c2e-abbb50997c12.png)

Render:
![Render](https://user-images.githubusercontent.com/4325054/33516408-a32756f6-d772-11e7-8753-f1995c0d94cd.jpg)

Real photo
![](https://github.com/m-labs/sinara/blob/master/Drawings/AMC_box_front.jpg)