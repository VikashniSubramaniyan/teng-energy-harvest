<h1 align="center">TENG Energy Harvesting</h1>
<p align="center">Self-powered footwear electronics: obstacle detection and gait sensing on ESP32</p>
<p align="center">
  <img src="https://img.shields.io/badge/MCU-ESP32-blue" alt="ESP32">
  <img src="https://img.shields.io/badge/Energy%20harvesting-TENG-green" alt="TENG">
  <img src="https://img.shields.io/badge/Status-Prototype-lightgrey" alt="Prototype">
  <img src="https://img.shields.io/badge/Visibility-Private-red" alt="Private">
</p>

## Overview
A self-powered wearable for visually impaired and elderly users that runs on energy harvested from walking. A Triboelectric Nanogenerator (TENG) in the sole converts the mechanical energy of each step into electrical energy. The energy is rectified and regulated to power an ESP32, which reads ultrasonic and infrared sensors for obstacle detection and a pressure sensor for basic gait analysis. When an obstacle comes within a set threshold, a vibration motor gives immediate haptic feedback.

Course project (21ECP302L), Department of ECE, SRM Institute of Science and Technology, academic year 2025-26. Guide: Dr. Abanah Shirley J.

## System architecture
Three subsystems work together: energy harvesting, sensing and processing.

<pre>
Footstep -> TENG -> Rectifier -> Voltage regulator (+ capacitor) -> ESP32
                                                                     |
        Ultrasonic sensor (long range) ------------------------------+
        IR sensor (short range, edges, surface changes) --------------+
        Pressure sensor / FSR (gait analysis) --------------------------+
                                                                     |
                                        Vibration motor (haptic alert) + serial output
</pre>

## How it works
- **Energy harvesting:** contact and separation of the triboelectric layers on each step gives an alternating output. A rectifier converts it to DC, a regulator stabilises it for the ESP32 and sensors, and a capacitor can smooth low-activity periods.
- **Obstacle detection:** the ultrasonic sensor measures distance by time of flight. The IR sensor covers nearby objects and surface variations. Using both reduces false detections.
- **Haptic feedback:** the ESP32 compares the measured distance with a threshold and drives the vibration motor when an obstacle is inside it.
- **Gait analysis:** a pressure sensor (FSR) in the sole is read through the ESP32 ADC. Pressure variation and step force are shown on the serial monitor.
- **Software:** Arduino IDE. Setup initialises the GPIO pins, then a continuous loop reads the sensors, evaluates the obstacle logic and reports distance, obstacle status, TENG status and pressure over serial.

## Hardware
| Component | Role |
|---|---|
| TENG | Harvests energy from walking |
| Rectifier, regulator, capacitor | Power conditioning |
| ESP32 | Sensing, processing and control |
| Ultrasonic sensor | Long-range obstacle detection |
| IR sensor | Short-range detection |
| Pressure sensor (FSR) | Foot pressure for gait analysis |
| Vibration motor | Haptic feedback |

## Results
Tested on a breadboard prototype, with the TENG built from conductive layers to simulate contact and separation.
- Applying mechanical input to the TENG powered the ESP32 and indicator LEDs. With no input, the system showed minimal response.
- Obstacles inside the threshold were detected and reported in real time on the LEDs and serial output (for example "Obstacle: YES", "TENG: PRESSED").
- The pressure sensor showed clear differences between idle, light and strong pressure.

## Limitations
- Low current output from the TENG.
- Output fluctuates with irregular walking and applied pressure.
- Sensors are sensitive to environmental conditions.
- A single pressure sensor limits gait accuracy.
- Results are qualitative; this is a breadboard prototype and not a finished product.

## Future scope
Multiple pressure sensors for pressure mapping, machine learning for gait abnormality detection, supercapacitor storage and better power management, richer sensing (LiDAR, ultrasonic arrays, vision), a smartphone app over the ESP32 wireless interface, and full integration into footwear.

## Why this repository is private
The design is being considered for patent protection, so the repository is kept private until that is decided. It currently documents the project; firmware will be added once the sketch is cleaned up.

## Team
Harani S, Shreyaa A Bhargava and Vikashni V S.

## References
1. F. R. Fan, Z. Q. Tian and Z. L. Wang, "Flexible triboelectric generator," Nano Energy, 2012.
2. Z. L. Wang, "Triboelectric nanogenerators as new energy technology and self-powered sensors," Faraday Discussions, 2014.
3. S. Niu and Z. L. Wang, "Theoretical systems of triboelectric nanogenerators," Nano Energy, 2015.
4. X. Pu et al., "Wearable triboelectric nanogenerator for harvesting biomechanical energy from human motion," Advanced Materials, 2016.
