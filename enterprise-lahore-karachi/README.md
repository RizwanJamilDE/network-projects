# Enterprise Network: Lahore to Karachi

A two-site enterprise network built in GNS3, connecting a Lahore head office with a Karachi branch over redundant GRE tunnels.

![Topology](configs/Lahore%20Karachi%20VPN.png)

## What is implemented
- VLAN segmentation for Admin, Sales, IT, and Guest departments
- Inter-VLAN routing on the core switch
- Primary and backup GRE tunnels between sites, with failover tested by shutting down the primary link
- ACL restricting Guest VLAN access to internal networks
- DHCP services at both sites
- STP root bridge configured on the core switch

## Devices
| Device | Role |
| --- | --- |
| R1-Lahore, R2-Lahore | Lahore edge routers |
| R3-Karachi, R4-Karachi | Karachi edge routers |
| Core-SW | Lahore core, inter-VLAN routing, STP root |
| Branch-SW | Karachi branch core |
| SW-Admin, SW-Sales, SW-IT, SW-Guest | Lahore access switches |
| SW-Admin-KHI, SW-Sales-KHI | Karachi access switches |

## Configurations
Full running configurations for every device are in the [configs](configs) folder.

## Verification
- End-to-end ping between Lahore and Karachi hosts
- Tunnel failover tested by administratively shutting the primary path
- ACL counters checked to confirm Guest traffic is blocked
