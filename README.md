# smoke-detector-arduino
Smoke detection system using gas sensor with Arduino and Tinkercad
# Smoke Detection System using Arduino

## Description

This project demonstrates how to detect smoke or gas using a sensor (MQ-2) with Arduino. When smoke is detected, an alert is triggered using LEDs and a buzzer.

## Components Used

* Arduino Uno
* Gas Sensor (MQ-2)
* Buzzer
* Red LED
* Green LED
* Resistors (220Ω, 10kΩ)
* Breadboard
* Jumper wires

## Working

The MQ-2 sensor detects smoke or gas concentration in the air and sends an analog signal to the Arduino. When the value exceeds a certain threshold:

* Red LED turns ON (alert)
* Green LED turns OFF
* Buzzer starts beeping

When no smoke is detected:

* Green LED remains ON
* Red LED stays OFF
* Buzzer remains OFF

## Circuit Diagram

![Circuit](images/smoke.png)

## Code

The code is available here: [smoke.ino](smoke.ino)

## Applications

* Fire detection systems
* Gas leakage detection
* Safety alarms

## Author

HimagnaMovva27
