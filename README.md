# 🚗 Smart Parking System 

An IoT-based Smart Parking System that combines **ESP32, IR sensors, ultrasonic sensors, and a Python Flask web application** to detect vehicle presence, monitor multiple parking slots, and support parking management through Wi-Fi HTTP communication.

## 📌 Project Overview

The Smart Parking System is designed to make parking monitoring more efficient by combining embedded hardware with a web-based management application.

The ESP32 processes sensor readings from IR and ultrasonic sensors to determine parking slot occupancy. Wi-Fi HTTP communication provides an interface for exchanging parking information between the embedded system and the web application.

The project demonstrates the integration of microcontrollers, sensors, IoT communication, backend programming, and database management.

## ✨ Implemented Features

### 🔌 Hardware and Embedded System

* **ESP32 Microcontroller:** Processes sensor inputs and controls the parking detection logic.
* **IR Sensor Integration:** Detects nearby vehicles using infrared obstacle detection.
* **Ultrasonic Sensor Integration:** Measures distance to help verify vehicle presence.
* **Multiple Parking Slots:** Supports monitoring more than one parking space.
* **Occupancy Detection:** Uses sensor readings to determine whether a parking slot is occupied or vacant.
* **Wi-Fi Connectivity:** Uses the ESP32's wireless connectivity for network communication.

### 💻 Software and Web Application

* **Python Flask Application:** Provides the web-based parking management interface.
* **SQLite Database:** Stores parking-related application records.
* **HTTP Communication:** Supports communication between the ESP32 and the web application when the endpoint integration is configured.
* **Parking Management:** Includes parking request and parking station registration functionality.

*Note: Live sensor updates on the website, automatic database synchronization, and end-to-end hardware-to-web integration should be marked as implemented only after they have been tested successfully.*

## 🛠️ Hardware Components

| Component                    | Purpose                                 |
| ---------------------------- | --------------------------------------- |
| ESP32 Development Board      | Main controller and Wi-Fi communication |
| IR Obstacle Sensors          | Detect vehicle presence near a slot     |
| HC-SR04 Ultrasonic Sensors   | Measure distance for vehicle detection  |
| Breadboard / Prototype Board | Circuit prototyping                     |
| Jumper Wires                 | Electrical connections                  |
| USB Power Supply             | Power and firmware upload               |

## 💻 Software and Technologies

| Technology            | Application                      |
| --------------------- | -------------------------------- |
| Embedded C/C++        | ESP32 firmware                   |
| Arduino IDE           | Firmware development and upload  |
| Python                | Backend programming              |
| Flask                 | Web application framework        |
| SQLite                | Database management              |
| HTML, CSS, JavaScript | Web interface                    |
| HTTP over Wi-Fi       | Hardware-to-server communication |
| Git and GitHub        | Version control                  |

## 🏗️ System Architecture

```text
           VEHICLE / PARKING SLOT
                    |
          +---------+---------+
          |                   |
          v                   v
      IR SENSOR          HC-SR04 SENSOR
          |                   |
          +---------+---------+
                    |
                    v
              ESP32 BOARD
        Sensor Reading & Logic
                    |
                    v
              Wi-Fi / HTTP
                    |
                    v
            PYTHON FLASK APP
                    |
                    v
             SQLITE DATABASE
                    |
                    v
          PARKING MANAGEMENT UI
```

The diagram shows the intended data flow. Actual real-time updates depend on the ESP32 firmware, Flask API endpoints, and database integration working together.

## ⚙️ Working Principle

1. The IR and ultrasonic sensors monitor the detection area of each parking slot.
2. The ESP32 reads the sensor outputs and distance measurements.
3. The occupancy logic evaluates the readings to classify a slot as occupied or vacant.
4. The ESP32 connects to a Wi-Fi network.
5. Parking status can be transmitted to a Flask HTTP endpoint.
6. The Flask application can process received data and update the SQLite database.
7. The web interface can display parking information when the live data integration is implemented and verified.

## 🚀 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Rupam4604/Smart-parking-system.git
cd Smart-parking-system
```

### 2. Create a Python virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Flask application

```bash
python app.py
```

Open your browser:

```text
http://127.0.0.1:5000/
```

### 5. Configure the ESP32 hardware

1. Install the ESP32 board package in Arduino IDE.
2. Connect the IR and HC-SR04 sensors to the configured GPIO pins.
3. Configure the Wi-Fi SSID and password.
4. Configure the Flask server's reachable IP address and HTTP endpoint.
5. Upload the firmware and inspect sensor readings in Serial Monitor.
6. Test HTTP communication and verify that the received occupancy data is processed correctly.

**Hardware safety:** The HC-SR04 Echo output is typically 5 V, while ESP32 GPIO inputs are not 5 V tolerant. Use a suitable voltage divider or level shifter on the Echo connection.

## 🧪 Testing and Verification

* Verify IR sensor output when a vehicle enters and leaves a slot.
* Check ultrasonic distance measurements at different vehicle distances.
* Test occupied and vacant states for each parking slot.
* Verify Wi-Fi connectivity and HTTP request responses.
* Confirm that the Flask endpoint receives valid parking data.
* Confirm database updates and dashboard status, if those integrations are enabled.

## 🚧 Planned Enhancements

The following features are future improvements unless already implemented and verified:

* Real-time parking occupancy updates on the website.
* Automatic synchronization between ESP32 sensor readings and SQLite records.
* Live dashboard displaying occupied, vacant, and total slots.
* Vehicle entry and exit history.
* RFID-based vehicle identification.
* Parking duration tracking and automatic fee calculation.
* Cloud-based monitoring and analytics.
* Improved sensor filtering and fault detection.

## 🎯 Skills Demonstrated

* ESP32 microcontroller programming
* IR and ultrasonic sensor interfacing
* Digital input handling and distance measurement
* Embedded C/C++ development
* Wi-Fi networking and HTTP communication
* Python and Flask application development
* SQLite database management
* Hardware–software integration
* IoT system design and debugging

## 👨‍💻 Author

**Rupam Ghosh**

B.Tech in Electronics & Communication Engineering, 2026

* GitHub: [@Rupam4604](https://github.com/Rupam4604)
* Project Repository: [Smart Parking System](https://github.com/Rupam4604/Smart-parking-system)

## 📄 License

This project is developed for educational and portfolio purposes. Add an open-source license if you intend to permit reuse and redistribution.
