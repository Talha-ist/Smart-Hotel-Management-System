<div align="center">

# Smart Hotel Management System

**Segmented Hotel Network | Cisco Packet Tracer Simulation**

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![Networking](https://img.shields.io/badge/Networking-VLAN%20%26%20Routing-0078D4?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-ACL%20%26%20WPA2-2EA44F?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-Academic-D4A54B?style=for-the-badge)

[![Download Simulation](https://img.shields.io/badge/Download-Packet%20Tracer%20Project-2EA44F?style=for-the-badge&logo=github)](./Smart%20Hotel%20Management%20System.pkt)

[Overview](#overview) • [Topology](#network-topology) • [Features](#features) • [IP Plan](#ipv4-addressing-plan) • [Getting Started](#getting-started) • [Testing](#testing-and-verification)

</div>

## Overview

An academic Computer Networks Lab project that models a small hotel network in Cisco Packet Tracer. The design separates staff departments, guest wireless clients and server services into five VLANs, using centralized addressing, inter-VLAN routing and guest traffic restrictions.

The staff and guest websites are static HTML demonstrations hosted within the simulation. This is not a production network or a database-driven hotel booking or payment application.

## Network Topology

<p align="center">
  <img src="./screenshots/network-topology.png" width="100%" alt="Cisco Packet Tracer hotel network topology"/>
</p>

A hierarchical star topology connects one Cisco 2911 router, two Cisco 2960 switches, one wireless access point, two servers, five desktop PCs, two laptops and two smartphones (15 simulated devices). The core switch connects staff devices and both servers; the access switch connects the guest access point.

## Features

| Feature | Purpose |
|---|---|
| VLAN segmentation | Separate staff, guests and server networks |
| IEEE 802.1Q trunking | Carry multiple VLANs across trunk links |
| Router-on-a-Stick | Enable controlled inter-VLAN routing |
| DHCP and DHCP relay | Assign client IPv4 settings centrally |
| DNS | Resolve local staff and guest domain names |
| HTTP | Host separate static staff and guest portals |
| Wireless access | Connect guest laptops and smartphones |
| WPA2-PSK / AES | Protect guest wireless association |
| Extended ACL | Restrict routed guest access to internal resources |
| Device access controls | Protect simulated router and switch management |

## IPv4 Addressing Plan

| VLAN | Purpose | Subnet | Gateway |
|---|---|---|---|
| 10 | Reception and administration | 192.168.10.0/24 | 192.168.10.1 |
| 20 | Housekeeping and operations | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Guest Wi-Fi | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Internal server services | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Guest information services | 192.168.50.0/24 | 192.168.50.1 |

Client VLANs 10, 20 and 30 use centralized DHCP. VLANs 40 and 50 host the internal and guest servers respectively.

## Web Portals

### Staff management portal

<p align="center">
  <img src="./screenshots/staff-portal.png" width="100%" alt="Static staff management dashboard"/>
</p>

### Guest information portal

<p align="center">
  <img src="./screenshots/guest-portal.png" width="100%" alt="Static guest information website"/>
</p>

The screenshots show demonstration pages inside Packet Tracer; the local `.test` domains are not public websites.

## Repository Structure

```text
Smart-Hotel-Management-System/
├── Smart Hotel Management System.pkt
├── README.md
└── screenshots/
    ├── network-topology.png
    ├── staff-portal.png
    └── guest-portal.png
```

## Getting Started

1. Install Cisco Packet Tracer using the official Cisco learning platform.
2. Download the `.pkt` file linked above, or use **Code > Download ZIP**.
3. Open `Smart Hotel Management System.pkt` in a compatible Packet Tracer version.
4. Inspect the topology and device configurations.
5. Use the simulated clients to check IP assignment, local web portals and permitted or restricted connectivity.

Use only the project's demonstration environment. No real hotel infrastructure is required.

## Testing and Verification

The project report documents VLAN and trunk verification, router interface and routing-table checks, DHCP assignment, portal access, and examples of permitted and blocked guest traffic. The final acceptance matrix in the report still contains unfilled result fields. Therefore, comprehensive final pass status is not claimed here.

Recommended final checks on the saved simulation:

- Staff connectivity and approved inter-VLAN communication
- Correct DHCP leases for all client devices
- Staff and guest portal access from the appropriate clients
- Guest access restrictions and DHCP renewal after ACL application
- Wireless authentication and device management controls
- Configuration persistence after saving and reopening the project

## Limitations

- Packet Tracer simulation, not a production deployment.
- Static demonstration websites; no booking, billing or customer database.
- Single router and core switch are points of failure.
- HTTP is unencrypted; no stateful firewall or guest-to-guest isolation is implemented.

## Academic Context and Contributions

Computer Networks Lab | Group 12 | Two-person academic project.

My documented contributions include DHCP and DHCP relay, DNS and HTTP services, HTML portals, wireless configuration, guest traffic restrictions, device security, troubleshooting and documentation. Network design and implementation were collaborative; this repository is not presented as solo work.

## Future Enhancements

HTTPS, stronger management controls, redundant infrastructure, logging and additional network resilience.

---

<div align="center">

**Smart Hotel Management System**  
Network Design • Connectivity • Segmentation • Security

</div>
