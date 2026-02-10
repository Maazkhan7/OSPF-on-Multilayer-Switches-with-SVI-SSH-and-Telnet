<div align="center">

# OSPF on Three Multilayer Switches with SVIs, SSH and Telnet

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-OSPF-2ea44f)

</div>

---

## Overview

A small office network without any router. Three multilayer switches route between VLANs with SVIs and exchange routes with OSPF over routed ports.

| Item | Detail |
|---|---|
| **Lab date** | 10 February 2026 |
| **Core** | 3 multilayer switches with routed links between them |
| **Routing** | OSPF process 1, area 0 |
| **VLANs** | 9 VLANs, three of them for Wi-Fi |
| **Management** | SSH on SW-1, Telnet on SW-2 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Verification

### OSPF neighbor

SW-2 is FULL with the neighbor 192.168.10.1, which is the DR on this Ethernet link.

![OSPF neighbor](01-ospf-neighbor.png)

### SW2 route table

Connected VLAN SVIs and OSPF routes in one table.

![SW2 route table](02-sw2-route-table.png)

### OSPF routes

Seven OSPF routes, with cost 2 for networks one switch away and cost 3 for two.

![OSPF routes](03-ospf-routes.png)

### OSPF database

Three router LSAs and two network LSAs in area 0.

![OSPF database](04-ospf-database.png)

### SSH SW1 routes

SSH to SW-1, then `show ip route`.

![SSH SW1 routes](05-ssh-sw1-routes.png)

### SSH SW1 VLANs

SSH to SW-1, then `show vlan`.

![SSH SW1 VLANs](06-ssh-sw1-vlans.png)

### Ping across switches

A PC reaches two other VLANs. Only the first packet is lost to ARP.

![Ping across switches](07-ping-across-switches.png)

## Key Takeaways

- `ip routing` turns a multilayer switch into a router. SVIs become the gateways.
- An Ethernet link elects a DR, a serial link does not. That is why this neighbor shows FULL/DR.
- Routed ports between switches remove spanning tree from the core links.

## Files

| File | Description |
|---|---|
| `OSPF-on-Multilayer-Switches-with-SVI-SSH-and-Telnet.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-ospf-neighbor.png` to `07-ping-across-switches.png` | Verification screenshots |

*Lab completed on 10 February 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
