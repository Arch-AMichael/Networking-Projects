# Lab 04: Basic Serial Connection Configuration

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 8:34 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Configure point-to-point serial links, including clock rate on the DCE side.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |

### ⌨️ Key Commands
```
interface s0/0/0
ip address <ip> <mask>
clock rate 64000
bandwidth <kbps>
no shutdown
```

### ✅ Verification Commands
```
show controllers s0 - For DTE AND DCE
show ip interface brief
show interfaces s0
```

### 📝 Notes
**Command to view DTE AND DCE**
```
show controllers serial 0
```
**Command to show CDP**
```
Show cdp neighbors
```
Command to change clock speed is **clock rate**
```
clock rate (speed)
```

CDP is the cisco version of LLDP, helps map the network by showing information of connected ports and devices connected to them

**DTE and DCE** [Difference Between DTE and DCE - GeeksforGeeks](https://www.geeksforgeeks.org/computer-networks/difference-between-dte-and-dce/)
DTE is understood as the devices implementing or processing digital information, for example, computers or printers whereas DCE involves the tools that help transfer the above-mentioned information through the networks, for instance, modems.


```
R1#show cdp neighbors

Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge

S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone

Device ID Local Intrfce Holdtme Capability Platform Port ID

SW1 Fas 0 167 S 2960 Fas 0/1

R2 Ser 0 154 R C810 Ser 0

R1#show controll

R1#show controllers ser

R1#show controllers serial 0

Interface Serial0

Hardware is PowerQUICC MPC860

🟡DCE V.35, clock rate 2000000

idb at 0x81081AC4, driver data structure at 0x81084AC0

SCC Registers:

General [GSMR]=0x2:0x00000000, Protocol-specific [PSMR]=0x8

Events [SCCE]=0x0000, Mask [SCCM]=0x0000, Status [SCCS]=0x00

Transmit on Demand [TODR]=0x0, Data Sync [DSR]=0x7E7E

Interrupt Registers:

Config [CICR]=0x00367F80, Pending [CIPR]=0x0000C000

Mask [CIMR]=0x00200000, In-srv [CISR]=0x00000000

Command register [CR]=0x580

Port A [PADIR]=0x1030, [PAPAR]=0xFFFF

[PAODR]=0x0010, [PADAT]=0xCBFF

Port B [PBDIR]=0x09C0F, [PBPAR]=0x0800E

[PBODR]=0x00000, [PBDAT]=0x3FFFD

Port C [PCDIR]=0x00C, [PCPAR]=0x200

[PCSO]=0xC20, [PCDAT]=0xDF2, [PCINT]=0x00F

Receive Ring

rmd(68012830): status 9000 length 60C address 3B6DAC4

rmd(68012838): status B000 length 60C address 3B6D444

Transmit Ring

tmd(680128B0): status 0 length 0 address 0

tmd(680128B8): status 0 length 0 address 0

tmd(680128C0): status 0 length 0 address 0

tmd(680128C8): status 0 length 0 address 0

tmd(680128D0): status 0 length 0 address 0

tmd(680128D8): status 0 length 0 address 0

tmd(680128E0): status 0 length 0 address 0

tmd(680128E8): status 0 length 0 address 0

tmd(680128F0): status 0 length 0 address 0

tmd(680128F8): status 0 length 0 address 0

tmd(68012900): status 0 length 0 address 0

tmd(68012908): status 0 length 0 address 0

tmd(68012910): status 0 length 0 address 0

tmd(68012918): status 0 length 0 address 0

tmd(68012920): status 0 length 0 address 0

tmd(68012928): status 2000 length 0 address 0

  

tx_limited=1(2)

SCC GENERAL PARAMETER RAM (at 0x68013C00)

Rx BD Base [RBASE]=0x2830, Fn Code [RFCR]=0x18

Tx BD Base [TBASE]=0x28B0, Fn Code [TFCR]=0x18

Max Rx Buff Len [MRBLR]=1548

Rx State [RSTATE]=0x0, BD Ptr [RBPTR]=0x2830

Tx State [TSTATE]=0x4000, BD Ptr [TBPTR]=0x28B0

SCC HDLC PARAMETER RAM (at 0x68013C38)

CRC Preset [C_PRES]=0xFFFF, Mask [C_MASK]=0xF0B8

Errors: CRC [CRCEC]=0, Aborts [ABTSC]=0, Discards [DISFC]=0

Nonmatch Addr Cntr [NMARC]=0

Retry Count [RETRC]=0

Max Frame Length [MFLR]=1608

Rx Int Threshold [RFTHR]=0, Frame Cnt [RFCNT]=0

User-defined Address 0000/0000/0000/0000

User-defined Address Mask 0x0000

  

  

buffer size 1524

  

PowerQUICC SCC specific errors:

0 input aborts on receiving flag sequence

0 throttles, 0 enables

0 overruns

0 transmitter underruns

0 transmitter CTS losts

0 aborted short frames

  

R1#conf t

Enter configuration commands, one per line. End with CNTL/Z.

R1(config)#int s0

R1(config-if)#clock rate ?

Speed (bits per second

1200

2400

4800

9600

19200

38400

56000

64000

72000

125000

128000

148000

250000

500000

800000

1000000

1300000

2000000

4000000

<300-4000000> Choose clockrate from list above

R1(config-if)#clock rate 64000

R1(config-if)#exip add 192.168.0.1 255.255.255.0

^

% Invalid input detected at '^' marker.

R1(config-if)#ip add 192.168.0.1 255.255.255.0

R1(config-if)#
```
### 🖼️ Picture

![Pasted image 20261127021240](images/Pasted%20image%2020261127021240.png)
![Pasted image 20261127021209](images/Pasted%20image%2020261127021209.png)

![Pasted image 20261127021223](images/Pasted%20image%2020261127021223.png)
![Pasted image 20261127021302](images/Pasted%20image%2020261127021302.png)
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
**Previous:** [Lab 03 - Basic Router Security Configuration 3](Lab%2003%20-%20Basic%20Router%20Security%20Configuration%203.md) | **Next:** [Lab 05 - VLAN Configuration](Lab%2005%20-%20VLAN%20Configuration.md)
