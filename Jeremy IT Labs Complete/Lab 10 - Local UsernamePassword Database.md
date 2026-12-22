# Lab 10: Local Username/Password Database

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 5:07 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Create local user accounts and use them for line authentication.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
| ------ | --------- | ----------------- | ----- |
| PC1    | RS 232    |                   |       |
| R1     | Serial    |                   |       |

### ⌨️ Key Commands
```
username <name> secret <pw>
line con 0
login local
```

### ✅ Verification Commands
```
show running-config | include username
```

### 📝 Notes
- Adding a third username and login does not appear in **show run** results
- Syntax for adding user
  ```
  username <name> secret <password>
  ```
- Apply user's configured to next login in console with command
	  l```Line con 0
	  login local
	  ```

**CONSOLE INFO**
```
Username: CCNA

Password:

% Login invalid

  

Username: CCNA

Password:

% Login invalid

  

Username: CCNA

Password:

  

R1>en

R1#show run

Building configuration...

  

Current configuration : 731 bytes

!

version 15.1

no service timestamps log datetime msec

no service timestamps debug datetime msec

no service password-encryption

!

hostname R1

!

!

!

!

!

!

!

!

ip cef

no ipv6 cef

!

!

!

username ccna secret 5 $1$mERr$uP0U5aamVaETEvWzvDbvp.

username ccnp secret 5 $1$mERr$NJdjwh5wX8Ia/X8aC4RIu.

!

!

license udi pid CISCO1941/K9 sn FTX15240W0B-

!

!

!

!

!

!

!

!

!

!

!

!

!

spanning-tree mode pvst

!

!

!

!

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

!

!

!

!

!

!

line con 0

login local

!

line aux 0

!

line vty 0 4

login

!

!

!

end

  

  

R1# end

Translating "end"...domain server (255.255.255.255) % Name lookup aborted

R1#exit

  

  

  

  

  

  

  

  

  

R1 con0 is now available

  

  

  

  

  

  

Press RETURN to get started.

  

  

  

  

  

  

  

  

  

  

  

  

  

User Access Verification

  

Username: CCNA

Password:

  

R1>en

R1#show run | include username

username ccna secret 5 $1$mERr$uP0U5aamVaETEvWzvDbvp.

username ccnp secret 5 $1$mERr$NJdjwh5wX8Ia/X8aC4RIu.

R1#
```
### 🖼️ Picture
![Pasted image 20261201002058](images/Pasted%20image%2020261201002058.png)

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
- [ ] Are usernames case-sensitive? Are passwords case-sensitive? 
      Yes they are

---
**Previous:** [Lab 09 - Inter-VLAN Routing (Routing on a Stick) - Troubleshooting 2](Lab%2009%20-%20Inter-VLAN%20Routing%20%28Routing%20on%20a%20Stick%29%20-%20Troubleshooting%202.md) | **Next:** [Lab 11 - Message of the Day and Login Banners](Lab%2011%20-%20Message%20of%20the%20Day%20and%20Login%20Banners.md)
