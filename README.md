🔌 Arduino Analog Data Acquisition System

📌 Project Overview

This project implements an Arduino-based Analog Data Acquisition System that collects real-world sensor data and converts analog signals into digital values using ADC. The system monitors soil moisture, temperature, and humidity for environmental sensing applications.


🎯 Objectives

* Convert analog sensor signals into digital data
  
* Monitor environmental parameters in real time
  
* Learn ADC interfacing with microcontrollers
  
* Display sensor data via Serial Monitor


⚙️ Components Used

* Arduino Uno/Nano
* DHT11 Temperature & Humidity Sensor
* Soil Moisture Sensor
* Breadboard & Jumper Wires
*Software: Arduino IDE

🔌 Circuit Connections

* DHT11 Data Pin → Digital Pin 2
* Soil Moisture Sensor → Analog Pin A0
* VCC → 5V
* GND → Ground


 💻 Code

Main Arduino code available in:
ADC.ino


▶️ Working Principle

Sensors generate analog signals based on environmental conditions.
The Arduino ADC converts these signals into digital values which are processed and displayed through the Serial Monitor.


