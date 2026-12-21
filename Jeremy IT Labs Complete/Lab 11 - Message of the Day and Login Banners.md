# Lab 11: 'Message of the Day' and Login Banners

| Field                  | Details                                 |
| ---------------------- | --------------------------------------- |
| **Exam section**       | ICND1 (100-105)                         |
| **Video length**       | 3:56                                    |
| **Packet Tracer file** |                                         |
| **Date completed**     | 12/02/2026                              |
| **Status**             | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)**   |                                         |

**Tags:** #ccna #lab

---

### 🎯 Objective
Configure MOTD and login banners with delimiters.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
| ------ | --------- | ----------------- | ----- |
| PC1    | RS 232    |                   |       |
| R1     | Console   |                   |       |

### ⌨️ Key Commands
```
banner motd <text> 
banner login <text>
```

### ✅ Verification Commands
```
show running-config | section banner
```

### 📝 Notes
- banner motd and banner login

### 🖼️ Picture
![[Pasted image 20261202011947.png]]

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
**Previous:** [[Lab 10 - Local UsernamePassword Database]] | **Next:** [[Lab 12 - Naming VLANs]]

~~~
vlan 13
hostname Mangement

vlan 24
hostname Engineering

int f0/2
switchport access vlan 13

int f0/3
switchport access vlan 24
~~~

```
int f0/1
switchport mode trunk
switchport trunk allowed vlan 13,24
```