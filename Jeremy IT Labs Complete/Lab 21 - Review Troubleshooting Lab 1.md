# Lab 21: Review Troubleshooting Lab 1

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 8:50 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Troubleshoot faults covering Labs 1–19.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
clear port-security sticky interface
clear port-security interface <interface>
```

### ✅ Verification Commands
```
show running-config
show interfaces trunk
show port-security
show port-security interface <int>
```

### 📝 Notes
- Ping Tests from pc to pc
From PC1 to PC2, PC3 and default  gateway = All failed

1. Router
	Wrong IP Address for Sub-interfaces 13 and wrong tag for vlan 24!
	![Pasted image 20261213000608](images/Pasted%20image%2020261213000608.png)![Pasted image 20261213000907](images/Pasted%20image%2020261213000907.png)
	**FIX**
	```
	config t
		int g0/0.13
		no ip add
		ip add 10.0.0.1 255.255.255.0
		
		no int g0/0.24
		int g0/0.24
		encapsulation dot1q 24
		ip add 10.0.1.1 255.255.255.0
		do show run
	```

2. Switch 1
	Problem with the **Port-Security** connected to PC1
	![Pasted image 20261213001708](images/Pasted%20image%2020261213001708.png)
	
	**FIX**
	```
	
	int f0/2
	shutdown
	no shut
	no switchport port-security mac-address aaaa.aaaa.aaaa
	no switchport port-security mac-address sticky aaaa.aaaa.aaaa
	switchport port-security mac-address sticky 0001.C7E8.2927

	```

3. Switch 2
	Wrong VLAN and No Trunk
	![Pasted image 20261213004028](images/Pasted%20image%2020261213004028.png)
	![Pasted image 20261213004113](images/Pasted%20image%2020261213004113.png)
	
	**FIX**
	```
	config t
	no vlan 23
	int f0/2
	switchport access vlan 13
	
	int f0/1
	switchport mode trunk
	switchport trunk allowed vlan 13,24
	
	```
	
### 🖼️ Picture
![Pasted image 20261222002049](images/Pasted%20image%2020261222002049.png)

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
**Previous:** [Lab 20 - Review Configuration Lab 1](Lab%2020%20-%20Review%20Configuration%20Lab%201.md) | **Next:** [Lab 22 - TelnetVTY Lines](Lab%2022%20-%20TelnetVTY%20Lines.md)
