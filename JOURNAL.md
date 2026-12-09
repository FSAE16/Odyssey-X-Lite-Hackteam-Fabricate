---
title: "ODYSSEY-X Lite"
github: "https://github.com/FSAE16/Odyssey-X-Lite-Hackteam-Fabricate"
description: "Odyssey-X Lite is a semi-autonomous planetary exploration rover designed to simulate exploration on Mars."
created_at: "December 7, 2026"
total_time: "in progress"
---
## December 9, 2026: First entry journal
Hii! This is my first journal entry. So today, I looked for the components I needed for the Mars Rover. As I'm a beginner it's quite difficult to predict everything I'll need. So what I did was to write down all the missions of OD-XL (shortened name of Odyssey-X Lite) and for each mission, the main component I needed. Here is what I have for now: 
1. The brain of OD-XL --> ESP32-WROOM-32 DevKit
   ![KiCad screenshot](images/ESP.png)
3. Measure of distances to obstacles --> HC-SR04 ultrasonic sensor
   ![KiCad screenshot](images/HC.png)
5. Measure of temperature, humidity, pressure and gas resistance --> BME680 environmental sensor
   ![KiCad screenshot](images/BME.png)
7. It should store datas that have been measured --> MicroSD module
   ![KiCad screenshot](images/images/Capture%20d%27%C3%A9cran%202026-12-09 074452.png)
9. This is not a mission but for voltage regulation --> LM2596 buck converter
    ![KiCad screenshot](images/LM.png)
So I decided to first install Kicad and Onshape and designed PBCs symbole KiCade doesn't have.
KiCad already had a TB6612FNG motor driver so I directly implemented it and placed them on the schematic board.
Next time, I'll start wiring the components between them.


**Total time spent: 1H 49MIN**
