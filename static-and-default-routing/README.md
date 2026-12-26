# Static and Default Routing

A multi-router network built in GNS3 using static routes for known destinations and a default route for everything else.

![Topology](configs/Static%20Default%20Routing.png)

## What is implemented
- Static routes between all routers for remote network reachability
- Default route pointing toward the exit router for unknown destinations
- IP addressing and subnetting across three LAN segments
- Switches connecting end devices at each site

## Devices
| Device | Role |
| --- | --- |
| R1, R2, R3 | Routers with static and default routes |
| SW1, SW2, SW3 | Access switches for each LAN |

## Configurations
Full running configurations for every device are in the [configs](configs) folder.

## Verification
- `show ip route` to confirm static (S) and default (S*) entries
- End-to-end ping between hosts on different LANs
- Traceroute to confirm traffic follows the expected path
