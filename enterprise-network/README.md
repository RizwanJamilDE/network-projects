# Enterprise Network with NAT and Router-on-a-Stick

A small enterprise network built in GNS3. A single router (R2) provides inter-VLAN routing for four VLANs using Router-on-a-Stick, and gives all internal users internet access through NAT overload (PAT). R1 simulates the ISP, with a loopback address of 8.8.8.8 representing a public internet server.

## Topology

![Topology](<configs/Enterprise Network.png>)

## Devices

| Device | Role |
| --- | --- |
| R1 | Simulated ISP / internet |
| R2 | Enterprise edge router: inter-VLAN routing + NAT |
| Switch1 | Access switch connecting the PCs |
| PC1 - PC4 | End hosts in different VLANs |

## IP Addressing

| Network | Subnet | Gateway |
| --- | --- | --- |
| VLAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 30 | 192.168.30.0/24 | 192.168.30.1 |
| VLAN 99 | 192.168.99.0/24 | 192.168.99.1 |
| WAN (R2 to ISP) | 209.165.200.224/30 | 209.165.200.225 |
| Internet (R1 loopback) | 8.8.8.8/32 | - |

## Features Implemented

- **Router-on-a-Stick**: Sub-interfaces on R2 GigabitEthernet0/0 (.10, .20, .30, .99) with 802.1Q encapsulation, one gateway per VLAN
- **NAT Overload (PAT)**: All internal 192.168.0.0/16 traffic translated to the single public WAN address 209.165.200.226
- **Default Route**: R2 sends all unknown traffic to the ISP at 209.165.200.225
- **ISP Simulation**: R1 loopback 8.8.8.8 acts as a public server, with a return static route for 192.168.0.0/16

## Verification

- PCs in different VLANs can ping each other through R2
- PCs can ping 8.8.8.8, confirming NAT and the default route work
- `show ip nat translations` on R2 shows active PAT translations
- `show ip route` on R2 shows the default route via the ISP

## Configs

Device configurations are available in the [configs](configs) folder.
