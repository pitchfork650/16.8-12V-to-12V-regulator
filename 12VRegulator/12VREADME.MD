https://docs.google.com/document/d/1ynUOBwiTsqPUm5xRgbg9ax9Kx3bgOdk-YQ3fofPUGFY/edit?usp=sharing


TritonUAS 12 Volt Regulator Board, by Gavin Huang
Application: 2 layer 10.5-18V to 12V regulator power supply board for Daniel's TritonUAS UAV gimbal system, powering three __GM3506__ gimbal motors.

Powered by: 4S LiPo battery pack (16.8V fully charged, possible 10-12V cutoff). 4-switch buck boost is needed so rail stays LOCKED at 12V throughout operation


Typical operation profile: 
- Idle current: 0.5A
- Continous design rating: 3A 
- Max current spikes (multi-axis motor): 5-6A bursts
- Operating environment: 40-50 C


Converter IC: Texas Instruments TPS55285VALR (22V max, 8A synchronous 4-switch buck boost converter. KiCAD reference in TPS55285VALR file. to import, simply go to preferences -> Manage Symbol Libraries -> press file menu and insert KiCad (folder with .kicad_sym files) and select the TPS55285VALR folder. it should show up in your add component menu.
- __IMPORTANT__ TPS55285VALR fixes (ERC will brick if you don't do this): 
  - change Pin 5 (VIN), Pin 7 (PGND), Pin 12 (AGND) to power input. 
  - Pin9 (VOUT), Pin 13 (VCC) to power output
  - Pin 6 (SW1), Pin 8 (SW2) to bidirectional (the half-bridge nodes for either high-side mosfet source or low-side mosfet drain)

Sheets and layout: https://webench.ti.com/appinfo/webench/scripts/SDP.cgi?ID=916AD5489F51D16A 
https://www.ti.com/lit/ds/symlink/tps55285.pdf?ts=1795055256364&ref_url=https%253A%252F%252Fwww.ti.com%252F
refer to google doc linked above for quick schematic and characteristics images, along with layout guides and calculations



11/19/2026 
rev1
- first schematic layout. used TI WEBENCH to generate a schematic with the following parameters: DC 10.5-18V input, outputting 12V with 3A nominal. operating temp 50C. Voltage lock-out 10.4V, FPWM mode of operation, 400KHZ switching frequency. chose TPS55285VALR out of three options: TPS 55285, TPS55288, TPS55289. Reason: 94.9% efficiency, small 326mm^2 footprint, relatively low BOM and lowest IC cost. 
  - 288 had higher efficiency but costed almost double, had a much larger footprint, halved the switching frequency. 

- WEBENCH initially gave me 0201 0401 and 0805 SMD resistors. these were consolidated into 0603 hand soldering footprints, reducing BOM to just 3 package footprints: thirteen 0603, two 1210, two 6.3x5.9 SMD cans. didn't want to condense Cinx1`, Coutx1, Cin1, and Cout1 into 0603 since compressing them would cause a massive effective capacitance loss
- connectors are generic jst ph connectors
- general layout considerations: L1 directly above U1, Cboot/Cboot immediately beside the top switching pins, 1uF high-frequency decoupling caps as CLOSE as possible to U1 power pins. SCL and SDA are unused, so put no-connect flags


11/20/2026
rev2
- changed around locations of components to pass DRC

11/21/2026
rev3
- Added 6 oscilloscope THT test points, so we can measure ripple, U1 tripping reliability, and general attitude
- JST PH connectors switched out to 2.5mm bare wire SMD solder pads since JST PH is only rated for 2A. Daniel also wants to directly solder the his mosfet board wires. also cleans up the board and gives more clearance
- AGND (signal ground) and PGND (power/earth gnd) weren't properly connected through the Cvcc capacitor, so a new 0.5mm net tie was used to tie them together. 
  - AGND used to have a trace in the back of the board, which cut through the entire B.CU gnd fill, effectively defeating the purpose of a signal ground anyways. 
  - AGND now routed on top of the board. __issue__: mode resistor was on the complete opposite side of the board, relative to the AGND. signal gnd would have to route around L1, which might mess up the signal ground signals. 
    - __solution__: move mode resistor all the way to the right of the board, where the AGND is. Mode traces would route all the way around L1, which is fine (doesn't mess up the signal reference)

