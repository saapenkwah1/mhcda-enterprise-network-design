# MHCDA Enterprise Network – Network Design and Architecture

## 1. Overview

This document describes the proposed network architecture for the MHCDA enterprise network.

The design provides a structured and scalable infrastructure to support departmental communication, centralized network services, end-user connectivity, and communication between headquarters and branch offices.

The network is being implemented and validated using Cisco Packet Tracer.

## 2. Enterprise Network Architecture

The proposed enterprise network consists of five sites:

- One central headquarters.
- Four branch offices.

Headquarters serves as the primary network hub. Branch offices are intended to communicate with headquarters through a hub-and-spoke WAN architecture.

Centralized network services are planned at headquarters to support users and systems across the organization.

### 2.1 Design Approach

The architecture adopts the following principles:

- Hierarchical network design.
- Centralized Layer 3 switching at headquarters.
- Layer 2 access switching for end-user connectivity.
- VLAN-based departmental segmentation.
- Structured IPv4 addressing.
- Centralized network services.
- Scalable inter-site connectivity.

## 3. Headquarters Network Architecture

### 3.1 Physical Topology

The headquarters LAN uses a star topology.

A central Cisco Catalyst 3560 multilayer switch connects directly to nine Cisco Catalyst 2960 access switches, with one access switch assigned to each floor.

Each floor switch provides connectivity for the departments and end-user devices located on that floor.

### 3.2 Network Devices

| Device | Quantity | Role |
|---|---:|---|
| Cisco Catalyst 3560 | 1 | Core multilayer switch and inter-VLAN routing |
| Cisco Catalyst 2960 | 9 | Floor-level Layer 2 access switching |
| End-user PCs | Multiple | Employee workstation connectivity |
| IP phones | Multiple | Voice connectivity |
| Network printers | Planned | Shared printing services |
| Servers | Planned | Centralized network and application services |

### 3.3 Core Layer

The HQ core layer consists of one Cisco Catalyst 3560 multilayer switch.

Its responsibilities include:

- Providing Layer 3 switching.
- Hosting departmental and infrastructure SVIs.
- Routing traffic between VLANs.
- Connecting all nine floor access switches through trunk links.
- Providing the default gateways for the configured HQ VLANs.

The core switch uses the `ip routing` command to enable inter-VLAN routing.

### 3.4 Access Layer

The access layer consists of nine Cisco Catalyst 2960 switches.

Each switch connects directly to the HQ core switch and provides network access to devices on its assigned floor.

Access switches are responsible for:

- Connecting desktop computers and other end devices.
- Assigning switch ports to the appropriate departmental VLANs.
- Supporting voice VLAN configuration where required.
- Forwarding VLAN traffic to the core through 802.1Q trunk links.
- Providing a management interface through VLAN 230.

### 3.5 Physical Connectivity

The physical connection model is:

`End Device → Floor Access Switch → HQ Core Switch`

For Floors 8 and 9, the IP phone connection model is:

`Desktop PC → IP Phone → Floor Access Switch → HQ Core Switch`

The phone's PC port provides desktop connectivity while its network port connects to the access switch.

## 4. Logical Network Architecture

### 4.1 VLAN-Based Segmentation

The HQ network uses VLANs to logically separate departmental and infrastructure traffic.

Nineteen departmental VLANs are assigned across the nine floors.

Additional infrastructure VLANs are designated for:

| VLAN | Name | Purpose |
|---:|---|---|
| 200 | SERVERS | Centralized server connectivity |
| 210 | PRINTERS | Network printer connectivity |
| 220 | VOICE | IP telephone traffic |
| 230 | NETWORK_MGMT | Network infrastructure management |
| 240 | GUEST_WIFI | Guest wireless connectivity |

Departmental VLANs provide logical separation at Layer 2. Additional access-control policies will be required to restrict communication between networks according to organizational security requirements.

### 4.2 Inter-VLAN Routing

Inter-VLAN routing is implemented on the Catalyst 3560 multilayer switch.

