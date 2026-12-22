# Lab 08: Inter-VLAN Routing (Router on a Stick) - Troubleshooting 1

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 7:48 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Find and fix ROAS faults (wrong encapsulation VLAN, IPs, trunk issues).

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
encapsulation dot1Q <vlan>
switchport mode trunk
```

### ✅ Verification Commands
```
show running-config | section interface
show interfaces trunk
show vlan brief
```

### 📝 Notes
- Router is fine
	- Ip address assigned to sub-interfaces
	- sub interfaces are up
	- Interface is up
	- The numbers are correct
	  
	Correction:
	The dot1q number for sub interface vlan 24 was wrong, it was 14 instead of 24
- Sw1 is fine
  ![Pasted image 20261130001136](images/Pasted%20image%2020261130001136.png)
	- Vlans are created 13 and 24 and right devices assigned
	- trunk protocol created and vlans added
	- interfaces are up
- Sw2 is fine
  ![Pasted image 20261130001057](images/Pasted%20image%2020261130001057.png)

### 🖼️ Picture
![Pasted image 20261130000752](images/Pasted%20image%2020261130000752.png)

### 🔧 Issues & Troubleshooting
| Problem          | Cause                                    | Fix |
| ---------------- | ---------------------------------------- | --- |
| ping not working | encapsulation was typed 14 instead of 24 |     |

### 💡 Key Takeaways
1. Always triple check the numbers. Especially for routers sub interface dot1q
2. 
3. 

### 📌 Exam Tips / Gotchas
- 

### ❓ Questions to Review
- [ ] 

---
**Previous:** [Lab 07 - Inter-VLAN Routing (Router on a Stick)](Lab%2007%20-%20Inter-VLAN%20Routing%20%28Router%20on%20a%20Stick%29.md) | **Next:** [Lab 09 - Inter-VLAN Routing (Routing on a Stick) - Troubleshooting 2](Lab%2009%20-%20Inter-VLAN%20Routing%20%28Routing%20on%20a%20Stick%29%20-%20Troubleshooting%202.md)
