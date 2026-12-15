<div align="center">

# SMART HOTEL MANAGEMENT SYSTEM

### Hotel Network Infrastructure & Simulation

**Design • Connect • Segment • Protect**

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![IOS](https://img.shields.io/badge/Configuration-Cisco%20IOS-0078D4?style=for-the-badge)
![VLAN](https://img.shields.io/badge/Network-5%20VLANs-00599C?style=for-the-badge)
![Security](https://img.shields.io/badge/Security-ACL%20%26%20WPA2-2EA44F?style=for-the-badge)
![Academic](https://img.shields.io/badge/Project-Computer%20Networks-F59E0B?style=for-the-badge)

<p align="center">
  <a href="./Smart%20Hotel%20Management%20System.pkt?raw=true">
    <img src="https://img.shields.io/badge/Download-Packet%20Tracer%20Project-2EA44F?style=for-the-badge&logo=github&logoColor=white" alt="Download Packet Tracer simulation"/>
  </a>
</p>

[Overview](#project-overview) • [Features](#features) • [Topology](#network-topology) • [Screenshots](#project-screenshots) • [Installation](#installation) • [Testing](#testing-and-verification)

</div>

---

## Project Overview

Smart Hotel Management System is a Computer Networks Lab project that models a hotel network using Cisco Packet Tracer. It connects staff departments, guest wireless clients and centralized network services through a hierarchical star topology.

The design demonstrates departmental segmentation, automated IPv4 addressing, controlled inter-VLAN routing, local web services and guest access restrictions. Separate staff and guest portals use static HTML demonstration data. This is a network simulation, not a production hotel booking, billing or customer database system.

| Project characteristic | Details |
|---|---|
| Topology | Hierarchical star |
| Network devices | 15 |
| Logical networks | 5 VLANs |
| Servers | 2 |
| Client devices | 9 |
| Routing | Router-on-a-Stick |
| Course | Computer Networks Lab |
| Team | Group 12 — two members |

## Features

| Module | Functionality |
|---|---|
| VLAN segmentation | Separates departmental, guest and server networks |
| IEEE 802.1Q | Carries tagged traffic over trunk links |
| Inter-VLAN routing | Provides connectivity between directly connected VLANs, subject to access rules |
| DHCP and relay | Centralizes dynamic client IPv4 configuration |
| DNS | Resolves local staff and guest domain names |
| HTTP | Hosts separate static hotel web portals |
| Guest Wi-Fi | Connects laptops and smartphones using WPA2-PSK/AES |
| Extended ACL | Restricts routed guest access to internal resources while permitting designated services |
| Device protection | Demonstrates restricted management access and authentication |
| Verification | Uses IOS status commands, client checks, ping and browser tests |

## Network Topology

<p align="center">
  <img src="./screenshots/network-topology.png" width="100%" alt="Actual Cisco Packet Tracer hotel topology"/>
</p>

The core switch aggregates staff endpoints, both servers and the access switch. The access switch connects the guest access point. A single router provides inter-VLAN routing over an 802.1Q trunk.

### Logical architecture

```mermaid
flowchart TD
    R[Cisco 2911 Router] ---|802.1Q trunk| C[Cisco 2960 Core Switch]
    C --- A[VLAN 10: Reception and Administration]
    C --- B[VLAN 20: Housekeeping and Operations]
    C --- S[VLAN 40: Internal Server]
    C --- G[VLAN 50: Guest Web Server]
    C ---|802.1Q trunk| W[Cisco 2960 Access Switch]
    W --- AP[VLAN 30: Guest Access Point]
    AP --- L[2 Laptops and 2 Smartphones]
```

### Equipment inventory

| Device | Quantity |
|---|---:|
| Cisco 2911 router | 1 |
| Cisco 2960 switches | 2 |
| Wireless access point | 1 |
| Servers | 2 |
| Desktop PCs | 5 |
| Laptops | 2 |
| Smartphones | 2 |
| **Total** | **15** |

## IPv4 Addressing Plan

| VLAN | Department / service | Subnet | Default gateway | Allocation |
|---|---|---|---|---|
| 10 | Reception and administration | 192.168.10.0/24 | 192.168.10.1 | DHCP .100–.199 |
| 20 | Housekeeping and operations | 192.168.20.0/24 | 192.168.20.1 | DHCP .100–.199 |
| 30 | Guest Wi-Fi | 192.168.30.0/24 | 192.168.30.1 | DHCP .100–.199 |
| 40 | Internal server services | 192.168.40.0/24 | 192.168.40.1 | Static .2 |
| 50 | Guest information services | 192.168.50.0/24 | 192.168.50.1 | Static .2 |

All five subnets use a /24 mask. Client VLANs receive their addressing information from the internal DHCP server via router relay.

## Network Services

| Service | Implementation |
|---|---|
| Centralized DHCP | Internal server at 192.168.40.2 serves client VLANs 10, 20 and 30 |
| Internal DNS | 192.168.40.2 resolves staff and guest portal names |
| Guest DNS | 192.168.50.2 resolves the guest portal name |
| Staff HTTP portal | `staff.hotel.test` — static staff dashboard |
| Guest HTTP portal | `www.hotel.test` — static guest information website |

The `.test` names operate inside the simulation and are not public Internet websites.

## Network Security

The documented design uses an inbound extended ACL on the guest VLAN to restrict access to internal departments and services while allowing designated DHCP, guest DNS, HTTP and diagnostic traffic. Guest wireless authentication uses WPA2-PSK with AES. Router and switch management protections are also documented.

These controls are educational demonstrations. The ACL is not a stateful firewall and does not provide same-VLAN guest isolation. Never reuse real credentials in the public simulation.

## Technology Stack

| Technology | Purpose |
|---|---|
| Cisco Packet Tracer | Network design, simulation and verification |
| Cisco IOS CLI | Router and switch configuration |
| Ethernet / IEEE 802.1Q | LAN connectivity and VLAN trunking |
| IPv4 / ARP / ICMP | Addressing, resolution and connectivity verification |
| DHCP / DNS / HTTP | Network and web services |
| HTML | Static demonstration portals |
| WPA2-PSK / AES / ACL | Wireless protection and routed access restrictions |
| GitHub | Project distribution and documentation |

## Project Screenshots

### Staff Management & Guest Information Portals

| Staff Management Portal | Guest Information Portal |
|:---:|:---:|
| <img src="./screenshots/staff-portal.png" alt="Staff management portal" width="100%"/> | <img src="./screenshots/guest-portal.png" alt="Guest information portal" width="100%"/> |

### Centralized DHCP

<p align="center">
  <img src="./screenshots/dhcp-pools.png" width="95%" alt="Configured DHCP client pools"/>
</p>

### Internal DNS Records

<p align="center">
  <img src="./screenshots/internal-dns.png" width="95%" alt="Internal DNS records for the two local portals"/>
</p>

Screenshots are from the supplied project evidence. They illustrate configuration and interface behavior, not a complete final acceptance test.

## Repository Structure

```text
Smart-Hotel-Management-System/
├── Smart Hotel Management System.pkt
├── README.md
└── screenshots/
    ├── network-topology.png
    ├── staff-portal.png
    ├── guest-portal.png
    ├── dhcp-pools.png
    └── internal-dns.png
```

## Installation

1. Install a compatible version of Cisco Packet Tracer through Cisco's official learning platform.
2. Download the `.pkt` file using the download badge, or download the repository using **Code > Download ZIP**.
3. If using the repository ZIP, extract it into a local folder.
4. Open `Smart Hotel Management System.pkt` in Packet Tracer.
5. Inspect the topology in Realtime mode and use the simulated clients to examine services.
6. Use Simulation Mode to observe protocol exchanges within this lab.

No physical hotel infrastructure or separate C++ build environment is required.

## Testing and Verification

The academic report records earlier guest connectivity and DHCP observations, router relay configuration, VLAN and trunk evidence, portal screenshots and examples of guest access restrictions. The final acceptance matrix still contains unfilled result fields. Comprehensive final pass status is therefore not claimed.

| Verification area | Evidence status |
|---|---|
| VLAN and trunk configuration | Screenshots documented in report |
| Router interface and routing table | Screenshots documented in report |
| Guest DHCP | Successful lease recorded before final ACL testing |
| Staff and guest web portals | Demonstration screenshots supplied |
| Guest restrictions | Blocked-access examples documented |
| Complete final acceptance matrix | Results require completion from saved simulation |

### Final verification checklist

- [ ] Open the saved simulation in Packet Tracer.
- [ ] Verify staff connectivity and authorized inter-VLAN communication.
- [ ] Verify correct IPv4 leases for all nine clients.
- [ ] Verify staff and guest portal access.
- [ ] Verify guest restrictions and DHCP renewal after ACL application.
- [ ] Verify wireless authentication and management access controls.
- [ ] Save, reopen and repeat relevant checks.

## Academic Objectives and Contributions

This two-person Group 12 project demonstrates network planning, IPv4 subnetting, VLAN segmentation, routing, centralized services, static web portal development, wireless connectivity, security and troubleshooting.

My documented contributions include DHCP and DHCP relay, DNS and HTTP services, HTML portals, wireless configuration, WPA2 and ACL implementation, device security, troubleshooting and documentation. Network topology, addressing, switching and routing were collaborative team work, with individual responsibilities documented in the academic report.

## Known Limitations

- Simulation rather than production infrastructure.
- Static HTML portals without booking, payments or a customer database.
- Single router and core switch are points of failure.
- HTTP is unencrypted.
- No stateful firewall or guest-to-guest isolation.
- Final acceptance testing needs complete documented results.

## Future Enhancements

- HTTPS and stronger management security.
- Dedicated management network and logging.
- Redundant infrastructure and resilient network services.
- Multi-branch hotel network design or controlled IoT integration as a separate scope.

## Licensing and Academic Use

This is a collaborative academic project. No independent project license is declared here. Respect the contributors' permissions and applicable Cisco software terms. Cisco Packet Tracer itself is not distributed in this repository.

---

<div align="center">

**SMART HOTEL MANAGEMENT SYSTEM**

Computer Networks Lab | Cisco Packet Tracer

**Design • Connect • Segment • Protect**

</div>
