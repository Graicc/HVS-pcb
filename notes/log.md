# Log

2026-12-22: Actually finished! Still need to order but I got all the routing and the silkscreen done. minimal bom is like 180 but with attrition and tariffs and stuff it'll be like 250. plus boards and stencil and hopefully it'll come in under $300

2026-12-21: "Finished" routing and theoretically could order the board now. need to do review and silkscreen. oh still need to do the separate net for rf to keep the copper pour away

2026-12-20: Locked in on most of the routing

2026-12-19: Added the 5v regulator and then was in design review mines for a while. But shouldtm be good to layout now

2026-12-18: Realized I needed 1s-2s lipo support for the solid rocket version. Had to redo all of the power circuitry. Got it mostly done. Need to figure out 5v for servos on the solid rocket version.

2026-12-16: Got the buzzer and flash in. Cleaned up the schematic. No more ERC issues (apart from me adding labels to the sensor schematics). Gonna have claude take a look at it as a design review, then send it to will and r/rocketry discord to look over.

2026-12-15: locked in today. Setup new buck converter, added level shifter, updated gps schematic, added bmp, added pyro circuit. I think the only things left now are buzzer and flash chip. I think I can golf it to 30x50mm.

2026-12-13: Got power circuitry mostly working. still need to size the inductor and capacitor. Had to make a custom symbol for the ideal diode, but it wasn't bad. The kicad docs on pin stacking don't tell you how to do the modern way. I want to get the ematch circuit done tomorrow. Then I "just" need to source level shifter, flash, and baro.

2026-12-11: Looked into pyro circuits a bunch. Finally understand how the easymini does it. I think I can skip the whole comparator circuit tbh, but maybe I'm just risking a brownout idk. Also imported the HPRC kicad library, added the ICM45686, planned the rest of the pinout, and selected some leds. I've got all free GPIOs used. I really need to find a power supply

2026-12-10: Started working on the layout. Got the ESP32-S3 in there, added servos, usb, got GPS mostly set up. Got a lot more done than I thought I would. The GPS really doesn't require anything.
