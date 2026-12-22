# Lab 03: Basic Router Security Configuration 3

| Field                  | Details                                 |
| ---------------------- | --------------------------------------- |
| **Exam section**       | ICND1 (100-105)                         |
| **Video length**       | 5:25                                    |
| **Packet Tracer file** | 003routerconsolepw.pkt                  |
| **Date completed**     | 2026/11/26                              |
| **Status**             | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)**   | 5                                       |

**Tags:** #ccna #lab

---

### 🎯 Objective
Secure the console line with a password and login requirement.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes                       |
| ------ | --------- | ----------------- | --------------------------- |
| PC1    | RS 232    |                   | Console connection with R1  |
| R1     | Console   |                   | Console connection with PC1 |

### ⌨️ Key Commands
```
line console 0
password <pw>
login
exec-timeout <min> <sec>
logging synchronous
```

### ✅ Verification Commands
```
show running-config | section line con
```

### 📝 Notes
- Don't know how to get into router from PV using console port

### 🖼️ Picture
_Paste topology and output screenshots here._
![Pasted image 20261126134330](images/Pasted%20image%2020261126134330.png)

----
### Running - Config
```
R1(config)#do show run

Building configuration...

Current configuration : 718 bytes

!

version 15.1

no service timestamps log datetime msec

no service timestamps debug datetime msec

service password-encryption

!

hostname R1

!

!

!

enable secret 5 $1$mERr$hx5rVt7rPNoS4wqbXKX7m0

!

!

ip cef

no ipv6 cef

!

!

license udi pid CISCO1941/K9 sn FTX1524V606-

!

!
spanning-tree mode pvst

!

!
interface GigabitEthernet0/0

no ip address

duplex auto

speed auto

shutdown

!

interface GigabitEthernet0/1

no ip address

duplex auto

speed auto

shutdown

!

interface Vlan1

no ip address

shutdown

!

ip classless

!

ip flow-export version 9

!
no cdp run

!
line con 0

password 7 08224F4008

logging synchronous

login

!
line aux 0

!
line vty 0 4

login

!
end
```
-----

### **Topology**
<img src="images/Pasted%20image%2020261126135722.png" width="700">

----

### 🔧 Issues & Troubleshooting
| Problem | Cause | Fix |
| ------- | ----- | --- |
|         |       |     |

### 💡 Key Takeaways
1. 2 commands to run for encrypting login via console
2. be inside the console identified through line 0 - ?
3. \
4. 

### 📌 Exam Tips / Gotchas
- Run both commands
	"***login***"
	"***logging synchronous***"

### ❓ Questions to Review
- [x] what is the difference between line console and line vty console?
      **console** and **VTY (Virtual Teletype)** are two different access lines to a device's command-line interface (CLI), while `login` is the authentication command applied under those lines. ==Console access uses a direct physical cable for local management, whereas VTY lines provide virtual access over the network via SSH or Telnet==.
      
      Key Differences: Console vs. VTY Lines
	
	- **Connection Method:** Console uses a physical serial or USB console cable connected directly to the device. VTY uses a network connection over TCP/IP via SSH or Telnet. [[1](https://www.youtube.com/watch?v=_UXAyfh7AeU&t=7), [2](https://www.youtube.com/shorts/6xjH5DG77lE), [3](https://netstuts.com/StepbyStepTut/console-vty-line-configuration)]
	
	- **Network Requirement:** Console works even when the device has no IP address or network reachability. VTY requires a valid IP address and routing/reachability. [[1](https://www.youtube.com/shorts/6xjH5DG77lE)]
	
	- **Number of Sessions:** A device typically has one console line (`line con 0`). VTY supports multiple concurrent sessions, commonly `0 4` (5 lines) or `0 15` (16 lines). [[1](https://www.vskills.in/certification/tutorial/console-and-vty-settings/), [2](https://netstuts.com/StepbyStepTut/console-vty-line-configuration)]
	
	- **Primary Use Case:** Console is used for initial setup, out-of-band access, and troubleshooting. VTY is used for routine remote administration. [[1](https://www.vskills.in/certification/tutorial/console-and-vty-settings/), [2](https://www.youtube.com/shorts/6xjH5DG77lE)]
	
	- **Default Security Behavior:** On many devices, the console line is open by default without a password, whereas VTY lines often reject connections until authentication and transport protocols are configured. Users on [Reddit](https://www.reddit.com/r/Cisco/comments/ob1yu4/vty_verses_console_connection/) agree that VTY sessions are virtual terminal connections over the network via Telnet or SSH, distinct from physical console cable connections
	
	---
	**Previous:** [Lab 02 - Basic Router Security Configuration 2](Lab%2002%20-%20Basic%20Router%20Security%20Configuration%202.md) | **Next:** [Lab 04 - Basic Serial Connection Configuration](Lab%2004%20-%20Basic%20Serial%20Connection%20Configuration.md)
