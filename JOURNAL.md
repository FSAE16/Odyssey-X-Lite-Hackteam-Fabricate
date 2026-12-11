---
title: "ODYSSEY-X Lite"
github: "https://github.com/FSAE16/Odyssey-X-Lite-Hackteam-Fabricate"
description: "Odyssey-X Lite is a semi-autonomous planetary exploration rover designed to simulate exploration on Mars."
created_at: "December 7, 2026"
total_time: "3h 33min 52s"
---
## December 9, 2026: First entry journal
Hii! This is my first journal entry. So today, I first installed Kicad and Onshape. I looked for the components I needed for the Mars Rover. As I'm a beginner it's quite difficult to predict everything I'll need. So what I did was to write down all the missions of OD-XL (shortened name of Odyssey-X Lite) and for each mission, the main component I needed. Here is what I designed for now: 
1. The brain of OD-XL --> ESP32-WROOM-32 DevKit
![KiCad screenshot](images/ESP.png)
2. Measure of distances to obstacles --> HC-SR04 ultrasonic sensor
![KiCad screenshot](images/HC.png)
3. Measure of temperature, humidity, pressure and gas resistance --> BME680 environmental sensor
![KiCad screenshot](images/BME.png)
4. It should store datas that have been measured --> MicroSD module
![KiCad screenshot](images/MS.png)
5. This is not a mission but for voltage regulation --> LM2596 buck converter
![KiCad screenshot](images/LM.png)
KiCad already had a TB6612FNG motor driver so I directly implemented it and placed them on the schematic board.
Total time spent: 1h 49min
**Total time spent: 1H 49MIN**

---

## December 10, 2026: Wiring [Part 1]
I had some time to think about my BOM, and I'll do it after completely finishing. Today, I started to study the different components and how they should be wired. Ain't gonna lie, it's super hard to determine where each pins should be connected, so I researched on google the pinout diagram of each component.
1. HC-SR04 pins
   
   ![KiCad screenshot](images/HC-diag.jpg)
   
2. BME680 pins
   
   ![KiCad screenshot](images/BME-diag.jpg)
   
3. MicroSD pins
   
   ![KiCad screenshot](images/MS-diag.jpg)
   
4. LM2596 pins
   
   ![KiCad screenshot](images/LM-diag.jpg)
   
I'm still not very sure that I'm doing everything right but I keep going. I'm first drawing everything on my notes for the wiring before doing it on KiCad.
**Total time spent: 1H 44MIN 52s**
---
## December 11, 2026: Wiring [Part 2]
Today I did not have much time to work on OD-XL due to atrocious Physics homework (elastic and gravitational potential energy ȚxȚ). But I still managed to wire some components.
![Samsungnote screenshot](images/Schematic.pdf)
You might be asking why do I have 2 motor drivers...well I'm considering using two instead of one because it gives me independant control of the 4 wheels and that's way cooler....
**Total time spent: 1H 25min 12s**
