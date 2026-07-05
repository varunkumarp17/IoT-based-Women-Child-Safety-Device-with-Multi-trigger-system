
# IoT-Based Women/Child Safety Device with Multi-Trigger Emergency System

An ESP32-C6 based wearable/portable safety device that provides real-time GPS location tracking, multi-level emergency alerting, and cloud monitoring — designed to give women and children a fast, simple, single-button way to raise an alarm during unsafe situations.

---

## Overview

Existing safety solutions like mobile apps depend on smartphones, internet connectivity, and multiple user interactions — all of which can fail exactly when they're needed most. This project solves that with a compact, dedicated hardware device that needs just **one button** to trigger different levels of alerts, works over GPS + Wi-Fi/GSM, and gives instant visual + audio feedback.

**Key capabilities:**
- 📍 Real-time GPS location tracking (latitude, longitude, altitude, speed, satellite count)
- 🚨 Multi-level alert system triggered by different press patterns on a single button
- 📟 On-device TFT display for live status and location feedback
- 🔊 Buzzer for audible alerts during emergencies
- ☁️ Cloud logging and visualization via ThingSpeak
- 📩 SMS/emergency notifications to predefined contacts via Twilio (GSM)

---

## System Architecture

### Alert Levels

| Level | Trigger | Action |
|---|---|---|
| **Level 0 – Disarmed** | Default state | Idle, "Click to arm" displayed, saves power |
| **Level 1 – Armed** | Single click | System enters monitoring/active state |
| **Level 2 – Alert** | Double click | Displays real-time GPS data (silent alert) |
| **Level 3 – Emergency (SOS)** | Long press (≥2 sec) / Triple click | Activates buzzer, displays critical alert + GPS data, logs to ThingSpeak, sends SMS via Twilio |

### Flow Chart

The system initializes all peripherals (GPS, TFT, buzzer, button), then continuously loops to read GPS data and monitor button input. Based on the detected press type (single / double / triple / hold), it updates the system level and performs the corresponding action.

```
START → Initialize System → Set Level = DISARMED
   → LOOP: Read GPS → Check Button
       → Not Pressed → Repeat Loop
       → Pressed → Detect Press Type
           → Hold (≥2s)     → Level = EMERGENCY (L3)
           → Double Click   → Level = ALERT (L2)
           → Single Click   → Toggle ARM/DISARM
           → Triple Click   → Level = EMERGENCY (L3)
       → Update Level → Perform Action → Repeat Loop
```

---

## Hardware

