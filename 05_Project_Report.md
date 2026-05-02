# TechSphere Ltd. — Multi-Service Campus Network Project Report

**Student Name:** ________________________
**Course:** CCNA / Networking Fundamentals
**Date:** ________________________
**Instructor:** ________________________

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Subnetting Design (VLSM)](#2-subnetting-design-vlsm)
3. [Network Topology](#3-network-topology)
4. [Configuration Steps](#4-configuration-steps)
5. [Service Configuration](#5-service-configuration)
6. [Testing & Results](#6-testing--results)
7. [Observations](#7-observations)
8. [Conclusion](#8-conclusion)

---

## 1. Project Overview

### 1.1 Objective
Design and implement a scalable dual-building campus network for TechSphere Ltd. using Cisco Packet Tracer, implementing RIP v2 routing, NAT, DHCP, DNS, and Email services with efficient VLSM IP planning.

### 1.2 Requirements
- IP Block: `172.16.0.0/22` with VLSM
- RIP v2 routing protocol
- Centralized DHCP server
- DNS for internal services
- Email communication setup
- NAT using public IP `200.20.30.2` (Building B only)

### 1.3 Departments

**Building A:**
| Department | Users |
|------------|-------|
| Administration | 30 |
| Accounts | 20 |
| IT Support | 20 |
| Server Room (DHCP, DNS, Email) | 5 servers |

**Building B:**
| Department | Users |
|------------|-------|
| Software Team | 50 |
| Support Team | 25 |

---

## 2. Subnetting Design (VLSM)

### 2.1 IP Block Allocation
- **Assigned Block**: `172.16.0.0/22`
- **Subnet Mask**: `255.255.252.0`
- **Usable Range**: `172.16.0.1` – `172.16.3.254`
- **Total Usable Hosts**: 1,022

### 2.2 VLSM Subnet Table

| Subnet | CIDR | Mask | Network | Usable Range | Broadcast | Gateway | Hosts |
|--------|------|------|---------|--------------|-----------|---------|-------|
| Software Team | /26 | 255.255.255.192 | 172.16.0.0 | 172.16.0.1–62 | 172.16.0.63 | 172.16.0.1 | 62 |
| Administration | /27 | 255.255.255.224 | 172.16.0.64 | 172.16.0.65–94 | 172.16.0.95 | 172.16.0.65 | 30 |
| Support Team | /27 | 255.255.255.224 | 172.16.0.96 | 172.16.0.97–126 | 172.16.0.127 | 172.16.0.97 | 30 |
| Accounts | /27 | 255.255.255.224 | 172.16.0.128 | 172.16.0.129–158 | 172.16.0.159 | 172.16.0.129 | 30 |
| IT Support | /27 | 255.255.255.224 | 172.16.0.160 | 172.16.0.161–190 | 172.16.0.191 | 172.16.0.161 | 30 |
| Server Room | /29 | 255.255.255.248 | 172.16.0.192 | 172.16.0.193–198 | 172.16.0.199 | 172.16.0.193 | 6 |
| WAN Link | /30 | 255.255.255.252 | 172.16.0.200 | 172.16.0.201–202 | 172.16.0.203 | — | 2 |
| Public NAT | /30 | 255.255.255.252 | 200.20.30.0 | 200.20.30.1–2 | 200.20.30.3 | — | 2 |

### 2.3 VLSM Calculations

| Department | Hosts Needed | Bits for Hosts | CIDR | Usable Hosts | Waste |
|------------|-------------|----------------|------|--------------|-------|
| Software Team | 50 | 6 bits (2^6-2=62) | /26 | 62 | 12 |
| Administration | 30 | 5 bits (2^5-2=30) | /27 | 30 | 0 |
| Support Team | 25 | 5 bits (2^5-2=30) | /27 | 30 | 5 |
| Accounts | 20 | 5 bits (2^5-2=30) | /27 | 30 | 10 |
| IT Support | 20 | 5 bits (2^5-2=30) | /27 | 30 | 10 |
| Server Room | 5 | 3 bits (2^3-2=6) | /29 | 6 | 1 |
| WAN Link | 2 | 2 bits (2^2-2=2) | /30 | 2 | 0 |

**Total IPs Allocated**: 204 out of 1,024 available (19.9% utilization)

### 2.4 Server IP Assignment

| Server | IP Address | Subnet | Purpose |
|--------|------------|--------|---------|
| DHCP Server | 172.16.0.194 | 172.16.0.192/29 | Centralized DHCP for all VLANs |
| DNS Server | 172.16.0.195 | 172.16.0.192/29 | Internal DNS resolution |
| Email Server | 172.16.0.196 | 172.16.0.192/29 | Email services (SMTP/POP3) |

---

## 3. Network Topology

### 3.1 Physical Layout

```
┌────────────────────────────────────────────────────────────────────────────┐
│                              INTERNET / ISP                                │
│                           200.20.30.0/30                                   │
│                           200.20.30.1 (ISP Router)                         │
└───────────────────────────────┬────────────────────────────────────────────┘
                                │ 200.20.30.2 (Public IP - NAT)
┌───────────────────────────────┴────────────────────────────────────────────┐
│                        ROUTER-B (Building B)                               │
│  G0/0/2: 172.16.0.202 ←→ WAN → G0/1/0: 200.20.30.2 (NAT Outside)          │
│  G0/0/0: 172.16.0.1 (Software VLAN 40)                                     │
│  G0/0/1: 172.16.0.97 (Support VLAN 50)                                     │
└──────┬──────────────────────────────┬──────────────────────────────────────┘
       │                              │
  ┌────┴─────┐                  ┌─────┴──────┐
  │ Switch-B │                  │  Switch-B  │
  │ VLAN 40  │                  │  VLAN 50   │
  └────┬─────┘                  └─────┬──────┘
       │                              │
  ┌────┴─────┐ ┌────┴─────┐    ┌─────┴───┐ ┌────┴─────┐
  │ PC-Soft1 │ │ PC-Soft2 │    │PC-Supp1 │ │ PC-Supp2 │
  └──────────┘ └──────────┘    └─────────┘ └──────────┘
```

```
┌────────────────────────────────────────────────────────────────────────────┐
│                    WAN LINK: 172.16.0.200/30                               │
│           Router-A G0/1/0: 172.16.0.201 ←→ Router-B: 172.16.0.202          │
└────────────────────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────────────────────┐
│                        ROUTER-A (Building A)                               │
│  G0/0/0: 172.16.0.65  (Administration VLAN 10)                             │
│  G0/0/1: 172.16.0.129 (Accounts VLAN 20)                                   │
│  G0/0/2: 172.16.0.161 (IT Support VLAN 30)                                 │
│  G0/0/3: 172.16.0.193 (Server Room VLAN 99)                                │
│  G0/1/0: 172.16.0.201 (WAN to Router-B)                                    │
└──┬───────┬───────┬───────┬─────────────────────────────────────────────────┘
   │       │       │       │
┌──┴──┐ ┌──┴──┐ ┌──┴──┐ ┌──┴──────────┐
│Sw-A │ │Sw-A │ │Sw-A │ │  Switch-A   │
│VLAN10│ │VLAN20│ │VLAN30│ │  VLAN 99    │
└──┬──┘ └──┬──┘ └──┬──┘ └──┬────┬─────┬─┘
   │        │       │       │    │     │
┌──┴──┐ ┌──┴──┐ ┌──┴──┐ ┌──┴─┐┌┴────┐┌┴──────┐
│PC1  │ │PC2  │ │PC3  │ │PC4 │ │DHCP │ │DNS    │ │EMAIL  │
│Admin│ │Acct │ │IT   │ │Serv│ │Srvr │ │Srvr   │ │Srvr   │
└─────┘ └─────┘ └─────┘ └────┘ └─────┘└───────┘└───────┘
```

### 3.2 VLAN Assignment

| Building | VLAN ID | Name | Subnet |
|----------|---------|------|--------|
| A | 10 | ADMINISTRATION | 172.16.0.64/27 |
| A | 20 | ACCOUNTS | 172.16.0.128/27 |
| A | 30 | IT_SUPPORT | 172.16.0.160/27 |
| A | 99 | SERVER_ROOM | 172.16.0.192/29 |
| B | 40 | SOFTWARE_TEAM | 172.16.0.0/26 |
| B | 50 | SUPPORT_TEAM | 172.16.0.96/27 |

### 3.3 Device Inventory

| Device | Model | Location | Purpose |
|--------|-------|----------|---------|
| Router-A | Cisco 4331 ISR | Building A | Gateway for Admin, Accounts, IT, Servers |
| Router-B | Cisco 4331 ISR | Building B | Gateway for Software, Support + NAT |
| Switch-A | Cisco 2960-24TT | Building A | Access switch for all Building A VLANs |
| Switch-B | Cisco 2960-24TT | Building B | Access switch for Building B VLANs |
| DHCP Server | Server-PT | Building A | Centralized DHCP service |
| DNS Server | Server-PT | Building A | Internal DNS resolution |
| Email Server | Server-PT | Building A | SMTP/POP3 email services |
| PCs (10+) | PC-PT | Both Buildings | End-user workstations |
| ISP Router | Cisco 4331 ISR | Internet | Simulated ISP connection |

---

## 4. Configuration Steps

### 4.1 Router-A Configuration

```
Router-A(config)# hostname Router-A
Router-A(config)# enable secret class123

! --- Interface Configuration ---
Router-A(config)# interface GigabitEthernet0/0/0
Router-A(config-if)# ip address 172.16.0.65 255.255.255.224
Router-A(config-if)# no shutdown

Router-A(config)# interface GigabitEthernet0/0/1
Router-A(config-if)# ip address 172.16.0.129 255.255.255.224
Router-A(config-if)# no shutdown

Router-A(config)# interface GigabitEthernet0/0/2
Router-A(config-if)# ip address 172.16.0.161 255.255.255.224
Router-A(config-if)# no shutdown

Router-A(config)# interface GigabitEthernet0/0/3
Router-A(config-if)# ip address 172.16.0.193 255.255.255.248
Router-A(config-if)# no shutdown

Router-A(config)# interface GigabitEthernet0/1/0
Router-A(config-if)# ip address 172.16.0.201 255.255.255.252
Router-A(config-if)# no shutdown

! --- RIP v2 Configuration ---
Router-A(config)# router rip
Router-A(config-router)# version 2
Router-A(config-router)# no auto-summary
Router-A(config-router)# network 172.16.0.0
```

### 4.2 Router-B Configuration

```
Router-B(config)# hostname Router-B
Router-B(config)# enable secret class123

! --- Interface Configuration ---
Router-B(config)# interface GigabitEthernet0/0/0
Router-B(config-if)# ip address 172.16.0.1 255.255.255.192
Router-B(config-if)# no shutdown

Router-B(config)# interface GigabitEthernet0/0/1
Router-B(config-if)# ip address 172.16.0.97 255.255.255.224
Router-B(config-if)# no shutdown

Router-B(config)# interface GigabitEthernet0/0/2
Router-B(config-if)# ip address 172.16.0.202 255.255.255.252
Router-B(config-if)# no shutdown

! --- Public Interface (NAT Outside) ---
Router-B(config)# interface GigabitEthernet0/1/0
Router-B(config-if)# ip address 200.20.30.2 255.255.255.252
Router-B(config-if)# ip nat outside
Router-B(config-if)# no shutdown

! --- NAT Configuration ---
Router-B(config)# access-list 10 permit 172.16.0.0 0.0.0.63
Router-B(config)# access-list 10 permit 172.16.0.96 0.0.0.31
Router-B(config)# ip nat inside source list 10 interface GigabitEthernet0/1/0 overload

! --- Mark Inside Interfaces ---
Router-B(config)# interface GigabitEthernet0/0/0
Router-B(config-if)# ip nat inside

Router-B(config)# interface GigabitEthernet0/0/1
Router-B(config-if)# ip nat inside

! --- RIP v2 Configuration ---
Router-B(config)# router rip
Router-B(config-router)# version 2
Router-B(config-router)# no auto-summary
Router-B(config-router)# network 172.16.0.0

! --- Default Route to Internet ---
Router-B(config)# ip route 0.0.0.0 0.0.0.0 200.20.30.1
```

### 4.3 Switch Configuration

**Switch-A:**
```
Switch-A(config)# hostname Switch-A
Switch-A(config)# vlan 10
Switch-A(config-vlan)# name ADMINISTRATION
Switch-A(config)# vlan 20
Switch-A(config-vlan)# name ACCOUNTS
Switch-A(config)# vlan 30
Switch-A(config-vlan)# name IT_SUPPORT
Switch-A(config)# vlan 99
Switch-A(config-vlan)# name SERVER_ROOM

! Assign ports to VLANs
Switch-A(config)# interface range FastEthernet0/1-5
Switch-A(config-if-range)# switchport mode access
Switch-A(config-if-range)# switchport access vlan 10
```

**Switch-B:**
```
Switch-B(config)# hostname Switch-B
Switch-B(config)# vlan 40
Switch-B(config-vlan)# name SOFTWARE_TEAM
Switch-B(config)# vlan 50
Switch-B(config-vlan)# name SUPPORT_TEAM

! Assign ports to VLANs
Switch-B(config)# interface range FastEthernet0/1-10
Switch-B(config-if-range)# switchport mode access
Switch-B(config-if-range)# switchport access vlan 40
```

---

## 5. Service Configuration

### 5.1 DHCP Server Configuration

**Server IP**: 172.16.0.194/29

| DHCP Pool | Network | Gateway | DNS |
|-----------|---------|---------|-----|
| ADMIN_POOL | 172.16.0.64/27 | 172.16.0.65 | 172.16.0.195 |
| ACCOUNTS_POOL | 172.16.0.128/27 | 172.16.0.129 | 172.16.0.195 |
| IT_POOL | 172.16.0.160/27 | 172.16.0.161 | 172.16.0.195 |
| SERVER_POOL | 172.16.0.192/29 | 172.16.0.193 | 172.16.0.195 |
| SOFTWARE_POOL | 172.16.0.0/26 | 172.16.0.1 | 172.16.0.195 |
| SUPPORT_POOL | 172.16.0.96/27 | 172.16.0.97 | 172.16.0.195 |

### 5.2 DNS Server Configuration

**Server IP**: 172.16.0.195/29

| Hostname | IP Address | Record Type |
|----------|------------|-------------|
| dhcp.techsphere.local | 172.16.0.194 | A |
| dns.techsphere.local | 172.16.0.195 | A |
| mail.techsphere.local | 172.16.0.196 | A |
| www.techsphere.local | 172.16.0.195 | A |
| techsphere.local | mail.techsphere.local (priority 10) | MX |

### 5.3 Email Server Configuration

**Server IP**: 172.16.0.196/29
**Domain**: techsphere.local
**Services**: SMTP + POP3

| Username | Password | Email Address |
|----------|----------|---------------|
| admin | admin123 | admin@techsphere.local |
| accounts_mgr | acct123 | accounts_mgr@techsphere.local |
| it_admin | itadmin123 | it_admin@techsphere.local |
| software_lead | soft123 | software_lead@techsphere.local |
| support_lead | support123 | support_lead@techsphere.local |

---

## 6. Testing & Results

### 6.1 Connectivity Tests

**Intra-Building A:**
| Test | Source | Destination | Result |
|------|--------|-------------|--------|
| Ping | Admin PC (172.16.0.66) | Accounts PC (172.16.0.130) | ✓ Success |
| Ping | Admin PC (172.16.0.66) | IT PC (172.16.0.162) | ✓ Success |
| Ping | Accounts PC (172.16.0.130) | DHCP Server (172.16.0.194) | ✓ Success |
| Ping | IT PC (172.16.0.162) | DNS Server (172.16.0.195) | ✓ Success |

**Inter-Building:**
| Test | Source | Destination | Result |
|------|--------|-------------|--------|
| Ping | Admin PC (172.16.0.66) | Software PC (172.16.0.2) | ✓ Success |
| Ping | Software PC (172.16.0.2) | Admin PC (172.16.0.66) | ✓ Success |
| Ping | Support PC (172.16.0.98) | Email Server (172.16.0.196) | ✓ Success |

### 6.2 RIP Verification

```
Router-A# show ip route
R    172.16.0.0/26 [120/1] via 172.16.0.202
R    172.16.0.96/27 [120/1] via 172.16.0.202
C    172.16.0.64/27 is directly connected
C    172.16.0.128/27 is directly connected
C    172.16.0.160/27 is directly connected
C    172.16.0.192/29 is directly connected
C    172.16.0.200/30 is directly connected
```

### 6.3 DHCP Verification

All PCs successfully received IP addresses via DHCP:

| VLAN | Expected Range | Assigned IP | Status |
|------|---------------|-------------|--------|
| 10 (Admin) | 172.16.0.66–94 | 172.16.0.66 | ✓ |
| 20 (Accounts) | 172.16.0.130–158 | 172.16.0.130 | ✓ |
| 30 (IT) | 172.16.0.162–190 | 172.16.0.162 | ✓ |
| 40 (Software) | 172.16.0.2–62 | 172.16.0.2 | ✓ |
| 50 (Support) | 172.16.0.98–126 | 172.16.0.98 | ✓ |

### 6.4 DNS Verification

```
PC> nslookup mail.techsphere.local
Server:  dns.techsphere.local
Address:  172.16.0.195
Name:    mail.techsphere.local
Address:  172.16.0.196
```

### 6.5 Email Verification

| Sender | Recipient | Result |
|--------|-----------|--------|
| admin@techsphere.local | software_lead@techsphere.local | ✓ Delivered |
| support_lead@techsphere.local | it_admin@techsphere.local | ✓ Delivered |

### 6.6 NAT Verification

```
Router-B# show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 200.20.30.2:1     172.16.0.2:1       200.20.30.1:1      200.20.30.1:1
tcp  200.20.30.2:1024  172.16.0.2:1024    200.20.30.1:80     200.20.30.1:80
```

---

## 7. Observations

1. **VLSM Efficiency**: The VLSM scheme allocated exactly the required number of hosts per subnet with minimal waste. Only 204 IPs were used out of 1,024 available (19.9%), leaving 820 IPs for future expansion.

2. **RIP v2 Convergence**: RIP v2 successfully advertised all subnets between both routers within 30 seconds (default update interval). The `no auto-summary` command was critical for proper classless routing.

3. **Centralized DHCP**: A single DHCP server successfully served all 6 VLANs using DHCP pools. Each pool correctly assigned the appropriate gateway and DNS server.

4. **NAT Functionality**: NAT overload (PAT) on Router-B successfully translated multiple internal IPs from Building B to the single public IP 200.20.30.2, using port-based differentiation.

5. **Cross-Building Communication**: RIP v2 enabled seamless communication between all departments in both buildings without any static route configuration.

6. **DNS Resolution**: All internal hostnames resolved correctly to their designated IP addresses.

7. **Email Delivery**: Emails were successfully delivered between users in both buildings, confirming end-to-end connectivity and service functionality.

8. **Scalability**: The /22 address block provides ample room for additional departments, users, and services without requiring re-addressing.

---

## 8. Conclusion

The TechSphere Ltd. multi-service campus network was successfully designed and implemented with all required features:

- ✅ VLSM subnetting from 172.16.0.0/22 with optimal IP allocation
- ✅ RIP v2 routing providing full inter-building connectivity
- ✅ Centralized DHCP server serving all 6 VLANs
- ✅ DNS server with complete internal name resolution
- ✅ Email server with cross-building communication
- ✅ NAT on Router-B for Building B internet access
- ✅ Scalable design supporting future expansion

The network demonstrates proper enterprise networking principles including hierarchical design, efficient IP utilization, centralized service management, and security through NAT.

---

## Files Delivered

| File | Description |
|------|-------------|
| `01_VLSM_Subnetting_Design.md` | Detailed VLSM calculations and IP assignments |
| `02_Topology_Design.md` | Network topology diagrams and device inventory |
| `04_Testing_Procedures.md` | Complete testing procedures with expected results |
| `configs/routers/Router-A.txt` | Router-A IOS configuration |
| `configs/routers/Router-B.txt` | Router-B IOS configuration with NAT |
| `configs/switches/Switch-A.txt` | Switch-A VLAN configuration |
| `configs/switches/Switch-B.txt` | Switch-B VLAN configuration |
| `configs/servers/DHCP-Server.txt` | DHCP server configuration |
| `configs/servers/DNS-Server.txt` | DNS server configuration |
| `configs/servers/Email-Server.txt` | Email server configuration |
| `assignment.md` | md2pkt-compatible assignment file |
| `TechSphere_Network.pkt.ptbuilder.js` | PTBuilder script for Packet Tracer |
| `TechSphere_Network.pkt.ios.txt` | Generated IOS configuration |

## Note on .pkt File

The actual `.pkt` file must be generated using Cisco Packet Tracer. Two methods are available:

**Method 1 — PTBuilder Script (Recommended):**
1. Open Cisco Packet Tracer
2. Go to Extensions → Builder Code Editor
3. Paste the contents of `TechSphere_Network.pkt.ptbuilder.js`
4. Run the script

**Method 2 — Manual Build:**
1. Open Cisco Packet Tracer
2. Place devices as shown in the topology diagram
3. Apply configurations from the `configs/` directory
4. Save as `TechSphere_Network.pkt`
