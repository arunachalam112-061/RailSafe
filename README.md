
<div align="center">

# 🚆 RailSafe

### AI-Powered Predictive Railway Track Health Monitoring System

<img src="images/railsafe.jpg" width="750" alt="RailSafe Project">

**Smart Railway Track Monitoring Using IoT Technology**

![ESP8266](https://img.shields.io/badge/Controller-ESP8266-blue)
![IoT](https://img.shields.io/badge/Technology-IoT-green)
![LoRa](https://img.shields.io/badge/Communication-LoRa-orange)
![GPS](https://img.shields.io/badge/Location-GPS-purple)
![Embedded C](https://img.shields.io/badge/Language-Embedded_C-yellow)

</div>

---

## 📌 1. Project Overview

RailSafe is an IoT-based railway track health monitoring system designed to monitor railway track conditions and identify abnormal conditions.

The system uses an ESP8266 microcontroller, MPU6050 vibration sensors, a DS18B20 temperature sensor, GPS, and LoRa communication to collect and transmit monitoring data.

It provides real-time sensor monitoring and alert indications to support early identification of abnormal track conditions.

## 🎯 2. Project Objectives

- Monitor railway track vibrations.
- Measure temperature conditions.
- Identify abnormal sensor readings.
- Track monitoring device location using GPS.
- Transmit sensor data using LoRa communication.
- Provide alerts using buzzer and LED indicators.
- Display monitoring information through an LCD.

## 🖼️ 3. Project Prototype

<div align="center">

<img src="images/railsafe.jpg" width="700" alt="RailSafe Project Prototype">

**RailSafe Hardware Prototype**

</div>

## ⚙️ 4. Hardware Components

| Component | Purpose |
|---|---|
| ESP8266 NodeMCU | Main microcontroller |
| MPU6050 × 2 | Vibration and acceleration monitoring |
| DS18B20 | Temperature measurement |
| NEO-6M GPS | Location tracking |
| RA-02 LoRa | Wireless data communication |
| 16×2 I2C LCD | Monitoring display |
| Buzzer | Alert indication |
| LED | Visual alert indication |

## 💻 5. Technologies Used

- Embedded C
- Arduino IDE
- ESP8266
- Internet of Things (IoT)
- LoRa Communication
- GPS
- Sensor Interfacing

## 🏗️ 6. System Architecture

<div align="center">

<img src="docs/block-diagram.png" width="700" alt="RailSafe Block Diagram">

**RailSafe System Block Diagram**

</div>

### System Flow

```text
       MPU6050 Sensors
              |
       DS18B20 Sensor
              |
              v
       ESP8266 NodeMCU
              |
       Data Processing
              |
       +------+------+
       |             |
       v             v
    GPS Module    Alert System
       |          Buzzer / LED
       |
       v
   LoRa Communication
       |
       v
  Monitoring Receiver
       |
       v
    LCD / Dashboard
```

## 🔄 7. Working Principle

1. MPU6050 sensors collect vibration and acceleration readings.
2. DS18B20 measures temperature.
3. ESP8266 receives and processes sensor readings.
4. GPS provides the monitoring device location.
5. LoRa transmits monitoring data wirelessly.
6. The system activates alerts when configured abnormal conditions are detected.
7. Sensor information can be displayed through the LCD and monitoring interface.

## ✨ 8. Key Features

- Railway track vibration monitoring.
- Temperature monitoring.
- GPS-based location information.
- LoRa wireless communication.
- Real-time sensor monitoring.
- Buzzer-based alert indication.
- LED status indication.
- LCD-based monitoring.

## 🔌 9. Circuit Diagram

<div align="center">

<img src="docs/circuit-diagram.png" width="700" alt="RailSafe Circuit Diagram">

**RailSafe Circuit Connections**

</div>

## 📷 10. Hardware Setup

<div align="center">

<img src="images/prototype.jpg" width="650" alt="RailSafe Hardware Setup">

**RailSafe Hardware Setup**

</div>

## 📁 11. Project Folder Structure

```text
RailSafe/
│
├── README.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── project-overview.md
│   ├── block-diagram.png
│   ├── circuit-diagram.png
│   └── presentation.pdf
│
├── hardware/
│   ├── components-list.md
│   ├── connections.md
│   └── circuit-details.md
│
├── firmware/
│   └── esp8266/
│       ├── RailSafe.ino
│       └── libraries.md
│
├── software/
│   └── android-app/
│
├── images/
│   ├── railsafe.jpg
│   ├── prototype.jpg
│   └── dashboard.jpg
│
└── results/
    ├── testing.md
    └── future-enhancements.md
```

## 🧪 12. Testing and Results

The prototype can be evaluated through:

- Vibration sensor readings.
- Temperature measurements.
- GPS location data.
- LoRa communication testing.
- LCD display operation.
- Buzzer and LED alert testing.

Actual test results should be added after testing the prototype.

## 🏭 13. Applications

- Railway track condition monitoring.
- Railway infrastructure monitoring.
- Vibration monitoring systems.
- Remote railway monitoring.
- IoT-based railway safety applications.

## 🚀 14. Future Enhancements

- Machine learning-based vibration analysis.
- Predictive maintenance techniques.
- Cloud-based data storage.
- Advanced railway monitoring dashboard.
- Improved GPS-based monitoring.
- Advanced abnormal condition detection.

## 👨‍💻 15. Team Information

**Project Name:** RailSafe

**Project Title:** AI-Powered Predictive Railway Track Health Monitoring System

**Team Member:** Arunachalam A

**Institution:** Kalaignar Karunanidhi Institute of Technology

**Location:** Coimbatore, Tamil Nadu, India.

## 📊 16. Project Status

**Status:** Prototype Development

## ⚠️ 17. Disclaimer

RailSafe is an educational engineering prototype intended for experimental monitoring and demonstration purposes. It is not a certified railway safety system and must not replace approved railway inspection and safety procedures.

## 📜 18. License

License to be decided.

---

<div align="center">

### 🚆 RailSafe

**Towards Smarter and Safer Railway Track Monitoring.**

Developed as an Engineering Project.

</div>
