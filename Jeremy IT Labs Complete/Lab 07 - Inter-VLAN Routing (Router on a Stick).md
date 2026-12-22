# Lab 07: Inter-VLAN Routing (Router on a Stick)

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 11:11 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Route between VLANs using router subinterfaces over a single trunk.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes                                             |
| ------ | --------- | ----------------- | ------------------------------------------------- |
| PC1    |           |                   | VLAN 13                                           |
| PC2    |           |                   | VLAN 24                                           |
| PC3    |           |                   | VLAN 13                                           |
| PC4    |           |                   | VLAN 24                                           |
| SW1    |           |                   | Access port for PC's, Trunk for Switch and Router |
| SW2    |           |                   | Access port for PC's, Trunk for Switch            |
| R1     |           |                   | Router on Stick configuration for sub-interfaces  |

### ⌨️ Key Commands
```
interface g0/0.<vlan>
encapsulation dot1Q <vlan> [native]
ip address <ip> <mask>
```

### ✅ Verification Commands
```
show ip interface brief
show interfaces trunk
show ip route connected
```

### 📝 Notes
**R1**
```
R1>en

R1#config t

Enter configuration commands, one per line. End with CNTL/Z.

R1(config)#int g0/0.13

R1(config-subif)#enca

R1(config-subif)#encapsulation do

R1(config-subif)#encapsulation dot1Q 13

R1(config-subif)#ip add 10.0.0.1 255.255.255.128

R1(config-subif)#no shut

R1(config-subif)#int g0/0.24

R1(config-subif)#encapsulation dot1Q 24

R1(config-subif)#ip add 10.0.0.129 255.255.255.128

R1(config-subif)#no shut

R1(config-subif)#int g0/0

R1(config-if)#no shut

  

R1(config-if)#

%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to up

  

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to up

  

%LINK-3-UPDOWN: Interface GigabitEthernet0/0.13, changed state to down

  

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.13, changed state to up

  

%LINK-3-UPDOWN: Interface GigabitEthernet0/0.24, changed state to down

  

%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.24, changed state to up

  

R1(config-if)#do show ip int brief

Interface IP-Address OK? Method Status Protocol

GigabitEthernet0/0 unassigned YES unset up up

GigabitEthernet0/0.13 10.0.0.1 YES manual up up

GigabitEthernet0/0.24 10.0.0.129 YES manual up up

GigabitEthernet0/1 unassigned YES unset administratively down down

Vlan1 unassigned YES unset administratively down down
```
### 🖼️ Picture
![Pasted image 20261128225636](images/Pasted%20image%2020261128225636.png)

### 🔧 Issues & Troubleshooting
| Problem                                                  | Cause                                                                    | Fix                                  |
| -------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------ |
| Ping Test failed after configuring vlans and router side | Forgot to make interface of switch connected toirouter a trunk interface | Made the interface a trunk interface |

### 💡 Key Takeaways
1. 
2. 
3. 

### 📌 Exam Tips / Gotchas
- 

### ❓ Questions to Review
- [ ] 

---
**Previous:** [Lab 06 - VLAN Configuration Trunk Encapsulation](Lab%2006%20-%20VLAN%20Configuration%20Trunk%20Encapsulation.md) | **Next:** [Lab 08 - Inter-VLAN Routing (Router on a Stick) - Troubleshooting 1](Lab%2008%20-%20Inter-VLAN%20Routing%20%28Router%20on%20a%20Stick%29%20-%20Troubleshooting%201.md)
