# Industrial Gas Leakage Detection and Automatic Ventilation System

## Project Overview

An ESP32-based Industrial Gas Leakage Detection System designed to monitor gas levels and provide automatic alerts during potential gas leakage conditions.

The system uses an MQ-2 gas sensor to detect changes in gas levels. When the sensor reading exceeds a predefined threshold, the ESP32 activates a buzzer, warning LED and relay-controlled ventilation signal. An OLED display provides real-time monitoring information.

The project is developed and simulated using Wokwi.

## Features

- Real-time gas level monitoring using MQ-2 sensor.
- ESP32-based embedded control system.
- OLED display for sensor readings and system status.
- Automatic gas leakage detection using threshold-based logic.
- Buzzer-based warning system.
- Red and green LED status indicators.
- Relay-based ventilation control.
- Custom Wokwi fan chip for ventilation status simulation.

## Components Used

| Component | Purpose |
|---|---|
| ESP32 DevKit V1 | Main controller |
| MQ-2 Gas Sensor | Gas detection |
| OLED SSD1306 | Display |
| Red LED | Warning indication |
| Green LED | Normal indication |
| Buzzer | Audio alert |
| Relay Module | Ventilation control |
| Custom Wokwi Chip | Fan status simulation |

## GPIO Pin Configuration

| Component | ESP32 GPIO |
|---|---|
| MQ-2 Analog Output | GPIO 34 |
| Green LED | GPIO 25 |
| Red LED | GPIO 26 |
| Buzzer | GPIO 27 |
| Relay IN | GPIO 14 |
| Fan Chip IN | GPIO 14 |
| OLED SDA | GPIO 21 |
| OLED SCL | GPIO 22 |

## Working Principle

1. The MQ-2 sensor continuously provides an analog gas-level reading.
2. The ESP32 processes the sensor reading.
3. The reading is compared against a predefined threshold.
4. Under normal conditions, the green LED remains ON.
5. When the threshold is exceeded, the red LED and buzzer are activated.
6. The relay is triggered to simulate automatic ventilation.
7. The OLED displays the gas reading and current system status.

## Software and Technologies

- Embedded C/C++
- ESP32
- Arduino Framework
- Wokwi Simulator
- Adafruit SSD1306 Library
- Adafruit GFX Library
- GPIO and ADC Interfacing
- I2C Communication

## Simulation

**Wokwi Project:** [https://wokwi.com/projects/483174154660193281]

## Project Status

Currently developing and testing the integrated Wokwi simulation.

## Future Improvements

- IoT-based remote monitoring dashboard.
- Cloud-based gas-level data logging.
- Sensor fault detection.
- Advanced alert notifications.
- Improved ventilation simulation.

## Important Safety Note

This is an educational simulation project. Sensor readings are not calibrated gas concentrations in PPM. The prototype is not certified for industrial safety applications.

## Author

Praveen Ananth K

Electronics and Communication Engineering Student

**Areas of Interest:** Embedded Systems | IoT | Automation | Electronics
