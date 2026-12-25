# HQ Core Switch Configuration and Verification

## 1. Device Overview

| Attribute | Details |
|---|---|
| Device Name | HQ-CORE-SW01 |
| Device Model | Cisco Catalyst 3560 Multilayer Switch |
| Network Role | Core / Layer 3 Distribution |
| Location | MHCDA Headquarters |
| Switching Function | Inter-VLAN Layer 2 switching |
| Routing Function | Inter-VLAN Layer 3 routing |
| Connected Devices | Nine floor access switches |
| Trunking Protocol | IEEE 802.1Q |

The HQ core switch provides centralized VLAN connectivity and performs inter-VLAN routing for the headquarters network.

Each of the nine floor access switches connects directly to the core switch, forming a star topology.

## 2. VLAN Implementation

A total of 24 VLANs were created and verified on the core switch.

### Departmental VLANs

| VLAN ID | VLAN Name | Department |
|---:|---|---|
| 10 | EXECUTIVE | Executive |
| 20 | HR | Human Resources |
| 30 | LEGAL | Legal |
| 40 | COMPLIANCE | Compliance |
| 50 | FINANCE | Finance |
| 60 | PROCUREMENT | Procurement |
| 70 | HOUSING_APPs | Housing Applications |
| 80 | TENAT_SERVICES | Tenant Services |
| 90 | PROPERTY_MGMT | Property Management |
| 100 | ASSET_MGMT | Asset Management |
| 110 | FIELD_OPS | Field Operations |
| 120 | INSPECTIONS | Inspections |
| 130 | NETWORK_ENG | Network Engineering |
| 140 | SYSTEMS_DEV | Systems Development |
| 150 | IT_SUPPORT | IT Support |
| 160 | COMMUNICATIONS | Communications |
| 170 | COMMUNITY_ENG | Community Engagement |
| 180 | SECURITY | Physical Security |
| 190 | ADMINISTRATION | Administration |

### Infrastructure VLANs

| VLAN ID | VLAN Name | Purpose |
|---:|---|---|
| 200 | SERVERS | Server infrastructure |
| 210 | PRINTERS | Network printers |
| 220 | VOICE | IP telephony |
| 230 | NETWORK_MGMT | Network device management |
| 240 | GUEST_WIFI | Guest wireless access |

**Verification:** `show vlan brief` confirmed that all 24 planned VLANs were active.

Note: VLAN names above reflect the observed switch output. VLAN 70 and VLAN 80 have minor naming inconsistencies with the addressing plan; these can be standardized in a subsequent configuration cleanup.

## 3. Inter-VLAN Routing and SVI Configuration

The Catalyst 3560 operates as the Layer 3 gateway for the departmental and network-management VLANs.

IP routing was enabled using:

```cisco
ip routing
```

### Configured Switch Virtual Interfaces

| VLAN | Department / Purpose | Gateway IP | Subnet Mask |
|---:|---|---|---|
| 10 | Executive | 10.40.10.1 | 255.255.255.0 |
| 20 | HR | 10.40.20.1 | 255.255.255.0 |
| 30 | Legal | 10.40.30.1 | 255.255.255.0 |
| 40 | Compliance | 10.40.40.1 | 255.255.255.0 |
| 50 | Finance | 10.40.50.1 | 255.255.255.0 |
| 60 | Procurement | 10.40.60.1 | 255.255.255.0 |
| 70 | Housing Applications | 10.40.70.1 | 255.255.255.0 |
| 80 | Tenant Services | 10.40.80.1 | 255.255.255.0 |
| 90 | Property Management | 10.40.90.1 | 255.255.255.0 |
| 100 | Asset Management | 10.40.100.1 | 255.255.255.0 |
| 110 | Field Operations | 10.40.110.1 | 255.255.255.0 |
| 120 | Inspections | 10.40.120.1 | 255.255.255.0 |
| 130 | Network Engineering | 10.40.130.1 | 255.255.255.0 |
| 140 | Systems Development | 10.40.140.1 | 255.255.255.0 |
| 150 | IT Support | 10.40.150.1 | 255.255.255.0 |
| 160 | Communications | 10.40.160.1 | 255.255.255.0 |
| 170 | Community Engagement | 10.40.170.1 | 255.255.255.0 |
| 180 | Physical Security | 10.40.180.1 | 255.255.255.0 |
| 190 | Administration | 10.40.190.1 | 255.255.255.0 |
| 230 | Network Management | 10.40.230.1 | 255.255.255.0 |

