# 🧠 System Design – Smart Room AI Assistant

This document explains the architecture, flow, and design decisions behind the Smart Room AI Assistant project.

---

## 🎯 Purpose

To build a local AI-powered assistant using JavaScript and Arduino that listens to voice/text commands, reads real-time sensor data, and speaks responses aloud.

---

## 📐 System Architecture

```
[ User (Voice or Text) ]
        ↓
[ Node.js AI Assistant ]
        ↓
[ Serial Command → Arduino ]
        ↓
[ Sensor Data (TEMP / HUMID / DIST) ]
        ↓
[ Node.js Response → TTS / Web UI ]
```

---

## 🔧 Module Breakdown

| Module          | Description |
|-----------------|-------------|
| `index.js`      | Main app controller. Listens for input, processes command, generates response. |
| `serial.js`     | Handles all serial communication with Arduino. |
| `voice.js`      | (Optional) Manages speech-to-text or audio input. |
| `say` (TTS)     | Speaks responses using system TTS. |
| Arduino Sketch  | Reads sensors and responds to text-based commands over Serial. |

---

## 🔁 Command-Response Flow

```text
User Input → "What is the temperature?"

↓

Intent Parser → Matches to "TEMP"

↓

Send Serial Command → Arduino receives "TEMP"

↓

Arduino reads DHT11, sends back temperature (e.g. 24.5)

↓

Assistant parses response → Speaks "The temperature is 24.5 degrees Celsius."
```

---

## 🧩 Voice Recognition Options

- ✅ `readline-sync` for keyboard-based simulation (offline, simple)
- 🔄 Upgrade path: Vosk, Google STT, Web Speech API

---

## 🕹️ Web Interface Expansion (Optional)

Use `Express.js` or `Socket.io` to serve a live dashboard:
- Temperature / humidity graphs
- Live distance reading
- Voice button trigger

---

## 🔋 Hardware I/O Mapping

| Sensor / Module  | Arduino Pin |
|------------------|-------------|
| DHT11            | D2          |
| HC-SR04 Trig     | D9          |
| HC-SR04 Echo     | D10         |
| Serial           | USB         |

---

## 📌 Design Notes

- Modular JS layout for maintainability
- Serial communication uses newline `\n` terminators
- Arduino uses `Serial.readStringUntil('\n')` for command parsing
- Non-blocking loop with `delay(200)` for responsiveness

---

## 🧱 Next Steps

- Add STT for true hands-free use
- Web UI for sensor visualization
- ESP32 port for Wi-Fi integration
