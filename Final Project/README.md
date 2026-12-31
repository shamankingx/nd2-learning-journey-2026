# AirSense Edge

**On-device Indoor Air Quality (IAQ) monitoring and $CO_2$ forecasting system powered by Edge AI on ESP32-S3, complete with a Web Portal and Desktop Provisioning App.**

![Platform](https://img.shields.io/badge/Platform-ESP32--S3%20\(ES3C28P\)-blue) ![Firmware](https://img.shields.io/badge/Firmware-ESP--IDF%20%7C%20LVGL-green) ![Edge AI](https://img.shields.io/badge/Edge%20AI-INT8%20%7C%20ESP--NN%20%2F%20ESP--DL-orange) ![Stack](https://img.shields.io/badge/Stack-TypeScript%20%7C%20React%20%7C%20Node.js%20%7C%20PostgreSQL-informational) ![Status](https://img.shields.io/badge/Status-Concept%20%26%20Planning-yellow)

> **Project Status Notice:** AirSense Edge is currently in the **concept and pre-prototype planning phase**. Hardware specifications are referenced from manufacturer datasheets (ES3C28P, Sensirion SCD41, Plantower PMS5003, Sensirion SPS30), while performance metrics, power budgets, and Edge AI benchmarks listed below are engineering planning targets to be validated through physical hardware testing.

---

## Overview

**AirSense Edge** helps building operators, offices, schools, and laboratories know *before* a room becomes stuffy—not after occupants feel uncomfortable. Built on an all-in-one **ESP32-S3 (ES3C28P)** display board paired with $CO_2$, temperature, humidity, and PM2.5 sensors, it runs lightweight **INT8 Edge AI** models directly on the chip to forecast $CO_2$ levels 15–30 minutes ahead, estimate room occupancy ranges without cameras or microphones, and detect sensor faults—even when Wi-Fi is offline.

### Core Components

1. **AirSense Station (Hardware):** Wall-mounted ES3C28P unit with a 2.8" capacitive touchscreen, Sensirion SCD41 ($CO_2$/Temp/RH), UART PM2.5 sensor, MicroSD slot, RGB status LED, speaker, and LiPo backup battery inside a thermally isolated, ventilated enclosure.
2. **AirSense Firmware & Edge AI:** Dual-core C/C++ firmware built on **ESP-IDF** and **LVGL**. Runs quantized **INT8** models (ESP-NN / ESP-DL) on-device every minute for $CO_2$ forecasting, privacy-preserving occupancy estimation, and sensor anomaly detection, with fail-safe signed OTA updates.
3. **AirSense Portal (Web Dashboard):** Full-stack TypeScript platform (Node.js, MQTT, PostgreSQL, React) offering building floorplans, real-time and 24-hour trends, 15–30 minute $CO_2$ forecast curves, early-warning alerts, model version management, and PDF/CSV reporting.
4. **AirSense Desk (Desktop App):** Cross-platform desktop utility (Electron / Tauri, targeting Windows) that connects via USB-C serial for offline-capable device registration, Wi-Fi provisioning, sensor calibration, health diagnostics, SD card CSV export, and firmware/model flashing.

---

## Key Features

* **Proactive $CO_2$ Forecasting (15–30 Min Ahead):** Warns facility staff to open ventilation *before* air quality crosses unhealthy thresholds.
* **Privacy-Preserving Occupancy Estimation:** Infers room occupancy buckets (`0`, `1–5`, `6–15`, `>15` people) solely from $CO_2$ dynamics—**no cameras or microphones** are used.
* **Sensor Anomaly Detection:** Automatically distinguishes stuck readings or blocked air vents from genuinely empty rooms.
* **Offline Resilience:** Continues forecasting, displaying alerts locally, and logging to MicroSD during network outages, backfilling telemetry automatically once reconnected.
* **Zero-Cloud-Inference Cost & Privacy:** Raw high-frequency data stays on-device; only summary telemetry and forecasts are transmitted over TLS/MQTT.
* **Fail-Safe OTA Updates:** Cryptographically signed firmware and AI model updates with automatic rollback on boot failure or power loss. If an AI model fails validation, the device seamlessly falls back to fixed-threshold alerting.

---

## System Architecture

```text
[SCD41 (I2C: CO2/Temp/RH)] ──┐
                             ├──► [ESP32-S3 (ES3C28P) Dual-Core @ 240 MHz]
[PM2.5 Sensor (UART)] ───────┘                      │
                  ┌─────────────────────────────────┴─────────────────────────────────┐
                  ▼                                                                   ▼
         Core 1: Sensing & Edge AI                                          Core 2: UI & Connectivity
         ├─ Sensor Polling & Filtering                                      ├─ 2.8" IPS Display (LVGL)
         ├─ Fixed-Threshold Alerts                                          ├─ Capacitive Touch (FT6336G)
         └─ INT8 Edge AI (1-min cycle)                                      ├─ MicroSD Ring Buffer (SDIO)
            • 15–30m CO2 Forecast                                           └─ Wi-Fi (MQTT / HTTPS) & OTA
            • Occupancy Range                                                         │
            • Sensor Anomaly Check                                                    ▼
                                                                           [Node.js + MQTT + PostgreSQL]
   [AirSense Desk (Electron/Tauri)] ◄──────── USB-C Serial ───────►                  │
   (Provisioning, Calibration, Flashing)                                             ▼
                                                                           [AirSense Portal (React)]
```

---

## Hardware Specifications & Pinout (ES3C28P)

### Main Board & Sensors

| Subsystem | Specification | Role in AirSense Edge |
| :--- | :--- | :--- |
| **MCU & Memory** | ESP32-S3 N16R8 (Dual-core Xtensa LX7 @ 240 MHz, 16 MB Flash, 8 MB PSRAM) | Core 1 for sensors & Edge AI; Core 2 for LVGL UI & Wi-Fi; PSRAM for buffers & model workspace |
| **Display & Touch** | 2.8" IPS TFT ($240 \times 320$, ILI9341V, SPI) + Capacitive Touch (FT6336G, I2C `0x38`) | Live IAQ metrics, forecast curves, alert status, and on-device touch controls |
| **$CO_2$ / Temp / RH** | Sensirion SCD41 (I2C `0x62`, 400–5,000 ppm, \~60s response) | Primary indoor air quality sensing (thermally isolated with per-unit temperature offset) |
| **PM2.5 Sensor** | UART Laser Dust Sensor (evaluating **Plantower PMS5003** vs. **Sensirion SPS30**) | Particulate matter monitoring (5V UART; final model selected after Month 1–3 lab benchmarks) |
| **Storage & Power** | MicroSD (SDIO), USB-C (primary), 3.7V 2,000 mAh LiPo (TP4054 500 mA charger) | Circular local logging and $\ge 4\text{ hr}$ battery backup during power outages |
| **Indicators** | WS2812B RGB LED (GPIO 42), Speaker | Visual (Green/Yellow/Red) and audible air quality alerts |

### PM2.5 Sensor Candidates (To Be Benchmarked)

| Parameter | Plantower PMS5003 | Sensirion SPS30 |
| :--- | :--- | :--- |
| **Interface & Power** | 3.3V UART (9600 bps), 5.0V supply ($\le 100\text{ mA}$) | UART / I2C (using UART), 5.0V supply (55 mA typ, 80 mA peak) |
| **Range** | $0\text{–}500\text{ }\mu\text{g/m}^3$ | $0\text{–}1,000\text{ }\mu\text{g/m}^3$ |
| **Rated Accuracy** | $\pm 10\text{ }\mu\text{g/m}^3$ ($0\text{–}100$), $\pm 10\%$ ($100\text{–}500$) | $\pm(5\text{ }\mu\text{g/m}^3 + 5\%)$ ($0\text{–}100$), $\pm 10\%$ ($100\text{–}1,000$) |
| **Rated Lifetime (MTTF)** | $\ge 3\text{ years}$ | $> 10\text{ years}$ (24/7 operation) |
| **Dimensions** | $50 \times 38 \times 21\text{ mm}$ | $41 \times 41 \times 12\text{ mm}$ |

### Pinout Reference (ES3C28P)

> **Note:** Always verify pin mappings against your specific board revision before flashing.

| Interface | Pins |
| :--- | :--- |
| **SPI Display (ILI9341V)** | `CS: IO10`, `DC: IO46`, `SCK: IO12`, `MOSI: IO11`, `MISO: IO13`, `BL: IO45` |
| **I2C Shared Bus (Touch `0x38` & SCD41 `0x62`)** | `SDA: IO16`, `SCL: IO15`, `Touch RST: IO18`, `Touch INT: IO17` |
| **MicroSD (SDIO)** | `CLK: IO38`, `CMD: IO40`, `D0: IO39`, `D1: IO41`, `D2: IO48`, `D3: IO47` |
| **Peripherals & Expansion (PM2.5 UART)** | `RGB LED: IO42`, `Battery ADC: IO9`, `Expansion GPIOs: 2, 3, 14, 21` |

---

## Edge AI & Resource Budget (Planning Targets)

* **Model Input:** 60-minute rolling window (1 sample/min) across 5 channels ($CO_2$, Temperature, Humidity, PM2.5, Time-of-Day) = 300 values.
* **Model Footprint:** Quantized **INT8** model $\le 300\text{ KB}$ in Flash (estimated $\approx 20\text{ KB}$ for \~20,000 parameters) and $\le 512\text{ KB}$ workspace in PSRAM.
* **Inference Latency:** $\le 200\text{ ms}$ per 1-minute cycle ($\approx 0.33\%$ CPU duty cycle on Core 1).
* **Storage & Bandwidth:**
  * Local MicroSD logging (64 bytes/min): $\approx 2.64\text{ MiB}$ per 30 days.
  * Portal database (100 devices @ 1 row/min): $\approx 4.9\text{ GiB/year}$ uncompressed.
* **Power Estimate:** $\approx 8.9\text{ hours}$ on a 2,000 mAh LiPo at an assumed 180 mA average draw (target: $\ge 4\text{ hours}$ backup with dimmed display).

---

## Target Acceptance Criteria (v1.0)

*AirSense Edge is designed as a building management monitoring tool and is not claimed to be a legally certified measurement instrument.*

| Metric | v1.0 Target |
| :--- | :--- |
| **$CO_2$ Accuracy** | $\pm(75\text{ ppm} + 5\%)$ at 400–2,000 ppm post-calibration across 10 units |
| **$CO_2$ Forecasting (15 min)** | $\ge 30\%$ lower MAE than persistence baseline on $\ge 3$ unseen rooms; $\ge 80\%$ early-warning recall |
| **Occupancy Estimation** | $\ge 80\%$ accuracy across 4 buckets (`0`, `1–5`, `6–15`, `>15`) without cameras or microphones |
| **Sensor Anomaly Detection** | $\ge 90\%$ detection of simulated faults (stuck values, blocked vents); $\le 1$ false alarm/device/week |
| **On-Device Inference** | $\le 200\text{ ms}$ per cycle; zero impact on sensor polling, UI, or Wi-Fi over 30 days |
| **System Stability** | 30 days continuous operation across 10 units; $\ge 99\%$ telemetry delivery (including SD backfill) |
| **Battery Backup** | $\ge 4\text{ hours}$ on 2,000 mAh LiPo (dimmed display) with graceful data flush before shutdown |
| **OTA Power-Cut Safety** | 20 forced power-cuts mid-update (firmware & model) per unit with 100% boot/rollback recovery |
| **Portal Performance** | $\le 3\text{ s}$ dashboard load time at 100 simulated devices; role-based access & security audit |
| **Usability** | $\ge 8/10$ non-developer installers complete mounting, registration via AirSense Desk, and live portal view in $\le 30\text{ min}$ |

---

## 12-Month Development Roadmap

* **Months 1–3 (Hardware, Sensors & Prototype):** Characterize 10 ES3C28P boards, integrate SCD41 and benchmark PMS5003 vs. SPS30, run 72-hour continuous portal ingestion tests, begin multi-room $CO_2$ data collection, and validate $\le 200\text{ ms}$ prototype inference on-device.
* **Months 4–6 (Core Software & Edge AI v1):** Implement calibration, MicroSD ring-buffer logging, initial Web Portal & AirSense Desk app, power-fail-safe OTA updates, and v1 Edge AI models ($CO_2$ forecasting & anomaly detection).
* **Months 7–9 (Scaling, Security & Pilot Batch):** Add RBAC, PDF/CSV reporting, load/security testing, occupancy estimation, thermal-isolated enclosure design, and produce 60 pilot units.
* **Months 10–12 (Field Pilots & v1.0 Release):** Deploy 30-day pilots across 6 buildings, validate real-world forecast accuracy, finalize manuals, and deliver v1.0.

---

## Suggested Repository Structure

```text
airsense-edge/
├── docs/               # Proposal, architecture diagrams, pinouts, API specs, test reports
├── hardware/           # Enclosure CAD, wall-mount files, BOM, test fixtures
├── firmware/           # ESP-IDF + LVGL C/C++ firmware source code
├── edge-ai/            # Python data pipeline, training scripts, INT8 quantization, benchmarks
├── portal/             # TypeScript Node.js backend, MQTT ingest, PostgreSQL schema, React UI
├── desktop/            # AirSense Desk (Electron / Tauri) USB-C provisioning & calibration app
└── README.md
```

---

## References

* **Hardware:** LCDWIKI *2.8inch ESP32-S3 Display (ES3C28P Specification V1.0)*, *ESP32-S3-ES3C28P BSP*, and LCD Wizard pinout notes.
* **Sensors:** Sensirion *SCD41 / SCD4x Datasheet*, Sensirion *SPS30 Datasheet*, Plantower *PMS5003 Data Manual V2.3*, and *WHO Global Air Quality Guidelines (2021)*.
* **Edge AI:** Espressif *ESP-NN* and *ESP-DL* official repositories.
