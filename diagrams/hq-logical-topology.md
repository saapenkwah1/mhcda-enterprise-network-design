
# HQ Logical Network Topology

The headquarters LAN uses departmental and infrastructure VLANs.
The Catalyst 3560 multilayer switch provides inter-VLAN routing
through Switch Virtual Interfaces (SVIs).

```mermaid
flowchart TB
    CORE["HQ-CORE-SW01<br/>Catalyst 3560<br/>Layer 3 Routing"]

    CORE --> F9["Floor 9 Access Switch"]
    CORE --> F8["Floor 8 Access Switch"]
    CORE --> OTHER["Floors 1–7 Access Switches"]

    F9 --> V10["VLAN 10 - EXECUTIVE<br/>10.40.10.0/24"]
    F9 --> V20["VLAN 20 - HR<br/>10.40.20.0/24"]
    F9 --> V220A["VLAN 220 - VOICE"]

    F8 --> V30["VLAN 30 - LEGAL<br/>10.40.30.0/24"]
    F8 --> V40["VLAN 40 - COMPLIANCE<br/>10.40.40.0/24"]
    F8 --> V220B["VLAN 220 - VOICE"]

    OTHER --> DEPT["Departmental VLANs<br/>30–190 as allocated"]
    OTHER --> MGMT["VLAN 230<br/>NETWORK_MGMT<br/>10.40.230.0/24"]

    CORE --> INFRA["Reserved Infrastructure VLANs"]
    INFRA --> S200["VLAN 200 - SERVERS"]
    INFRA --> S210["VLAN 210 - PRINTERS"]
    INFRA --> S240["VLAN 240 - GUEST_WIFI"]
```

## VLAN and Routing Design

- Departmental VLANs provide logical separation between organizational units.
- Each configured departmental VLAN has an SVI on the multilayer switch.
- The SVI provides the default gateway for its respective subnet.
- VLAN 230 provides network management connectivity.
- VLAN 220 carries voice traffic on Floors 8 and 9.
- VLANs 200, 210, and 240 are reserved for infrastructure services.

## Routing

The Catalyst 3560 performs inter-VLAN routing using:

```cisco
ip routing
```

The routing table contains directly connected departmental and management networks.

## Important Implementation Note

VLAN creation does not automatically enforce security isolation between departments at Layer 3.

Access Control Lists and other security controls will be introduced in a later implementation phase.
```
