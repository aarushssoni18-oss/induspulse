# IndusPulse – Smart Industrial IoT Monitoring System

<p align="center">

  **An ESP8266-Based Industrial IoT Monitoring and Automation Prototype**

  Monitoring • Automation • Cloud Connectivity • Smart Factory

</p>

---

## 1. Project Overview

**IndusPulse** is an Industrial Internet of Things (IIoT) monitoring and automation prototype developed using the ESP8266 NodeMCU ESP-12E microcontroller.

The system is designed to monitor environmental conditions and movement within a factory or workshop environment. It collects temperature and humidity readings using a DHT11 sensor and detects movement using an HC-SR505 PIR motion sensor.

Based on the measured temperature, the system automatically controls a ventilation fan and activates local warning devices when predefined temperature thresholds are reached.

The collected sensor information is transmitted over Wi-Fi to the Adafruit IO cloud platform, where it can be monitored remotely through an integrated web dashboard.

The project combines embedded systems, sensor-based monitoring, automation, wireless communication and cloud-based data visualization into one unified solution.

---

## 2. Problem Statement

In small factories and workshops, environmental conditions and activity around machinery may require regular manual observation.

Manual monitoring can make it difficult to continuously observe temperature, humidity and movement in a particular area.

IndusPulse addresses this problem by developing a prototype that:

- Continuously monitors environmental temperature and humidity.
- Detects movement in a monitored factory area.
- Automatically controls a ventilation fan according to temperature thresholds.
- Activates visual and audible alerts when the temperature becomes too high.
- Sends sensor readings and device statuses to a cloud platform.
- Provides a remote dashboard for viewing the system's latest readings.

---

## 3. Project Objectives

The primary objectives of IndusPulse are:

1. Monitor environmental temperature using a DHT11 sensor.
2. Measure relative humidity in the monitored environment.
3. Detect movement using an HC-SR505 PIR sensor.
4. Transmit sensor readings to a cloud platform using Wi-Fi.
5. Display live monitoring information through a web dashboard.
6. Automatically control a low-voltage DC ventilation fan.
7. Activate an LED and buzzer during high-temperature conditions.
8. Demonstrate an integrated Industrial IoT monitoring architecture.

---

## 4. Hardware Components

| Component | Purpose |
|---|---|
| ESP8266 NodeMCU ESP-12E | Main microcontroller and Wi-Fi connectivity |
| DHT11 Sensor | Temperature and humidity measurement |
| HC-SR505 PIR Sensor | Movement detection |
| Red LED | Visual warning indication |
| Buzzer | Audible warning indication |
| L298N Motor Driver | DC motor control |
| DC Motor | Represents the ventilation fan |
| Breadboard and jumper wires | Circuit connections |
| USB cable | Power and programming connection |

### Main Controller

The project specifically uses the **ESP8266 NodeMCU ESP-12E**, not an ESP32.

The ESP8266 acts as the central controller. It receives sensor readings, processes the control conditions, operates the output devices and communicates with the cloud platform over Wi-Fi.

---

## 5. Software and Technologies Used

| Technology | Application |
|---|---|
| Arduino C++ | Embedded programming |
| ESP8266 NodeMCU | Microcontroller platform |
| Circzy | Online circuit simulation |
| Adafruit IO | Cloud data storage and monitoring |
| Wi-Fi | Wireless communication |
| HTTPS | Secure communication with cloud services |
| Cloudflare Workers | Backend API for dashboard data and reset requests |
| Cloudflare Turnstile | Reset-request verification |
| HTML | Website structure |
| CSS | Website styling |
| JavaScript | Dashboard functionality |
| GitHub | Source code repository |
| GitHub Pages | Public project website hosting |

---

## 6. Circuit Connections

The following table describes the main ESP8266 connections used in the project.

| Component | Connection | ESP8266 Pin |
|---|---|---|
| DHT11 | DATA | D2 |
| HC-SR505 | OUT | D5 |
| Red LED | Control | D6 |
| Buzzer | Control | D7 |
| L298N | IN1 | D1 |
| L298N | IN2 | GND |
| L298N | ENA | Jumper enabled |

The motor is connected through the L298N motor driver rather than directly to the ESP8266 GPIO pins.

**Important:** These connections describe the simulation configuration. Physical hardware implementation requires appropriate power supplies, common grounding, driver wiring and voltage compatibility checks. In particular, the HC-SR505 requires an appropriate supply voltage for the actual module; its physical supply should not be assumed to be 3.3V.

---

## 7. System Architecture

The overall system follows this architecture:

```text
          DHT11 SENSOR
       Temperature/Humidity
                 |
                 |
          HC-SR505 PIR
          Motion Detection
                 |
                 v
       ESP8266 NodeMCU
            ESP-12E
                 |
        +--------+--------+
        |                 |
        v                 v
   Local Control      Wi-Fi / HTTPS
        |                 |
   +----+----+            v
   |         |       Adafruit IO
   v         v       Cloud Platform
  Fan      LED/Buzzer      |
                           |
                           v
                  Cloud Data Feeds
                           |
                           v
                  Cloudflare Worker
                           |
                           v
                  IndusPulse Website
                    Live Dashboard
```

### System Workflow

1. The ESP8266 initializes the sensors and output devices.
2. It connects to the available Wi-Fi network.
3. The DHT11 measures temperature and humidity.
4. The PIR sensor detects movement in the monitored area.
5. The microcontroller evaluates the temperature thresholds.
6. The ventilation fan is controlled automatically.
7. The LED and buzzer provide warnings when required.
8. Sensor readings and device statuses are transmitted to Adafruit IO.
9. The website retrieves the latest cloud readings through the backend API.
10. The dashboard automatically refreshes its displayed values.

---

## 8. Working Principle and Automation Logic

IndusPulse uses predefined temperature thresholds to control the ventilation system and warning devices.

### Temperature-Based Control

| Temperature Condition | Fan | LED | Buzzer |
|---|---|---|---|
| Below 35°C | OFF | OFF | OFF |
| 35°C to below 40°C | ON | OFF | OFF |
| 40°C or above | ON | ON | ON |

### Motion Detection

The HC-SR505 PIR sensor detects movement in its monitored area.

- **Motion detected:** The sensor reports an active signal.
- **No motion detected:** The sensor reports an inactive signal.

The PIR sensor indicates movement; it does not directly confirm whether industrial machinery is operating.

### Automatic Fan Control

The ESP8266 evaluates the temperature reading and controls the ventilation fan through the L298N motor driver.

When the temperature reaches 35°C, the fan turns ON. When the temperature falls below the threshold, the fan turns OFF.

### High-Temperature Warning

When the temperature reaches 40°C or above, the system activates the red LED and buzzer to provide a local warning.

---

## 9. Cloud Monitoring – Adafruit IO

Adafruit IO is used as the cloud platform for receiving and storing the system's monitoring data.

The ESP8266 sends five data values to individual Adafruit IO feeds.

### Configured Data Feeds

| Feed Key | Description |
|---|---|
| `temperature` | Current temperature reading |
| `humidity` | Current humidity reading |
| `machine-activity` | PIR movement status
