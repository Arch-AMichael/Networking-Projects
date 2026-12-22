# Lab 19: Port Security (Part 3)

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 10:11 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Use sticky MAC learning and aging.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
switchport port-security mac-address sticky
switchport port-security aging time <min>
switchport port-security aging type {absolute|inactivity}
```

### ✅ Verification Commands
```
show port-security address
show running-config interface <int>
```

### 📝 Notes
1. Ping from PC1 to PC2 to generate traffic between them.

2. View the MAC address table of SW1, and take note of the MAC address of PC1.

3. Enable port security on SW1's F0/2 interface, and manually configure PC1's MAC address as a secure MAC address.

4. Repeat the process on SW2 for PC2.

5. Ping between PC1 and PC2 to test.

6. Remove the cables connecting the PCs to the switches, and then connect PC1 to SW2's F0/2 interface, and PC2 to SW1's F0/2 interface.

7. Ping from PC1 to PC2.  What happens?  

8. Reconnect the cables as in the original topology.

9. Ping from PC1 to PC2.  What happens?

10. Fix the problem and try to ping from PC1 to PC2 once more.
```
config t
int f0/2
switchport mode access
switchport port-security
switchport port-security mac-address sticky 
switchport port-security mac-address sticky 0002.16e2.2193
```

```
en
show mac-address-table


config t
int f0/2
switchport mode access
switchport port-security
switchport port-security mac-address sticky 
switchport port-security mac-address sticky 0007.ec28.0631
```

```
no switchport mode access
no switchport port-security
no switchport port-security mac-address sticky 
```
### 🖼️ Picture
![Pasted image 20261211172604](images/Pasted%20image%2020261211172604.png) 
![Pasted image 20261211165918](images/Pasted%20image%2020261211165918.png)


After Port channel Violation
![Pasted image 20261211172541](images/Pasted%20image%2020261211172541.png)

![Pasted image 20261211172508](images/Pasted%20image%2020261211172508.png)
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
**Previous:** [Lab 18 - Port Security (Part 2)](Lab%2018%20-%20Port%20Security%20%28Part%202%29.md) | **Next:** [Lab 20 - Review Configuration Lab 1](Lab%2020%20-%20Review%20Configuration%20Lab%201.md)
