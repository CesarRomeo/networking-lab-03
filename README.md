
# Networking Lab 03 – Enterprise VLAN Segmentation

![Cisco](https://img.shields.io/badge/Cisco-IOS-049FD9)
![VLAN](https://img.shields.io/badge/Network-VLAN-orange)
![Trunking](https://img.shields.io/badge/Trunking-IEEE_802.1Q-blue)
![Routing](https://img.shields.io/badge/Routing-Router--on--a--Stick-green)
![SSH](https://img.shields.io/badge/Management-SSH_v2-purple)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

## 1. Project Overview

This project implements a segmented enterprise network using Cisco Packet Tracer and Cisco IOS.

The main objective is to design, implement and verify a network infrastructure that separates different business departments into individual VLANs while providing inter-VLAN routing and remote device administration.

Unlike the previous networking laboratories, this project was independently designed from scratch to simulate the network infrastructure of a small enterprise.

The implementation includes:

- Department-based network segmentation.
- IEEE 802.1Q trunking.
- Router-on-a-Stick architecture.
- Inter-VLAN routing.
- Dedicated management VLAN.
- SSH-based remote administration.
- Basic network hardening.
- Network troubleshooting and verification.

## 2. Technologies & Protocols

- Cisco IOS
- Cisco Packet Tracer
- IPv4
- Virtual Local Area Networks (VLANs)
- IEEE 802.1Q
- Access and Trunk Ports
- Native VLAN
- Allowed VLANs
- Router-on-a-Stick
- Inter-VLAN Routing
- Switched Virtual Interfaces (SVIs)
- Spanning Tree Protocol (PVST)
- PortFast
- SSH Version 2
- RSA Key Authentication Infrastructure
- MAC Address Learning
- ICMP
- Network Troubleshooting

## 3. Network Topology

![Enterprise Network Topology](diagrams/topology.png)

The simulated enterprise infrastructure consists of:

| Device | Model | Quantity |
|---|---|---:|
| Router | Cisco 2911 | 1 |
| Switch | Cisco Catalyst 2960-24TT | 2 |
| Workstation | PC-PT | 8 |
| **Total** | | **11** |

Four business departments are distributed across two access switches:

- Administration
- Engineering
- Sales
- Guests

Each switch connects one workstation from each department.

This distribution demonstrates that logical network segmentation is independent of the physical location of the connected devices.

## 4. VLAN & IP Addressing Plan

### VLAN Configuration

| VLAN ID | Name | Network | Default Gateway |
|---|---|---|---|
| 10 | ADMINISTRATION | 192.168.10.0/24 | 192.168.10.1 |
| 20 | ENGINEERING | 192.168.20.0/24 | 192.168.20.1 |
| 30 | SALES | 192.168.30.0/24 | 192.168.30.1 |
| 40 | GUESTS | 192.168.40.0/24 | 192.168.40.1 |
| 99 | MANAGEMENT | 192.168.99.0/24 | 192.168.99.1 |
| 999 | NATIVE | N/A | N/A |

All user departments operate within separate IPv4 subnets and Layer 2 broadcast domains.

VLAN 99 is dedicated to device management, while VLAN 999 is reserved as the native VLAN without an assigned IPv4 subnet.

### End Device Addressing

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

The addressing scheme uses host identifier .11 for workstations connected to S1 and .12 for workstations connected to S2.

## 5. Access Port Configuration

The same access port assignment was implemented on both switches.

| Interface | VLAN | Department |
|---|---|---|
| Fa0/1 | 10 | Administration |
| Fa0/2 | 20 | Engineering |
| Fa0/3 | 30 | Sales |
| Fa0/4 | 40 | Guests |

PortFast was enabled on workstation-facing interfaces to allow connected end devices to transition rapidly into the forwarding state.

Unused interfaces were administratively disabled.

### Verification

- [S1 VLAN Table](screenshots/01a-vlan-table-s1.png)
- [S2 VLAN Table](screenshots/01b-vlan-table-s2.png)

## 6. IEEE 802.1Q Trunking

Trunk links were implemented to transport multiple VLANs across individual physical Ethernet connections.

### Trunk Interfaces

| Link | Source Interface | Destination Interface |
|---|---|---|
| R1 - S1 | R1 Gi0/0 | S1 Gi0/1 |
| S1 - S2 | S1 Gi0/2 | S2 Gi0/1 |

### Trunk Parameters

| Parameter | Configuration |
|---|---|
| Encapsulation | IEEE 802.1Q |
| Native VLAN | 999 |
| Allowed VLANs | 10,20,30,40,99,999 |
| VLAN 1 | Excluded from allowed VLANs |

A dedicated native VLAN was selected instead of using the default VLAN 1.

Only the required VLANs are permitted across the trunk links.

### Verification

Both switches were inspected to verify the trunking state, native VLAN, allowed VLANs and Spanning Tree forwarding state.

- [S1 Trunk Verification](screenshots/02a-trunk-verification-s1.png)
- [S2 Trunk Verification](screenshots/02b-trunk-verification-s2.png)

## 7. Router-on-a-Stick Architecture

Inter-VLAN routing was implemented using a Router-on-a-Stick architecture.

A single physical Gigabit Ethernet interface connects R1 to S1. Multiple logical subinterfaces provide the default gateways for the individual VLANs.

### Router Subinterfaces

| Device | Interface | VLAN | IPv4 Address |
|---|---|---|---|
| R1 | Gi0/0.10 | 10 | 192.168.10.1/24 |
| R1 | Gi0/0.20 | 20 | 192.168.20.1/24 |
| R1 | Gi0/0.30 | 30 | 192.168.30.1/24 |
| R1 | Gi0/0.40 | 40 | 192.168.40.1/24 |
| R1 | Gi0/0.99 | 99 | 192.168.99.1/24 |
| R1 | Gi0/0.999 | 999 | Unassigned |

Each routed subinterface uses IEEE 802.1Q encapsulation corresponding to its assigned VLAN.

The physical interface does not require an IPv4 address.

The native VLAN subinterface is configured without an IPv4 address and does not provide routing services.

### Routing Behavior

All five IPv4 subnets appear as directly connected networks in the routing table of R1.

No static or dynamic routing protocols are required for communication between these locally connected networks.

### Verification

- [Router Subinterface Verification](screenshots/03-router-subinterfaces.png)
- [Inter-VLAN Routing Table](screenshots/04-inter-vlan-routing-table.png)

## 8. Connectivity Verification

### Intra-VLAN Connectivity

Communication between workstations belonging to the same VLAN was verified across the two physical switches.

Example:

ADM1 to ADM2 (192.168.10.12)

This demonstrates that devices within the same VLAN can communicate through trunk links without requiring Layer 3 routing.

![Intra-VLAN Connectivity](screenshots/05-intra-vlan-connectivity.png)

### Inter-VLAN Connectivity

Communication between different departments was verified after implementing Router-on-a-Stick.

| Source | Destination | Destination IP | Result |
|---|---|---|---|
| ADM1 | ENG1 | 192.168.20.11 | Successful |
| ADM1 | SALES2 | 192.168.30.12 | Successful |
| ADM1 | GUEST2 | 192.168.40.12 | Successful |

![Inter-VLAN Connectivity](screenshots/06-inter-vlan-connectivity.png)

The results demonstrate successful Layer 3 communication between separate VLANs through R1.

## 9. Management VLAN

A dedicated management network was implemented using VLAN 99.

Both switches are configured with Switched Virtual Interfaces (SVIs), allowing remote administration without assigning IP addresses to individual Layer 2 switch ports.

### Management Addressing

| Device | Interface | IPv4 Address | Default Gateway |
|---|---|---|---|
| R1 | Gi0/0.99 | 192.168.99.1/24 | N/A |
| S1 | VLAN 99 | 192.168.99.2/24 | 192.168.99.1 |
| S2 | VLAN 99 | 192.168.99.3/24 | 192.168.99.1 |

The default VLAN 1 management interfaces were administratively disabled on both switches.

### Verification

Management connectivity was verified from the Administration workstation.

![Management VLAN Connectivity](screenshots/07-management-vlan-connectivity.png)

## 10. Secure Remote Management

SSH Version 2 was configured on all three network devices to provide encrypted remote administrative access.

The implementation includes:

- Local administrator authentication.
- RSA key generation.
- SSH Version 2.
- Local authentication on VTY lines.
- SSH-only remote access.
- Disabled Telnet access.
- Dedicated management IP addresses.

### SSH Verification

| Device | Management IP | Evidence |
|---|---|---|
| S1 | 192.168.99.2 | [SSH Access to S1](screenshots/08a-ssh-management-s1.png) |
| S2 | 192.168.99.3 | [SSH Access to S2](screenshots/08b-ssh-management-s2.png) |
| R1 | 192.168.99.1 | [SSH Access to R1](screenshots/08c-ssh-management-r1.png) |

Successful remote access was verified from ADM1.

## 11. Basic Network Hardening

Several foundational security measures were implemented:

- Encrypted remote administration using SSH.
- Password-protected administrative access.
- Disabled unused physical interfaces.
- Dedicated management VLAN.
- Dedicated native VLAN.
- Restricted allowed VLAN lists on trunk interfaces.
- Disabled default management SVIs.
- Unauthorized access warning banners.

These measures provide a basic security foundation for the simulated enterprise network.

Advanced access control and security policies are reserved for future laboratories.

## 12. MAC Address Learning

The MAC address tables of both switches were inspected to verify dynamic address learning across multiple VLANs.

This demonstrates how Layer 2 forwarding decisions are associated with both MAC addresses and VLAN identifiers.

### Verification

- [S1 MAC Address Table](screenshots/09a-mac-address-table-s1.png)
- [S2 MAC Address Table](screenshots/09b-mac-address-table-s2.png)

## 13. Troubleshooting Case Study

### Issue: Incorrect Default Gateway

During the initial inter-VLAN connectivity tests, workstation ENG1 was unreachable from the Administration network.

However, the Engineering gateway and the second Engineering workstation remained reachable.

### Diagnostic Results

| Test | Result |
|---|---|
| ADM1 to Engineering Gateway | Successful |
| ADM1 to ENG2 | Successful |
| ADM1 to ENG1 | Failed |

These results indicated that the router subinterface and VLAN 20 infrastructure were operational.

The issue was therefore isolated to the individual workstation configuration.

### Root Cause

The default gateway configured on ENG1 contained a typographical error.

| Parameter | Incorrect Configuration | Correct Configuration |
|---|---|---|
| Default Gateway | 19.168.20.1 | 192.168.20.1 |

The incorrect gateway was outside the local IPv4 subnet.

As a result, ENG1 could not correctly forward return traffic to remote networks.

### Resolution

The default gateway was corrected and the inter-VLAN connectivity test was repeated successfully.

No changes to the switching or routing infrastructure were necessary.

### Lessons Learned

- Verify endpoint addressing before modifying network infrastructure.
- Use successful connectivity tests to isolate the scope of a failure.
- Distinguish local connectivity from routed connectivity.
- Apply a structured troubleshooting methodology.

## 14. Device Configurations

The annotated Cisco IOS configurations are available in the following files:

| Device | Configuration |
|---|---|
| S1 | [Switch S1 Configuration](configs/s1.txt) |
| S2 | [Switch S2 Configuration](configs/s2.txt) |
| R1 | [Router R1 Configuration](configs/r1.txt) |

The configuration extracts document the VLAN assignments, trunk links, management interfaces, router subinterfaces and SSH configuration.

Passwords, credential hashes and unnecessary device-specific information have been removed from the documented configurations.

The files are annotated configuration extracts rather than complete deployment scripts.

## 15. Diagnostic Commands

| Command | Purpose |
|---|---|
| `show vlan brief` | Verify VLAN creation and access port assignment |
| `show interfaces trunk` | Inspect trunk configuration |
| `show ip interface brief` | Inspect interface addressing and status |
| `show ip route` | Inspect directly connected networks |
| `show mac address-table` | Verify MAC address learning |
| `show ip ssh` | Verify SSH configuration |
| `show users` | Inspect active administrative sessions |
| `show running-config` | Inspect active device configuration |
| `ipconfig` | Verify workstation addressing |
| `ping` | Verify network connectivity |
| `ssh -l admin <address>` | Establish a remote administrative session |

## 16. Technical Limitations

This laboratory represents a simplified enterprise network rather than a production-ready infrastructure.

- Router-on-a-Stick introduces a single point of failure.
- The router trunk may become a bandwidth bottleneck.
- No physical link redundancy is implemented.
- Inter-VLAN access is unrestricted because ACLs are not configured.
- The Guest VLAN is logically segmented but is not security-isolated from other departments.
- Management VLAN access is not restricted to authorized source networks.
- Workstation IPv4 addresses are manually configured.
- Internet connectivity, NAT and DHCP are not implemented.
- Laboratory credentials are not suitable for production environments.

Potential improvements include Layer 3 switching, redundant infrastructure, EtherChannel, DHCP, access control lists and advanced port security.

## 17. Repository Structure

    networking-lab-03/
    ├── configs/
    │   ├── s1.txt
    │   ├── s2.txt
    │   └── r1.txt
    ├── diagrams/
    │   └── topology.png
    ├── screenshots/
    │   ├── 01a-vlan-table-s1.png
    │   ├── 01b-vlan-table-s2.png
    │   ├── 02a-trunk-verification-s1.png
    │   ├── 02b-trunk-verification-s2.png
    │   ├── 03-router-subinterfaces.png
    │   ├── 04-inter-vlan-routing-table.png
    │   ├── 05-intra-vlan-connectivity.png
    │   ├── 06-inter-vlan-connectivity.png
    │   ├── 07-management-vlan-connectivity.png
    │   ├── 08a-ssh-management-s1.png
    │   ├── 08b-ssh-management-s2.png
    │   ├── 08c-ssh-management-r1.png
    │   ├── 09a-mac-address-table-s1.png
    │   └── 09b-mac-address-table-s2.png
    ├── enterprise-vlan-segmentation-lab.pkt
    └── README.md

## 18. Packet Tracer Simulation

The complete network implementation can be opened and tested using Cisco Packet Tracer.

[Download Enterprise VLAN Segmentation Lab](enterprise-vlan-segmentation-lab.pkt)

The simulation includes the configured network devices, workstations, VLANs, trunk connections, inter-VLAN routing and SSH management.

## 19. Key Learning Outcomes

Through this independently designed project, I developed practical skills in:

- Designing departmental enterprise networks.
- Implementing logical network segmentation.
- Configuring access and trunk interfaces.
- Understanding IEEE 802.1Q encapsulation.
- Configuring native and allowed VLANs.
- Implementing Router-on-a-Stick architectures.
- Establishing inter-VLAN routing.
- Configuring dedicated management networks.
- Implementing encrypted remote administration.
- Applying basic network hardening.
- Diagnosing endpoint configuration errors.
- Producing structured technical documentation.

## 20. Author

**César Romeo**

Computer Science Student | Network Engineering & IT Infrastructure

This project is part of my practical networking portfolio focused on enterprise network infrastructure, Cisco technologies and network troubleshooting.

### Previous Projects

- [Networking Lab 01 – Cisco Switching Fundamentals](https://github.com/CesarRomeo/networking-lab-01)
- [Networking Lab 02 – IPv4 & IPv6 Static Routing](https://github.com/CesarRomeo/networking-lab-02)
