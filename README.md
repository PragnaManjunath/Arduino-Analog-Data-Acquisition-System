# Arduino Analog Data Acquisition System

An Arduino-based Analog Data Acquisition System that acquires real-time environmental data using analog and digital sensors. The system reads temperature, and humidity values and displays the processed data through the Arduino Serial Monitor.

## Features

- Real-time sensor data acquisition
- Analog-to-Digital Conversion (ADC)
- Temperature and humidity monitoring using DHT11
- Serial Monitor output

## Components Used

### Hardware
- Arduino Uno/Nano
- DHT11 Temperature & Humidity Sensor
- Breadboard
- Jumper Wires

### Software
- Arduino IDE

## Circuit Connections

| Component | Arduino Pin |
|----------|-------------|
| DHT11 Data | Digital Pin 2 |
| VCC | 5V |
| GND | GND |

## Project Files

- `ADC.ino` – Arduino source code

## How to Run

1. Open `ADC.ino` in Arduino IDE.
2. Select the appropriate Arduino board and COM port.
3. Upload the code to the Arduino board.
4. Open the Serial Monitor to view sensor readings.

## Applications

- Environmental monitoring
- Embedded systems learning
- Sensor interfacing
- Data acquisition systems

## Future Improvements

- LCD/OLED display integration
- IoT-based remote monitoring using ESP8266/ESP32
- Cloud-based data logging
- Mobile application integration



