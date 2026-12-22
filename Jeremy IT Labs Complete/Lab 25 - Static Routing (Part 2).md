# Lab 25: Static Routing (Part 2)

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 9:05 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Configure default routes and summary static routes.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
ip route 0.0.0.0 0.0.0.0 <next-hop>
ip route <summary> <mask> <next-hop>
```

### ✅ Verification Commands
```
show ip route
show ip route 0.0.0.0
```

### 🖼️ Picture
![Pasted image 20261217012103](images/Pasted%20image%2020261217012103.png)
![Pasted image 20261217014422](images/Pasted%20image%2020261217014422.png)

### 📝 Notes 
#### R1
```
en
config t
ip route 10.0.3.0 255.255.255.0 192.168.13.3
ip route 10.0.2.0 255.255.255.0 192.168.12.2
ip route 10.0.4.0 255.255.255.0 192.168.12.2

ip route 192.168.34.0 255.255.255.0 192.168.13.3
ip route 192.168.24.0 255.255.255.0 192.168.12.2

```

#### R2
```
en
config t
ip route 10.0.3.0 255.255.255.0 192.168.24.4
ip route 10.0.1.0 255.255.255.0 192.168.12.1
ip route 10.0.4.0 255.255.255.0 192.168.24.4

ip route 192.168.13.0 255.255.255.0 192.168.12.1
ip route 192.168.34.0 255.255.255.0 192.168.24.4

```
#### R3
```
en
config t
ip route 10.0.1.0 255.255.255.0 192.168.13.1
ip route 10.0.2.0 255.255.255.0 192.168.13.1
ip route 10.0.4.0 255.255.255.0 192.168.34.4

ip route 192.168.12.0 255.255.255.0 192.168.13.1
ip route 192.168.24.0 255.255.255.0 192.168.34.4

```

#### R4
```
en
config t
ip route 10.0.3.0 255.255.255.0 192.168.34.3
ip route 10.0.2.0 255.255.255.0 192.168.24.2
ip route 10.0.1.0 255.255.255.0 192.168.34.3

ip route 192.168.13.0 255.255.255.0 192.168.34.3
ip route 192.168.12.0 255.255.255.0 192.168.24.2

```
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
**Previous:** [Lab 24 - Static Routing (Part 1)](Lab%2024%20-%20Static%20Routing%20%28Part%201%29.md) | **Next:** [Lab 26 - Static Routing (Part 3)](Lab%2026%20-%20Static%20Routing%20%28Part%203%29.md)
