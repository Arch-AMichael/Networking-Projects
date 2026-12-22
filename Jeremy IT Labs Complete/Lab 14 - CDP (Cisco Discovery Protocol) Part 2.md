
# Lab 14: CDP (Cisco Discovery Protocol) Part 2

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 6:57 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Tune CDP timers and disable CDP globally or per interface.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
| ------ | --------- | ----------------- | ----- |
| SW1    |           |                   |       |
| SW2    |           |                   |       |
| R1     |           |                   |       |
| R2     |           |                   |       |

### ⌨️ Key Commands
```
cdp timer <sec>
cdp holdtime <sec>
no cdp run
no cdp enable
cdp advertise-v2
```

### ✅ Verification Commands
```
show cdp
show cdp interface
show cdp traffic
```

### 📝 Notes
- (Make sure 'Show Device Model Labels' in the Options -> Preferences menu is disabled)

1. Use CDP to identify which interfaces are used to connect the routers and switches.
2. Use CDP to identify the router/switch model of neighboring devices from each device.
3. Use CDP to identify the IOS version of neighboring devices from each device.

**Template**
	```
	en
	show cdp neighbor detail
	```

**Results**
- SW1
	```
	SW1#show cdp neighbor detail
	Device ID: R1
	
	Entry address(es):
	
	Platform: cisco C1900, Capabilities: Router
	
	Interface: GigabitEthernet0/1, Port ID (outgoing port): GigabitEthernet0/1
	
	Holdtime: 167
	
	  
	
	Version :
	
	Cisco IOS Software, C1900 Software (C1900-UNIVERSALK9-M), Version 15.1(4)M4, RELEASE SOFTWARE (fc2)
	
	Technical Support: http://www.cisco.com/techsupport
	
	Copyright (c) 1986-2012 by Cisco Systems, Inc.
	
	Compiled Thurs 5-Jan-12 15:41 by pt_team
	
	  
	
	advertisement version: 2
	
	Duplex: full

	  
	
	SW1#
	```
- R1
	```
	R1>en
	
	R1#
	
	R1#show cdp neighbor detail
	
	  
	
	Device ID: R2
	
	Entry address(es):
	
	Platform: cisco C2900, Capabilities: Router
	
	Interface: GigabitEthernet0/0, Port ID (outgoing port): GigabitEthernet0/0
	
	Holdtime: 160
	
	  
	
	Version :
	
	Cisco IOS Software, C2900 Software (C2900-UNIVERSALK9-M), Version 15.1(4)M4, RELEASE SOFTWARE (fc2)
	
	Technical Support: http://www.cisco.com/techsupport
	
	Copyright (c) 1986-2012 by Cisco Systems, Inc.
	
	Compiled Thurs 5-Jan-12 15:41 by pt_team
	
	  
	
	advertisement version: 2
	
	Duplex: full
	
	---------------------------
	
	  
	
	Device ID: SW1
	
	Entry address(es):
	
	Platform: cisco 2960, Capabilities: Switch
	
	Interface: GigabitEthernet0/1, Port ID (outgoing port): GigabitEthernet0/1
	
	Holdtime: 160
	
	  
	
	Version :
	
	Cisco IOS Software, C2960 Software (C2960-LANBASE-M), Version 12.2(25)FX, RELEASE SOFTWARE (fc1)
	
	Copyright (c) 1986-2005 by Cisco Systems, Inc.
	
	Compiled Wed 12-Oct-05 22:05 by pt_team
	
	  
	
	advertisement version: 2
	
	Duplex: full
	
	  
	
	R1#`
	```
- R2
	```
		
	R2>en
	R2#
	R2#show cdp neighbor detail
	
	Device ID: R1
	Entry address(es): 
	Platform: cisco C1900, Capabilities: Router
	Interface: GigabitEthernet0/0, Port ID (outgoing port): GigabitEthernet0/0
	Holdtime: 148
	
	Version :
	Cisco IOS Software, C1900 Software (C1900-UNIVERSALK9-M), Version 15.1(4)M4, RELEASE SOFTWARE (fc2)
	Technical Support: http://www.cisco.com/techsupport
	Copyright (c) 1986-2012 by Cisco Systems, Inc.
	Compiled Thurs 5-Jan-12 15:41 by pt_team
	
	advertisement version: 2
	Duplex: full
	---------------------------
	
	Device ID: SW2
	Entry address(es): 
	Platform: cisco 3560, Capabilities: Router
	Interface: GigabitEthernet0/1, Port ID (outgoing port): GigabitEthernet0/1
	Holdtime: 148
	
	Version :
	Cisco IOS Software, C3560 Software (C3560-ADVIPSERVICESK9-M), Version 12.2(37)SE1, RELEASE SOFTWARE (fc1)
	Copyright (c) 1986-2007 by Cisco Systems, Inc.
	Compiled Thu 05-Jul-07 22:22 by pt_team
	
	advertisement version: 2
	Duplex: full
	
	R2#
	```
- SW2
	```
	SW2>en
	
	SW2#
	
	SW2#show cdp neighbor detail
	
	  
	
	Device ID: R2
	
	Entry address(es):
	
	Platform: cisco C2900, Capabilities: Router
	
	Interface: GigabitEthernet0/1, Port ID (outgoing port): GigabitEthernet0/1
	
	Holdtime: 141
	
	  
	
	Version :
	
	Cisco IOS Software, C2900 Software (C2900-UNIVERSALK9-M), Version 15.1(4)M4, RELEASE SOFTWARE (fc2)
	
	Technical Support: http://www.cisco.com/techsupport
	
	Copyright (c) 1986-2012 by Cisco Systems, Inc.
	
	Compiled Thurs 5-Jan-12 15:41 by pt_team
	
	  
	
	advertisement version: 2
	
	Duplex: full
	
	  
	
	SW2#
	```

### 🖼️ Picture
![Pasted image 20261202235506](images/Pasted%20image%2020261202235506.png)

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
**Previous:** [Lab 13 - CDP (Cisco Discovery Protocol) Part 1](Lab%2013%20-%20CDP%20%28Cisco%20Discovery%20Protocol%29%20Part%201.md) | **Next:** [Lab 15 - System Configuration Dialog](Lab%2015%20-%20System%20Configuration%20Dialog.md)
