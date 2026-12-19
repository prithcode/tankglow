---
title: "TankGlow — Smart Aquarium LED Lighting"
github: "https://github.com/prithcode/tankglow"
description: "TankGlow is a DIY smart aquarium light I’m building with an ESP32 and an addressable LED strip. My goal is to control the color and brightness from my phone and automate a daily lighting schedule with gradual sunrise and sunset transitions. I’ll be documenting the wiring, setup, and testing on GitHub."
created_at: "2026-12-08"
total_time: "11h 18m"
---

# December 11, 2026: Full research on the parts and wiring diagrams
<!-- fabricate:entry 5967 -->

## What I did

I spent this session researching and planning. I checked that every part works with the others, finalized the wiring plan, and built my parts list for the order.

## Choosing the software

I compared WLED with the Arduino IDE. WLED seems better because I only want a temperature readout, not lights that react to it. It gives me a phone app, effects, and sunrise/sunset schedules, with no code for the lighting side. The temperature sensor will run on a separate ESP32 SuperMini I already have, using ESPHome with its built-in web page, so I don't need a custom WLED build. But if I want more complexity or just for fun I will probably use Arduino IDE.

## Checking compatibility

- **Strip voltage:** I caught that one strip in my cart was a 5 V WS2812B, which wouldn't work with a 12 V system. I switched to a **WS2815 12 V** strip.
- **Power:** at 144 LEDs/m, 2 m is 288 LEDs, which can draw about 5-6 A at full white. That's why I'm using a 12 V 10 A adapter. For 2 rows of 61 cm (about 176 LEDs) I'll cap WLED's max current to match.
- **ESP32 power:** a Mini560 buck converter steps 12 V down to 5 V. It's a fixed-output module, so I'll check it with a multimeter before connecting the ESP32.
- **Data line:** the ESP32 outputs 3.3 V and the strip wants more, and my data wire will be long because the electronics sit in a waterproof box. I'm adding a **74AHCT125 level shifter** and a **330 ohm resistor**, and twisting the data wire with a ground.
- **Protection:** a 5 A inline fuse on the +12 V line.

- **WLED settings:** WS281x RGB, GRB color order, GPIO 16, and 20 mA per LED (the 55 mA default is for 5 V strips).

## Wiring

- WS2815 has a backup data line (BI), which I'll tie to ground.
- Strips only accept data at the **DI/BI** end, and the printed arrows point away from it. All the wiring NEEDS to be away from the arrows on the LED strips
- Two rows are chained in a zigzag so WLED sees one long strip, with DO/BO joined to the next row's DI/BI.
- I drafted a wiring diagram with the help of AI* and the knowledge that I have. I did exclude the level shifter because there would be lots of points to solder onto, and I feel like I should research more. ***AI will not be used for the final wiring, I will make it completely by myself. AI was only used in drafting the diagram with wago connectors.***

## Mounting and safety

The tank is open-topped, so the light has to be held 15-20 cm above the water on a bar or bracket. I'm using U-shaped aluminum channels with transparent covers, cut to fit the 61 cm tank length. The electronics go in a plastic/3d printed box above the splash zone, with drip loops, a GFCI outlet, and silicone-sealed joints. Only the DS18B20 probe goes in the water.

## Next

design electronics enclosure and find ways to waterproof it and create final wiring diagram on KiCad

