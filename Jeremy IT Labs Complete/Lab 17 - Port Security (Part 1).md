# Lab 17: Port Security (Part 1)

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 9:58 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Enable port security with max MACs and the default shutdown violation mode.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
switchport mode access - switches the port from dynamic to access
switchport port-security - turns in port security
switchport port-security maximum <n> - specifies number of mac address to store
switchport port-security mac-address <mac> - manully assigns mac address
switchport port-security violation <violation type> - Three violation types (Protect, Restrict and Shutdown)
```

### ✅ Verification Commands
```
show port-security
show port-security interface <int>
show port-security address
show int status
show mac-address-table
```

### 📝 Notes
2. Why don't the MAC addresses of PC1 and PC2 appear in the MAC address tables of SW1 and SW2?
   
   Because PC1 and PC2 frame hasn't yet been sent through the switches. The switches learn mac address from data being sent through them.

### 🖼️ Picture
![Pasted image 20261206160353](images/Pasted%20image%2020261206160353.png)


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
**Previous:** [Lab 16 - Loopback Interface Configuration](Lab%2016%20-%20Loopback%20Interface%20Configuration.md) | **Next:** [Lab 18 - Port Security (Part 2)](Lab%2018%20-%20Port%20Security%20%28Part%202%29.md)
