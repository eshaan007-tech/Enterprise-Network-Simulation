# Enterprise Network Simulation

A multi-office enterprise network simulation designed to demonstrate hierarchical network architecture, IPv4 addressing, subnetting, VLAN segmentation, redundant switching, wireless connectivity, and enterprise network infrastructure.

## Network Topology

![Enterprise Network Topology](./Enterprise%20Network%20Design%281%29.webp)

## Project Overview

This project involves designing and simulating a multi-office enterprise network connecting two office environments (Office A and Office B) through a structured network infrastructure.

The network follows a hierarchical three-tier architecture consisting of Core, Distribution, and Access layers, providing organized connectivity between network devices, end users, and external networks.

## Network Architecture

### 1. Core Layer
- Two Core Switches (CSW1 and CSW2).
- Provides connectivity between the distribution layer and edge router.
- Connects the enterprise network to external networks.

### 2. Distribution Layer
- Office A: DSW-A1 and DSW-A2.
- Office B: DSW-B1 and DSW-B2.
- Connects core and access layer switches.
- Provides connectivity between different network segments.

### 3. Access Layer
- Office A: ASW-A1, ASW-A2 and ASW-A3.
- Office B: ASW-B1, ASW-B2 and ASW-B3.
- Connects end-user devices to the network.
- Supports PCs, laptops, IP phones, wireless access points, and servers.

### 4. Wireless Infrastructure
- Wireless LAN Controller (WLC).
- Lightweight Wireless Access Points (LWAP).
- Provides centralized wireless network management.

### 5. WAN & Internet Connectivity
- Edge Router (R1).
- Connects the enterprise network to the Internet.
- Provides external network connectivity.

## Network Components

| Component | Quantity |
|---|---:|
| Core Switches | 2 |
| Distribution Switches | 4 |
| Access Switches | 6 |
| Edge Router | 1 |
| Wireless LAN Controller | 1 |
| Lightweight Access Points | 2 |
| IP Phones | 3 |
| PCs | 3 |
| Laptops | 2 |
| Server | 1 |

## Key Networking Concepts

- Hierarchical Three-Tier Network Architecture
- IPv4 Addressing and Subnetting
- VLAN Configuration and Network Segmentation
- Inter-VLAN Routing
- Redundant Network Connectivity
- Wireless LAN Infrastructure
- IP Telephony
- Enterprise WAN and Internet Connectivity

## Project Objectives

- Design a structured multi-office enterprise network.
- Establish connectivity between two office environments.
- Implement logical network segmentation.
- Understand hierarchical network design and switching infrastructure.
- Integrate wired and wireless network devices.
- Simulate enterprise network connectivity and infrastructure.

## Tools & Technologies

- Cisco Packet Tracer
- IPv4 Networking
- VLANs
- Ethernet Switching
- Wireless Networking

## Project Status

**Enterprise Network Simulation**

## Author

**Eshaan Uddin**

GitHub: [eshaan007-tech](https://github.com/eshaan007-tech)

---

*Designed to explore enterprise network architecture, connectivity, and infrastructure management.*
