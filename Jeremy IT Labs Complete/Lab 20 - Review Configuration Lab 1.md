# Lab 20: Review Configuration Lab 1

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 12:37 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Pull together Labs 1–19 in one build.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
(see Labs 1–19)
```

### ✅ Verification Commands
```
show running-config
show ip interface brief
show vlan brief
```

### 📝 Notes
1. Configure the hostnames of R1, SW1, and SW2 according to the diagram.
2. Configure an enable secret of 'CCNA' for each networking device. 
3. Configure the switchports to which PCs are connected as access ports in the following VLANS:
   VLAN13: PC1, PC3
   VLAN24: PC2, PC4
4. Use CDP to identify which interfaces are used to connect SW1 and SW2, and configure a trunk link between them.
5. Configure port security on the switchports connected to PCs, with the following settings:
   -sticky MAC address learning enabled
   -violation action: 'restrict'
6. Configure inter-VLAN routing with the 'router on a stick' method, according to the network diagram and the following subinterface addresses:
   VLAN13: 10.0.0.1
   VLAN24: 10.0.1.1
7. Ping between the PCs to confirm full connectivity, including between different VLANs.
R1
```
en
config t
hostname R1
enable secret CCNA

int g0/0.13
encapsulation dot1q 13
ip add 10.0.0.1
no shut

int g0/0.24
encapsulation dot1q 24
ip add 10.0.1.1
no shut

int g0/0
no shut

```
SW1
```
en
config t
hostname SW1
enable secret CCNA

int f0/2
switchport mode access
switchport access vlan 13

int f0/3
switchport mode access
switchport access vlan 24

do show cdp neighbors

int range f0/2-3
switchport port-security
switchport port-security maximum 1
switchport port-security violation restrict
switchport port-security mac-address sticky

int f0/1
switchport mode trunk
switchport trunk allowed vlan 13,24

int g0/1
switchport mode trunk
switchport trunk allowed vlan 13,24

do show vlan
do show int trunk
```
SW2
```
en
config t
hostname SW2
enable secret CCNA

int f0/2
switchport mode access
switchport access vlan 13

int f0/3
switchport mode access
switchport access vlan 24

do show cdp neighbors

int range f0/2-3
switchport port-security
switchport port-security maximum 1
switchport port-security violation restrict
switchport port-security mac-address sticky

int f0/1
switchport mode trunk
switchport trunk allowed vlan 13,24

do show vlan
do show int trunk

```
### 🖼️ Picture
![Pasted image 20261211183833](images/Pasted%20image%2020261211183833.png)
![Pasted image 20261211183823](images/Pasted%20image%2020261211183823.png)

### 🔧 Issues & Troubleshooting
| Problem | Cause | Fix |
|---|---|---|
|  |  |  |

### 💡 Key Takeaways
1. 
2. 
3. 

### 📌 Exam Tips / Gotchas
- 

### ❓ Questions to Review
- [ ] 

---
**Previous:** [Lab 19 - Port Security (Part 3)](Lab%2019%20-%20Port%20Security%20%28Part%203%29.md) | **Next:** [Lab 21 - Review Troubleshooting Lab 1](Lab%2021%20-%20Review%20Troubleshooting%20Lab%201.md)
