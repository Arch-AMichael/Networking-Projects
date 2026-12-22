# Lab 16: Loopback Interface Configuration

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 7:36 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Configure loopback interfaces and understand their uses (router ID, management).

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
interface loopback <n>
ip address <ip> 255.255.255.255
```

### ✅ Verification Commands
```
show ip interface brief
ping <loopback>
```

### 📝 Notes
```
en
config t
int g0/0
ip add 192.168.1.2 255.255.255.0
no shut



int loopback 1
ip add 1.1.1.2 255.255.255.255
```
A loopback address on a router is a **virtual interface you create yourself**. It isn't tied to any physical port, so it stays up as long as the router is running.

People sometimes mix it up with **127.0.0.1**, the host loopback a device uses to talk to itself. That one never leaves the device. On routers, "loopback" usually means an interface like `Loopback0` that you give a real, routable IP, often a /32.

```
interface Loopback0
 ip address 10.255.255.1 255.255.255.255
```

**Why it matters**

- **It's always up.** A physical interface goes down if its cable is pulled or its link fails. Loopback0 stays up as long as the router is running and the address can be reached over _any_ working path. That makes it a reliable "address of this router."
- **Router ID for OSPF, EIGRP and BGP.** If you don't set a router ID by hand, OSPF picks the highest loopback IP first, then the highest active physical IP. A loopback gives the router a stable ID that won't change when a link flaps. (Best practice is still to set `router-id` yourself.)
- **BGP peering.** iBGP neighbors usually peer between loopbacks with `update-source Loopback0`. If one link between them dies, the session stays up over another path.
- **Management.** You SSH to the loopback, and send SNMP, syslog, NTP and TACACS from it. Monitoring tools always see the same source IP, whichever interface the traffic leaves from.
- **Testing and labs.** In Packet Tracer or GNS3 you can add loopbacks to fake extra networks (10.1.1.0/24, 10.1.2.0/24 and so on). It's a handy way to practice route summarization, redistribution and filtering without more hardware.

**CCNA exam angles to know:** the order OSPF uses to pick its router ID (manual, then highest loopback, then highest active interface), the fact that OSPF advertises a loopback as a /32 by default unless you set `ip ospf network point-to-point`, and that a loopback is always "up/up" unless you shut it down.

A good lab exercise: build a three-router OSPF triangle, give each router a Loopback0, and ping loopback to loopback. Then shut one link and watch the pings keep working over the other path.

### 🖼️ Picture
![Pasted image 20261222001906](images/Pasted%20image%2020261222001906.png)
![Pasted image 20261206153141](images/Pasted%20image%2020261206153141.png)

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
**Previous:** [Lab 15 - System Configuration Dialog](Lab%2015%20-%20System%20Configuration%20Dialog.md) | **Next:** [Lab 17 - Port Security (Part 1)](Lab%2017%20-%20Port%20Security%20%28Part%201%29.md)
