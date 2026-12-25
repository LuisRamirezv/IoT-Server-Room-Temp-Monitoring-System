
# IoT Environmental Monitoring and Security System

## Project Overview

This project is an IoT-based monitoring system designed to monitor temperature, detect movement and identify possible tampering.

The system uses a Raspberry Pi Pico to collect sensor data, display information and communicate with an MQTT broker. A Python dashboard receives and displays the data remotely.

A UPS provides battery backup during electricity interruptions, allowing the equipment to continue operating.

## Main Features

- **Temperature monitoring:** Measures the surrounding temperature using a thermistor.
- **Motion detection:** Detects movement using a PIR motion sensor.
- **Tamper detection:** Monitors the system for unauthorised physical interference.
- **LCD display:** Displays temperature readings and system alerts locally.
- **MQTT communication:** Sends sensor readings and security events to an MQTT broker.
- **Python dashboard:** Receives and displays monitoring information remotely.
- **UPS backup:** Provides battery power during interruptions to the main electricity supply.

## Hardware Components

### Networking Equipment

| Device | Model | Description |
|---|---|---|
| Cisco Switch | Catalyst 2960-C (WS-C2960C-8PC-L) | Provides wired network connectivity between the monitoring system and the network infrastructure. |
| Cisco Wireless Access Point | AIR-LAP1142N-E-K9 | Provides wireless connectivity for devices connecting to the network. |
| Raspberry Pi Pico | Pico 2 W | Main microcontroller responsible for collecting sensor readings, processing events and communicating through Wi-Fi and MQTT. |

### Sensors and Electronic Components

| Device | Description |
|---|---|
| Thermistor | Measures environmental temperature through changes in electrical resistance. |
| PIR Motion Sensor | Detects movement within its detection range. |
| Tamper Sensor | Detects physical interference with the monitoring enclosure. |
| LCD Display | Displays temperature readings and system alerts locally. |
| UPS | Provides backup battery power to keep the equipment running during power interruptions. |
| Breadboard | Used to assemble the electronic circuit. |
| Resistors | Used in the thermistor voltage-divider circuit. |
| Jumper Wires | Connect the electronic components. |

## Software and Technologies

- MicroPython
- Python 3
- MQTT
- Eclipse Mosquitto MQTT Broker
- Paho MQTT Python Client
- Raspberry Pi Pico
- PowerShell (Windows)

## System Architecture

```text
       SENSORS
          |
          v
   Raspberry Pi Pico
          |
          +------> LCD Display
          |
          v
      MQTT Broker
      (Mosquitto)
          |
          v
    Python Dashboard
      (Paho MQTT)

   UPS --> Backup power
          for the system
```

## Installation and Setup

### 1. Hardware Setup

1. Connect the thermistor to the Raspberry Pi Pico using a voltage-divider circuit.
2. Connect the PIR motion sensor to a suitable GPIO pin.
3. Connect the tamper sensor to a GPIO input.
4. Connect the LCD display using the selected communication interface.
5. Connect the UPS to provide backup power to the required equipment.
6. Check all connections before powering on the system.

### 2. Raspberry Pi Pico Configuration

1. Install MicroPython on the Raspberry Pi Pico.
2. Configure the GPIO pins for the sensors.
3. Configure the LCD display.
4. Connect the Pico to the network using the selected network interface.
5. Configure the MQTT broker IP address and credentials.
6. Run the MicroPython monitoring program.

### 3. MQTT Broker Setup

Install Eclipse Mosquitto on the computer acting as the MQTT broker.

Configure the broker to:

- Listen for MQTT connections.
- Use the appropriate network port.
- Authenticate clients using a username and password.
- Receive sensor readings and security events.

### 4. Python Dashboard Setup

Install Python 3 on the Windows computer.

Install the MQTT client library:

```powershell
pip install paho-mqtt
```

Navigate to the folder containing the dashboard:

```powershell
cd path\to\project
```

Run the dashboard:

```powershell
python dashboard.py
```

The dashboard connects to the Mosquitto broker and subscribes to the relevant MQTT topics.

## Expected System Behaviour

| Event | System Response |
|---|---|
| Temperature changes | Updated temperature is displayed and published through MQTT. |
| Motion detected | Motion event is displayed on the LCD and reported through MQTT. |
| Tampering detected | Tamper alert is displayed on the LCD and reported through MQTT. |
| Main electricity interrupted | UPS supplies backup battery power. |
| MQTT connection lost | Remote monitoring is temporarily unavailable until communication is restored. |

## Project Objectives

1. Develop an IoT monitoring system using a Raspberry Pi Pico.
2. Monitor environmental temperature.
3. Detect movement and possible physical tampering.
4. Display local information and alerts using an LCD.
5. Implement MQTT communication for remote monitoring.
6. Develop a Python dashboard to visualise sensor information.
7. Integrate a UPS to improve system availability during power interruptions.

## Future Improvements

- Add historical temperature graphs.
- Store sensor readings in a database.
- Implement automatic MQTT reconnection.
- Add a web-based dashboard.
- Improve sensor calibration and monitoring reliability.

## Author

**Luis Ramirez**

IoT, Networking and Cloud Computing Project.



<img width="1600" height="1200" alt="WhatsApp Image 2026-12-25 at 14 55 27" src="https://github.com/user-attachments/assets/32fc834f-18aa-46c7-898d-56a7f8174475" />

<img width="1200" height="1600" alt="WhatsApp Image 2026-12-25 at 14 55 19 (1)" src="https://github.com/user-attachments/assets/c3c01741-1c69-4ad1-9fe6-f2b863c06546" />
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-25 at 14 55 19" src="https://github.com/user-attachments/assets/f61fe71e-3dd1-48ce-a9da-4a348a85093d" />
<img width="683" height="518" alt="image" src="https://github.com/user-attachments/assets/ed6e205b-31f5-429b-88c3-1d0aeeec353c" />
<img width="748" height="479" alt="image" src="https://github.com/user-attachments/assets/13c927fd-a9cf-43b3-8dd5-1bbbb97f2450" />
