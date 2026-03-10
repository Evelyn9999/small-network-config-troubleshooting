# Small Network Configuration & Troubleshooting

Cisco Packet Tracer academic project documenting the design, configuration, security hardening, testing, and troubleshooting of a small routed network.

## Overview

This project demonstrates how to build and verify a small network from scratch using a Cisco ISR4321 router, two Cisco 2960 switches, and two PCs. The lab required IPv4/IPv6 addressing, subnetting, SSH-based device access, connectivity verification, and troubleshooting.

## Network Topology

![Network topology and addressing](assets/topology-and-addressing.png)

**Devices used**
- 1 × Cisco ISR4321 router (R1)
- 2 × Cisco 2960-24TT switches (S1, S2)
- 2 × PCs (PCA, PCB)

**Logical layout**
- **Subnet B (100 hosts):** `192.168.1.0/25`
- **Subnet A (50 hosts):** `192.168.1.128/26`
- Router R1 connects the two LAN segments and provides default gateway functionality.

## Addressing Plan

### IPv4 subnets
| Segment | Network |
|---|---|
| Subnet B | `192.168.1.0/25` |
| Subnet A | `192.168.1.128/26` |

### Example device addresses used in the lab
| Device | Interface / Role | IPv4 |
|---|---|---|
| R1 | G0/0/1 (Subnet B gateway) | `192.168.1.126/25` |
| R1 | G0/0/0 (Subnet A gateway) | `192.168.1.190/26` |
| S1 | VLAN 1 management | `192.168.1.189/26` |
| PCA | End host | `192.168.1.129/26` |
| PCB | End host | `192.168.1.1/25` |

### IPv6 examples visible in the lab
- `2001:db8:acad:b::1/64`
- `2001:db8:acad:a::1/64`
- Link-local gateway: `fe80::1`

## Configuration Tasks

The project work included:
- Designing the topology and splitting the original network into suitable subnets
- Assigning IPv4/IPv6 addresses to router interfaces, switch management interfaces, and PCs
- Configuring router and switch hostnames
- Setting local authentication, secure passwords, and console login
- Generating RSA keys and enabling SSH access on network devices
- Configuring switch default gateways and router interfaces
- Testing connectivity between hosts, switches, and router interfaces

## Troubleshooting

A key troubleshooting step in this lab was diagnosing failed IPv6 connectivity. After testing, the issue was fixed by enabling IPv6 routing on the router:

```txt
R1(config)# ipv6 unicast-routing
```

This restored IPv6 end-to-end communication between segments.

## Verification

The lab included connectivity and access validation such as:
- Ping tests to gateways and management IPs
- Cross-subnet connectivity checks
- IPv6 ping verification after the routing fix
- SSH login tests to router and switch management interfaces

![Verification and SSH testing](assets/verification-and-ssh.png)

## Result

The final network was successfully configured and verified. After troubleshooting the routing/configuration issue, both connectivity testing and SSH-based management access worked as expected.

## Skills Demonstrated

- Small network design
- IPv4 subnetting
- Basic IPv6 configuration
- Cisco router and switch configuration
- SSH hardening and device access control
- Connectivity verification
- Network troubleshooting and documentation

## Repository Structure

```txt
small-network-config-troubleshooting/
├── README.md
├── assets/
│   ├── topology-and-addressing.png
│   └── verification-and-ssh.png
└── docs/
    └── project-summary.md
```
