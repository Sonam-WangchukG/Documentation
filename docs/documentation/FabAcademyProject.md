<h1 align="center">Fab Academy Project</h1>

<p align="center">17.12.2026</p>

<h2 align="center">Dual-Axis Solar Tracker</h2>

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1VOLoKz6N62g1gWd50Mqv1dbwXa0J_wbP&sz=w800" width="700">
</p>

---

# 1. About My Project

Initially, I came up with three project ideas that could address practical needs in our school and community. I wanted to explore how electronics, sensors and mechanical design could be used to create useful solutions.

### 1.1 Improved Dual-Axis Solar Tracker

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1QZjFS-57w6KFuJZH_Iv-pPVApg6njCV1&sz=w800" width="700">
</p>

An improved version of my previous solar tracker project. It would use two stepper motors and four LDR sensors to track sunlight along two axes, allowing the solar panel to adjust its position throughout the day and capture more sunlight.

### 1.2 Smart Irrigation System

<p align="center">
<img src="https://drive.google.com/thumbnail?id=10SUsyD28MDv0Or99eaDnDCP3Ui-a_Hwo&sz=w800" width="700">
</p>

A system that automatically waters plants based on the moisture level of the soil. It would use soil moisture sensors to detect when the soil becomes dry and activate a water pump when needed. I thought this could be useful for the school's farm and gardens by reducing manual watering and unnecessary water use.

### 1.3 Smart Water Filtration Monitoring System

<p align="center">
<img src="https://drive.google.com/thumbnail?id=13I7aqKDNocKUyMdIAL9_44-zJ7WgWgm9&sz=w800" width="700">
</p>

A system that monitors the quality of water after it passes through a filtration system. It would use sensors, such as a turbidity sensor, to measure the clarity of water and identify when further filtration may be needed. I considered this idea because clean water is important in a residential school like TRA.

# 2. Why I Chose the Dual-Axis Solar Tracker

After considering all three ideas, I decided to work on the Dual-Axis Solar Tracker. I was inspired by seeing solar panels installed on top of the Dzongs and dormitories, which made me curious about how their efficiency could be improved.

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1Tr1ug2jjB33apvnfKFVWojhhXSF7vkwL&sz=w800" width="700">
</p>

Since I had already worked on a solar tracker before, I saw this as an opportunity to improve my previous design. This time, I planned to use two stepper motors instead of my earlier motor arrangement, along with four LDR sensors to detect the direction of sunlight.

I chose this project because it connects with my interest in electronics, engineering and renewable energy while allowing me to turn an earlier idea into a better working prototype.

# 3. Circuit Design

I was fortunate to have learned about Wokwi last year during the TechTrek Project, so I was already familiar with the platform. However, I had not used it much and was still unfamiliar with many of its tools and features. Through the process of designing a circuit for the selection process, I got the opportunity to explore the platform further and improve my understanding of how to use it.

