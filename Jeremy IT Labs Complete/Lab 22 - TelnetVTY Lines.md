# Lab 22: Telnet/VTY Lines

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 7:25 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Allow remote management over Telnet on the VTY lines.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
line vty 0 15
password <pw>
login
transport input telnet
access-class <acl> in
```

### ✅ Verification Commands
```
show line
show users
telnet <ip>
```

### 📝 Notes
**SW1**
```
config t
username cisco secret CCNA
int vlan 1
ip add 192.168.1.2 255.255.255.0
no shut

line vty 0 15
login local
transport input telnet
```
**R1**
```
en
config t
username cisco secret CCNA
int g0/0
ip add 192.168.1.1 255.255.255.0
no shut

line vty 0 15
login local
transport input telnet
```
### 🖼️ Picture
![Pasted image 20261213233651](images/Pasted%20image%2020261213233651.png)
![Pasted image 20261213233642](images/Pasted%20image%2020261213233642.png)
### 🔧 Issues & Troubleshooting
| Problem | Cause | Fix |
|---|---|---|
|  |  |  |

### 💡 Key Takeaways
1. When you add Ip add on vlan in layer 2 switch, don't forget to run the no shutdown commands
2. 
3. 

### 📌 Exam Tips / Gotchas
- 

### ❓ Questions to Review
- [ ] 

---
**Previous:** [Lab 21 - Review Troubleshooting Lab 1](Lab%2021%20-%20Review%20Troubleshooting%20Lab%201.md) | **Next:** [Lab 23 - SSHVTY Lines](Lab%2023%20-%20SSHVTY%20Lines.md)
