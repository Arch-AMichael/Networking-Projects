# Lab 05: VLAN Configuration

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 8:40 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Create VLANs and assign access ports.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes                             |
| ------ | --------- | ----------------- | --------------------------------- |
| PC1    |           | 10.0.0.1          | VLAN 1                            |
| PC2    |           | 10.0.0.2          | VLAN 2                            |
| PC3    |           | 10.0.0.3          | VLAN 1                            |
| PC4    |           | 10.0.0.4          | VLAN 2                            |
| SW1    |           |                   | Vlan 1 & 2 \| Trunk allowed 1 & 2 |
| SW2    |           |                   | Vlan 1 & 2 \| Trunk allowed 1 & 2 |

### ⌨️ Key Commands
```
vlan <id>
interface <int>
switchport mode access
switchport access vlan <id>
```

### ✅ Verification Commands
```
show vlan brief
show interfaces <int> switchport
```

### 📝 Notes
- PC's in the same vlan can ping each other
- Pc's not on the same vlan can not ping each other
- A router or layer 3 switch is needed for inter-vlan routing

### 🖼️ Picture
![Pasted image 20261222001038](images/Pasted%20image%2020261222001038.png)
![Pasted image 20261222001503](images/Pasted%20image%2020261222001503.png)

### 🔧 Issues & Troubleshooting
| Problem | Cause | Fix |
| ------- | ----- | --- |
|         |       |     |

### 💡 Key Takeaways
1. 
2. 
3. 

### 📌 Exam Tips / Gotchas
- 

### ❓ Questions to Review
- [ ] 

---
**Previous:** [Lab 04 - Basic Serial Connection Configuration](Lab%2004%20-%20Basic%20Serial%20Connection%20Configuration.md) | **Next:** [Lab 06 - VLAN Configuration Trunk Encapsulation](Lab%2006%20-%20VLAN%20Configuration%20Trunk%20Encapsulation.md)
