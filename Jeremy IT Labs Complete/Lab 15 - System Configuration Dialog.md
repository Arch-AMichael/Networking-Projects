# Lab 15: System Configuration Dialog

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 7:55 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Use the initial setup dialog on a device with no startup config.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
setup
```

### ✅ Verification Commands
```
show running-config
show startup-config
```

### 📝 Notes
- On a Cisco router, the `setup` command launches an interactive text-based configuration wizard that walks you through basic initial settings from privileged EXEC mode (`Router#`). You can also trigger this wizard automatically at startup by answering **yes** to the initial configuration dialog.
```
R1#

%SYS-5-CONFIG_I: Configured from console by console

  

R1#setup

  

  

--- System Configuration Dialog ---

  

Continue with configuration dialog? [yes/no]:y

  

At any point you may enter a question mark '?' for help.

Use ctrl-c to abort configuration dialog at any prompt.

Default settings are in square brackets '[]'.

  

  

Basic management setup configures only enough connectivity

for management of the system, extended setup will ask you

to configure each interface on the system

  

Would you like to enter basic management setup? [yes/no]: n

First, would you like to see the current interface summary? [yes]:y

  

Current interface summary

  

Interface IP-Address OK? Method Status Protocol

  

GigabitEthernet0/0 unassigned YES manual administratively down down

  

GigabitEthernet0/1 unassigned YES manual administratively down down

  

GigabitEthernet0/2 unassigned YES manual administratively down down

  

Vlan1 unassigned YES manual administratively down down

  

Configuring global parameters:

  

Enter host name [R1]: R1

  

The enable secret is a password used to protect access to

privileged EXEC and configuration modes. This password, after

entered, becomes encrypted in the configuration.

Enter enable secret: Cisco

  

The enable password is used when you do not specify an

enable secret password, with some older software versions, and

some boot images.

Enter enable password: CCNA

  

The virtual terminal password is used to protect

access to the router over a network interface.

Enter virtual terminal password: CCENT

Configure SNMP Network Management? [no]:n

Configuring interface parameters:

  

Do you want to configure Vlan1 interface? [no]:n

Do you want to configure GigabitEthernet0/0 interface? [no]:192.168.1.1 255.255.255.0

% Please answer 'yes' or 'no'.

Do you want to configure GigabitEthernet0/0 interface? [no]:y

IP address for this interface: 192.168.1.1 255.255.255.0

% Bad Internet address.

% Enter an Internet address of the form 'X.X.X.X', where each

% letter corresponds to a decimal number between 0 and 255.

  

IP address for this interface: 192.168.1.1 255.255.255.0

% Bad Internet address.

% Enter an Internet address of the form 'X.X.X.X', where each

% letter corresponds to a decimal number between 0 and 255.

  

IP address for this interface: 192.168.1.1

Subnet mask for this interface [255.255.255.0] : 255.255.255.0

Do you want to configure GigabitEthernet0/1 interface? [no]:n

Do you want to configure GigabitEthernet0/2 interface? [no]:no

  

The following configuration command script was created:

  

!

hostname R1

enable secret 5 $1$mERr$YlCkLMcTYWwkF1Ccndtll.

enable password CCNA

line vty 0 4

password CCENT

!

interface Vlan1

shutdown

no ip address

!

interface GigabitEthernet0/0

no shutdown

ip address 192.168.1.1 255.255.255.0

!

interface GigabitEthernet0/1

shutdown

no ip address

!

interface GigabitEthernet0/2

shutdown

no ip address

!

end

  

[0] Go to the IOS command prompt without saving this config.

[1] Return back to the setup without saving this config.

[2] Save this configuration to nvram and exit.

  

Enter your selection [2]: 2

Building configuration...

[OK]

Use the enabled mode 'configure' command to modify this configuration.

  

R1#

%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up

  

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up

  

%SYS-5-CONFIG_I: Configured from console by console

  

R1#
```

### 🖼️ Picture
![Pasted image 20261204090838](images/Pasted%20image%2020261204090838.png)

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
**Previous:** [Lab 14 - CDP (Cisco Discovery Protocol) Part 2](Lab%2014%20-%20CDP%20%28Cisco%20Discovery%20Protocol%29%20Part%202.md) | **Next:** [Lab 16 - Loopback Interface Configuration](Lab%2016%20-%20Loopback%20Interface%20Configuration.md)
