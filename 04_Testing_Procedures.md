# Testing Procedures & Expected Results — TechSphere Ltd.

---

## Test 1: Connectivity Testing (Ping)

### 1.1 Intra-Building Communication (Building A)

| Source | Destination | Command | Expected Result |
|--------|-------------|---------|-----------------|
| Admin PC | Accounts PC | `ping 172.16.0.130` | ✓ Reply |
| Admin PC | IT Support PC | `ping 172.16.0.162` | ✓ Reply |
| Admin PC | DHCP Server | `ping 172.16.0.194` | ✓ Reply |
| Accounts PC | DNS Server | `ping 172.16.0.195` | ✓ Reply |
| IT Support PC | Email Server | `ping 172.16.0.196` | ✓ Reply |

### 1.2 Intra-Building Communication (Building B)

| Source | Destination | Command | Expected Result |
|--------|-------------|---------|-----------------|
| Software PC | Support PC | `ping 172.16.0.98` | ✓ Reply |
| Software PC | Software PC 2 | `ping 172.16.0.3` | ✓ Reply |

### 1.3 Inter-Building Communication

| Source | Destination | Command | Expected Result |
|--------|-------------|---------|-----------------|
| Admin PC (A) | Software PC (B) | `ping 172.16.0.2` | ✓ Reply |
| Accounts PC (A) | Support PC (B) | `ping 172.16.0.98` | ✓ Reply |
| IT Support PC (A) | Software PC (B) | `ping 172.16.0.2` | ✓ Reply |
| Software PC (B) | Admin PC (A) | `ping 172.16.0.66` | ✓ Reply |

### 1.4 Gateway Reachability

| Source | Gateway | Command | Expected Result |
|--------|---------|---------|-----------------|
| Any VLAN 10 PC | 172.16.0.65 | `ping 172.16.0.65` | ✓ Reply |
| Any VLAN 20 PC | 172.16.0.129 | `ping 172.16.0.129` | ✓ Reply |
| Any VLAN 30 PC | 172.16.0.161 | `ping 172.16.0.161` | ✓ Reply |
| Any VLAN 40 PC | 172.16.0.1 | `ping 172.16.0.1` | ✓ Reply |
| Any VLAN 50 PC | 172.16.0.97 | `ping 172.16.0.97` | ✓ Reply |
| Any VLAN 99 Device | 172.16.0.193 | `ping 172.16.0.193` | ✓ Reply |

---

## Test 2: RIP v2 Routing Verification

### 2.1 Check Routing Table (Router-A)

```
Router-A# show ip route
```

**Expected Output should include:**
```
Codes: R - RIP, C - connected, S - static

R    172.16.0.0/26 [120/1] via 172.16.0.202, GigabitEthernet0/1/0
R    172.16.0.96/27 [120/1] via 172.16.0.202, GigabitEthernet0/1/0
C    172.16.0.64/27 is directly connected, GigabitEthernet0/0/0
C    172.16.0.128/27 is directly connected, GigabitEthernet0/0/1
C    172.16.0.160/27 is directly connected, GigabitEthernet0/0/2
C    172.16.0.192/29 is directly connected, GigabitEthernet0/0/3
C    172.16.0.200/30 is directly connected, GigabitEthernet0/1/0
```

### 2.2 Check Routing Table (Router-B)

```
Router-B# show ip route
```

**Expected Output should include:**
```
Codes: R - RIP, C - connected, S - static

C    172.16.0.0/26 is directly connected, GigabitEthernet0/0/0
R    172.16.0.64/27 [120/1] via 172.16.0.201, GigabitEthernet0/0/2
R    172.16.0.96/27 is directly connected, GigabitEthernet0/0/1
R    172.16.0.128/27 [120/1] via 172.16.0.201, GigabitEthernet0/0/2
R    172.16.0.160/27 [120/1] via 172.16.0.201, GigabitEthernet0/0/2
R    172.16.0.192/29 [120/1] via 172.16.0.201, GigabitEthernet0/0/2
C    172.16.0.200/30 is directly connected, GigabitEthernet0/0/2
```

### 2.3 Verify RIP Protocol

```
Router-A# show ip protocols
```

**Expected Output:**
```
Routing Protocol is "rip"
  Sending updates every 30 seconds
  Version 2
  Network: 172.16.0.0
  Passive interface(s):
    GigabitEthernet0/0/0
    GigabitEthernet0/0/1
    GigabitEthernet0/0/2
    GigabitEthernet0/0/3
```

---

## Test 3: DHCP Service Verification

### 3.1 PC Auto-IP Assignment

1. Go to any PC → Desktop → IP Configuration
2. Select **DHCP**
3. Wait for DHCP assignment

**Expected Results per VLAN:**