![](https://fabricate.hackclub-assets.com/d5ac4dd9eb4d06f3fd34f4026f8a6afb7dc0389eaba6c7fc5cdc765ade2b3c4f/image-png/Screenshot%202026-12-11%20at%204.49.02%E2%80%AFPM.png)
![](https://fabricate.hackclub-assets.com/459c01b6faaef00d8cfc968015141e0230fe0f2c09216a581a11ea21cb46dd94/image-png/Screenshot%202026-12-11%20at%206.01.52%E2%80%AFPM.png)

**Total time spent: 4h**

# December 12, 2026: I did the full wiring diagram for the entire build on KiCad
<!-- fabricate:entry 6063 -->

Finished the full wiring schematic for the aquarium light in KiCad. This is the second version of it. It covers the whole build: a 12V 10A supply through a 5A fuse, a Mini560 buck converter for the ESP32's 5V, the ESP32 running WLED, and the WS2815 strip.

The big change from the first version is a 74AHCT125 level shifter between GPIO16 and the strip, since the ESP32's 3.3V data signal is too weak for a 12V strip, especially over a long wire. I tied all the unused pins on the chip to ground and marked the unused outputs as no connects. There's a 330 ohm resistor between the chip and the strip's DI pin, plus a 100 nF cap on the 5V side and a big cap across the 12V at the strip.

I also used WAGO lever connectors for mostly every junction, so I can rewire things while I'm testing. One of them is a 5 pin that handles the strip's ground and BI, the cap, and a link to the logic ground.

Next, i'm probably gonna build the water proof box for the electronics.

![](https://fabricate.hackclub-assets.com/3902b27061d9c05bfac8c52abb66cbd3532d8d4b4b6a74bd1794f29598cf253c/image-jpeg/1797098027619-b7755103-69e9-439f-852f-5506377fe9f2_1.jpg)

**Total time spent: 3h 30m**

# December 12, 2026 (entry 2): drafted enclosure for the electronics
<!-- fabricate:entry 6076 -->

The enclosure is a super simple rectangular box with rounded outer corners and a shallow, open cavity. It will have plenty of room for the esp32 and other electronics aswell as being waterproof with an additional rectangular rubber gasket that will be added.

![](https://fabricate.hackclub-assets.com/7c555308522a49b2b3f2fcfc68a020a52bf403ca9f06622b72b723c9c40f2d8c/image-png/Screenshot%202026-12-12%20141859.png)
![](https://fabricate.hackclub-assets.com/9da522052cb329386ff008faace166a0f408fe9adc4a1f79bea728af1297846f/image-png/Screenshot%202026-12-12%20141835.png)

**Total time spent: 1h 30m**

# December 12, 2026 (entry 3): Made a UI for the DS18B20 temp module and and LED strip
<!-- fabricate:entry 6086 -->

****Spent today on the software side. Powered an extra ESP32 that I had with USB, got WLED up, and hooked the custom aquarium dashboard that I made to my home network.****

Tested it both ways. Changed the brightness on the dashboard of my page and it showed up in WLED right away. Then I changed the color in WLED and the dashboard preview picked it up. So the dashboard can send commands and read changes back, which was the whole point. 

The temp sensor is still in works right now, i'm planning on using a esp32 supermini for that. Right now the interface has a temperature placeholder because I don't know yet how i'm going to get readings and graphs up into my webpage.

Still waiting on the LED strip parts, so I couldn't test with actual lights, but it's nice to know the software side works with just the ESP32. Once the strip shows up It should be able to run.

![](https://fabricate.hackclub-assets.com/7dcc6e9443bd943ecadc931c60c0f644e86949117c3a55fc1fce1d5b08e6adcf/image-jpeg/IMG_3925.jpeg)

**Total time spent: 2h**

# December 19, 2026: Small, quick changes inside github.
<!-- fabricate:entry 6941 -->

I added the schematic files for the wiring diagram in the main branch and added some pictures of the website inside of the readme. I also explained to my reviewer how the aquarium.htm was the website file.

![](https://fabricate.hackclub-assets.com/480b6fdc4e8c18213f0cc4eb249e79c158f2f383ba385222bfde1f8a5f1704eb/image-png/Screenshot%202026-12-19%20at%2011.59.07%E2%80%AFAM.png)
![](https://fabricate.hackclub-assets.com/9e9bf3e4115bad4bc2470843121c2ffd20d332ecdb9de7cfa77ce4a18266be88/image-png/Screenshot%202026-12-19%20at%2011.58.54%E2%80%AFAM.png)
![](https://fabricate.hackclub-assets.com/0f0ea9c0b29f7a6c923102c9f5aa5501607e327fff602894d91787a21f08cd4b/image-png/Screenshot%202026-12-19%20at%2011.58.43%E2%80%AFAM.png)

**Total time spent: 18m**
