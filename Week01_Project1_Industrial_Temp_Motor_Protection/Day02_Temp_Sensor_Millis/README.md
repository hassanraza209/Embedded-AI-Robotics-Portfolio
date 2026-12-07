# Day 2 — DHT22 Temperature Reading & Non-Blocking Timer

## 🎯 Purpose
Learn how to interface a digital temperature sensor (DHT22) and implement a non-blocking timer using `millis()` instead of `delay()`.

## 🧩 Components Used
- ESP32 DevKit v1
- DHT22 Temperature & Humidity Sensor
- LED (representing a motor for future logic)
- 220Ω Resistor
- Serial Monitor @ 115200 baud

## ⚙️ How It Works
- The `DHT` library is used to communicate with the sensor.
- `millis()` acts as a stopwatch to read the temperature exactly every 1 second without blocking the CPU.
- `isnan()` is used for error handling to ensure the sensor sends valid data.
- The LED is currently kept OFF, waiting for threshold logic on Day 3.

## 🚀 How to Run
1. Open the `.ino` file in [Wokwi](https://wokwi.com).
2. Press **▶ Start Simulation**.
3. Open Serial Monitor. Temperature updates every second.
4. Click on the DHT22 sensor in Wokwi to change temperature/humidity values and see live updates.

## 📸 Result
✅ Temperature reads successfully at 1Hz frequency.
✅ Serial Monitor displays accurate values (e.g., `Temp: 41.60 C`).
✅ Wiring verified: DHT22 Data on GPIO 15, LED on GPIO 2.

## 💡 Concepts Covered
- `millis()` vs `delay()` (Non-blocking programming)
- Interfacing digital sensors (DHT22)
- Using external libraries (`Adafruit DHT library`)
- Error handling using `isnan()`

## 👤 Author
Muhammad Hassan Raza — BSc Electrical Engineering, Riphah International University (2026)
