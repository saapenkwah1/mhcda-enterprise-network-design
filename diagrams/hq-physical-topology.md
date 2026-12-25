
# HQ Physical Network Topology

The headquarters LAN uses a star topology. Nine floor-level
Catalyst 2960 access switches connect directly to the central
Catalyst 3560 multilayer core switch.

```mermaid
flowchart TB
    CORE["HQ-CORE-SW01<br/>Cisco Catalyst 3560<br/>Core Multilayer Switch"]

    CORE --- F01["HQ-F01-SW01<br/>Floor 1 Access Switch"]
    CORE --- F02["HQ-F02-SW01<br/>Floor 2 Access Switch"]
    CORE --- F03["HQ-F03-SW01<br/>Floor 3 Access Switch"]
    CORE --- F04["HQ-F04-SW01<br/>Floor 4 Access Switch"]
    CORE --- F05["HQ-F05-SW01<br/>Floor 5 Access Switch"]
    CORE --- F06["HQ-F06-SW01<br/>Floor 6 Access Switch"]
    CORE --- F07["HQ-F07-SW01<br/>Floor 7 Access Switch"]
    CORE --- F08["HQ-F08-SW01<br/>Floor 8 Access Switch"]
    CORE --- F09["HQ-F09-SW01<br/>Floor 9 Access Switch"]

    F01 --- D1["Floor 1 End Devices"]
    F02 --- D2["Floor 2 End Devices"]
    F03 --- D3["Floor 3 End Devices"]
    F04 --- D4["Floor 4 End Devices"]
    F05 --- D5["Floor 5 End Devices"]
    F06 --- D6["Floor 6 End Devices"]
    F07 --- D7["Floor 7 End Devices"]
    F08 --- P8["IP Phones and PCs"]
    F09 --- P9["IP Phones and PCs"]
```

## Physical Connectivity

- Each floor switch has a direct uplink to the HQ core.
- The core-to-access connections operate as 802.1Q trunks.
- End-user devices connect to their respective floor switches.
- On Floors 8 and 9, desktop PCs connect through IP phones.
- Copper straight-through connections are used for the end-device and switch connections in the Packet Tracer simulation.

## Design Note

The core switch is a single central point of connectivity for all nine floors.
This design is simple to manage but introduces a potential single point of failure.