All 20 configured SVIs were verified as operational (`up/up`).

VLAN 1 remains without an IP address and is administratively shut down.

VLANs 200, 210, 220, and 240 have been created, but their Layer 3 gateway interfaces have not yet been implemented.

## 4. Core-to-Floor Trunk Configuration

Nine FastEthernet interfaces connect the core switch directly to the nine floor access switches.

All nine links use IEEE 802.1Q trunking.

| Core Interface | Floor | Allowed VLANs |
|---|---|---|
| Fa0/1 | Floor 1 | 180, 190, 230 |
| Fa0/2 | Floor 2 | 160, 170, 230 |
| Fa0/3 | Floor 3 | 130, 140, 150, 230 |
| Fa0/4 | Floor 4 | 110, 120, 230 |
| Fa0/5 | Floor 5 | 90, 100, 230 |
| Fa0/6 | Floor 6 | 70, 80, 230 |
| Fa0/7 | Floor 7 | 50, 60, 230 |
| Fa0/8 | Floor 8 | 30, 40, 220, 230 |
| Fa0/9 | Floor 9 | 10, 20, 220, 230 |

### Trunk Configuration Example

```cisco
interface FastEthernet0/9
 switchport trunk allowed vlan 10,20,220,230
 switchport trunk encapsulation dot1q
 switchport mode trunk
```

The allowed VLAN lists restrict each floor's trunk to the VLANs required by that floor.

The native VLAN is currently VLAN 1 on all nine trunk links.

## 5. Verification and Testing

The following commands were used to validate the core switch implementation.

| Command | Verification Result |
|---|---|
| `show vlan brief` | All 24 planned VLANs active |
| `show running-config \| section interface Vlan` | 20 SVI configurations present |
| `show running-config \| section interface FastEthernet` | Nine configured trunk interfaces identified |
| `show interfaces trunk` | Nine trunk links operational |
| `show ip interface brief` | All 20 configured SVIs up/up |
| `show running-config \| include ip routing` | IP routing enabled |
| `show ip route` | 20 directly connected routes installed |

### Inter-VLAN Connectivity Testing

Successful connectivity tests were completed between departmental PCs located on different floors.

Examples include:

- Executive (VLAN 10) to Legal (VLAN 30).
- Executive (VLAN 10) to HR (VLAN 20).

These tests confirmed that the multilayer switch successfully routes traffic between the configured departmental VLANs.

## 6. Current Network Limitations

The following capabilities remain outside the current implementation:

- No default route or upstream WAN routing configured.
- No centralized DHCP service implemented yet.
- No ACLs restricting inter-VLAN communication.
- No server or printer gateway SVIs configured yet.
- Voice VLAN 220 is provisioned on Floors 8 and 9, but voice DHCP and call-control services are not implemented.
- Guest Wi-Fi VLAN 240 has been created but is not yet integrated with wireless infrastructure.
- The HQ core currently uses a single multilayer switch, representing a potential single point of failure.

## 7. Next Implementation Steps

Planned improvements include:

1. Implement centralized DHCP services.
2. Configure server and printer network gateways.
3. Implement inter-VLAN ACLs and security policies.
4. Complete IP telephony services.
5. Integrate guest wireless connectivity.
6. Implement WAN connectivity to branch offices.
7. Introduce routing and redundancy improvements as the design evolves.

---

**Project:** MHCDA Enterprise Network Design  
**Environment:** Cisco Packet Tracer  
**Device:** HQ-CORE-SW01  
**Documentation Status:** Configuration and operational verification completed for the current HQ core implementation.
