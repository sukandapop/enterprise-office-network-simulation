# enterprise-office-network-simulation
จำลองเครือข่ายสำนักงานที่มีการแบ่ง VLAN, Routing, DHCP และ Security Policy
# Enterprise Office Network Simulation

## Project Overview

This project simulates a small enterprise network using Cisco Packet Tracer.

The network is segmented into multiple VLANs to improve security and traffic management. Inter-VLAN communication is implemented using Router-on-a-Stick. DHCP is configured for automatic IP address allocation, and ACLs are applied to isolate guest users from internal departments.

## Network Design

### VLANs

| VLAN | Department | Network         |
| ---- | ---------- | --------------- |
| 10   | HR         | 192.168.10.0/24 |
| 20   | IT         | 192.168.20.0/24 |
| 30   | Guest      | 192.168.30.0/24 |

## Features

* VLAN Segmentation
* Access Port Configuration
* 802.1Q Trunking
* Router-on-a-Stick Inter-VLAN Routing
* DHCP Configuration
* ACL Security Policy
* Network Troubleshooting

## Technologies

* Cisco Packet Tracer
* Cisco IOS
* VLAN
* DHCP
* ACL
* Inter-VLAN Routing

## Verification

* Verified VLAN communication
* Verified DHCP address assignment
* Verified Inter-VLAN Routing
* Verified Guest VLAN isolation using ACL

## Learning Outcomes

* Configure VLANs and Trunk Links
* Implement Router-on-a-Stick
* Deploy DHCP Services
* Apply Access Control Lists
* Troubleshoot Layer 2 and Layer 3 Network Issues

## Author

Sukanda Somsiang
Computer Science Student
Loei Rajabhat University