| VLAN | Expected IP Range | Expected Gateway | Expected DNS |
|------|-------------------|------------------|--------------|
| 10 (Admin) | 172.16.0.66-94 | 172.16.0.65 | 172.16.0.195 |
| 20 (Accounts) | 172.16.0.130-158 | 172.16.0.129 | 172.16.0.195 |
| 30 (IT Support) | 172.16.0.162-190 | 172.16.0.161 | 172.16.0.195 |
| 40 (Software) | 172.16.0.2-62 | 172.16.0.1 | 172.16.0.195 |
| 50 (Support) | 172.16.0.98-126 | 172.16.0.97 | 172.16.0.195 |
| 99 (Server) | 172.16.0.194-198 | 172.16.0.193 | 172.16.0.195 |

### 3.2 Verify DHCP Leases

```
Router-A# show ip dhcp binding
```
or on DHCP Server:
```
DHCP-Server# show ip dhcp pool
DHCP-Server# show ip dhcp binding
```

---

## Test 4: DNS Service Verification

### 4.1 DNS Lookup Tests

From any PC, open **Command Prompt**:

| Command | Expected Result |
|---------|-----------------|
| `nslookup dhcp.techsphere.local` | 172.16.0.194 |
| `nslookup dns.techsphere.local` | 172.16.0.195 |
| `nslookup mail.techsphere.local` | 172.16.0.196 |
| `nslookup www.techsphere.local` | 172.16.0.195 |
| `nslookup admin.techsphere.local` | 172.16.0.65 |
| `nslookup software.techsphere.local` | 172.16.0.1 |

### 4.2 Web Browser Test

1. Open Web Browser on any PC
2. Navigate to: `http://www.techsphere.local`
3. **Expected**: Packet Tracer web page loads

---

## Test 5: Email Service Verification

### 5.1 Send Test Email

1. Open **Email Client** on Admin PC
2. Configure account:
   - Email: `admin@techsphere.local`
   - Incoming/Outgoing: `172.16.0.196`
   - Username: `admin` / Password: `admin123`
3. Compose new email:
   - To: `software_lead@techsphere.local`
   - Subject: `Network Setup Complete`
   - Body: `The new TechSphere network is operational.`
4. Click **Send**

### 5.2 Receive Test Email

1. Open **Email Client** on Software PC
2. Configure account:
   - Email: `software_lead@techsphere.local`
   - Incoming/Outgoing: `172.16.0.196`
   - Username: `software_lead` / Password: `soft123`
3. Click **Receive**
4. **Expected**: Email from Admin appears in inbox

### 5.3 Cross-Building Email Test

| Sender | Recipient | Building | Expected |
|--------|-----------|----------|----------|
| Admin (A) | Software Lead (B) | A→B | ✓ Delivered |
| Support Lead (B) | IT Admin (A) | B→A | ✓ Delivered |
| Accounts (A) | Support Lead (B) | A→B | ✓ Delivered |

---

## Test 6: NAT Verification (Building B Only)

### 6.1 Verify NAT Translations

```
Router-B# show ip nat translations
```

**Expected Output after traffic from Building B:**
```
Pro  Inside global     Inside local       Outside local      Outside global
icmp 200.20.30.2:1     172.16.0.2:1       200.20.30.1:1      200.20.30.1:1
tcp  200.20.30.2:1024  172.16.0.2:1024    200.20.30.1:80     200.20.30.1:80
```

### 6.2 Verify NAT Statistics

```
Router-B# show ip nat statistics
```

**Expected Output:**
```
Total active translations: 2 (1 static, 1 dynamic)
Outside interfaces:
  GigabitEthernet0/1/0
Inside interfaces:
  GigabitEthernet0/0/0
  GigabitEthernet0/0/1
Hits: 15  Misses: 0
CEF translated packets: 15
```

### 6.3 Test NAT from Building B to Internet

From a Software Team PC:
```
ping 200.20.30.1
```

Then check NAT table on Router-B:
```
Router-B# show ip nat translations
```
**Expected**: Translation entry showing 172.16.0.x → 200.20.30.2

---

## Test 7: End-to-End Integration Test

### 7.1 Full Service Test from Building B PC

1. **DHCP**: PC receives IP via DHCP → ✓
2. **DNS**: `nslookup mail.techsphere.local` → 172.16.0.196 → ✓
3. **Routing**: `ping 172.16.0.66` (Admin PC) → ✓ Reply
4. **Email**: Send email to admin@techsphere.local → ✓ Delivered
5. **NAT**: Check `show ip nat translations` on Router-B → ✓ Entry exists

---

## Troubleshooting Checklist

| Issue | Command to Diagnose | Solution |
|-------|---------------------|----------|
| No inter-building ping | `show ip route` | Verify RIP is running on both routers |
| DHCP not assigning | `show ip dhcp binding` | Check DHCP pools and network statements |
| DNS not resolving | `nslookup` on PC | Verify DNS service is ON and records exist |
| Email not sending | Check Email server service | Verify SMTP/POP3 are enabled |
| NAT not working | `show ip nat translations` | Verify inside/outside interfaces |
| No RIP routes | `debug ip rip` | Check `version 2` and `no auto-summary` |
| Wrong VLAN | `show vlan brief` | Verify port VLAN assignments |
