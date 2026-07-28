# 🏨 Vic Modern Hotel Network Design

A Cisco Packet Tracer project that simulates an enterprise network for a three-floor hotel using VLANs, OSPF, DHCP, SSH, and Port Security.

---

## 📌 Project Objective

Design and implement a secure, scalable, and fully connected hotel network where every department is placed in a separate VLAN while allowing communication between all departments.

---

## 🛠 Technologies Used

- Cisco Packet Tracer
- Cisco Routers
- Cisco Switches
- VLAN
- Inter-VLAN Routing
- OSPF
- DHCP
- SSH

---

## 🏢 Hotel Layout

### First Floor
- Reception
- Store
- Logistics

### Second Floor
- Finance
- HR
- Sales

### Third Floor
- IT
- Admin

---

## 🌐 Network Design

- 3 Routers
- 3 Switches
- Serial DCE Connections
- OSPF Dynamic Routing
- DHCP on Every Router
- SSH Remote Access
- WiFi Support
- Printer for Every Department

---

## 🖥 VLAN Plan

| Department | VLAN | Network |
|------------|------|----------------|
| IT | 10 | 192.168.1.0/24 |
| Admin | 20 | 192.168.2.0/24 |
| Sales | 30 | 192.168.3.0/24 |
| HR | 40 | 192.168.4.0/24 |
| Finance | 50 | 192.168.5.0/24 |
| Logistics | 60 | 192.168.6.0/24 |
| Store | 70 | 192.168.7.0/24 |
| Reception | 80 | 192.168.8.0/24 |

---

## 🔗 Router Links

| Connection | Network |
|------------|----------------|
| R1 ↔ R2 | 10.10.10.0/30 |
| R2 ↔ R3 | 10.10.10.4/30 |
| R3 ↔ R1 | 10.10.10.8/30 |

---

## ✅ Features

- VLAN Segmentation
- Inter-VLAN Communication
- OSPF Dynamic Routing
- Automatic IP Assignment (DHCP)
- Secure SSH Login
- End-to-End Connectivity

---

## 🧪 Verification

- Ping Test
- OSPF Neighbors
- DHCP Address Assignment
- SSH Login
- VLAN Verification
