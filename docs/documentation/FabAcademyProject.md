<h1 align="center">Fab Academy Project</h1>

<p align="center">17.12.2026</p>

<h2 align="center">Dual Axis Solar Tracker</h2>

<p align="center">
  <img src="https://drive.google.com/thumbnail?id=1VOLoKz6N62g1gWd50Mqv1dbwXa0J_wbP&sz=w800" width="800">
</p>

<br>

# About My Project

Initially, I came up with three project ideas that could address practical needs in our school and community. I wanted to explore how electronics, sensors and mechanical design could be used to create useful solutions.
### 1. Improved Dual-Axis Solar Tracker

![DEGER-3000NT-1024x767](https://drive.google.com/thumbnail?id=1QZjFS-57w6KFuJZH_Iv-pPVApg6njCV1&sz=w800)

An improved version of my previous solar tracker project. It would use two stepper motors and four LDR sensors to track sunlight along two axes, allowing the solar panel to adjust its position throughout the day and capture more sunlight.


### 2. Smart Irrigation System

![js6676907-fig-0004-m](https://drive.google.com/thumbnail?id=10SUsyD28MDv0Or99eaDnDCP3Ui-a_Hwo&sz=w800)

A system that automatically waters plants based on the moisture level of the soil. It would use soil moisture sensors to detect when the soil becomes dry and activate a water pump when needed. I thought this could be useful for the school's farm and gardens by reducing manual watering and unnecessary water use.


### 3. Smart Water Filtration Monitoring System

![Water-Quality-Monitoring-ESP32-780x439](https://drive.google.com/thumbnail?id=13I7aqKDNocKUyMdIAL9_44-zJ7WgWgm9&sz=w800)

A system that monitors the quality of water after it passes through a filtration system. It would use sensors, such as a turbidity sensor, to measure the clarity of water and identify when further filtration may be needed. I considered this idea because clean water is important in a residential school like TRA.
<br>

## Why I Chose the Dual-Axis Solar Tracker

After considering all three ideas, I decided to work on the Dual-Axis Solar Tracker. I was inspired by seeing solar panels installed on top of the Dzongs and dormitories, which made me curious about how their efficiency could be improved.

![Comparison-between-Fixed-and-Simple-Solar-Tracking-Systems](https://drive.google.com/thumbnail?id=1Tr1ug2jjB33apvnfKFVWojhhXSF7vkwL&sz=w800)

Since I had already worked on a solar tracker before, I saw this as an opportunity to improve my previous design. This time, I planned to use two stepper motors instead of my earlier motor arrangement, along with four LDR sensors to detect the direction of sunlight. I chose this project because it connects with my interest in electronics, engineering and renewable energy while allowing me to turn an earlier idea into a better working prototype.

<br><br>
## Circuit Design
<br>
I was fortunate to have learned about Wokwi last year during the TechTrek Project, so I was already familiar with the platform. However, I had not used it much and was still unfamiliar with many of its tools and features. Through the process of designing a circuit for the selection process, I got the opportunity to explore the platform further and improve my understanding of how to use it.

**The link to use Wokwi and explore more on it:**  
[Wokwi – Online Electronics Simulator](https://wokwi.com/)

**My Circuit Design:**  
[View my Dual-Axis Solar Tracker Circuit](https://wokwi.com/projects/483539518837622785)

**The Youtube I referred to:**  
[Click here to watch the YouTube tutorial](https://youtu.be/E-8tgX-45ws)

**My Previous Circuit design in Tinkercad**
https://www.tinkercad.com/things/7sw39ygx1q9-dual-axis-solar-panel
### Components needed :
1. *Arduino Uno R3 – 1*
 Acts as the brain of the system and processes the LDR readings.
![Screenshot_2026-12-17_at_6.21.15_PM](https://drive.google.com/thumbnail?id=17-QKNboG8_d0ImEauzbX2aiSQciIqcui&sz=w800)

2. *LDR sensors – 4*
 Detect light from four different directions to determine where the panel should turn.
![Screenshot_2026-12-17_at_6.21.33_PM](https://drive.google.com/thumbnail?id=1PpxqhX9QwJa65rHGwTAxUSInmAMpbNhW&sz=w800)

3. *NEMA 17 stepper motors – 2*
 - One for horizontal rotation (azimuth).
- One for vertical movement (elevation).
![Screenshot_2026-12-17_at_6.22.10_PM](https://drive.google.com/thumbnail?id=1GzdycmUmJL8NcS9GHg3qM4fKyh4phBRr&sz=w800)

4. *A4988 motor drivers – 2*
 Control the two stepper motors using signals from the Arduino.
![Screenshot_2026-12-17_at_6.22.31_PM](https://drive.google.com/thumbnail?id=1lYpxtvdSSiHFxT6rWEcDLIDup-9J0a4J&sz=w800)

5. LCD 1602 with I2C module – 1
 Displays sensor readings or the tracker status.
![Screenshot_2026-12-17_at_6.21.55_PM](https://drive.google.com/thumbnail?id=1dFFPsSHqjlEoShwcOkvaaIbODd6guLl_&sz=w800)

6. *Breadboard – 1*
 For connecting circuit components.
![Screenshot_2026-12-17_at_6.22.56_PM](https://drive.google.com/thumbnail?id=1ZVlg1Dl-CpXLH1f4hdN6D5ewd2_UecC5&sz=w800)

7. *Jumper wires*
 For electrical connections.

### Designing the Cuircuit and Assembling

Step 1.
![Screenshot_2026-12-16_092449](https://drive.google.com/thumbnail?id=1PMtJJA3jR41Eq8oBgHpI1ls9PhZ4SMjG&sz=w800)Firstly assemble the components such as Arduino,Photoresistors and a bread board

Step 2.
![Screenshot_2026-12-16_092653](https://drive.google.com/thumbnail?id=1GOjCEBefU26-x8UXobdeEOiWpYNh71ZV&sz=w800)Connect the 5V power to the positive terminal of the Bread board and the GND with the Negative terminal of the board. (Power is RED and GND is BLACK)

Step 3.
![Screenshot_2026-12-16_093036](https://drive.google.com/thumbnail?id=1mEukDEOJfuV7_EJVLpKhJk-RpNkbjO3u&sz=w800)Now we have to connect the Photoresistor with the Arduino to communicate. Connect the VCC of the Photoresistor with the Positive terminal of the Bread board for power, GND with the negative terminal of the board and the Analogue Output Pin of the LDR with the Analogue input pin of the Arduino.

Step 4.
![Screenshot_2026-12-16_093012](https://drive.google.com/thumbnail?id=13S9uDDxMyyT_t5VMkcWd2VrgN6a1njb-&sz=w800) Connect that way for all the 4 Photoresistors as light needs to be detected from all the 4 directions.

Step 5.
![Screenshot_2026-12-16_093524](https://drive.google.com/thumbnail?id=1jjE-i4ELUXDSRPhuldOUSaA1KRtT2AIy&sz=w800)Now add Two Stepper motors and Two A4988 motor drivers which acts as a bridge between the Arduino and the Stepper Motor.

Step 6.
![Screenshot_2026-12-16_095004](https://drive.google.com/thumbnail?id=13zuQG5NwG6k7o1aU-u8SZSz9bLowh-A6&sz=w800)Connect the Motor driver with the Arduino, with the Stepper Motor and the Bread Board
RST ↔ SLP
EN → GND
1A → A+
1B → A−
2A → B+
2B → B−
Follow this order for the proper connection of the Motor Driver.

Step 7. 
![Screenshot_2026-12-16_095111](https://drive.google.com/thumbnail?id=1ICu0OXwQhqPGUqYvBj2V2JJ7VjF2wIY5&sz=w800)Also to clearly see the different wire connections, we can change the colour to recognize them.
- Red (VDD → 5V)
- Black(GND → GND)
- Orange(STEP → Arduino)
-  Yellow(DIR → Arduino)
-  Green(RESET → SLEEP)
-  Blue(Motor coil connections)
-  Purple(Sensor signal wires)

Step 8. 
![Screenshot_2026-12-16_095734](https://drive.google.com/thumbnail?id=1Ypd2JKRErOgF0bs12CmQmLfYz95vwr9E&sz=w800)Connect with the other Stepper motor.

Step 9.
![Screenshot_2026-12-16_100018](https://drive.google.com/thumbnail?id=1y3xEARpqEV6YEgOuldZL_mm-CpewxxaB&sz=w800)Connect the LCD with the Arduino to display the readings.

Step 10.
![Screenshot_2026-12-16_100329](https://drive.google.com/thumbnail?id=1xp_rkhi_roDWBJf5EmPsk9lnYf_mKoO7&sz=w800)Horray! Your design is ready and it is working properly.

### Comparison with my Previous Circuit Design.
![Untitled_Design](https://drive.google.com/thumbnail?id=1GZgP6nFwHxKjpiI0RmzLsNI2REPzCRIU&sz=w800)Upper on in Tinkercad 
Below in Wokwi








