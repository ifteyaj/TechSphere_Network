# VLSM Subnetting Design — TechSphere Ltd.

## IP Block Allocation
- **Assigned Block**: `172.16.0.0/22`
- **Subnet Mask**: `255.255.252.0`
- **Usable Range**: `172.16.0.1` — `172.16.3.254`
- **Total Usable Hosts**: 1022

---

## Subnetting Strategy (Largest to Smallest)

| # | Department/Link | Hosts Needed | CIDR | Subnet Mask | Usable Range | Network Address | Broadcast | Usable Hosts |
|---|-----------------|--------------|------|-------------|--------------|-----------------|-----------|--------------|
| 1 | Software Team (B) | 50 | /26 | 255.255.255.192 | 172.16.0.1 – 172.16.0.62 | 172.16.0.0 | 172.16.0.63 | 62 |
| 2 | Administration (A) | 30 | /27 | 255.255.255.224 | 172.16.0.65 – 172.16.0.94 | 172.16.0.64 | 172.16.0.95 | 30 |
| 3 | Support Team (B) | 25 | /27 | 255.255.255.224 | 172.16.0.97 – 172.16.0.126 | 172.16.0.96 | 172.16.0.127 | 30 |
| 4 | Accounts (A) | 20 | /27 | 255.255.255.224 | 172.16.0.129 – 172.16.0.158 | 172.16.0.128 | 172.16.0.159 | 30 |
| 5 | IT Support (A) | 20 | /27 | 255.255.255.224 | 172.16.0.161 – 172.16.0.190 | 172.16.0.160 | 172.16.0.191 | 30 |
| 6 | Server Room (A) | 5 | /29 | 255.255.255.248 | 172.16.0.193 – 172.16.0.198 | 172.16.0.192 | 172.16.0.199 | 6 |
| 7 | WAN Link A↔B | 2 | /30 | 255.255.255.252 | 172.16.0.201 – 172.16.0.202 | 172.16.0.200 | 172.16.0.203 | 2 |
| 8 | Public NAT Link | 2 | /30 | 255.255.255.252 | 200.20.30.1 – 200.20.30.2 | 200.20.30.0 | 200.20.30.3 | 2 |

---

## Gateway IP Assignment (First Usable IP per Subnet)

| Subnet | Gateway | DHCP Server | DNS Server | Email Server |
|--------|---------|-------------|------------|--------------|
| 172.16.0.0/26 (Software) | 172.16.0.1 | — | — | — |
| 172.16.0.64/27 (Admin) | 172.16.0.65 | — | — | — |
| 172.16.0.96/27 (Support) | 172.16.0.97 | — | — | — |
| 172.16.0.128/27 (Accounts) | 172.16.0.129 | — | — | — |
| 172.16.0.160/27 (IT Support) | 172.16.0.161 | — | — | — |
| 172.16.0.192/29 (Server Room) | 172.16.0.193 | 172.16.0.194 | 172.16.0.195 | 172.16.0.196 |
| 172.16.0.200/30 (WAN) | Router-A: 172.16.0.201<br>Router-B: 172.16.0.202 | — | — | — |

---

## IP Efficiency Summary

| Metric | Value |
|--------|-------|
| Total IPs Available | 1024 |
| IPs Allocated | 204 |
| IPs Reserved for Growth | 820 |
| Waste Percentage | ~0% (optimal VLSM) |

---

## Building A Summary

| VLAN | Department | Subnet | VLAN ID |
|------|------------|--------|---------|
| VLAN 10 | Administration | 172.16.0.64/27 | 10 |
| VLAN 20 | Accounts | 172.16.0.128/27 | 20 |
| VLAN 30 | IT Support | 172.16.0.160/27 | 30 |
| VLAN 99 | Server Room | 172.16.0.192/29 | 99 |

## Building B Summary

| VLAN | Department | Subnet | VLAN ID |
|------|------------|--------|---------|
| VLAN 40 | Software Team | 172.16.0.0/26 | 40 |
| VLAN 50 | Support Team | 172.16.0.96/27 | 50 |
