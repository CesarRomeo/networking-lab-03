
# Networking Lab 03 – Enterprise VLAN Segmentation

## Network Topology

![Network Topology](diagrams/topology.png)

## VLAN Addressing Plan

| VLAN ID | Name | Network | Default Gateway |
|---|---|---|---|
| 10 | ADMINISTRATION | 192.168.10.0/24 | 192.168.10.1 |
| 20 | ENGINEERING | 192.168.20.0/24 | 192.168.20.1 |
| 30 | SALES | 192.168.30.0/24 | 192.168.30.1 |
| 40 | GUESTS | 192.168.40.0/24 | 192.168.40.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 |
| 999 | NATIVE | N/A | N/A |

## End Device Addressing

| Device | Switch Port | VLAN | IPv4 Address | Default Gateway |
|---|---|---|---|---|
| ADM1 | S1 Fa0/1 | 10 | 192.168.10.11/24 | 192.168.10.1 |
| ADM2 | S2 Fa0/1 | 10 | 192.168.10.12/24 | 192.168.10.1 |
| ENG1 | S1 Fa0/2 | 20 | 192.168.20.11/24 | 192.168.20.1 |
| ENG2 | S2 Fa0/2 | 20 | 192.168.20.12/24 | 192.168.20.1 |
| SALES1 | S1 Fa0/3 | 30 | 192.168.30.11/24 | 192.168.30.1 |
| SALES2 | S2 Fa0/3 | 30 | 192.168.30.12/24 | 192.168.30.1 |
| GUEST1 | S1 Fa0/4 | 40 | 192.168.40.11/24 | 192.168.40.1 |
| GUEST2 | S2 Fa0/4 | 40 | 192.168.40.12/24 | 192.168.40.1 |

## Router Subinterfaces

| Device | Interface | VLAN | IPv4 Address |
|---|---|---|---|
| R1 | Gi0/0.10 | 10 | 192.168.10.1/24 |
| R1 | Gi0/0.20 | 20 | 192.168.20.1/24 |
| R1 | Gi0/0.30 | 30 | 192.168.30.1/24 |
| R1 | Gi0/0.40 | 40 | 192.168.40.1/24 |
| R1 | Gi0/0.99 | 99 | 192.168.99.1/24 |
| R1 | Gi0/0.999 | 999 | Unassigned |

## Switch Management Interfaces

| Device | Interface | IPv4 Address | Default Gateway |
|---|---|---|---|
| S1 | VLAN 99 | 192.168.99.2/24 | 192.168.99.1 |
| S2 | VLAN 99 | 192.168.99.3/24 | 192.168.99.1 |

## Trunk Links

| Link | Source Interface | Destination Interface |
|---|---|---|
| R1 - S1 | R1 Gi0/0 | S1 Gi0/1 |
| S1 - S2 | S1 Gi0/2 | S2 Gi0/1 |

- Encapsulation: IEEE 802.1Q
- Native VLAN: 999
- Allowed VLANs: 10, 20, 30, 40, 99, 999
