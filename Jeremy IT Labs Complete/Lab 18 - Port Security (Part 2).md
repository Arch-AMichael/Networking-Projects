# Lab 18: Port Security (Part 2)

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 7:19 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Compare violation modes (protect, restrict, shutdown) and recover err-disabled ports.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
switchport port-security violation {protect|restrict|shutdown}
shutdown / no shutdown
errdisable recovery cause psecure-violation
```

### ✅ Verification Commands
```
show interfaces status err-disabled
show port-security interface <int>
```

### 📝 Notes
**Questions:**
1. Enable port security on the switchports connected to end hosts.

2. Ping from PC1 to PC2 to generate traffic between them.

3. Use a show command to view the secure MAC addresses on SW1.  PC1's MAC address should be in the table.

4. Check the configuration of SW1's F0/2 interface in the running configuration.  Take note of the configurations.

5. Save the running configuration of SW1, and reload the switch.

6. View the secure MAC addresses on SW1 again.  Is PC1's MAC address still present?

7. Enable sticky secure MAC addresses on the F0/2 interface of SW1, and ping from PC1 to PC2 to generate traffic.

8.  View the secure MAC addresses on SW1, then view the configuration of F0/2 in the running configuration.  What is different?

9. Save the running configuration and reload the switch.

10. View the secure MAC addresses on SW1 again.  Is PC1's MAC address still present?

**Work**:
- Identify which port belongs to PC2 using **show int brief** and **cdp neighbors**
```
en
config t
int f0/2
switchport mode access
switchport port-security
```
### 🖼️ Picture
![Pasted image 20261211163818](images/Pasted%20image%2020261211163818.png)
![Pasted image 20261211000043](images/Pasted%20image%2020261211000043.png)

![Pasted image 20261211000955](images/Pasted%20image%2020261211000955.png)


### 🔧 Issues & Troubleshooting
| Problem                                                   | Cause                                      | Fix                                        |
| --------------------------------------------------------- | ------------------------------------------ | ------------------------------------------ |
| The mac address disappears from port-channel after reload | Mac address no permanently saved to memory | Save the mac address as sticky mac-address |

### 💡 Key Takeaways
1. Save mac-address as sticky mac address when port-channel is enabled
2. 
3. 

### 📌 Exam Tips / Gotchas
- 

### ❓ Questions to Review
- [ ] 

---
**Previous:** [Lab 17 - Port Security (Part 1)](Lab%2017%20-%20Port%20Security%20%28Part%201%29.md) | **Next:** [Lab 19 - Port Security (Part 3)](Lab%2019%20-%20Port%20Security%20%28Part%203%29.md)
