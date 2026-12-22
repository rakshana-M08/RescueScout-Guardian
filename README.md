# RescueScout Guardian

**Smart rover for disaster response** · 24-Hour Hackathon 2026 · Safety, Security & Disaster Management

A remotely operated inspection rover concept that helps rescue teams assess collapsed or hard-to-reach spaces before entering.

**Team:** Rithika GK, Sasidaran G, Rakshana M, Rithanya S, Shanmitha D

## Problem
After earthquakes or industrial accidents, rescuers may not be able to see inside damaged buildings. Darkness, smoke, debris and hazardous gases make entry risky.

## Proposed features
- Live video over Wi-Fi (ESP32-CAM)
- Remote movement (DC motors + L298N driver)
- Obstacle distance (HC-SR04)
- Temperature and humidity (DHT11)
- Gas / smoke response (MQ-2)
- Camera panning (SG90 servo)

## Hardware and tools
Arduino Uno (sensor and motor test sketches), ESP32-CAM (camera view only), L298N, 4 DC motors, sensors, servo, protected 2S battery, regulators, chassis, Arduino IDE.

Note: the presentation describes an ESP32-based design; the current build uses an Arduino Uno.

## Estimated prototype budget
₹2,920 – ₹5,550

## Demo
[Watch the demo video](demo.mp4)

## Future improvements
Thermal camera, two-way audio, longer-range link, mapping and data logging, rugged chassis.

## Presentation
[View the slides](RescueScout_Guardian.pptx)

*Educational proof-of-concept, not a certified rescue robot.*
# RescueScout-Guardian