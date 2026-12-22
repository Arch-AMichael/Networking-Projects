# Lab 12: Naming VLANs

| Field                  | Details                                 |
| ---------------------- | --------------------------------------- |
| **Exam section**       | ICND1 (100-105)                         |
| **Video length**       | 7:49                                    |
| **Packet Tracer file** |                                         |
| **Date completed**     | 12/02/2026                              |
| **Status**             | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)**   |                                         |

**Tags:** #ccna #lab

---

### 🎯 Objective
Name VLANs and verify assignments.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
| ------ | --------- | ----------------- | ----- |
| PC1    |           | 192.168.0.1       |       |
| PC2    |           | 192.168.0.2       |       |
| PC3    |           | 192.168.0.3       |       |
| PC4    |           | 192.168.0.4       |       |
| SW1    |           |                   |       |
| SW2    |           |                   |       |

### ⌨️ Key Commands
```
vlan <id>
name <name>
```

### ✅ Verification Commands
```
show vlan brief
```

### 📝 Notes
Write the command on a note and just copy and paste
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

### 🖼️ Picture
![Pasted image 20261202013211](images/Pasted%20image%2020261202013211.png)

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
**Previous:** [Lab 11 - Message of the Day and Login Banners](Lab%2011%20-%20Message%20of%20the%20Day%20and%20Login%20Banners.md) | **Next:** [Lab 13 - CDP (Cisco Discovery Protocol) Part 1](Lab%2013%20-%20CDP%20%28Cisco%20Discovery%20Protocol%29%20Part%201.md)