**The link to use Wokwi and explore more about it:**  
[Wokwi – Online Electronics Simulator](https://wokwi.com/)

**My Circuit Design:**  
[View my Dual-Axis Solar Tracker Circuit](https://wokwi.com/projects/483539518837622785)

**The YouTube tutorial I referred to:**  
[Click here to watch the YouTube tutorial](https://youtu.be/E-8tgX-45ws)

**My Previous Circuit Design in Tinkercad:**  
[View my previous Dual-Axis Solar Tracker circuit](https://www.tinkercad.com/things/7sw39ygx1q9-dual-axis-solar-panel)

## 3.1 Components Required

### 1. Arduino Uno R3 – 1

Acts as the brain of the system and processes the readings from the LDR sensors.

<p align="center">
<img src="https://drive.google.com/thumbnail?id=17-QKNboG8_d0ImEauzbX2aiSQciIqcui&sz=w800" width="700">
</p>

### 2. LDR Sensor Modules – 4

Detect light from four different directions to determine where the solar panel should turn.

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1PpxqhX9QwJa65rHGwTAxUSInmAMpbNhW&sz=w800" width="700">
</p>

### 3. NEMA 17 Stepper Motors – 2

- One for horizontal rotation (azimuth).
- One for vertical movement (elevation).

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1GzdycmUmJL8NcS9GHg3qM4fKyh4phBRr&sz=w800" width="700">
</p>

### 4. A4988 Motor Drivers – 2

Control the two stepper motors using signals from the Arduino.

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1lYpxtvdSSiHFxT6rWEcDLIDup-9J0a4J&sz=w800" width="700">
</p>

### 5. LCD 1602 with I2C Module – 1

Displays sensor readings or the tracker status.

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1dFFPsSHqjlEoShwcOkvaaIbODd6guLl_&sz=w800" width="700">
</p>

### 6. Breadboard – 1

Used to connect the different circuit components without soldering.

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1ZVlg1Dl-CpXLH1f4hdN6D5ewd2_UecC5&sz=w800" width="700">
</p>

### 7. Jumper Wires

Used to establish electrical connections between the different components.

# 4. Designing the Circuit and Assembling the Components

### Step 1: Placing the Components

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1PMtJJA3jR41Eq8oBgHpI1ls9PhZ4SMjG&sz=w800" width="700">
</p>

First, assemble the main components, such as the Arduino, photoresistor modules and breadboard.

### Step 2: Connecting the Power Supply

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1GOjCEBefU26-x8UXobdeEOiWpYNh71ZV&sz=w800" width="700">
</p>

Connect the 5V pin of the Arduino to the positive terminal of the breadboard and the GND pin to the negative terminal.

- Red represents positive power.
- Black represents GND.

### Step 3: Connecting the LDR Sensor

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1mEukDEOJfuV7_EJVLpKhJk-RpNkbjO3u&sz=w800" width="700">
</p>

Now, connect the LDR sensor module to the Arduino so that it can communicate with it.

- Connect VCC to the positive terminal of the breadboard.
- Connect GND to the negative terminal.
- Connect the analogue output pin of the LDR module to an analogue input pin of the Arduino.

### Step 4: Connecting All Four LDR Sensors

<p align="center">
<img src="https://drive.google.com/thumbnail?id=13S9uDDxMyyT_t5VMkcWd2VrgN6a1njb-&sz=w800" width="700">
</p>

Repeat the same connections for all four LDR sensors. This allows the system to detect light from four different directions.

### Step 5: Adding the Stepper Motors and Drivers

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1jjE-i4ELUXDSRPhuldOUSaA1KRtT2AIy&sz=w800" width="700">
</p>

Next, add two stepper motors and two A4988 motor drivers. The motor drivers act as an interface between the Arduino and the stepper motors, allowing the Arduino to control their movement.

### Step 6: Connecting the A4988 Motor Drivers

<p align="center">
<img src="https://drive.google.com/thumbnail?id=13zuQG5NwG6k7o1aU-u8SZSz9bLowh-A6&sz=w800" width="700">
</p>

Connect each motor driver to the Arduino, stepper motor and breadboard.

The following connections are used for the driver:

- RST ↔ SLP
- EN → GND
- 1A → A+
- 1B → A−
- 2A → B+
- 2B → B−

Follow the correct pin connections for the motor driver to ensure that the stepper motor operates properly.

### Step 7: Organising the Wire Colours

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1ICu0OXwQhqPGUqYvBj2V2JJ7VjF2wIY5&sz=w800" width="700">
</p>

To make the circuit easier to understand, I changed the colours of the wires so that the different connections could be identified easily.

- Red – VDD to 5V
- Black – GND to GND
- Orange – STEP to Arduino
- Yellow – DIR to Arduino
- Green – RESET to SLEEP
- Blue – Motor coil connections
- Purple – Sensor signal wires

### Step 8: Connecting the Second Stepper Motor

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1Ypd2JKRErOgF0bs12CmQmLfYz95vwr9E&sz=w800" width="700">
</p>

Repeat the same process to connect the second stepper motor and its A4988 driver to the Arduino.

### Step 9: Connecting the LCD Display

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1y3xEARpqEV6YEgOuldZL_mm-CpewxxaB&sz=w800" width="700">
</p>

Finally, connect the LCD display to the Arduino using the I2C connections. The display helps show the sensor readings and the status of the tracker.

### Step 10: Final Circuit Design

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1xp_rkhi_roDWBJf5EmPsk9lnYf_mKoO7&sz=w800" width="700">
</p>

Hooray! The circuit design is complete and the simulation is working properly.

# 5. Comparison with My Previous Circuit Design

<p align="center">
<img src="https://drive.google.com/thumbnail?id=1GZgP6nFwHxKjpiI0RmzLsNI2REPzCRIU&sz=w800" width="800">
</p>

**