# Day 1 — ESP32 Blink Test (Virtual Lab Verification)

## 🎯 Purpose
Verify that the Wokwi virtual lab environment is working correctly before starting Project 1 (Industrial Temp & Motor Protection System).

## 🧩 Components Used
- ESP32 DevKit v1 (virtual)
- Onboard LED on GPIO 2
- Serial Monitor @ 115200 baud

## ⚙️ How It Works
- `setup()` initializes Serial communication and sets GPIO 2 as OUTPUT.
- `loop()` toggles GPIO 2 between HIGH and LOW every 500 ms.
- Serial Monitor logs "LED ON" / "LED OFF" for debugging.

## 🚀 How to Run
1. Open the `.ino` file in [Wokwi](https://wokwi.com).
2. Press **▶ Start Simulation**.
3. Open Serial Monitor to view debug output.

## 📸 Result
✅ Simulation verified — LED blinks at 1 Hz (0.5s ON, 0.5s OFF).
✅ Serial output working correctly at 115200 baud.

## 💡 Concepts Covered
- ESP32 GPIO pins (input/output modes)
- Digital HIGH/LOW signal
- `pinMode()` vs `digitalWrite()`
- `setup()` vs `loop()` execution model
- Serial Monitor for debugging
- `#define` for clean code

## 👤 Author
Muhammad Hassan Raza — BSc Electrical Engineering, Riphah International University (2026)
