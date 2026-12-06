# ESP32-C3 I/O Relay Development Board ⚡

A professional, modular, production-grade I/O and relay controller board powered by **ESP32-C3** and **ESP-IDF**. It features dual Wi-Fi (STA/AP fallback), real-time WebSocket communication, a local SPIFFS web application, a physical OLED status display, a CAN bus (TWAI) communication layer, and robust I2C peripheral management (MCP23017 for 8-channel relays/inputs and INA3221 for multi-channel voltage/sensor monitoring).

[![Get on Tindie](https://img.shields.io/badge/Get%20on-Tindie-0077b5?style=for-the-badge)](https://www.tindie.com/products/smuqdev/esp32-c3-heavy-duty-can-ina3221-relay-dev-board/)
[![Get on Lectronz](https://img.shields.io/badge/Get%20on-Lectronz-ff6600?style=for-the-badge)](https://www.lectronz.com/products/esp32-c3-i-o-dev-board-can-ina3221)

---

## 📸 Gallery

| Physical Relay Board & OLED Display | Web Application Control UI |
| :---: | :---: |
| *![alt text](image-1.png) | ![alt text](image.png) |

---

## 🔌 Pinout & Wiring Connections

| Interface / Peripheral | ESP32-C3 Pin | Description |
| :--- | :--- | :--- |
| **I2C Bus (SCL)** | `GPIO 4` | I2C Clock (shared by MCP23017, INA3221, OLED) |
| **I2C Bus (SDA)** | `GPIO 5` | I2C Data (shared by MCP23017, INA3221, OLED) |
| **MCP23017 Interrupt** | `GPIO 3` | Hardware input change interrupt (active-low with pull-up) |
| **CAN Bus (TWAI TX)** | `GPIO 7` | Transmit data line to CAN transceiver |
| **CAN Bus (TWAI RX)** | `GPIO 6` | Receive data line from CAN transceiver |
| **Power Supply / Rails** | `+3.3V / GND` | Logic power supply from onboard regulator |

---

## 🛠️ Hardware Architecture

- **Microcontroller:** ESP32-C3 (RISC-V single-core).
- **I2C Peripherals (400kHz):**
  - **MCP23017:** 16-bit I/O expander handling 8 relay outputs and 8 digital inputs with hardware interrupt routing on **GPIO3** (including software debouncing).
  - **INA3221:** Triple-channel high-side current/voltage monitor for power rail and sensor monitoring.
  - **OLED Display (128x64 / SSD1306):** Real-time system status rendering using a custom 5x7 font engine.
- **CAN Bus (TWAI):** 500kbps interface with automated heartbeat broadcasting, frame error counters, and bus-off auto-recovery.
- **Network & Storage:** Dual STA/AP mode with automatic fallback to an AP access point and SPIFFS flash storage serving the responsive frontend web application.

### 12 V automotive applications and INA3221 input protection

The board can be used for prototyping with nominal 12 V automotive systems. Vehicle electrical systems can produce electrical noise and voltage transients that exceed the INA3221's input limits. The INA3221 supports bus-voltage measurements from 0 V to 26 V, with an absolute maximum input range of -0.3 V to +26 V. Add appropriately designed automotive input-protection and filtering circuitry to each monitored supply before connecting it to the INA3221, and verify that it keeps the input within these limits under expected operating and transient conditions. A nominal 12 V rating alone does not provide sufficient protection. This development board is not automotive-certified; provide any additional protection required by your application.

---

## 📂 Project Structure

```text
camper_relay_tst/
├── CMakeLists.txt             # Root build configuration
├── partitions.csv             # Custom partition table (SPIFFS storage)
├── secrets_tmp.h              # Credentials template (copy to secrets.h)
├── webapp/                    # Frontend assets (HTML, CSS, JS)
│   ├── index.html
│   ├── styles.css
│   └── app.js
├── main/                      # Entry point & startup sequence
│   ├── CMakeLists.txt
│   └── main.c
└── components/                # Modular ESP-IDF components
    ├── can_bus/               # TWAI driver, filters, and state handlers
    ├── peripherals/           # I2C bus, INA3221 polling, MCP23017 ISR, OLED rendering
    └── wifi_webserver/        # Wi-Fi STA/AP manager, SPIFFS file server, WebSocket (/ws)