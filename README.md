# Enterprise Network Topology Simulation (Cisco Packet Tracer)

## 📌 Project Overview
This project simulates a secure, multi-department enterprise network infrastructure built using **Cisco Packet Tracer**. Designed to mimic a mid-to-large organization layout, it demonstrates core enterprise networking principles including hierarchical segmentation, dynamic host configuration, and inter-VLAN routing.

## 🏗️ Network Architecture & Subnetting
The network is structured into three distinct departmental zones utilizing Variable Length Subnet Masking (VLSM) with `/26` subnets:
*   **Admin / IT Department:** VLAN 10 (`192.168.1.0/26`)
*   **Finance Department:** VLAN 20 (`192.168.1.64/26`)
*   **Customer Service Department:** VLAN 30 (`192.168.1.128/26`)
<img width="1716" height="787" alt="image" src="https://github.com/user-attachments/assets/2e15d386-a957-4cdd-a33e-f786df212259" />


## ⚙️ Technologies & Protocols Implemented
*   **Switching & VLANs:** Configured trunk ports and access ports using 802.1Q encapsulation, organizing devices into departmental VLANs.
*   **Inter-VLAN Routing (Router-on-a-Stick):** Configured logical subinterfaces on a Cisco 2911 Router (`GigabitEthernet0/0.10`, `.20`, `.30`) with dot1Q tagging to allow secure inter-departmental communication.
*   **DHCP Server Pools:** Configured the Cisco router to act as a DHCP server, dynamically allocating IP addresses, default gateways, and DNS settings across all departmental subnets.
*   **Wireless Infrastructure:** Deployed enterprise Wireless Access Points (WAPs) utilizing WPA2-PSK/AES encryption to secure wireless mobile endpoints.
<img width="1247" height="582" alt="image" src="https://github.com/user-attachments/assets/ff8323ee-9585-4f2f-bfcf-1f708135d9ae" />
<img width="1012" height="912" alt="image" src="https://github.com/user-attachments/assets/56d0e23a-5dc0-45d3-b77b-3a77569069d3" />
<img width="1872" height="917" alt="image" src="https://github.com/user-attachments/assets/cf31e5f8-5f78-4703-bbb1-0d19d894c905" />



## 📂 Repository Structure & Contents
```text
Enterprise-Network-Topology/
│
├── Topology/
│   └── Enterprise_Network.pkt          # Main Cisco Packet Tracer simulation file
│
├── Configs/
│   ├── router1-config.txt              # CLI running-config backup for Cisco 2911 Router
│   └── switch-config.txt               # CLI running-config backup for Cisco Catalyst Switch
│
└── README.md                           # Project documentation
