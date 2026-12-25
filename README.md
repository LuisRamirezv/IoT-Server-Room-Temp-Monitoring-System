
# IoT Environmental Monitoring and Security System

## Project Overview

This project is an IoT monitoring system that measures temperature, detects possible tampering and reports readings over a segmented wireless network.

A Raspberry Pi Pico 2 W reads the sensors, shows information on an LCD and publishes it to a Mosquitto MQTT broker. A Cisco access point and switch carry the traffic on a dedicated IoT VLAN. A UPS board keeps the Pico running during power interruptions.

## Main Features

- **Temperature monitoring** using a thermistor.
- **Motion detection** using a PIR sensor.
- **Tamper detection** using a tilt switch.
- **LCD display** for temperature, battery level and alerts.
- **MQTT communication** for sensor readings and device status.
- **Python dashboard** that shows live readings in a web browser.
- **UPS battery backup** for the Pico, with an estimated battery percentage.
- **Network segmentation** with separate management and IoT VLANs.

## Hardware

| Device | Model | Purpose |
|---|---|---|
| Switch | Cisco Catalyst 2960-C (WS-C2960C-8PC-L) | VLANs, trunking, DHCP and PoE for the AP |
| Access point | Cisco AIR-LAP1142N-E-K9 (autonomous firmware) | Wireless access for the IoT network |
| Microcontroller | Raspberry Pi Pico 2 W | Sensors, LCD, Wi-Fi and MQTT |
| UPS | UPS Pico Lite V0.4 with 18650 cell | Battery backup for the Pico |
| Sensors | Thermistor, PIR, tilt switch | Temperature, motion and tamper |
| Display | 1602 I2C LCD | Local readings and alerts |

## Network Design

```
Pico 2 W ~~Wi-Fi (SSID: IoT)~~ AP ==trunk== Fa0/2 [ 2960-C ] Fa0/3 ── PC (broker + dashboard)
                                                   Fa0/1 ── Management PC
```

| VLAN | Name | Subnet | Use |
|---|---|---|---|
| 10 | MGMT | 192.168.10.0/24 | AP and switch management (native VLAN) |
| 30 | IOT | 192.168.30.0/24 | Pico and MQTT broker |

| Device | Address |
|---|---|
| Switch VLAN 10 / VLAN 30 | 192.168.10.1 / 192.168.30.1 |
| Access point | DHCP (VLAN 10) |
| PC / MQTT broker | 192.168.30.10 (static) |
| Pico 2 W | 192.168.30.20 (static) |

| Switch port | Connected to | Mode |
|---|---|---|
| Fa0/1 | Management PC | Access, VLAN 10 |
| Fa0/2 | Access point | Trunk, VLANs 10 and 30, native 10 |
| Fa0/3 | PC / broker | Access, VLAN 30 |

## Switch Configuration

```
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.30.1 192.168.30.29
!
ip dhcp pool MGMT
 network 192.168.10.0 255.255.255.0
ip dhcp pool IOT
 network 192.168.30.0 255.255.255.0
!
vlan 10
 name MGMT
vlan 30
 name IOT
!
interface FastEthernet0/1
 description MANAGEMENT
 switchport access vlan 10
 switchport mode access
 spanning-tree portfast
!
interface FastEthernet0/2
 description AP
 switchport trunk allowed vlan 10,30
 switchport trunk native vlan 10
 switchport mode trunk
 spanning-tree portfast trunk
!
interface FastEthernet0/3
 description PC
 switchport access vlan 30
 switchport mode access
 spanning-tree portfast
!
interface Vlan10
 ip address 192.168.10.1 255.255.255.0
interface Vlan30
 ip address 192.168.30.1 255.255.255.0
```

## Access Point Configuration

```
dot11 ssid IoT
 vlan 30
 authentication open
 authentication key-management wpa version 2
 guest-mode
 wpa-psk ascii <YOUR_WIFI_PASSWORD>
!
interface Dot11Radio0
 encryption vlan 30 mode ciphers aes-ccm
 ssid IoT
 no shutdown
!
interface Dot11Radio0.10
 encapsulation dot1Q 10 native
 bridge-group 1
interface Dot11Radio0.30
 encapsulation dot1Q 30
 bridge-group 30
!
interface GigabitEthernet0.10
 encapsulation dot1Q 10 native
 bridge-group 1
interface GigabitEthernet0.30
 encapsulation dot1Q 30
 bridge-group 30
!
interface BVI1
 ip address dhcp
```

`authentication open` is the 802.11 association method. The network is still protected by WPA2-PSK with AES.

## Software

- MicroPython with `umqtt.simple`
- Python 3 with `paho-mqtt`
- Eclipse Mosquitto MQTT broker
- PowerShell (Windows)

## Setup

### 1. MQTT broker

Create a user, then add these settings to `mosquitto.conf`:

```
listener 1883
allow_anonymous false
password_file C:\Program Files\Mosquitto\passwd
```

Allow TCP port 1883 through Windows Firewall from the local network only.

### 2. Raspberry Pi Pico

1. Install MicroPython and `umqtt.simple`.
2. Set the Wi-Fi name, password, broker address and MQTT login in `main.py`.
3. Set the static address:

```python
wlan.ifconfig(("192.168.30.20", "255.255.255.0",
               "192.168.30.10", "192.168.30.10"))
```

4. Save the program to the Pico as `main.py`.

### 3. Python dashboard

```
pip install paho-mqtt
python dashboard.py
```

Open `http://localhost:8000`.

## Verification

```
show vlan brief
show interfaces trunk
show ip dhcp binding
show dot11 associations      (on the AP)
```

```
mosquitto_sub -h localhost -u <user> -P <password> -t "serverroom/#" -v
```

## Expected Behaviour

| Event | Response |
|---|---|
| Temperature changes | Updated on the LCD and published over MQTT |
| Motion detected | Shown on the LCD and reported over MQTT |
| Tampering detected | Shown on the LCD and reported over MQTT |
| External power lost | UPS keeps the Pico running |
| Wi-Fi or MQTT lost | The Pico retries the connection automatically |

The UPS powers only the Pico. Remote monitoring also needs the switch, access point and PC to remain powered.

## Future Improvements

- Apply and test ACLs to limit IoT traffic.
- Secure switch and AP management with SSH.
- Add historical temperature graphs and a database.
- Add TLS to MQTT.
- Improve sensor calibration.

## Author

Luis Ramirez

IoT, Networking and Cloud Computing Project.



<img width="1600" height="1200" alt="WhatsApp Image 2026-12-25 at 14 55 27" src="https://github.com/user-attachments/assets/32fc834f-18aa-46c7-898d-56a7f8174475" />

<img width="1200" height="1600" alt="WhatsApp Image 2026-12-25 at 14 55 19 (1)" src="https://github.com/user-attachments/assets/c3c01741-1c69-4ad1-9fe6-f2b863c06546" />
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-25 at 14 55 19" src="https://github.com/user-attachments/assets/f61fe71e-3dd1-48ce-a9da-4a348a85093d" />
<img width="683" height="518" alt="image" src="https://github.com/user-attachments/assets/ed6e205b-31f5-429b-88c3-1d0aeeec353c" />
<img width="748" height="479" alt="image" src="https://github.com/user-attachments/assets/13c927fd-a9cf-43b3-8dd5-1bbbb97f2450" />
