# 🔊 Smart Room AI Assistant (Arduino + JavaScript)

A local, voice-controlled AI assistant that interacts with an Arduino Uno R3 to monitor real-time room conditions — including temperature, humidity, object distance, and time. Built using Node.js, JavaScript, and Arduino C.

---

## 🚀 Features

- 🎙️ Voice command recognition (text input now, voice input optional)
- 🌡️ Reads temperature and humidity using DHT11
- 📏 Measures distance using ultrasonic sensor
- ⏰ Provides real-time clock via PC system time
- 🗣️ Speaks responses aloud using text-to-speech
- 💻 Modular and ready for web or desktop dashboard integration

---

## 🧠 System Overview

```
[ Microphone / Text Input ]
        ↓
[ Node.js AI Assistant ]
        ↓
[ Serial Command → Arduino ]
        ↓
[ Sensor Data → Node.js ]
        ↓
[ Spoken Response / Web UI ]
```

---

## ⚙️ Hardware Requirements

- Arduino Uno R3
- DHT11 temperature & humidity sensor
- HC-SR04 ultrasonic distance sensor
- Jumper wires, breadboard
- USB cable for serial connection

---

## 💾 Software Stack

| Component       | Tool / Library             |
|----------------|-----------------------------|
| Voice Input     | readline-sync (text input) or Vosk (optional) |
| Serial Comm     | `serialport` (Node.js)      |
| Speech Output   | `say` (Text-to-Speech)      |
| AI Logic        | Custom Node.js rules        |
| Time Query      | JavaScript `Date()`         |

---

## 🧪 How to Run

1. **Upload Arduino Firmware**
   - Flash the provided `smart_monitor.ino` sketch to your Arduino Uno.
   - Confirm the sensors are wired correctly and working.

2. **Install Node.js Dependencies**
   ```bash
   npm install
   ```

3. **Edit Serial Port Config**
   - In `serial.js`, set the correct COM port (e.g. `COM3`, `/dev/ttyUSB0`).

4. **Run the Assistant**
   ```bash
   node index.js
   ```

5. **Use Text Commands (e.g.):**
   ```
   You: what's the temperature?
   You: show humidity
   You: what time is it?
   You: check distance
   ```

---

## 🛠️ Example Arduino Commands

| Spoken Phrase         | Serial Command Sent | Arduino Response        |
|------------------------|---------------------|--------------------------|
| "What's the temperature?" | `TEMP`            | `24.0` (°C)              |
| "Check humidity"         | `HUMID`           | `52.0` (%)               |
| "How far is the object?" | `DIST`            | `15.4` (cm)              |

---

## 📈 Future Improvements

- 🔗 Full voice control via Vosk or Google STT
- 🧠 OpenAI integration for conversation
- 🌐 Web dashboard using Express.js + WebSocket
- 📦 Electron desktop version
- ☁️ Cloud sync / ESP32 for wireless IoT

---

## 🙌 Credits

Created by **Kinyanjui Brandly Waweru**  
Powered by Arduino, JavaScript, and caffeine ☕  
GitHub: [@Brand-ly](https://github.com/Brand-ly)

---

## 🧠 License

MIT — use, modify, and build on it freely.
