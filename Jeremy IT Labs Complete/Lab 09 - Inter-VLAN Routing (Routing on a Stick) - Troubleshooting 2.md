# Lab 09: Inter-VLAN Routing (Routing on a Stick) - Troubleshooting 2

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 5:09 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
More ROAS troubleshooting: gateways, subinterface and port assignment errors.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
interface g0/0.<vlan>
switchport access vlan <id>
```

### ✅ Verification Commands
```
show ip interface brief
show vlan brief
ipconfig (PC)
```

### 📝 Notes
- SW1 had PC1 in wrong vlan. Vlan 13 instead of 12
  ![Pasted image 20261130003526](images/Pasted%20image%2020261130003526.png)
- SW2 did not have trunk configurred for connectino with SW1 in g0/1 interface
  ![Pasted image 20261130003543](images/Pasted%20image%2020261130003543.png)
- R1 had the wrong IP address for vlan 13 subinterface
	![Pasted image 20261130003454](images/Pasted%20image%2020261130003454.png)

### 🖼️ Picture
![Pasted image 20261130003431](images/Pasted%20image%2020261130003431.png)

### 🔧 Issues & Troubleshooting
| Problem      | Cause | Fix        |
| ------------ | ----- | ---------- |
| Three issues |       | fix em all |

### 💡 Key Takeaways
1. 
2. 
3. 

### 📌 Exam Tips / Gotchas
- 

### ❓ Questions to Review
- [ ] 

---
**Previous:** [Lab 08 - Inter-VLAN Routing (Router on a Stick) - Troubleshooting 1](Lab%2008%20-%20Inter-VLAN%20Routing%20%28Router%20on%20a%20Stick%29%20-%20Troubleshooting%201.md) | **Next:** [Lab 10 - Local UsernamePassword Database](Lab%2010%20-%20Local%20UsernamePassword%20Database.md)
