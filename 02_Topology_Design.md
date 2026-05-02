# Network Topology Design — TechSphere Ltd.

## Physical Layout

```
                    ┌─────────────────────────────────────────────────────┐
                    │                 INTERNET / ISP                      │
                    │              200.20.30.0/30                         │
                    └──────────────────────┬──────────────────────────────┘
                                           │
                              200.20.30.1 │
                              (ISP Router)
                                           │ 200.20.30.2 (Public IP)
                    ┌──────────────────────┴──────────────────────────────┐
                    │               ROUTER-B (Building B)                 │
                    │  G0/0/2: 172.16.0.202 ← WAN → G0/1/0: 200.20.30.2 │
                    │  G0/0/0: 172.16.0.1 (Software VLAN 40)             │
                    │  G0/0/1: 172.16.0.97 (Support VLAN 50)             │
                    └──────┬───────────────────────────────┬──────────────┘
                           │                               │
              ┌────────────┴────────────┐  ┌───────────────┴───────────────┐
              │      SWITCH-B           │  │        SWITCH-B               │
              │   (Gig0/1 Trunk)        │  │                               │
              └────┬─────────────┬──────┘  └───────────────────────────────┘
                   │             │
         Fa0/1-10  │             │ Fa0/11-20
         VLAN 40   │             │ VLAN 50
      ┌──┴───┐   ┌──┴───┐    ┌──┴───┐   ┌──┴───┐
      │ PC1  │   │ PC2  │    │ PC3  │   │ PC4  │
      │Soft1 │   │Soft2 │    │Supp1 │   │Supp2 │
      └──────┘   └──────┘    └──────┘   └──────┘
```

```
                    ┌──────────────────────────────────────────────────────┐
                    │ 172.16.0.200/30 WAN LINK                            │
                    │ Router-A G0/1/0: 172.16.0.201 ←→ Router-B: 172.16.0.202
                    └──────────────────────────────────────────────────────┘

                    ┌──────────────────────────────────────────────────────┐
                    │               ROUTER-A (Building A)                  │
                    │  G0/0/0: 172.16.0.65  (Admin VLAN 10)              │
                    │  G0/0/1: 172.16.0.129 (Accounts VLAN 20)           │
                    │  G0/0/2: 172.16.0.161 (IT Support VLAN 30)         │
                    │  G0/0/3: 172.16.0.193 (Server Room VLAN 99)        │
                    │  G0/1/0: 172.16.0.201 (WAN to Router-B)            │
                    └──┬──────┬──────┬───────┬────────────────────────────┘
                       │      │      │       │
              ┌────────┘  ┌───┘  ┌───┘   ┌───┘
              │           │      │       │
         ┌────┴────┐ ┌───┴───┐ ┌┴──────┐┌┴──────────┐
         │SWITCH-A │ │SWITCH │ │SWITCH ││ SWITCH-A   │
         │VLAN 10  │ │A VLAN20│ │A VLAN30││ VLAN 99    │
         └────┬────┘ └───┬───┘ └┬──────┘└┬──────────┘
              │          │      │        │
         ┌────┴───┐ ┌───┴───┐ ┌┴───┐ ┌──┴──┬────────┬────────┐
         │PC-Adm1 │ │PC-Acct│ │PC-IT│ │DHCP │ DNS    │ EMAIL  │
         │PC-Adm2 │ │PC-Acct│ │PC-IT│ │Server│Server  │Server  │
         └────────┘ └───────┘ └─────┘ └─────┘ └───────┘└────────┘
```

---

## Device Inventory

| Device | Type | Location | Interfaces Used |
|--------|------|----------|-----------------|
| Router-A | 4331 ISR | Building A | G0/0/0, G0/0/1, G0/0/2, G0/0/3, G0/1/0 |
| Router-B | 4331 ISR | Building B | G0/0/0, G0/0/1, G0/0/2, G0/1/0 |
| Switch-A | 2960-24TT | Building A | Fa0/1-20, Gig0/1 |
| Switch-B | 2960-24TT | Building B | Fa0/1-20, Gig0/1 |
| DHCP Server | Server-PT | Building A | Gig0/0 |
| DNS Server | Server-PT | Building A | Gig0/0 |
| Email Server | Server-PT | Building A | Gig0/0 |
| PCs (x10+) | PC-PT | Both Buildings | FastEthernet0 |
| ISP Router | 4331 ISR | Internet | G0/0, G0/1 |

---

## Connection Details

### Building A Connections

| Switch Port | Connected To | VLAN |
|-------------|--------------|------|
| Fa0/1-5 | Admin PCs | VLAN 10 |
| Fa0/6-10 | Accounts PCs | VLAN 20 |
| Fa0/11-15 | IT Support PCs | VLAN 30 |
| Fa0/16 | DHCP Server | VLAN 99 |
| Fa0/17 | DNS Server | VLAN 99 |
| Fa0/18 | Email Server | VLAN 99 |
| Gig0/1 | Router-A G0/0/0-3 | Trunk |

### Building B Connections

| Switch Port | Connected To | VLAN |
|-------------|--------------|------|
| Fa0/1-10 | Software Team PCs | VLAN 40 |
| Fa0/11-20 | Support Team PCs | VLAN 50 |
| Gig0/1 | Router-B G0/0/0-1 | Trunk |

### WAN Connections

| Router-A Interface | Router-B Interface | Network |
|-------------------|-------------------|---------|
| G0/1/0 | G0/0/2 | 172.16.0.200/30 |

### Internet Connection

| Device | Interface | IP Address |
|--------|-----------|------------|
| Router-B G0/1/0 | ISP Router | 200.20.30.2/30 |

---

## Packet Tracer Build Steps

### Step 1: Place Devices
1. Add 2x Router 4331 (Router-A, Router-B)
2. Add 2x Switch 2960 (Switch-A, Switch-B)
3. Add 3x Server-PT (DHCP, DNS, Email)
4. Add 10+ PC-PT devices (2 per department minimum)
5. Add 1x Router 4331 as ISP Router

### Step 2: Connect Devices
1. Connect Router-A to Switch-A using Copper Straight-Through cables
2. Connect Router-B to Switch-B using Copper Straight-Through cables
3. Connect Router-A to Router-B using Serial DCE/DTE cable (or Copper Cross-Over)
4. Connect Switch-A to servers and PCs
5. Connect Switch-B to PCs
6. Connect Router-B to ISP Router

### Step 3: Configure Devices
1. Apply configurations from the config files
2. Start with routers, then switches, then servers
3. Verify connectivity after each step
