# MHCDA Enterprise Network – IP Addressing Plan

## 1. Overview

This document defines the IPv4 addressing strategy for the MHCDA enterprise network.

The addressing plan is designed to provide structured IP allocation across headquarters, departmental networks, infrastructure services, and future branch office networks.

The HQ LAN uses private IPv4 addressing within the `10.40.0.0` address space.

## 2. Addressing Design Principles

The following principles guide the addressing strategy:

- Use private IPv4 address space.
- Assign dedicated subnets to departmental and infrastructure VLANs.
- Use a consistent relationship between VLAN IDs and subnet identifiers.
- Reserve gateway addresses for Layer 3 interfaces.
- Separate infrastructure and management addressing from end-user networks.
- Avoid overlapping subnets.
- Reserve address space for future branch office connectivity.

## 3. Headquarters Addressing Scheme

### 3.1 Departmental VLANs

Each departmental VLAN is allocated a dedicated `/24` subnet.

The addressing convention is:

`10.40.<VLAN-ID>.0/24`

The default gateway is assigned the first usable address:

`10.40.<VLAN-ID>.1`

| Floor | Department | VLAN | Network | Default Gateway |
|---|---|---:|---|---|
| 9 | Executive | 10 | 10.40.10.0/24 | 10.40.10.1 |
| 9 | HR | 20 | 10.40.20.0/24 | 10.40.20.1 |
| 8 | Legal | 30 | 10.40.30.0/24 | 10.40.30.1 |
| 8 | Compliance | 40 | 10.40.40.0/24 | 10.40.40.1 |
| 7 | Finance | 50 | 10.40.50.0/24 | 10.40.50.1 |
| 7 | Procurement | 60 | 10.40.60.0/24 | 10.40.60.1 |
| 6 | Housing Applications | 70 | 10.40.70.0/24 | 10.40.70.1 |
| 6 | Tenant Services | 80 | 10.40.80.0/24 | 10.40.80.1 |
| 5 | Property Management | 90 | 10.40.90.0/24 | 10.40.90.1 |
| 5 | Asset Management | 100 | 10.40.100.0/24 | 10.40.100.1 |
| 4 | Field Operations | 110 | 10.40.110.0/24 | 10.40.110.1 |
| 4 | Inspections | 120 | 10.40.120.0/24 | 10.40.120.1 |
| 3 | Network Engineering | 130 | 10.40.130.0/24 | 10.40.130.1 |
| 3 | Systems Development | 140 | 10.40.140.0/24 | 10.40.140.1 |
| 3 | IT Support | 150 | 10.40.150.0/24 | 10.40.150.1 |
| 2 | Communications | 160 | 10.40.160.0/24 | 10.40.160.1 |
| 2 | Community Engagement | 170 | 10.40.170.0/24 | 10.40.170.1 |
| 1 | Security | 180 | 10.40.180.0/24 | 10.40.180.1 |
| 1 | Administration | 190 | 10.40.190.0/24 | 10.40.190.1 |

### 3.2 Infrastructure VLANs

The following VLANs are reserved for infrastructure and shared network services.

| VLAN | Name | Proposed subnet | Proposed gateway |
|---:|---|---|---|
| 200 | SERVERS | 10.40.200.0/24 | 10.40.200.1 |
| 210 | PRINTERS | 10.40.210.0/24 | 10.40.210.1 |
| 220 | VOICE | 10.40.220.0/24 | 10.40.220.1 |
| 230 | NETWORK_MGMT | 10.40.230.0/24 | 10.40.230.1 |
| 240 | GUEST_WIFI | 10.40.240.0/24 | 10.40.240.1 |

**Implementation note:** VLANs 200, 210, 220, 230, and 240 have been created. However, the current active SVI configuration includes VLAN 230, while the other infrastructure gateways remain planned for their respective implementation stages.

## 4. Network Management Addressing

VLAN 230 is used for managing the headquarters switching infrastructure.

| Device | Management IP | VLAN |
|---|---|---:|
| HQ-CORE-SW01 | 10.40.230.1 | 230 |
| HQ-F01-SW01 | 10.40.230.11 | 230 |
| HQ-F02-SW01 | 10.40.230.12 | 230 |
| HQ-F03-SW01 | 10.40.230.13 | 230 |
| HQ-F04-SW01 | 10.40.230.14 | 230 |
| HQ-F05-SW01 | 10.40.230.15 | 230 |
| HQ-F06-SW01 | 10.40.230.16 | 230 |
| HQ-F07-SW01 | 10.40.230.17 | 230 |
| HQ-F08-SW01 | 10.40.230.18 | 230 |
| HQ-F09-SW01 | 10.40.230.19 | 230 |

Management subnet:

- Network: `10.40.230.0/24`
- Subnet mask: `255.255.255.0`
- Default gateway: `10.40.230.1`
- Core switch SVI: `10.40.230.1`
- Floor switch addresses: `10.40.230.11` – `10.40.230.19`

## 5. Subnetting Reference

The HQ departmental and infrastructure VLANs use a `/24` prefix.

| Property | Value |
|---|---|
| Subnet mask | 255.255.255.0 |
| Prefix length | /24 |
| Total addresses | 256 |
| Usable host addresses | 254 |
| Network address | .0 |
| Broadcast address | .255 |
| Default gateway convention | .1 |

The first usable address is reserved for the VLAN gateway where an SVI is implemented.

Other infrastructure addresses should be reserved to avoid conflicts with dynamically assigned client addresses.

## 6. Branch Office Addressing

Branch office subnets and WAN transit addressing will be documented during the branch network implementation phase.

The addressing plan will ensure that:

- Each branch has unique network subnets.
- Branch networks do not overlap with HQ networks.
- WAN transit networks are distinct from LAN networks.
- Routing can be implemented between all five sites.

Branch subnet allocations: **To be determined during Phase 4.**

## 7. Address Allocation and DHCP Strategy

The design reserves static addressing for network infrastructure, gateways, and designated servers.

Dynamic addressing will be implemented for end-user devices through centralized DHCP services.

The DHCP implementation will include:

- A separate DHCP scope for each applicable VLAN.
- The correct subnet mask and default gateway.
- Reserved addresses for infrastructure devices.
- DHCP relay configuration on the multilayer switch for remote VLANs.

The detailed DHCP scope allocation will be documented during Phase 3.

## 8. Current Implementation Status

The following addressing components have been implemented:

- Nineteen departmental `/24` networks.
- Departmental default gateways using SVIs.
- VLAN 230 management subnet.
- Static management IP addresses for nine floor switches.
- Core switch management gateway.

The departmental SVIs and management SVI have been verified as operational.

Infrastructure gateways, DHCP scopes, and branch network addressing will be implemented in subsequent phases.

## 9. Conclusion

The MHCDA addressing strategy provides a consistent IPv4 allocation structure for the headquarters network.

The VLAN-based subnetting approach simplifies administration, supports logical network segmentation, and provides a foundation for centralized services and future branch connectivity.
