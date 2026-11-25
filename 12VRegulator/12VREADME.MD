Quick Schematic and characteristic graph, layout guides and calcs: https://docs.google.com/document/d/1ynUOBwiTsqPUm5xRgbg9ax9Kx3bgOdk-YQ3fofPUGFY/edit?usp=sharing \BOM: https://docs.google.com/spreadsheets/d/1ce_sfRHjHZ_GeiqaD3Rooj8OeKEvnhM03yxs7df7TSk/edit?usp=sharing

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


Footprints (for values, look at BOM list):
| Reference | Value | KiCad Footprint | Notes |
| --- | --- | --- | --- |
| U1 | TPS55285VALR | TPS55285VALR:CONV_TPS55285VALR | custom footprint from SnapEDA |
| L1 | 8.2 uH | Inductor_SMD:L_Vishay_IHLP-2525 | built-in Vishay inductor |
| Cin1 (C3)| 47 uF (25V) | Capacitor_SMD:CP_Elec_6.3x5.9 | Panasonic C6 can |
| Cout1 (C5)| 120 uF (20V) | Capacitor_SMD:CP_Elec_6.3x5.9 | Panasonic C6 can |
| Cinx1 (C2)| 4.7 uF (50V) | Capacitor_SMD:C_1210_3225Metric_Pad1.33x2.70mm_HandSolder | 1210 MLCC |
| Coutx1 (C6)| 22 uF (25V) | Capacitor_SMD:C_1210_3225Metric_Pad1.33x2.70mm_HandSolder | 1210 MLCC (X7R) |
| Rfbt1 (R4)| 102 kOhm | Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder | 0603 resistor (1%) |
| Rfbb1 (R5)| 2.46 kOhm | Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder | 0603 resistor (0.1%) |
| Rent1 (R1)| 90.9 kOhm | Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder | 0603 resistor (1%, UVLO) |
| RRenb1 (R2)| 10 kOhm | Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder | 0603 resistor (1%, UVLO) |
| Rmode1 (R3)| 24.9 kOhm | Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder | 0603 resistor (1%, startup OE) |
| Rcomp1 (R6)| 105 kOhm | Resistor_SMD:R_0603_1608Metric_Pad0.98x0.95mm_HandSolder | 0603 resistor (1%, loop comp) |
| Cinx2 (C1)| 1 uF (25V) | Capacitor_SMD:C_0603_1608Metric_Pad1.08x0.95mm_HandSolder | 0603 capacitor |
| Coutx2 (C7)| 1 uF (25V) | Capacitor_SMD:C_0603_1608Metric_Pad1.08x0.95mm_HandSolder | 0603 capacitor |
| Cvcc1 (C4)| 4.7 uF (16V) | Capacitor_SMD:C_0603_1608Metric_Pad1.08x0.95mm_HandSolder | 0603 capacitor |
| Cboot1 (C8)| 100 nF (25V) | Capacitor_SMD:C_0603_1608Metric_Pad1.08x0.95mm_HandSolder | 0603 capacitor |
| Cboot2 (C9)| 100 nF (25V) | Capacitor_SMD:C_0603_1608Metric_Pad1.08x0.95mm_HandSolder | 0603 capacitor |
| Ccomp1 (C10)| 4.7 nF (50V) | Capacitor_SMD:C_0603_1608Metric_Pad1.08x0.95mm_HandSolder | 0603 capacitor |
| Ccomp2 (C11)| 13 pF (50V) | Capacitor_SMD:C_0603_1608Metric_Pad1.08x0.95mm_HandSolder | 0603 capacitor (C0G/NP0) |
| NT1 | NetTie_2 (0 Ohm bridge) | NetTie:NetTie-2_SMD_Pad0.5mm | ties AGND and PGND at Cvcc1 |
| Vin1 | N/A | TestPoint:TestPoint_Pad_2.5x2.5mm | square 2.5mm SMD power wire solder pad |
| Vout1 | N/A | TestPoint:TestPoint_Pad_2.5x2.5mm | square 2.5mm SMD power wire solder pad |
| GND1 | N/A | TestPoint:TestPoint_Pad_D2.5mm | circular 2.5mm SMD ground wire solder pad |
| GND2 | N/A | TestPoint:TestPoint_Pad_D2.5mm | circular 2.5mm SMD ground wire solder pad |
| 12Vin1 | N/A | TestPoint:TestPoint_Pad_D1.0mm | THT oscilloscope probe pad (optional) |
| 12Vout1 | N/A | TestPoint:TestPoint_Pad_D1.0mm | THT oscilloscope probe pad (optional) |
| PGND1 | N/A | TestPoint:TestPoint_THTPad_D1.5mm_Drill0.7mm | THT oscilloscope probe pad (optional) |
| PGND2 | N/A | TestPoint:TestPoint_THTPad_D1.5mm_Drill0.7mm | THT oscilloscope probe pad (optional) |
| SW1 | N/A | TestPoint:TestPoint_Pad_D1.0mm | THT oscilloscope probe pad (optional) |
| SW2 | N/A | TestPoint:TestPoint_Pad_D1.0mm | THT oscilloscope probe pad (optional) |


