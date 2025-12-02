# 🛰️ IoT Water Level Monitoring System — `iot-water-level`

## 📘 Overview

The **IoT Water Level Monitoring System** is a platform designed to measure and visualize the water level of reservoirs using an **ESP32** microcontroller and an **HC-SR04 ultrasonic sensor**.  
Data collected by the embedded device is sent to an **IoT backend** over **MQTT**, stored in a **SQLite database**, and made available through a **REST API** for visualization in a web-based front-end.

This system aims to help utilities and users track reservoir levels in real time and support decisions related to water management.

---

## ⚙️ System Architecture

<img width="933" height="558" alt="image" src="https://github.com/user-attachments/assets/26c3f2ba-bbe7-48d5-9347-03b36c15e76a" />


### Overview

The system is divided into two main parts:

1. **Embedded System (ESP32)**  
   Responsible for reading and buffering sensor data locally before sending it to the IoT platform.
2. **Cloud Platform (Notebook/Server)**  
   Responsible for message brokering, data persistence, processing, and visualization.

---

### 🧩 Components

| Layer | Component | Description |
|-------|------------|--------------|
| **Embedded System** | **HC-SR04 Ultrasonic Sensor** | Measures the distance to the water surface, allowing calculation of water level percentage. |
|  | **ESP32 Microcontroller** | Reads data from the sensor, stores it in a local buffer, and transmits the buffered measurements to the MQTT broker. |
| **Network Layer** | **MQTT Broker** | Receives data from the embedded device via MQTT over WebSockets (TCP/IP via Wi-Fi) and forwards it to the backend. |
| **Backend Platform** | **IoT Backend Service** | Subscribes to MQTT topics, processes received measurements, applies business logic (alert thresholds, validations), and persists data to a SQLite database. |
| **Database** | **SQLite** | Stores all received measurements with timestamps and calculated status levels. |
| **Frontend Platform** | **IoT Dashboard** | Fetches data from the backend REST API and displays it to users in graphical form (time × water level). |

---

## 🧠 Data Flow

1. The **HC-SR04 sensor** measures the distance to the water surface.
2. The **ESP32** calculates the water level percentage.
3. Readings are stored in a **local buffer**.
4. Every few minutes, the ESP32 **publishes buffered data** to the MQTT topic using **MQTT over WebSockets (TCP/IP)**.
5. The **MQTT Broker** receives the message and forwards it to the **IoT Backend**.
6. The **Backend** stores the data in the **SQLite database**, applies alert-level logic, and makes it available via **REST API**.
7. The **Frontend Dashboard** consumes the REST API and visualizes water levels to the user.

---

## 📨 MQTT Message Structure

**Topic:** `iot/water-level`  
**Message Payload Example:**
```json
{
  "buffer": [
    {
      "water_level": 56
    },
    {
      "water_level": 89
    }
  ]
}
```

* Timestamps are calculated in the backend, considering the last received message as now.
