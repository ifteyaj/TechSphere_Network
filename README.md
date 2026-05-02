# TechSphere Ltd. — Multi-Service Campus Network

## Project Summary
A complete dual-building campus network for TechSphere Ltd. with RIP v2 routing, NAT, DHCP, DNS, and Email services using VLSM from the `172.16.0.0/22` address block.

## Files

| File | Description |
|------|-------------|
| `TechSphere_Network.pkt` | **Packet Tracer file** — open directly in Cisco Packet Tracer |
| `01_VLSM_Subnetting_Design.md` | VLSM calculations and IP assignments |
| `02_Topology_Design.md` | Network topology diagrams and device inventory |
| `04_Testing_Procedures.md` | Testing procedures with expected results |
| `05_Project_Report.md` | Complete project report (submit this) |
| `README.md` | This file |
| `generate_pkt.py` | Python script that generated the .pkt file |
| `TechSphere_Network.pkt.ptbuilder.js` | PTBuilder script (alternative auto-build method) |
| `TechSphere_Network.pkt.ios.txt` | All IOS configurations |
| `configs/routers/` | Individual router config files |
| `configs/switches/` | Individual switch config files |
| `configs/servers/` | Individual server config files |

## Opening the .pkt File

1. Open **Cisco Packet Tracer**
2. Open `TechSphere_Network.pkt`
3. The topology will appear with all devices, links, and IP addresses pre-configured

## Post-Opening Configuration

After opening the .pkt file, complete these configurations:

### 1. Router-A — RIP v2
```
Router-A> enable
Router-A# configure terminal
Router-A(config)# router rip
Router-A(config-router)# version 2
Router-A(config-router)# no auto-summary
Router-A(config-router)# network 172.16.0.0
Router-A(config-router)# passive-interface GigabitEthernet0/0/0
Router-A(config-router)# passive-interface GigabitEthernet0/0/1
Router-A(config-router)# passive-interface GigabitEthernet0/0/2
Router-A(config-router)# passive-interface GigabitEthernet0/0/3
Router-A(config-router)# end
Router-A# write memory
```

### 2. Router-B — RIP v2 + NAT
```
Router-B> enable
Router-B# configure terminal

! RIP v2
Router-B(config)# router rip
Router-B(config-router)# version 2
Router-B(config-router)# no auto-summary
Router-B(config-router)# network 172.16.0.0
Router-B(config-router)# passive-interface GigabitEthernet0/0/0
Router-B(config-router)# passive-interface GigabitEthernet0/0/1
Router-B(config-router)# exit

! NAT ACL
Router-B(config)# access-list 10 permit 172.16.0.0 0.0.0.63
Router-B(config)# access-list 10 permit 172.16.0.96 0.0.0.31

! NAT Overload
Router-B(config)# ip nat inside source list 10 interface GigabitEthernet0/1/0 overload

! Mark interfaces
Router-B(config)# interface GigabitEthernet0/0/0
Router-B(config-if)# ip nat inside
Router-B(config-if)# exit
Router-B(config)# interface GigabitEthernet0/0/1
Router-B(config-if)# ip nat inside
Router-B(config-if)# exit
Router-B(config)# interface GigabitEthernet0/1/0
Router-B(config-if)# ip nat outside
Router-B(config-if)# exit

! Default route to ISP
Router-B(config)# ip route 0.0.0.0 0.0.0.0 200.20.30.1
Router-B(config)# end
Router-B# write memory
```

### 3. DHCP Server (GUI)
1. Click **DHCP-Server** → **Services** tab → **DHCP**
2. Create 6 pools matching the table in `01_VLSM_Subnetting_Design.md`
3. Set DHCP service to **On**

### 4. DNS Server (GUI)
1. Click **DNS-Server** → **Services** tab → **DNS**
2. Add A records from `configs/servers/DNS-Server.txt`
3. Add MX record for `techsphere.local`
4. Set DNS service to **On**

### 5. Email Server (GUI)
1. Click **Email-Server** → **Services** tab → **Email**
2. Set Domain: `techsphere.local`
3. Create users from `configs/servers/Email-Server.txt`
4. Set SMTP and POP3 to **On**

## Testing Checklist

- [ ] Ping between all departments (Building A ↔ Building B)
- [ ] Verify RIP routing tables (`show ip route`)
- [ ] Verify NAT translations (`show ip nat translations`)
- [ ] Test DNS resolution (`nslookup`)
- [ ] Test email delivery between users
- [ ] Verify DHCP assignments

## VLSM Summary

| Department | Subnet | CIDR | Hosts |
|------------|--------|------|-------|
| Software Team | 172.16.0.0 | /26 | 62 |
| Administration | 172.16.0.64 | /27 | 30 |
| Support Team | 172.16.0.96 | /27 | 30 |
| Accounts | 172.16.0.128 | /27 | 30 |
| IT Support | 172.16.0.160 | /27 | 30 |
| Server Room | 172.16.0.192 | /29 | 6 |
| WAN Link | 172.16.0.200 | /30 | 2 |

## Report

The complete project report is in `05_Project_Report.md`.
