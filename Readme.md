<p align="center">
  <img src="./img.png" alt="Project Banner" width="100%">
</p>

# Smart Obstacle Navigation Robot 🎯

## Basic Details

### Team Name: Dynamic Duo

### Team Members
- Member 1: Soumya Rajan - College of engineering and management punnapara
- Member 2: Pooja Aji - College of engineering and management punnapara

### Hosted Project Link
[mention your project hosted link here]

### Project Description
The Smart Obstacle Navigation Robot moves automatically without human control.
It uses an ultrasonic sensor to detect obstacles and stops when something is in front of it.
Then it scans the surroundings and changes direction to continue moving safely.

### The Problem statement
The Smart Obstacle Navigation Robot solves the problem of collisions in moving systems. Many basic robots or vehicles crash into obstacles because they cannot sense their surroundings. This project provides automatic obstacle detection and safe navigation, reducing damage and improving efficiency without human control.

### The Solution
We solve this problem by using an ultrasonic sensor to continuously measure the distance between the robot and nearby objects.
When an obstacle is detected within a set range, the robot automatically stops, scans left and right using a servo motor, and chooses a clear path.
This allows the robot to navigate safely and avoid collisions without human control.

---

## Technical Details

### Components Used

- Main components:
Arduino UNO
Ultrasonic Sensor (HC-SR04)
Servo Motor (SG90)
L293D Motor Driver Module
2 DC Gear Motors
Robot Chassis with Wheels
Battery (7–9V)
Jumper Wires
- Specifications: 
Microcontroller: 
Arduino UNO (ATmega328P)
Operating Voltage: 5V (Arduino & sensors)
Motor Voltage: 7–12V DC
Obstacle Detection Range: 2 cm to 400 cm (HC-SR04)
Detection Accuracy: ±3 mm
Servo Rotation Range: 0° to 180°
Communication: Serial Monitor (9600 baud rate)
- Tools required: 
Screwdriver
Soldering Iron (if permanent connections needed)
Wire Stripper / Cutter
Breadboard (for testing)
Double-sided tape or screws (for mounting components)

---

## Features

List the key features of your project:
- Feature 1: Autonomous Navigation
The robot moves automatically without any human control.
- Feature 2: Ultrasonic Obstacle Detection
It uses an ultrasonic sensor to measure distance and detect obstacles in real time.
- Feature 3: Servo-Based Scanning System
The servo motor rotates the sensor left and right to scan the surroundings before choosing a new direction.
- Feature 4: Automatic Direction Control
When an obstacle is detected, the robot stops, moves backward, and changes its path to avoid collision.

---

## Implementation

#### Components Required
Arduino UNO (ATmega328P)
Operating Voltage: 5V
Digital I/O Pins: 14
Microcontroller-based control unit
Ultrasonic Sensor (HC-SR04)
Operating Voltage: 5V
Detection Range: 2 cm – 400 cm
Accuracy: ±3 mm
Servo Motor (SG90)
Operating Voltage: 4.8V – 6V
Rotation Angle: 0° – 180°
Used for scanning left and right
Motor Driver Module (L293D)
Motor Supply Voltage: 7V – 12V
Logic Voltage: 5V
Controls two DC motors
DC Gear Motors (2 Units)
Voltage: 6V – 12V
Speed: ~100–300 RPM (depending on model)
Robot Chassis with Wheels and Castor Wheel
Mechanical base for mounting components
Battery (7V–9V or 12V depending on motors)
Power source for motors and Arduino
Jumper Wires and Connecting Cables
For electrical connections

#### Circuit Setup
1 Connect the Ultrasonic Sensor (HC-SR04)
VCC → 5V of Arduino
GND → GND of Arduino
Trig → Digital Pin 9
Echo → Digital Pin 8
2️ Connect the Servo Motor (SG90)
Red wire → 5V
Brown/Black wire → GND
Orange/Yellow wire → Digital Pin 10
3️ Connect the Motor Driver (L293D Module)
IN1 → Arduino Pin 4
IN2 → Arduino Pin 5
IN3 → Arduino Pin 6
IN4 → Arduino Pin 7
OUT1 & OUT2 → Left DC Motor
OUT3 & OUT4 → Right DC Motor
4️ Power Connections
Motor driver motor supply → 7–12V battery
Arduino → USB or 7–9V battery
Connect all GNDs together (Arduino GND + Motor Driver GND + Battery GND)
5️ Final Check
Ensure no loose wires
Verify correct pin connections
Upload the code and test the robot

---

## Project Documentation

#### Schematic & Circuit

circuit.png 

Schematic.png

#### Build Photos

Team.png

Components.png

Build.png

Final.png

---

#### Bill of Materials (BOM)

| Component | Quantity | Specifications | Price | Link/Source |
|-----------|----------|----------------|-------|-------------|
| Arduino Uno | 1 | ATmega328P, 16MHz | ₹450 | [Link] |
| LED | 5 | Red, 5mm, 20mA | ₹5 each | [Link] |
| Resistor | 5 | 220Ω, 1/4W | ₹1 each | [Link] |
| Breadboard | 1 | 830 points | ₹100 | [Link] |
| Jumper Wires | 20 | Male-to-Male | ₹50 | [Link] |
| [Add more...] | | | | |

**Total Estimated Cost:** College MakerSpace 

#### Assembly Instructions

**Step 1: Prepare Components**
(images/assembly-step1.jpg)


**Step 2: Build the Power Supply**
(images/assembly-step2.jpg)

**Step 3: Add Components**
(images/assembly-step3.jpg)


**Step 4: [Continue for all steps...]**

**Final Assembly:**
(images/final-build.jpg)


---

## Project Demo

### Video
https://drive.google.com/file/d/1KXFY8jwpzCFU_QXBXmvR5Dx-oroOHR-8/view?usp=drivesdk

Key Features Demonstrated
The video shows the robot moving autonomously without human control.
It detects obstacles using the ultrasonic sensor and immediately stops when an object is placed in front of it.
The servo motor scans left and right, and the robot automatically turns toward a clear path before continuing its movement.
User Flow
The robot is powered ON.
It starts moving forward automatically.
When an obstacle appears, it stops.
It scans the surroundings.
It changes direction and continues moving safely.
Technical Highlights
Real-time distance measurement using ultrasonic sensing.
Microcontroller-based decision making (Arduino UNO).
Servo-assisted environmental scanning.
Automatic motor control through L293D driver module.

### Additional Demos
[Add any extra demo materials/links - Live site, APK download, online demo, etc.]

---

## Team Contributions

- Pooja Aji: Hardware and Circiut Setup
  Soumya Rajan: Software And Programming
---

## License

This project is licensed under the [MIT] License - see the [LICENSE](LICENSE) file for details.

---

Made with ❤️ at TinkerHub
