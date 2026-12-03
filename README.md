# 🏠 Smart Home Automation System using Cisco Packet Tracer

An Internet of Things (IoT) and wireless networking simulation designed in Cisco Packet Tracer (v9.0.1). This project demonstrates how household appliances and security devices can be interconnected through a central Home Gateway (DLC100) for real-time remote monitoring and condition-based automation.

---

## 📋 Project Overview

Traditional homes rely on manual switches and mechanical locks, leading to energy wastage and limited remote security awareness. This simulation solves these challenges by creating a unified local wireless IoT network (`192.168.25.0/24`) where devices can be controlled manually via a Smartphone dashboard or triggered automatically based on sensor inputs.

### ✨ Key Features
- Wireless IoT Integration: All smart endpoints connect wirelessly to the Home Gateway using WPA2-PSK security (`SSID: SmartHome_WiFi`).
- Dynamic IP Addressing: Automated IPv4 allocation via the gateway's built-in DHCP Server.
- Centralized Remote Control: Real-time appliance toggling (On/Off, Lock/Unlock) through the web-based IoT Monitor portal on a Smartphone (`http://192.168.25.1`).
- Event-Driven Automation: Automated `IF-THEN` rules where detecting motion automatically turns ON the Street Lamp and activates the Security Webcam.

---

## 🛠️ Tools & Components Used

- Simulation Tool: Cisco Packet Tracer (Version 9.0.1)
- Central Controller: 1x Cisco Home Gateway (`DLC100`) — acts as Wireless Router, DHCP Server, and IoT Server
- User Interface: 1x Wireless Smartphone (`SMARTPHONE-PT`)
- Smart IoT Endpoints:
  - Smart Door (`IoT0`)
  - Street / Smart Lamp (`IoT1`)
  - Ceiling Fan (`IoT2`)
  - Motion Detector (`IoT3`)
  - Security Webcam (`IoT4`)

---

## 🌐 Network Addressing Table

| Device Name (ID) | Interface | IP Mode | IPv4 Address | Subnet Mask |
| :--- | :--- | :--- | :--- | :--- |
| Home Gateway0 (DLC100) | LAN / Wireless | Static | `192.168.25.1` | `255.255.255.0` |
| Smartphone0 | Wireless0 | DHCP | `192.168.25.100` | `255.255.255.0` |
| Door (IoT0) | Wireless0 | DHCP | `192.168.25.101` | `255.255.255.0` |
| Street Lamp (IoT1) | Wireless0 | DHCP | `192.168.25.102` | `255.255.255.0` |
| Fan (IoT2) | Wireless0 | DHCP | `192.168.25.103` | `255.255.255.0` |
| Motion Detector (IoT3) | Wireless0 | DHCP | `192.168.25.104` | `255.255.255.0` |
| Webcam (IoT4) | Wireless0 | DHCP | `192.168.25.105` | `255.255.255.0` |

---

## 🚀 How to Run the Simulation

1. Download the `.pkt` simulation file from this repository.
2. Open the file in Cisco Packet Tracer (v9.0.1 or newer).
3. Click on Smartphone0 -> Desktop -> IoT Monitor (or Web Browser at `http://192.168.25.1` with credentials `admin` / `admin`) to manually control devices.
4. Hold `Alt` + Click on the Motion Detector (IoT3) in the workspace to trigger motion and observe the Street Lamp and Webcam activate automatically.

---

## 📂 Repository Contents

- `Smart_Home_Automation_Final_Report-v3.pdf` — Complete academic project documentation including system design, test cases, and simulation screenshots.
- `Smart_Home_Automation.pkt` — Cisco Packet Tracer network simulation file (replace with your exact `.pkt` file name).

---

## 👨‍💻 Author

- Name: Niketan
- Course: B.Tech — Computer Science & Engineering (1st Semester)
- Institution: ABES Engineering College, Ghaziabad# HCLTECH-project
Wireless Smart Home Automation and IoT monitoring simulation built using Cisco Packet Tracer (DLC100 Home Gateway).
