# TaskFlow Two-Site Office Network

## Project Overview
This project demonstrates a basic two-site office network for TaskFlow Software using Cisco Packet Tracer.

The network connects the Head Office (HO) and Branch Office through two Cisco routers. Each office has its own LAN, switch, and two PCs.

## Network Topology
- Head Office Router: R1-HO
- Branch Office Router: R2-Branch
- Head Office Switch: SW1-HO
- Branch Office Switch: SW2-Branch
- End Devices: Four PCs

## IP Addressing Plan

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1-HO | G0/0 | 10.10.10.1 | 255.255.255.0 |
| R1-HO | G0/1 | 10.10.255.1 | 255.255.255.252 |
| R2-Branch | G0/0 | 10.10.20.1 | 255.255.255.0 |
| R2-Branch | G0/1 | 10.10.255.2 | 255.255.255.252 |
| PC1-Dev | NIC | 10.10.10.10 | 255.255.255.0 |
| PC2-Support | NIC | 10.10.10.11 | 255.255.255.0 |
| PC3-Team1 | NIC | 10.10.20.10 | 255.255.255.0 |
| PC4-Team2 | NIC | 10.10.20.11 | 255.255.255.0 |

## Routing
Static routing is configured between the two office networks.

**R
