# Lab 13: CDP (Cisco Discovery Protocol) Part 1

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 9:09 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Use CDP to discover directly connected Cisco neighbors and map the topology.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
cdp run
cdp enable

no eun cdp
```

### ✅ Verification Commands
```
show cdp
show cdp neighbors
show cdp neighbors detail
show cdp interface

show controllers s0 
clock rate <speed>

```

### 📝 Notes
- Use **show cdp neighbors detail** to view cdp hold timer
- To disable cdp run **no cdp run**
- **show cdp interface** is used to view send and hold speeds

### 🖼️ Picture
![Pasted image 20261202234416](images/Pasted%20image%2020261202234416.png)

### 🔧 Issues & Troubleshooting
| Problem | Cause | Fix |
|---|---|---|
|  |  |  |

### 💡 Key Takeaways
1. Remember verification command for showing **DTE** and **DCE** | ``show controllers <interface>
2. Always disable cdp and lldp on switches connection to pc's
3. 
4. 

### 📌 Exam Tips / Gotchas
- 

### ❓ Questions to Review
- [ ] 

---
**Previous:** [Lab 12 - Naming VLANs](Lab%2012%20-%20Naming%20VLANs.md) | **Next:** [Lab 14 - CDP (Cisco Discovery Protocol) Part 2](Lab%2014%20-%20CDP%20%28Cisco%20Discovery%20Protocol%29%20Part%202.md)