| Component | Purpose |
|---|---|
| **ESP32-C6 (WROOM-1)** | Main controller — handles all peripherals, Wi-Fi connectivity, and logic |
| **NEO-6M GPS Module** | Real-time location tracking (UART, 9600 baud, 3.3V) |
| **ST7735 TFT Display (1.8", 128×160, SPI)** | Displays system status and GPS data |
| **Passive Buzzer** | Audible emergency alerts |
| **Tactile Push Button (INPUT_PULLUP)** | Single-button interface for all trigger types |
| **Breadboard & Jumper Wires** | Prototyping connections |

### Pin Mapping (ESP32-C6)

**ST7735 TFT (SPI)**

| TFT Pin | ESP32-C6 Pin |
|---|---|
| SCL / SCLK | GPIO 6 |
| SDA / MOSI | GPIO 7 |
| DC / A0 | GPIO 4 |
| CS | GPIO 5 |
| RST | 3.3V |
| VCC | 3.3V |
| GND | GND |

**NEO-6M GPS (UART)**

| GPS Pin | ESP32-C6 Pin |
|---|---|
| TX (out) | GPIO 20 (RXD) |
| RX (in) | GPIO 21 (TXD) |
| VCC | 3.3V |
| GND | GND |

**Passive Buzzer**

| Buzzer Pin | ESP32-C6 Pin |
|---|---|
| + (Signal) | GPIO 3 |
| - (GND) | GND |

**Tactile Button**

| Button Pin | ESP32-C6 Pin |
|---|---|
| Pin A | GPIO 2 |
| Pin B | GND |

> ⚠️ **Notes:** All modules run on 3.3V logic — do **not** connect 5V to any module. All GND pins must be common. Button uses `INPUT_PULLUP` (released = HIGH, pressed = LOW). GPS TX → ESP RX, GPS RX → ESP TX (crossed).

---

## Software & Cloud

| Tool | Purpose |
|---|---|
| **Arduino IDE** | Writing, compiling, and uploading firmware to the ESP32-C6 |
| **ThingSpeak** | Cloud platform for real-time data logging and visualization (lat, long, speed, distance) |
| **Twilio** | SMS-based emergency alerts and location sharing to predefined contacts |

---

## Working Principle

1. On boot, the system initializes the GPS, TFT, buzzer, and button, then sets the level to **DISARMED**.
2. The main loop continuously reads GPS data and monitors button input.
3. Press type is classified as single, double, triple, or long press using timing thresholds (`HOLD_THRESHOLD = 2000ms`, `CLICK_WINDOW = 600ms`).
4. Based on the detected press, the system updates its alert level and performs the corresponding action (arm/disarm, show GPS, trigger SOS).
5. In Emergency Mode, the buzzer sounds, GPS coordinates are displayed with a Google Maps link, and the reading is pushed to ThingSpeak.

---

## Results

The prototype was tested on a breadboard with all peripherals wired to the ESP32-C6. Across all four states, the TFT correctly displayed:

- **DISARMED** — "Click to arm"
- **LEVEL 1 (Armed)** — Monitoring active, satellite count shown
- **LEVEL 2 (Alert)** — Live GPS coordinates, altitude, speed, satellite count
- **LEVEL 3 (SOS/Emergency)** — GPS coordinates + "ThingSpeak: Sent OK!" confirmation

Serial monitor logs confirmed GPS readings (latitude, longitude, altitude, speed, satellite count) along with an auto-generated Google Maps link, and ThingSpeak charts confirmed successful real-time data logging for latitude, longitude, speed, and distance fields.

The system consistently detected single/double/triple/long presses accurately and responded within real time, confirming reliable and fast performance suitable for emergency use.

---

## Repository Structure

```
├── safety_device.ino          # Main firmware (Arduino sketch)
├── Circuit_Diagram.png        # Breadboard wiring diagram
├── Pin_Mapping.png            # ESP32-C6 pin mapping reference
├── Flow_Chart.png             # System logic flowchart
├── TFT_Display.jpeg           # TFT output across all alert levels
├── Thingspeak.jpeg            # ThingSpeak dashboard charts
├── console.jpeg               # Serial monitor output sample
├── Project_Report.pdf         # Full project report
└── IoT_Project_SEE_Presentation.pdf  # SEE presentation slides
```

---

## Future Improvements

- Mobile app integration for remote monitoring
- Additional sensors (fall detection, heart rate, sound-based distress detection)
- Direct connectivity with emergency services / local authorities
- Battery optimization for extended portable use

---

## References

1. A. Kumar and P. Singh, "Women Safety System using IoT," *International Journal of Engineering Research and Technology*, vol. 9, no. 5, pp. 123–127, 2020.
2. S. Sharma and R. Gupta, "GPS Based Tracking System for Personal Safety," *IEEE International Conference on Communication Systems*, pp. 45–49, 2019.
3. M. Patel and K. Shah, "GSM-Based Emergency Alert System," *International Journal of Advanced Research in Electronics*, vol. 7, no. 3, pp. 67–70, 2018.
4. R. Verma and S. Mehta, "IoT-Based Smart Safety Device for Women," *IEEE Access*, vol. 10, pp. 11234–11240, 2022.

---

*Developed as part of the 6th semester IoT Lab, Bachelor of Engineering in Electronics and Communication Engineering, NMAM Institute of Technology, Nitte — 2025-2026.*
