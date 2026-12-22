# Lab 06: VLAN Configuration: Trunk Encapsulation

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 6:08 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Configure 802.1Q trunks and set allowed and native VLANs.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes           |
| ------ | --------- | ----------------- | --------------- |
| PC     |           | 10.0.0.1/24       | Vlan 1          |
| PC2    |           | 10.0.0.2/24       | Added to vlan 2 |
| PC3    |           | 10.0.0.3/24       | Added to vlan 2 |
| SW1    |           |                   |                 |
| SW2    |           |                   |                 |

### ⌨️ Key Commands
```
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan <list>
switchport trunk native vlan <id>
```

### ✅ Verification Commands
```
show interfaces trunk
```

### 📝 Notes
**SW1**
```
SW1>en

SW1#config t

Enter configuration commands, one per line. End with CNTL/Z.

SW1(config)#int f0/3

SW1(config-if)#switchport access vlan 2

% Access VLAN does not exist. Creating vlan 2

SW1(config-if)#int f0/1

SW1(config-if)#switchport mode trunk

Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.

SW1(config-if)#switchport trunk allowed vlan 2

SW1(config-if)#do show vlan

  

VLAN Name Status Ports

---- -------------------------------- --------- -------------------------------

1 default active Fa0/1, Fa0/2, Fa0/4, Fa0/5

Fa0/6, Fa0/7, Fa0/8, Fa0/9

Fa0/10, Fa0/11, Fa0/12, Fa0/13

Fa0/14, Fa0/15, Fa0/16, Fa0/17

Fa0/18, Fa0/19, Fa0/20, Fa0/21

Fa0/22, Fa0/23, Fa0/24, Gig0/1

Gig0/2

2 VLAN0002 active Fa0/3

1002 fddi-default active

1003 token-ring-default active

1004 fddinet-default active

1005 trnet-default active

  

VLAN Type SAID MTU Parent RingNo BridgeNo Stp BrdgMode Trans1 Trans2

---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------

1 enet 100001 1500 - - - - - 0 0

2 enet 100002 1500 - - - - - 0 0

1002 fddi 101002 1500 - - - - - 0 0

1003 tr 101003 1500 - - - - - 0 0

1004 fdnet 101004 1500 - - - ieee - 0 0

1005 trnet 101005 1500 - - - ibm - 0 0

  

VLAN Type SAID MTU Parent RingNo BridgeNo Stp BrdgMode Trans1 Trans2

---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------

  

Remote SPAN VLANs

------------------------------------------------------------------------------

  

Primary Secondary Type Ports

------- --------- ----------------- ------------------------------------------

SW1(config-if)#do show int trunk

  

  

SW1(config-if)#int f0/1

SW1(config-if)#switchport trunk allowed vlan 2

SW1(config-if)#do show int trunk

  

  

SW1(config-if)#switchport mode trunk

Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.

SW1(config-if)#Switch(config-if)# switchport trunk encapsulation dot1q

^

% Invalid input detected at '^' marker.

SW1(config-if)#switchport trunk encapsulation dot1q

SW1(config-if)#switchport mode trunk

  

SW1(config-if)#

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to down

  

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to up

  

SW1(config-if)#do show int trunk

Port Mode Encapsulation Status Native vlan

Fa0/1 on 802.1q trunking 1

  

Port Vlans allowed on trunk

Fa0/1 2

  

Port Vlans allowed and active in management domain

Fa0/1 2

  

Port Vlans in spanning tree forwarding state and not pruned

Fa0/1 none

  

SW1(config-if)#
```

**SW2**
```
SW2>en

SW2#config t

Enter configuration commands, one per line. End with CNTL/Z.

SW2(config)#int f0/2

SW2(config-if)#switchport access vlan 2

% Access VLAN does not exist. Creating vlan 2

SW2(config-if)#int f0/1

SW2(config-if)#switchport mode trunk

Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.

SW2(config-if)#switchport trunk allowed vlan 2

SW2(config-if)#do show vlan

  

VLAN Name Status Ports

---- -------------------------------- --------- -------------------------------

1 default active Fa0/1, Fa0/3, Fa0/4, Fa0/5

Fa0/6, Fa0/7, Fa0/8, Fa0/9

Fa0/10, Fa0/11, Fa0/12, Fa0/13

Fa0/14, Fa0/15, Fa0/16, Fa0/17

Fa0/18, Fa0/19, Fa0/20, Fa0/21

Fa0/22, Fa0/23, Fa0/24, Gig0/1

Gig0/2

2 VLAN0002 active Fa0/2

1002 fddi-default active

1003 token-ring-default active

1004 fddinet-default active

1005 trnet-default active

  

VLAN Type SAID MTU Parent RingNo BridgeNo Stp BrdgMode Trans1 Trans2

---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------

1 enet 100001 1500 - - - - - 0 0

2 enet 100002 1500 - - - - - 0 0

1002 fddi 101002 1500 - - - - - 0 0

1003 tr 101003 1500 - - - - - 0 0

1004 fdnet 101004 1500 - - - ieee - 0 0

1005 trnet 101005 1500 - - - ibm - 0 0

  

VLAN Type SAID MTU Parent RingNo BridgeNo Stp BrdgMode Trans1 Trans2

---- ----- ---------- ----- ------ ------ -------- ---- -------- ------ ------

  

Remote SPAN VLANs

------------------------------------------------------------------------------

  

Primary Secondary Type Ports

------- --------- ----------------- ------------------------------------------

SW2(config-if)#do show int trunk

  

  

SW2(config-if)#int f0/1

SW2(config-if)#switchport trunk allowed vlan 2

SW2(config-if)#%SPANTREE-2-RECV_PVID_ERR: Received 802.1Q BPDU on non trunk FastEthernet0/1 VLAN1.

  

%SPANTREE-2-BLOCK_PVID_LOCAL: Blocking FastEthernet0/1 on VLAN0001. Inconsistent port type.

  

  

SW2(config-if)#switchport trunk encapsulation dot1q

SW2(config-if)#do show vlan

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed state to down

  

%LINEPROTO-5-UPDOWN: Line protocol on Interface FastEthernet0/1, changed switchport mode trunk

SW2(config-if)#do show int trunk

Port Mode Encapsulation Status Native vlan

Fa0/1 on 802.1q trunking 1

  

Port Vlans allowed on trunk

Fa0/1 2

  

Port Vlans allowed and active in management domain

Fa0/1 2

  

Port Vlans in spanning tree forwarding state and not pruned

Fa0/1 none

  

SW2(config-if)#
```
### 🖼️ Picture
![Pasted image 20261128222920](images/Pasted%20image%2020261128222920.png)
### 🔧 Issues & Troubleshooting
| Problem                                                                                              | Cause                | Fix                                                                   |
| ---------------------------------------------------------------------------------------------------- | -------------------- | --------------------------------------------------------------------- |
| Message: **An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.** | trunk is set to auto | Run the dot1q command first: **switchport trunk encapsulation dot1q** |

### 💡 Key Takeaways
1. 
2. 
3. 

### 📌 Exam Tips / Gotchas
- 

### ❓ Questions to Review
- [ ] 

---
**Previous:** [Lab 05 - VLAN Configuration](Lab%2005%20-%20VLAN%20Configuration.md) | **Next:** [Lab 07 - Inter-VLAN Routing (Router on a Stick)](Lab%2007%20-%20Inter-VLAN%20Routing%20%28Router%20on%20a%20Stick%29.md)
