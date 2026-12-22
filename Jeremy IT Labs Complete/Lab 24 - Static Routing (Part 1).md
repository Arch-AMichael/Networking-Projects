# Lab 24: Static Routing (Part 1)

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 12:08 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Configure static routes with next-hop IP and exit interface.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
ip route <net> <mask> <next-hop>
ip route <net> <mask> <exit-int>
```

### ✅ Verification Commands
```
show ip route
show ip route static
ping / traceroute
```

### 📝 Notes
#### R1
```
en
config t

int g0/1
ip add 192.168.1.1 255.255.255.0

int g0/0
ip add 10.0.0.1 255.255.255.0
int range g0/0-1
no shut

ip route 192.168.2.0 255.255.255.0 10.0.0.2

do wr

```

#### R2
```
en
config t

int g0/1
ip add 192.168.2.1 255.255.255.0

int g0/0
ip add 10.0.0.2 255.255.255.0
int range g0/0-1
no shut

ip route 192.168.1.0 255.255.255.0 10.0.0.1

do wr

```
### 🖼️ Picture
![Pasted image 20261217004622](images/Pasted%20image%2020261217004622.png)

### 🔧 Issues & Troubleshooting
| Problem | Cause | Fix |
|---|---|---|
|  |  |  |

### 💡 Key Takeaways
1. It is not int range g0/0 - g0/1, it is int range g/0-1
2. Don't forget to include the netmask
3. 

### 📌 Exam Tips / Gotchas
- 

### ❓ Questions to Review
- [ ] 

---
**Previous:** [Lab 23 - SSHVTY Lines](Lab%2023%20-%20SSHVTY%20Lines.md) | **Next:** [Lab 25 - Static Routing (Part 2)](Lab%2025%20-%20Static%20Routing%20%28Part%202%29.md)
