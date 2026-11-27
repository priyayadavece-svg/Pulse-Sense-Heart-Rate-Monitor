# Pulse-Sense: Heart Rate Monitor

## About
Measures heart rate (BPM) in real time using an Arduino Nano and a pulse sensor. The BPM is shown on an OLED display, with an LED and buzzer giving feedback on each heartbeat.

## Components Used
- Arduino Nano
- Pulse sensor
- SSD1306 OLED display (I2C)
- LED with current-limiting resistor
- Buzzer

## Connections
| Component | Pin | Arduino Nano |
|-----------|-----|--------------|
| Pulse sensor | Red (VCC) | 5V |
| Pulse sensor | Black (GND) | GND |
| Pulse sensor | Purple (Signal) | A0 |
| OLED display | GND | GND |
| OLED display | VCC | 5V |
| OLED display | SCL | A5 |
| OLED display | SDA | A4 |
| LED | Anode (+) via resistor | D2 |
| LED | Cathode (-) | GND |
| Buzzer | Positive (+) | D3 |
| Buzzer | Negative (-) | GND |

## How It Works
The pulse sensor detects blood flow changes in the fingertip and sends an analog signal to pin A0. The Arduino counts the beats, calculates BPM, and shows it on the OLED display. The LED blinks and the buzzer beeps with each heartbeat.

## Circuit Diagram
![Circuit Diagram](circuit_diagram.png)

## Demo
https://youtube.com/@priyayadav-wp5db

## Author
Priya R, ECE, Mahendra Engineering College
