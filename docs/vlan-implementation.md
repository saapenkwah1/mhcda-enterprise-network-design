# MHCDA Enterprise Network – VLAN Implementation

## 1. Overview

This document describes the implementation of Virtual Local Area Networks (VLANs) within the MHCDA headquarters network.

VLANs are used to logically segment the network according to organizational departments and infrastructure functions.

The implementation uses a Cisco Catalyst 3560 multilayer switch as the central switching device and nine Cisco Catalyst 2960 switches as floor-level access switches.

## 2. VLAN Design Objectives

The VLAN implementation aims to:

- Separate departmental network traffic.
- Organize network devices according to their operational functions.
- Provide dedicated infrastructure and management networks.
- Support voice and data traffic.
- Establish a foundation for inter-VLAN routing.
- Simplify network administration and troubleshooting.

## 3. VLAN Allocation

A total of 24 VLANs were created on the headquarters core switch.

### 3.1 Departmental VLANs

| VLAN ID | VLAN Name | Department | Floor |
|---:|---|---|---:|
| 10 | EXECUTIVE | Executive | 9 |
| 20 | HR | Human Resources | 9 |
| 30 | LEGAL | Legal | 8 |
| 40 | COMPLIANCE | Compliance | 8 |
| 50 | FINANCE | Finance | 7 |
| 60 | PROCUREMENT | Procurement | 7 |
| 70 | HOUSING_APPS | Housing Applications | 6 |
| 80 | TENANT_SERVICES | Tenant Services | 6 |
| 90 | PROPERTY_MGMT | Property Management | 5 |
| 100 | ASSET_MGMT | Asset Management | 5 |
| 110 | FIELD_OPS | Field Operations | 4 |
| 120 | INSPECTIONS | Inspections | 4 |
| 130 | NETWORK_ENG | Network Engineering | 3 |
| 140 | SYSTEMS_DEV | Systems Development | 3 |
| 150 | IT_SUPPORT | IT Support | 3 |
| 160 | COMMUNICATIONS | Communications | 2 |
| 170 | COMMUNITY_ENG | Community Engagement | 2 |
| 180 | SECURITY | Security | 1 |
| 190 | ADMINISTRATION | Administration | 1 |

### 3.2 Infrastructure VLANs

| VLAN ID | VLAN Name | Purpose |
|---:|---|---|
| 200 | SERVERS | Centralized server connectivity |
| 210 | PRINTERS | Network printer connectivity |
| 220 | VOICE | IP telephone traffic |
| 230 | NETWORK_MGMT | Network infrastructure management |
| 240 | GUEST_WIFI | Guest wireless connectivity |

## 4. VLAN Distribution Across Floor Switches

Each floor access switch carries the VLANs required by its assigned departments, together with the network management VLAN.

| Floor Switch | Departmental VLANs | Management VLAN |
|---|---|---|
| HQ-F01-SW01 | 180, 190 | 230 |
| HQ-F02-SW01 | 160, 170 | 230 |
| HQ-F03-SW01 | 130, 140, 150 | 230 |
| HQ-F04-SW01 | 110, 120 | 230 |
| HQ-F05-SW01 | 90, 100 | 230 |
| HQ-F06-SW01 | 70, 80 | 230 |
| HQ-F07-SW01 | 50, 60 | 230 |
| HQ-F08-SW01 | 30, 40 | 220, 230 |
| HQ-F09-SW01 | 10, 20 | 220, 230 |

Only the VLANs required on each floor are carried across its access-switch trunk.

## 5. VLAN Creation on the Core Switch

All 24 VLANs were created on the Catalyst 3560 core switch.

The following Cisco IOS commands illustrate the VLAN creation process:

```cisco
configure terminal

vlan 10
 name EXECUTIVE

vlan 20
 name HR

vlan 30
 name LEGAL

vlan 40
 name COMPLIANCE

! Continue with the remaining VLANs

end
write memory
```

The complete VLAN database was verified using:

```cisco
show vlan brief
```

## 6. VLAN Creation on Access Switches

The departmental VLANs required by each floor were also created on their respective Catalyst 2960 access switches.

This ensures that the access switches can assign end-device ports to the correct VLANs and forward traffic through their trunk uplinks.

VLANs were configured locally on the access switches. VLAN creation on the core does not automatically create the same VLANs on independent access switches when VTP synchronization is not being used.

## 7. Verification

The following commands were used to verify the VLAN implementation:

### Display VLAN Database

```cisco
show vlan brief
```

### Verify Trunk Links

```cisco
show interfaces trunk
```

### Inspect an Individual Interface

```cisco
show interfaces fastEthernet0/1 switchport
```

The actual interface identifier should be substituted according to the device's physical topology.

## 8. Implementation Results

The following results were achieved:

- All 24 VLANs were created on the HQ core switch.
- Departmental VLANs were created on the relevant floor access switches.
- VLAN 230 was used for network management.
- VLAN 220 was configured for voice traffic on Floors 8 and 9.
- Departmental access ports were assigned to their appropriate VLANs.
- Trunk links were configured to carry the required VLANs between the core and floor switches.

## 9. Design Considerations

### Departmental Segmentation

VLANs provide logical separation at Layer 2. However, VLANs alone do not enforce security restrictions between networks once Layer 3 routing is enabled.

Additional access-control policies are required to implement departmental communication restrictions.

### Voice and Data Separation

The voice VLAN configuration allows IP phones and desktop computers to share an access-switch connection while maintaining separate logical traffic.

### Trunk VLAN Allow Lists

Restricting trunk links to the VLANs required on each floor reduces unnecessary VLAN propagation and keeps the network organized.

## 10. Conclusion

The VLAN implementation establishes the logical segmentation foundation for the MHCDA headquarters network.

The completed configuration supports departmental connectivity, network management, voice traffic, and the subsequent implementation of inter-VLAN routing and centralized network services.
