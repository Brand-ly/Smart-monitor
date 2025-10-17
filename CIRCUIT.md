# 🔌 Circuit Wiring – Smart Room AI Assistant

This document outlines the circuit connections for the Arduino Uno R3 with the DHT11 and HC-SR04 sensors.

---

## 🛠️ Components Required

| Component                  | Quantity |
|----------------------------|----------|
| Arduino Uno R3             | 1        |
| DHT11 Temperature/Humidity | 1        |
| HC-SR04 Ultrasonic Sensor  | 1        |
| Breadboard                 | 1        |
| Jumper Wires               | 6–8      |
| USB Cable (for Serial)     | 1        |

---

## 🔧 Wiring Table

### 🔹 DHT11 Sensor

| DHT11 Pin | Connects To    |
|-----------|----------------|
| VCC       | 5V             |
| GND       | GND            |
| DATA      | D2             |

### 🔹 HC-SR04 Sensor

| HC-SR04 Pin | Connects To    |
|-------------|----------------|
| VCC         | 5V             |
| GND         | GND            |
| TRIG        | D9             |
| ECHO        | D10            |

---

## 📘 Notes

- Use pull-up resistor (10kΩ) on DHT11 data pin if needed.
- Ensure correct orientation of ultrasonic sensor (facing outward).
- Avoid using pins 0 and 1 (used for Serial communication).
- Maintain solid connections for reliable readings.

---

## 📷 Circuit Diagram (Optional)

You can draw this using:
- Fritzing (free breadboard + circuit tool)
- Tinkercad Circuits (online simulator)
- Lucidchart, draw.io (for basic schematic)

---

## ⚠️ Power Notes

- All components powered by Arduino 5V.
- If using more sensors later, consider external power + regulator.

