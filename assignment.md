# TechSphere Ltd. — Dual-Building Campus Network

## Overview
Build a scalable multi-service network for TechSphere Ltd.'s dual-building campus.

## Topology
- 2 routers connected via WAN link
- 2 switches (one per building)
- 6 PCs distributed across departments
- 3 servers in Building A (DHCP, DNS, Email)

## Building A
- 1 switch connecting: Administration, Accounts, IT Support, and Server Room
- 30 users in Administration
- 20 users in Accounts
- 20 users in IT Support
- 3 servers: DHCP Server, DNS Server, Email Server

## Building B
- 1 switch connecting: Software Team and Support Team
- 50 users in Software Team
- 25 users in Support Team

## Services Required
- DHCP server centralized in Building A for all subnets
- DNS server for internal name resolution
- Email server for inter-department communication
- RIP version 2 routing between buildings
- NAT on Building B router for internet access (public IP: 200.20.30.2)

## IP Scheme
- Use 172.16.0.0/22 with VLSM subnetting
- Software Team: 172.16.0.0/26 (50 hosts)
- Administration: 172.16.0.64/27 (30 hosts)
- Support Team: 172.16.0.96/27 (25 hosts)
- Accounts: 172.16.0.128/27 (20 hosts)
- IT Support: 172.16.0.160/27 (20 hosts)
- Server Room: 172.16.0.192/29 (5 hosts)
- WAN Link: 172.16.0.200/30 (2 hosts)

## Routing
- Configure RIP v2 on both routers
- Enable version 2 with no auto-summary

## NAT
- Configure NAT overload (PAT) on Building B router
- Inside networks: Software Team and Support Team
- Outside interface: 200.20.30.2

## VLANs
- VLAN 10: Administration
- VLAN 20: Accounts
- VLAN 30: IT Support
- VLAN 40: Software Team
- VLAN 50: Support Team
- VLAN 99: Server Room
