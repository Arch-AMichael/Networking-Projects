# Lab 23: SSH/VTY Lines

| Field | Details |
|---|---|
| **Exam section** | ICND1 (100-105) |
| **Video length** | 9:12 |
| **Packet Tracer file** |  |
| **Date completed** |  |
| **Status** | ⬜ Not started / 🟨 In progress / ✅ Done |
| **Confidence (1–5)** |  |

**Tags:** #ccna #lab

---

### 🎯 Objective
Set up SSHv2: hostname, domain, RSA keys, local login.

### 🗺️ Topology & Addressing
| Device | Interface | IP Address / Mask | Notes |
|---|---|---|---|
|  |  |  |  |
## SSH Configuration
1. Configure host name
2. Configure enable PW, username/PW
3. Configure DNS domain name
4. Generate RSA key pair
5. Configure VT Y lines
6) Enable SSHv2 (only)

### ⌨️ Key Commands
```
enable secret <secret>
hostname <name>
username <user> secret <secret>
ip domain name <domain>
crypto key generate rsa general-keys modulus <number>
line vty 0 15
login local
transport input ssh
exec-timeout 5 0
ip ssh version 2
```

### Configuration with ACL
```
enable secret <secret>
hostname <name>
username <user> secret <secret>
ip domain name <domain>
access-list 1 permit host <host address>
crypto key generate rsa general-keys modulus <number>
line vty 0 15
login local
transport input ssh
exec-timeout 5 0
ip ssh version 2
access-class 1 in
```

![Pasted image 20261215221827](images/Pasted%20image%2020261215221827.png)
![Pasted image 20261215222353](images/Pasted%20image%2020261215222353.png)


```
hostname <name>
ip domain name <domain>
crypto key generate rsa modulus 2048
enable secret <secret>
username <user> secret <secret>
line vty 0 15
login local
ip ssh version 2
transport input ssh
```
![Pasted image 20261215222235](images/Pasted%20image%2020261215222235.png)
### ✅ Verification Commands
```
show ip ssh
show ssh
ssh -l <user> <ip>
```

### 📝 Notes (Commands Ran)
```
en
config t
hostname SW1
enable password cisco

int vlan 1
ip add 192.168.1.2 255.255.255.0
no shut
exit

username cisco password CCNA

ip domain-name cisco.com
crypto key generate rsa general-keys modulus 1024
ip ssh version 2

line vty 0 15
login local
transport input ssh
exec-timeout 5 0
ip ssh version 2

end
wr

```
**R1**
```
en
config t
hostname R1
enable password cisco

int g0/0
ip add 192.168.1.1 255.255.255.0
no shut

exit
username cisco password CCNA

ip domain-name cisco.com
crypto key generate rsa general-keys modulus 1024


line vty 0 15
login local
transport input ssh
exec-timeout 5 0
ip ssh version 2

end
wr
copy run start
```

```
no user ccna secret CCNA
username cisco password CCNA
line vty 0 15
login local
do wr
```
### 🖼️ Picture
![Pasted image 20261217002006](images/Pasted%20image%2020261217002006.png)

### 🔧 Issues & Troubleshooting
| Problem                                        | Cause         | Fix                                                    |
| ---------------------------------------------- | ------------- | ------------------------------------------------------ |
| PC not connecting to router and switch via SSH | Wrong command | Replace device name with username configured on device |

### 💡 Key Takeaways
1. In order to sash into router or switch from a PC, the syntax is like this
   ```
   ssh -l <user in device> <ip of device>
   <password>
   ```
2. ip domain-name no ip domain name
3. You have configure enable password  and hostname for ssh to work

### 📌 Exam Tips / Gotchas
- 

### ❓ Questions to Review
- [ ] 

---
**Previous:** [Lab 22 - TelnetVTY Lines](Lab%2022%20-%20TelnetVTY%20Lines.md) | **Next:** [Lab 24 - Static Routing (Part 1)](Lab%2024%20-%20Static%20Routing%20%28Part%201%29.md)
