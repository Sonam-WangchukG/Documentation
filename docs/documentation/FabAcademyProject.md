# Fab Academy Project

<p align="center">17.12.2026</p>

<h2 align="center">Dual-Axis Solar Tracker</h2>

![Dual-Axis Solar Tracker](https://drive.google.com/uc?export=view&id=1VOLoKz6N62g1gWd50Mqv1dbwXa0J_wbP)

---

# About My Project

Initially, I came up with three project ideas that could address practical needs in our school and community. I wanted to explore how electronics, sensors and mechanical design could be used to create useful solutions.

## Improved Dual-Axis Solar Tracker

![Improved Dual-Axis Solar Tracker](https://drive.google.com/uc?export=view&id=1QZjFS-57w6KFuJZH_Iv-pPVApg6njCV1)

An improved version of my previous solar tracker project. It would use two stepper motors and four LDR sensors to track sunlight along two axes, allowing the solar panel to adjust its position throughout the day and capture more sunlight.

## Smart Irrigation System

![Smart Irrigation System](https://drive.google.com/uc?export=view&id=10SUsyD28MDv0Or99eaDnDCP3Ui-a_Hwo)

A system that automatically waters plants based on the moisture level of the soil. It would use soil moisture sensors to detect when the soil becomes dry and activate a water pump when needed. I thought this could be useful for the school's farm and gardens by reducing manual watering and unnecessary water use.

## Smart Water Filtration Monitoring System

![Smart Water Filtration Monitoring System](https://drive.google.com/uc?export=view&id=13I7aqKDNocKUyMdIAL9_44-zJ7WgWgm9)

A system that monitors the quality of water after it passes through a filtration system. It would use sensors, such as a turbidity sensor, to measure the clarity of water and identify when further filtration may be needed. I considered this idea because clean water is important in a residential school like TRA.

---

# Why I Chose the Dual-Axis Solar Tracker

After considering all three ideas, I decided to work on the Dual-Axis Solar Tracker. I was inspired by seeing solar panels installed on top of the Dzongs and dormitories, which made me curious about how their efficiency could be improved.

![Solar Tracker Inspiration](https://drive.google.com/uc?export=view&id=1Tr1ug2jjB33apvnfKFVWojhhXSF7vkwL)

Since I had already worked on a solar tracker before, I saw this as an opportunity to improve my previous design. This time, I planned to use two stepper motors instead of my earlier motor arrangement, along with four LDR sensors to detect the direction of sunlight.

I chose this project because it connects with my interest in electronics, engineering and renewable energy while allowing me to turn an earlier idea into a better working prototype.

---

# Circuit Design

I was fortunate to have learned about Wokwi last year during the TechTrek Project, so I was already familiar with the platform. However, I had not used it much and was still unfamiliar with many of its tools and features. Through the process of designing a circuit for the selection process, I got the opportunity to explore the platform further and improve my understanding of how to use it.

**The link to use Wokwi and explore more about it:**

[Wokwi – Online Electronics Simulator](https://wokwi.com/)

**My Circuit Design:**

[View my Dual-Axis Solar Tracker Circuit](https://wokwi.com/projects/483539518837622785)

**The YouTube tutorial I referred to:**

[https://youtu.be/E-8tgX-45ws](https://youtu.be/E-8tgX-45ws)

**My Previous Circuit Design in Tinkercad:**

[https://www.tinkercad.com/things/7sw39ygx1q9-dual-axis-solar-panel](https://www.tinkercad.com/things/7sw39ygx1q9-dual-axis-solar-panel)

## Components Required

### Arduino Uno R3 – 1

Acts as the brain of the system and processes the readings from the LDR sensors.

![Arduino Uno R3](https://drive.google.com/uc?export=view&id=17-QKNboG8_d0ImEauzbX2aiSQciIqcui)

### LDR Sensor Modules – 4

Detect light from four different directions to determine where the solar panel should turn.

![LDR Sensor Modules](https://drive.google.com/uc?export=view&id=1PpxqhX9QwJa65rHGwTAxUSInmAMpbNhW)

### NEMA 17 Stepper Motors – 2

- One for horizontal rotation (azimuth).
- One for vertical movement (elevation).

![NEMA 17 Stepper Motor](https://drive.google.com/uc?export=view&id=1GzdycmUmJL8NcS9GHg3qM4fKyh4phBRr)

### A4988 Motor Drivers – 2

Control the two stepper motors using signals from the Arduino.

![A4988 Motor Driver](https://drive.google.com/uc?export=view&id=1lYpxtvdSSiHFxT6rWEcDLIDup-9J0a4J)

### LCD 1602 with I2C Module – 1

Displays sensor readings or the tracker status.

![LCD Display](https://drive.google.com/uc?export=view&id=1dFFPsSHqjlEoShwcOkvaaIbODd6guLl_)

### Breadboard – 1

Used to connect the different circuit components without soldering.

![Breadboard](https://drive.google.com/uc?export=view&id=1ZVlg1Dl-CpXLH1f4hdN6D5ewd2_UecC5)

### Jumper Wires

Used to establish electrical connections between the different components.

---

# Designing the Circuit and Assembling the Components

## Placing the Components

![Placing the Components](https://drive.google.com/uc?export=view&id=1PMtJJA3jR41Eq8oBgHpI1ls9PhZ4SMjG)

First, assemble the main components, such as the Arduino, photoresistor modules and breadboard.

## Connecting the Power Supply

![Connecting the Power Supply](https://drive.google.com/uc?export=view&id=1GOjCEBefU26-x8UXobdeEOiWpYNh71ZV)

Connect the 5V pin of the Arduino to the positive terminal of the breadboard and the GND pin to the negative terminal.

- Red represents positive power.
- Black represents GND.

## Connecting the LDR Sensor

![Connecting the LDR Sensor](https://drive.google.com/uc?export=view&id=1mEukDEOJfuV7_EJVLpKhJk-RpNkbjO3u)

Now, connect the LDR sensor module to the Arduino so that it can communicate with it.

- Connect VCC to the positive terminal of the breadboard.
- Connect GND to the negative terminal.
- Connect the analogue output pin of the LDR module to an analogue input pin of the Arduino.

## Connecting All Four LDR Sensors

![Connecting All Four LDR Sensors](https://drive.google.com/uc?export=view&id=13S9uDDxMyyT_t5VMkcWd2VrgN6a1njb-)

Repeat the same connections for all four LDR sensors. This allows the system to detect light from four different directions.

## Adding the Stepper Motors and Drivers

![Adding Stepper Motors and Drivers](https://drive.google.com/uc?export=view&id=1jjE-i4ELUXDSRPhuldOUSaA1KRtT2AIy)

Next, add two stepper motors and two A4988 motor drivers. The motor drivers act as an interface between the Arduino and the stepper motors, allowing the Arduino to control their movement.

## Connecting the A4988 Motor Drivers

![Connecting A4988 Motor Drivers](https://drive.google.com/uc?export=view&id=13zuQG5NwG6k7o1aU-u8SZSz9bLowh-A6)

Connect each motor driver to the Arduino, stepper motor and breadboard.

The following connections are used for the driver:

- RST ↔ SLP
- EN → GND
- 1A → A+
- 1B → A−
- 2A → B+
- 2B → B−

Follow the correct pin connections for the motor driver to ensure that the stepper motor operates properly.

## Organising the Wire Colours

![Organising the Wire Colours](https://drive.google.com/uc?export=view&id=1ICu0OXwQhqPGUqYvBj2V2JJ7VjF2wIY5)

To make the circuit easier to understand, I changed the colours of the wires so that the different connections could be identified easily.

- Red – VDD to 5V
- Black – GND to GND
- Orange – STEP to Arduino
- Yellow – DIR to Arduino
- Green – RESET to SLEEP
- Blue – Motor coil connections
- Purple – Sensor signal wires

## Connecting the Second Stepper Motor

![Connecting the Second Stepper Motor](https://drive.google.com/uc?export=view&id=1Ypd2JKRErOgF0bs12CmQmLfYz95vwr9E)

Repeat the same process to connect the second stepper motor and its A4988 driver to the Arduino.

## Connecting the LCD Display

![Connecting the LCD Display](https://drive.google.com/uc?export=view&id=1y3xEARpqEV6YEgOuldZL_mm-CpewxxaB)

Finally, connect the LCD display to the Arduino using the I2C connections. The display helps show the sensor readings and the status of the tracker.

## Final Circuit Design

![Final Circuit Design](https://drive.google.com/uc?export=view&id=1xp_rkhi_roDWBJf5EmPsk9lnYf_mKoO7)

Hooray! The circuit design is complete and the simulation is working properly.

---

# Comparison with My Previous Circuit Design

![Comparison with Previous Circuit Design](https://drive.google.com/uc?export=view&id=1GZgP6nFwHxKjpiI0RmzLsNI2REPzCRIU)

## Code – Got from the Internet, Modified and Debugged with the Help of ChatGPT

```cpp
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// LCD address and dimensions
LiquidCrystal_I2C lcd(0x27, 16, 2);

// Photoresistors
const int TL = A0;
const int TR = A1;
const int BL = A2;
const int BR = A3;

// Motor 1 - Azimuth
const int STEP1 = 2;
const int DIR1 = 3;

// Motor 2 - Elevation
const int STEP2 = 4;
const int DIR2 = 5;

const int tolerance = 50;

void setup() {
  pinMode(STEP1, OUTPUT);
  pinMode(DIR1, OUTPUT);
  pinMode(STEP2, OUTPUT);
  pinMode(DIR2, OUTPUT);

  Serial.begin(9600);

  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("Dual Axis Solar");
  lcd.setCursor(0, 1);
  lcd.print("Tracker Ready");
  delay(2000);
}

void moveMotor(int stepPin, int dirPin, int direction) {
  digitalWrite(dirPin, direction);
  digitalWrite(stepPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(stepPin, LOW);
  delayMicroseconds(10);
}

void loop() {
  int topLeft = analogRead(TL);
  int topRight = analogRead(TR);
  int bottomLeft = analogRead(BL);
  int bottomRight = analogRead(BR);

  int left = (topLeft + bottomLeft) / 2;
  int right = (topRight + bottomRight) / 2;
  int top = (topLeft + topRight) / 2;
  int bottom = (bottomLeft + bottomRight) / 2;

  // Horizontal tracking
  if (left > right + tolerance) {
    moveMotor(STEP1, DIR1, HIGH);
  }
  else if (right > left + tolerance) {
    moveMotor(STEP1, DIR1, LOW);
  }

  // Vertical tracking
  if (top > bottom + tolerance) {
    moveMotor(STEP2, DIR2, HIGH);
  }
  else if (bottom > top + tolerance) {
    moveMotor(STEP2, DIR2, LOW);
  }

  // LCD display
  lcd.setCursor(0, 0);
  lcd.print("L:");
  lcd.print(left);
  lcd.print(" R:");
  lcd.print(right);
  lcd.print("  ");

  lcd.setCursor(0, 1);
  lcd.print("T:");
  lcd.print(top);
  lcd.print(" B:");
  lcd.print(bottom);
  lcd.print("  ");

  delay(100);
}
```

---

# 3D Design

For my 3D model I used Fusion 360. It was a great platform where we design and explore. Through the process I could learn many new features which I didn't know before.

**My 3D Design:**

[View my Dual-Axis Solar Tracker 3D Design](https://a360.co/3Ybpq4r)

**The video I referred to improve my knowledge in Autodesk Fusion design:**

[https://youtu.be/7lKpzGtoQX0](https://youtu.be/7lKpzGtoQX0)

## Steps to Make the Dual-Axis Solar Tracker 2.0

### Sketch Plan

![Sketch Plan](https://drive.google.com/uc?export=view&id=1PHmjIkliw0gAnfCB1wH7o1oqjmWViIB9)

I initially wanted to insert two realistic motors but wasn't able to add them. Instead, I used box-shaped placeholders in the design.

### Base

![Base](https://drive.google.com/uc?export=view&id=1CnjKGAGKeqb4oUUMftviU8SwkTzWv7Pn)

Everything has a base. Therefore, we have to make a rectangular base for the tracker.

### Placeholder for the Stepper Motor

![Stepper Motor Placeholder](https://drive.google.com/uc?export=view&id=18uJEOP7bAH-YVDAnCpOm3stTFDsKtZh8)

Since I could not add an actual stepper motor model, the box on top of the base acts as a placeholder.

### Stepper Motor Design

![Stepper Motor Design](https://drive.google.com/uc?export=view&id=1kI-o66BfzalX-5cRurhK_1DwG3a4B9FU)

A hypothetical design of the stepper motor. I then made a hole in the box.

### Extruding the Hole

![Extruding the Hole](https://drive.google.com/uc?export=view&id=1j-WULCAhwLJuJVK4-r1C7psxM3B1r62k)

Now we have a design of a stepper motor which just acts as a placeholder.

### Rotating Platform

![Rotating Platform](https://drive.google.com/uc?export=view&id=1r6YruETKqM2RhjflCGNR-c1FTPrNmeMb)

Design a circular rotating platform on top of the horizontal-axis stepper motor.

### Vertical Supports

![Vertical Supports](https://drive.google.com/uc?export=view&id=1VYImceGhHhqG-ybPTKcuTmA1kY34Oi5e)

Design two vertical supports from the two end edges, which will support the solar panel frame.

### Vertical Stepper Motor

![Vertical Stepper Motor](https://drive.google.com/uc?export=view&id=1mIGqs7BOgV7JJsmV0CQasm8hBOQKBKc5)

Place a placeholder for a vertical stepper motor on one of the vertical supports. Also, make holes between the vertical supports to later put a horizontal support.

### Horizontal Supports

![Horizontal Supports](https://drive.google.com/uc?export=view&id=1p9m0qPKEEV8robOXPaXizMHd0lD5t2S4)

Now design two horizontal supports using the holes that you made earlier.

### Solar Panel Frame

![Solar Panel Frame](https://drive.google.com/uc?export=view&id=1XGgCyI6Ee4VWbcJYIeJRUD9XiCQz1TD2)

Now design a rectangular frame for the solar panel.

### Final Design

![Final 3D Design](https://drive.google.com/uc?export=view&id=14sm4clMufkXfkEwWoGbL6jLa1LnSdKa2)

Boom! Your design is ready. You can add an image of the solar panel from online, but it should be in PNG format.

---

# Final Comparison with My Previous Design

![Final Design Comparison](https://drive.google.com/uc?export=view&id=1qaEpZuuEKWe2vZjUYtNzPyL6m_iCxYQ4)

Top one – My initial design of the Fab Academy project.

Below one – New one, more improvised.