11/19/2026 
rev1
- first schematic layout. used TI WEBENCH to generate a schematic with the following parameters: DC 10.5-18V input, outputting 12V with 3A nominal. operating temp 50C. Voltage lock-out 10.4V, FPWM mode of operation, 400KHZ switching frequency. chose TPS55285VALR out of three options: TPS 55285, TPS55288, TPS55289. Reason: 94.9% efficiency, small 326mm^2 footprint, relatively low BOM and lowest IC cost, largest crossover frequency. 
  - 288 had higher efficiency but costed 50% more, had a much larger footprint and larger BOM, halved the switching frequency. 2.7V to 36V input, with 16A max current, which we don't need
  - 289 DOUBLE the cost. 95.1% efficiency, smaller BOM (by one component)

- WEBENCH initially gave 0201 0401 and 0805 SMD resistors. these were consolidated into 0603 hand soldering footprints, reducing BOM to just 3 package footprints: thirteen 0603, two 1210, two 6.3x5.9 SMD cans. didn't want to condense Cinx1, Coutx1, Cin1, and Cout1 into 0603 since compressing them would cause a massive effective capacitance loss
- connectors are generic jst ph connectors
- Solid F.CU back copper fill, with AGND and PGND connected to it with vias


11/20/2026
rev2
- changed around locations of components to pass DRC
- MISTAKE: 0603 1uF decoupling caps were super far away from U1 pins, and the 1210 caps were too close to U1. They have since been switched back.
- general layout considerations: L1 directly above U1, Cboot/Cboot immediately beside the top switching pins, 1uF high-frequency decoupling caps as CLOSE as possible to U1 power pins. SCL and SDA are unused, so put no-connect flags
- 0603 resistors were too close to each other, so DRC didn't enjoy the wiring clearance
- F.Cu wiring for Vin, Vout, and Sw1/Sw2 have now been turned into polygons instead of normal traces for better power delivery and minimized inductance. GNDS stay filled zones with thermal reliefs for easier soldering. 
  - polygons didn't meet the clearances set, so they have been changed


11/21/2026
rev3
- Added 6 oscilloscope THT test points, so we can measure ripple, U1 tripping reliability, and general attitude
- JST PH connectors switched out to 2.5mm bare wire SMD solder pads since JST PH is only rated for 2A. Daniel also wants to directly solder the his mosfet board wires. also cleans up the board and gives more clearance
- AGND (signal ground) and PGND (power/earth gnd) weren't properly connected through the Cvcc capacitor, so a new 0.5mm net tie was used to tie them together. 
  - AGND used to have a trace in the back of the board, which cut through the entire B.CU gnd fill, effectively defeating the purpose of a signal ground anyways. AGND now routed on top of the board. width: 15mm -> 0.25mm 
    - __issue__: mode resistor was on the complete opposite side of the board, relative to the AGND. signal gnd would have to route around L1, which might mess up the signal ground signals. 
    - __solution__: move mode resistor all the way to the right of the board, where the AGND is. Mode traces would route all the way around L1, which is fine (doesn't mess up the signal reference, and TPS55285 only samples MODE only ONCE during startup before L1 is charged or switching begins)
- Never implemented the correct resistor values as indicated in google docs. UVLO values were 900k/100k instead of 90k/10k. schematic now read 90.9k/10k to account for 1% tolerance typical in SMD resistors
- Misread WEBENCH's specifications for Coutx1: supposed to be 2x 10uF instead of 1x 10uF. have since changed it to 1x22uF
- Sent to Oliver (President, Electrical Lead) and awaiting design review! 



11/24/2026
rev4
- Passed President's review. notes:
  - make sure inductor is the right value, same with caps
  - why is agnd and gnd unable to be tied together nominally?
    - Gemini says that by making it all one big ground plane, the internal reference relative to AGND will get noisy, and the FB pin might get fooled. IC might think 12V isn't stable when it actually is. compensation elements might get noisy. So a single star point reference works the best
  - move mode resistor so that the agnd trace and mode traces are shorter
  - add a bunch more vias, make them big too (ground oscilloscope probe works like a via)
- routed Cvcc1's gnd to a via, instead of a long trace
- switched SW1 and SW2 oscilloscope test points to TestPoint:TestPoint_Pad_D1.0mm pads instead of THT, so it doesn't disrupt the back ground fill, same with 12Vin and 12Vout
- Resistor and Cap references have now been simplified to R1,R2,...Rn, and C1,C2,...Cn.
- 
- Gerber files have been generated, BOM updated.
