# Cisco Packet Tracer DHCP / DNS / FTP / RIP Lab

Cisco Packet Tracer lab focused on multi-subnet routing, centralized DHCP, DNS-based service discovery, and FTP access across a routed network.

This repository is meant as a compact portfolio project showing hands-on work with:

- Cisco IOS CLI configuration on routers
- IP addressing and subnet planning
- DHCP relay with `ip helper-address`
- RIP v2 dynamic routing
- Static server addressing with DNS records
- End-to-end connectivity validation

## Topology

![Network topology](assets/topology.png)

## What Was Configured

- A new DHCP-enabled subnet was added to the existing topology.
- Client PCs were configured to receive addressing dynamically.
- DNS and FTP servers were configured with static IP addresses.
- DNS `A` records were added for statically addressed devices.
- Routing between all subnets was enabled with RIP v2.
- Router configurations were saved to startup configuration.

## Technical Scope

The router-side network configuration was performed in Cisco IOS CLI.

Packet Tracer server services such as DNS records, FTP users, and desktop IP settings were configured through the simulator interfaces where appropriate.

## Addressing Plan

### WAN links

| Link | Network | Addressing |
| --- | --- | --- |
| R0 ↔ R1 | `15.38.47.0/30` | R0 `15.38.47.1`, R1 `15.38.47.2` |
| R0 ↔ R2 | `15.38.47.4/30` | R0 `15.38.47.5`, R2 `15.38.47.6` |
| R0 ↔ R3 | `15.38.47.8/30` | R0 `15.38.47.9`, R3 `15.38.47.10` |
| R0 ↔ R4 | `15.38.47.12/30` | R0 `15.38.47.13`, R4 `15.38.47.14` |
| R0 ↔ R5 | `15.38.47.16/30` | R0 `15.38.47.17`, R5 `15.38.47.18` |
| R5 ↔ R6 | `15.38.47.20/30` | R5 `15.38.47.21`, R6 `15.38.47.22` |
| R6 ↔ R7 | `15.38.47.24/30` | R6 `15.38.47.25`, R7 `15.38.47.26` |
| R0 ↔ ISP | `15.38.47.28/30` | R0 `15.38.47.29`, ISP `15.38.47.30` |
| R0 ↔ DNS | `15.38.47.32/30` | R0 `15.38.47.33`, DNS `15.38.47.34` |

### LAN segments

| Subnet | Gateway | Allocation mode | Devices |
| --- | --- | --- | --- |
| `15.38.1.0/24` | R1 `15.38.1.1` | DHCP | PC_1 |
| `15.38.2.0/24` | R2 `15.38.2.1` | DHCP | PC_2, PC_3 |
| `15.38.3.0/24` | R3 `15.38.3.1` | DHCP | PC_4, PC_5, PC_6 |
| `15.38.4.0/24` | R4 `15.38.4.1` | DHCP | PC_7, PC_8, PC_9, PC_10 |
| `15.38.7.0/24` | R7 `15.38.7.1` | DHCP | PC_11 |
| `15.38.8.0/24` | R7 `15.38.8.1` | Static | FTP `15.38.8.2` |
| `15.38.47.32/30` | R0 `15.38.47.33` | Static | DNS `15.38.47.34` |

## Network Services

### DHCP

DHCP pools were created centrally on R0 for all client LANs:

- `15.38.1.0/24`
- `15.38.2.0/24`
- `15.38.3.0/24`
- `15.38.4.0/24`
- `15.38.7.0/24`

Remote LAN routers used `ip helper-address` to forward DHCP requests to the central router.

### DNS

The DNS server was configured with static addressing and the following host records:

- `ftp.lab` → `15.38.8.2`
- `dns.lab` → `15.38.47.34`
- `isp.lab` → `15.38.47.30`

### FTP

The FTP server was configured with static addressing and made reachable by DNS name from client hosts.

## Validation Performed

The project was validated in Packet Tracer with the following checks:

- CLI verification of IP addressing on router interfaces
- `ping` from `PC_11` to `ISP`
- `ping` from `PC_11` to `PC_5`
- FTP connection from `PC_2` to `ftp.lab` using DNS resolution

## Repository Contents

- `Cisco-Packet-Tracer-DHCP-DNS-FTP-RIP.pkt` - Packet Tracer project file
- `assets/topology.png` - topology screenshot
- `README.md` - project overview and implementation summary

## Why This Project Matters

This lab demonstrates practical understanding of core networking topics that are directly relevant for junior network, support, NOC, and infrastructure roles:

- subnetting and address planning
- routed multi-network environments
- DHCP and relay behavior
- service resolution with DNS
- CLI-based router configuration
- connectivity testing and troubleshooting

## Author

Aleksander Pietrzak
