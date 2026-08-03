# Enterprise Network Topology Simulation (Cisco Packet Tracer)

## 📌 Project Overview
This project simulates a secure, multi-department enterprise network infrastructure built using **Cisco Packet Tracer**. Designed to mimic a mid-to-large organization layout, it demonstrates core enterprise networking principles including hierarchical segmentation, dynamic host configuration, and inter-VLAN routing.

## 🏗️ Network Architecture & Subnetting
The network is structured into three distinct departmental zones utilizing Variable Length Subnet Masking (VLSM) with `/26` subnets:
*   **Admin / IT Department:** VLAN 10 (`192.168.1.0/26`)
*   **Finance Department:** VLAN 20 (`192.168.1.64/26`)
*   **Customer Service Department:** VLAN 30 (`192.168.1.128/26`)

## ⚙️ Technologies & Protocols Implemented
*   **Switching & VLANs:** Configured trunk ports and access ports using 802.1Q encapsulation, organizing devices into departmental VLANs.
*   **Inter-VLAN Routing (Router-on-a-Stick):** Configured logical subinterfaces on a Cisco 2911 Router (`GigabitEthernet0/0.10`, `.20`, `.30`) with dot1Q tagging to allow secure inter-departmental communication.
*   **DHCP Server Pools:** Configured the Cisco router to act as a DHCP server, dynamically allocating IP addresses, default gateways, and DNS settings across all departmental subnets.
*   **Wireless Infrastructure:** Deployed enterprise Wireless Access Points (WAPs) utilizing WPA2-PSK/AES encryption to secure wireless mobile endpoints.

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
