# Omni Bot

3-wheeled omnidirectional robot project with a **Unity** 3D digital twin and **ESP32-WROOM-32** control, supporting **Google Teachable Machine** direction cards, Bluetooth mobile control, and **Praya Labs** (`api.prayalabs.com`) integration.

## Overview

* **Microcontroller:** ESP32-WROOM-32 (Arduino IDE + `ArduinoJson`)
* **Simulation:** Unity 3D digital twin (C#)
* **Drive & Power:** 3-wheel omnidirectional setup with dual motor drivers powered from a single battery source
* **Control Inputs:** Google Teachable Machine direction cards, Bluetooth mobile controller, and `api.prayalabs.com`

## Setup

1. Open the project in **Unity Hub** and load your simulation scene.
2. Open the ESP32 sketch in the **Arduino IDE**, configure Wi-Fi/Bluetooth/API settings and pin mappings, and flash to the **ESP32-WROOM-32**.
3. Run direction card classification in **Teachable Machine** or connect via Bluetooth / `api.prayalabs.com` to test movement.

## Author

* **C. Susheel Kumar** — B.Tech ECE, SRMIST