Each departmental VLAN has a corresponding Switch Virtual Interface (SVI), which provides the default gateway for devices within that subnet.

The core switch routes traffic between VLANs.

For example, a workstation in the Executive VLAN can communicate with an authorized workstation in the Legal VLAN through the multilayer switch.

### 4.3 Network Management

VLAN 230 is dedicated to network management.

The management network uses:

- Network: `10.40.230.0/24`
- Core SVI: `10.40.230.1`
- Floor switch management addresses: `10.40.230.11` through `10.40.230.19`

This provides a dedicated logical network for managing the HQ switches.

## 5. Departmental Distribution Across HQ Floors

The organizational VLAN allocation is distributed as follows:

| Floor | Departments / Teams | VLAN IDs |
|---|---|---|
| 9 | Executive, HR | 10, 20 |
| 8 | Legal, Compliance | 30, 40 |
| 7 | Finance, Procurement | 50, 60 |
| 6 | Housing Applications, Tenant Services | 70, 80 |
| 5 | Property Management, Asset Management | 90, 100 |
| 4 | Field Operations, Inspections | 110, 120 |
| 3 | Network Engineering, Systems Development, IT Support | 130, 140, 150 |
| 2 | Communications, Community Engagement | 160, 170 |
| 1 | Security, Administration | 180, 190 |

## 6. Voice Network Design

Voice VLAN 220 is designated for IP telephone traffic.

The initial implementation covers Floors 8 and 9.

Switch access ports connected to IP phones are configured with:

- A data VLAN for the connected desktop.
- Voice VLAN 220 for telephone traffic.

This allows a desktop computer and IP phone to share a physical switch port while maintaining separate logical traffic.

The initial implementation establishes VLAN separation and Layer 2 connectivity. DHCP voice options, call-control services, and phone registration are planned for subsequent implementation stages.

## 7. Branch Network Architecture

The enterprise design includes four branch offices connected to headquarters through a planned hub-and-spoke WAN architecture.

Headquarters is the central hub, while the branch offices operate as remote sites.

The intended architecture will support:

- Communication between branch offices and headquarters.
- Access to centralized organizational services.
- Routing between the different site networks.
- Consistent network segmentation and addressing.

Branch router configuration, WAN addressing, routing protocols, and inter-site connectivity will be documented during the branch implementation phase.

## 8. Centralized Network Services

The design reserves VLAN 200 for centralized server connectivity.

Planned services include:

- DHCP for automated IP address assignment.
- DNS for name resolution.
- Web and application services.
- File services.
- NTP for time synchronization.
- Syslog for network event logging.

These services will be introduced progressively during the network services implementation phase.

## 9. Security and Future Improvements

The architecture establishes logical network segmentation through VLANs.

Further security controls are planned, including:

- Access Control Lists (ACLs) between departmental networks.
- Guest network isolation.
- Secure device management.
- Controlled access to centralized services.
- Appropriate WAN security controls.

The initial HQ design uses a single core multilayer switch. This represents a potential single point of failure. Redundant core switching and alternative network paths are possible future improvements.

## 10. Current Implementation Status

The following HQ design components have been implemented and tested:

- One multilayer core switch.
- Nine directly connected floor access switches.
- Departmental and infrastructure VLAN creation.
- Management IP addressing.
- 802.1Q trunk links.
- Departmental access-port assignments.
- Voice VLAN configuration on Floors 8 and 9.
- Twenty operational SVIs, including VLAN 230.
- Inter-VLAN routing.
- Successful cross-floor connectivity tests.

Centralized services, branch WAN connectivity, and additional security controls remain part of subsequent implementation phases.

## 11. Conclusion

The MHCDA HQ network establishes a structured enterprise LAN using hierarchical design principles, Layer 2 access switching, multilayer switching, and VLAN-based segmentation.

The architecture provides a foundation for implementing centralized services, branch connectivity, and additional security controls as the project progresses.
