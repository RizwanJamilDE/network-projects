# Seven Floor Building Network

A seven-floor office building network built in GNS3, with one VLAN per floor, a core switch, and a router providing inter-VLAN routing and access control.

[![Topology](<configs/7 layer building.png>)](https://github.com/RizwanJamilDE/network-projects/blob/main/7-layer-building/configs/Topology.png)

## What is implemented
- 7 VLANs (10 to 70), one per floor, each on its own /24 subnet: 192.168.10.0/24 to 192.168.70.0/24
- Trunk links from every floor switch (SW-L1 to SW-L7) to the core switch
- STP root bridge on the core switch for all VLANs (priority 8192)
- Router-on-a-stick: R1 sub-interfaces Gi0/0.10 to Gi0/0.70 act as the default gateway for each VLAN
- Department ACL (DEPT-IN): departments cannot reach each other, but all can reach the shared server at 192.168.10.10
- Guest ACL (GUEST-IN) on VLAN 70: guest traffic is blocked from all internal networks

## Devices
| Device | Role |
| --- | --- |
| R1 | Inter-VLAN routing and ACL enforcement |
| Core-Switch | Trunk aggregation, STP root for all VLANs |
| SW-L1 to SW-L7 | Floor access switches |

## Configurations
Full running configurations for every device are in the [configs](configs) folder.

## Verification
- Ping from a department PC to the server 192.168.10.10 succeeds
- Ping between two department PCs fails due to DEPT-IN
- Ping from Guest VLAN to any internal host fails due to GUEST-IN
- `show spanning-tree` confirms the core switch is root for every VLAN
