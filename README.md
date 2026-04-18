# IoT Smart Garage System

## Project Overview
The **IoT Smart Garage** is an automated parking management system designed to streamline vehicle entry, exit, and monitoring. By integrating hardware sensors with a cloud-based communication protocol, the system provides real-time data on parking occupancy and enhances security through automated access control.

## Key Features
* **Automated Access Control:** Utilizes RFID technology and License Plate Recognition (LPR) to authorize vehicle entry and exit.
* **Real-time Monitoring:** IR sensors track the occupancy of each parking spot, providing instant updates on availability.
* **Cloud Connectivity:** Uses the MQTT protocol for efficient, low-latency communication between the garage hardware and the user application.
* **User Notification:** Integrated mobile application for users to check available spots and manage their parking sessions.

## System Architecture
The project is built on a tiered architecture combining edge computing and IoT protocols:

1.  **Hardware Layer (Sensors & Actuators):**
    * **Raspberry Pi & Arduino:** Serve as the primary controllers for data acquisition and hardware manipulation.
    * **IR Sensors:** Detect the presence of vehicles in specific parking slots.
    * **RFID Reader:** Scans user tags for identity verification.
    * **Camera Module:** Captures images for License Plate Recognition.
    * **Servo Motors:** Control the physical barriers (gates) of the garage.

2.  **Communication Layer:**
    * **MQTT Broker:** Facilitates the exchange of messages between the Raspberry Pi and the mobile client.
    * **TCP/IP:** Standard networking for cloud and local connectivity.

3.  **Software Layer:**
    * **C++ & Python:** Used for hardware logic, sensor data processing, and image recognition algorithms.
    * **Mobile Application:** Developed to provide a user-friendly interface for garage interaction.

## Development Phases
* **Phase 1: Hardware Integration:** Connecting IR sensors and RFID modules to the Arduino/Raspberry Pi and testing basic logic.
* **Phase 2: Communication Setup:** Implementation of the MQTT protocol to ensure reliable data transmission.
* **Phase 3: Image Processing:** Developing and fine-tuning the License Plate Recognition system using camera inputs.
* **Phase 4: Application Development:** Finalizing the mobile UI and connecting it to the real-time sensor feed.

## Setup Requirements
* **Hardware:** Raspberry Pi (3/4), Arduino Uno, IR sensors, RFID RC522, Servo motors, USB/CSI Camera.
* **Software Tools:** * Linux-based OS for Raspberry Pi.
    * MQTT Broker (e.g., Mosquitto).
    * OpenCV for image processing.
    * C++ and Python environments.

## How It Works
1.  A vehicle approaches the entrance and the **RFID tag** or **license plate** is scanned.
2.  The system verifies the user's credentials against the database.
3.  Upon verification, the **servo motor** opens the gate.
4.  **IR sensors** update the cloud (via MQTT) when the vehicle occupies a spot.
5.  The **mobile app** reflects the updated garage status for all users.
