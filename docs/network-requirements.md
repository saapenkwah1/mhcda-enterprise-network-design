# MHCDA Enterprise Network – Business and Technical Requirements

## 1. Introduction

### 1.1 Project Background

MHCDA is a fictional public-sector agency responsible for providing affordable housing, managing properties and infrastructure, administering housing assistance, conducting inspections, and delivering tenant services.

As the organization expands its operations across multiple locations, it requires a structured enterprise network capable of supporting communication, access to business applications, centralized IT services, and secure connectivity between its offices.

This project focuses on designing and implementing a simulated enterprise network using Cisco Packet Tracer.

### 1.2 Project Scope

The proposed network covers five organizational sites:

| Location | Site designation | Planning staff |
|---|---|---:|
| Manhattan | Headquarters (HQ) | 240 |
| Bronx | North Branch | 55 |
| Brooklyn | South Branch | 55 |
| Queens | East Branch | 55 |
| Jersey City | West Branch | 55 |
| **Total** | **5 sites** | **460** |

The figures represent the project's planning scenario, not actual organizational employee records.

## 2. Business Requirements

The network must support the following organizational needs:

1. **Multi-site connectivity:** Employees at headquarters and branch offices must be able to communicate and access authorized organizational resources.

2. **Departmental operations:** Different departments must have reliable access to the applications, systems, and services required for their daily responsibilities.

3. **Centralized IT services:** Core network services and shared organizational resources should be hosted centrally at headquarters.

4. **Business continuity:** The network design should support future improvements in availability and resilience as the organization grows.

5. **Network manageability:** IT administrators must be able to monitor, manage, troubleshoot, and maintain network infrastructure across the different sites.

6. **Security:** The network must support logical segmentation, controlled access to resources, and appropriate protection of organizational information.

7. **Scalability:** The design must accommodate additional employees, devices, departments, and network services without requiring a complete redesign.

## 3. Technical Requirements

### 3.1 Network Architecture

- Implement a hierarchical network architecture at headquarters.
- Use a central multilayer switch to provide Layer 3 routing within the HQ LAN.
- Deploy dedicated access switches to connect end-user devices on the nine HQ floors.
- Connect branch offices to headquarters using a hub-and-spoke WAN architecture.
- Use routing between sites to enable communication across the enterprise.

### 3.2 IP Addressing and VLAN Segmentation

- Implement a structured private IPv4 addressing scheme.
- Assign dedicated VLANs to departments and infrastructure services.
- Separate network management, servers, printers, voice, and guest wireless traffic.
- Provide appropriate default gateways for departmental networks.
- Ensure that the addressing plan supports future network expansion.

### 3.3 Network Services

The proposed centralized network services include:

- Dynamic Host Configuration Protocol (DHCP).
- Domain Name System (DNS).
- Web services (HTTP/HTTPS).
- File Transfer Protocol (FTP).
- Network Time Protocol (NTP).
- Syslog for centralized logging.

### 3.4 Network Security

The network should support:

- Departmental network segmentation.
- Access control between VLANs and network resources.
- Separation of guest wireless traffic from internal business networks.
- Secure management of network infrastructure.
- Appropriate security controls between headquarters and branch offices.

### 3.5 End-User Connectivity

The infrastructure must support:

- Desktop and laptop computers.
- Network printers.
- IP telephones.
- Wireless access points and wireless clients.
- Centralized business applications and shared services.

## 4. Headquarters Requirements

Headquarters is located in Manhattan and serves as the organization's primary administrative and network hub.

The HQ network must support:

- Nine floors of departmental operations.
- Nineteen organizational units, comprising sixteen departments and three IT teams.
- Dedicated access switching for each floor.
- Centralized Layer 3 switching and inter-VLAN routing.
- Centralized network services.
- Voice and data connectivity.
- Network management and monitoring.

## 5. Branch Office Requirements

The four branch offices must have access to the organizational resources required for their operations.

The branch network design should provide:

- Local connectivity for employees and network devices.
- Departmental or functional network segmentation.
- Connectivity to centralized HQ services.
- Inter-site communication through the enterprise WAN.
- Consistent network addressing and configuration standards.

## 6. Non-Functional Requirements

| Requirement | Description |
|---|---|
| Scalability | Support organizational and infrastructure growth. |
| Availability | Provide reliable connectivity and allow progressive introduction of redundancy. |
| Performance | Support normal business applications, voice, and data traffic. |
| Manageability | Enable centralized and consistent network administration. |
| Security | Restrict unauthorized access and separate different traffic types. |
| Maintainability | Use consistent configurations, documentation, and troubleshooting practices. |

## 7. Project Constraints and Assumptions

- Cisco Packet Tracer is the primary simulation environment.
- Cisco routers and Catalyst switches are used to model the enterprise infrastructure.
- The organization, locations, employee figures, and network requirements are fictional project assumptions.
- The implementation is educational and does not represent a production deployment.
- Redundancy and advanced security capabilities will be introduced progressively as the project develops.

## 8. Project Success Criteria

The project will be considered successful when:

1. All five sites are represented in the enterprise topology.
2. Departmental and infrastructure VLANs are implemented.
3. Devices receive appropriate IP addressing.
4. Inter-VLAN routing operates successfully.
5. Branch offices can communicate with headquarters.
6. Centralized network services operate as intended.
7. Appropriate network security controls are implemented and tested.
8. Connectivity, routing, and service functionality are documented through verification evidence.

## 9. Project Status

This document establishes the business and technical requirements that guide the design and implementation of the MHCDA enterprise network.
