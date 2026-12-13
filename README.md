# Small Enterprise Network

**Enterprise Network Design, VLAN Segmentation & Infrastructure Services**

![GNS3](https://img.shields.io/badge/Platform-GNS3-blue)
![Cisco](https://img.shields.io/badge/Networking-Cisco%20IOS-049fd9)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)

## Overview
This project involves the design and implementation of a simulated small enterprise network using GNS3.

The network utilizes a centralized Cisco switching infrastructure, with departmental segmentation implemented through VLANs. A Cisco IOSv router provides inter-VLAN routing through a router-on-a-stick configuration.

Linux-based infrastructure hosts provide centralized DHCP services, allowing the simulated organization to utilize common enterprise networking services.

The project focuses on developing practical experience with network architecture, VLAN segmentation, routing, infrastructure services, and network troubleshooting.

## Project Objectives
- Design and implement a logical network architecture for a small enterprise.
- Implement departmental network segmentation using VLANs.
- Configure centralized switching and 802.1Q trunk connectivity.
- Implement router-on-a-stick inter-VLAN routing.
- Deploy centralized DHCP and DNS services.
- Explore network access controls and infrastructure security.
- Emulate Network security hardening.
- Document configurations, testing procedures, and troubleshooting.

## Network Architecture
The simulated organization is divided into four logical network segments.

| VLAN | Department | Purpose |
|---|---|---|
| 10 | Administration | Administrative workstations |
| 20 | Sales | Sales department workstations |
| 30 | IT | IT department workstations |
| 50 | Servers | Internal infrastructure services |

The network uses a centralized switching architecture, with a Cisco IOSvL2 switch connecting departmental endpoints and server infrastructure.

A Cisco IOSv router provides inter-VLAN routing using a router-on-a-stick configuration.

### Topology
![Small Enterprise Network Topology](diagrams/small-enterprise-network_12-12-2026_Diagram.png)
*Topology diagram showing departmental VLANs, centralized switching, routing, and Linux server hosts.*

![GNS Active Project Topology](screenshots/ActiveProjectTopology_12-13-2026.png)
*Active topology showing departmental VLANs, centralized switching, routing, and Linux server hosts. (A bit more messy than the diagram)*

## Device Inventory
| Device | Platform | Role |
|---|---|---|
| IOSv-1 | Cisco IOSv | Router |
| IOSvL2-1 | Cisco IOSvL2 | Central Layer 2 switch |
| VPC1, VPC2 | GNS3 VPCS | Administration workstation |
| Alpine-C | Alpine Linux | Linux sales device |
| VPC2, VPC4 | GNS3 VPCS | Sales workstation |
| KaliCLI-1 | Kali Minimal | IT workstation |
| Alpine-S | Alpine Linux | Linux server host |
| Ubuntu-1 | Ubuntu Linux | Linux server host |

## Network Segmentation
Each department is assigned its own VLAN to establish logical separation between organizational networks.

This provides a foundation for controlling interdepartmental communication, managing broadcast domains, and implementing network access policies.

The server network is separated from departmental workstations to provide a dedicated segment for shared infrastructure services.

## Routing
Inter-VLAN routing is implemented using a router-on-a-stick architecture on the Cisco IOSv router.

The router uses 802.1Q subinterfaces to provide gateway functionality for the departmental VLANs and facilitate communication between network segments.

## Infrastructure Services
The server VLAN provides a dedicated environment for internal network services.

The following services have been implemented:

- **DHCP:** Operational address allocation for network clients.
- **DNS:** Operational internal name resolution.

These services provide centralized network configuration and name resolution for the simulated enterprise environment.

## Testing & Validation
Network functionality is evaluated through configuration verification and connectivity testing.

Current implementation includes:

- VLAN creation and port assignments.
- Trunk connectivity.
- Router-on-a-stick configuration.
- DHCP service operation.

The next implamentation will be....
- DNS service operation.

Additional validation and testing will be documented as the project develops.

## Challenges & Troubleshooting
This section documents technical challenges encountered during development, including configuration issues, device compatibility, connectivity problems, and their resolutions.

The goal is to demonstrate the troubleshooting process alongside the final network configuration.

## Future Development
Potential extensions include:

- DNS service operation
- Access Control Lists (ACLs) for departmental segmentation.
- SSH-based network device administration.
- Centralized logging and monitoring.
- Internal web services.
- Network management and infrastructure monitoring.
- Additional security controls and traffic analysis.

## Lessons Learned
**Iteration 1**
**Iteration 2**
*Current*



*Project findings, configuration discoveries, and practical networking experience will be documented as development continues.*

---

**Project Platform:** GNS3  
**Networking Technologies:** Cisco IOSv, Cisco IOSvL2, VLANs, 802.1Q, Router-on-a-Stick  
**Infrastructure:** Ubuntu Linux, Alpine Linux, GNS3 VPCS  
**Services:** DHCP

*This project is actively under development. Features, configurations, and implementation details will be updated as the network evolves.*
