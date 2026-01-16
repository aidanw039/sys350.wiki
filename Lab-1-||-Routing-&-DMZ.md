# Lab 1 || Routing & DMZ Lab 

## Step 1 configuring rw1:
- logged in under champuser and setup localuser with admin permissions (addeded to groups sudo,adm,plugdev)
- changed hostname to aidanh-rw01aq
- in the vm hardware config tab added a networking device using bridge sec03073 (sec350-02-wan)
- using nmtui added a static network configuration with the following configuriation: 
  - IP 10.0.17.16/24
  - Gateway: 10.0.17.2
- Using nano I edited the /etc/resolv.conf to use 10.0.17.2 as the default nameserver. 
- Lab 1 Deliverable 1: 
![Lab 1 Deliverable 1](https://github.com/aidanw039/sys350/blob/main/Lab1/deliverable/sec350-lab1-d1.png)
---
## Step 2: Configuring basic routing on fw01
- added the lan & dmz networks as their own NIC's in hardware config, assigned eth1 and eth2 respectively
- logged in under vyos with the default pwd 
- set hostname to fw1-aidanh 
- set description for each interface to match the network they are attached to.
- set each interfaces IP to match the assignments listed in the ip assignment [ip assignment here](https://docs.google.com/spreadsheets/d/1K4XCpC80ek2wci836V0C0uY5e8ZNCPjvmPzKY6KjyG0/edit?gid=2000835468#gid=2000835468) 
  - WAN IP: 10.0.17.116/24
  - LAN IP: 172.16.150.2/24
  - DMZ IP: 172.16.50.2/29
- added 10.0.17.2 as default gateway & dns server.
- Lab 1 Deliverable 2: 
![Lab 1 Deliverable 1](https://github.com/aidanw039/sys350/blob/main/Lab1/deliverable/sec350-lab1-d2.png)
--- 
## Step 3: configuring web01
- added a network adapter using the dmz bridge 
- added user `aidan` using the wheel group for access to sudo
- set hostname to web01-aidanh
- using nmtui added a manual connection to use specified ip 
- switched over to fw01, i added a nat source rule to allow for nat translations on the 172.16.50.0/29 subnet (DMZ)
```set nat source rule 10 description "NAT FROM DMZ to WAN"
set nat source rule 10 outbound-interface name eth0
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
```
 - this allows me to ping 8.8.8.8 from the rocky vm, but not do any nameserver lookups: (deliverable 3) 
![deliverable 3](https://github.com/aidanw039/sys350/blob/main/Lab1/deliverable/sec350-lab1-d3.png)

### Allowing dns lookups on DMZ 
 - to allow dns lookups on DMZ, i added a dns forwarding listener on the dg for dmz, allowed lookups on any device on the dmz, and turned it on 
 - cli entries for the above:
 ```
configure
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns forwarding system
commit
save
exit
 ```
 - Proof of dns lookups on web01:
![Deliverable 4](https://github.com/aidanw039/sys350/blob/main/Lab1/deliverable/sec350-lab1-d4.png)
---
## Step 4: Configuring log01
 - As with web01, i configured the hostname to be log01-aidanh, setup my local superuser, and added it to the dmz network with an IP ending in .5
 - deliverable 5: `ip a && ping -c1 google.com`
![Deliverable 5](https://github.com/aidanw039/sys350/blob/main/Lab1/deliverable/sec350-lab1-d5.png)
---
## Step 5: Configuring/Testing httpd on web01
### Installation / Configuration
 - installed httpd using `sudo dnf install httpd`
 - enabled/started it with `sudo systemctl {enable,start} httpd`
 - allowed http{,s} traffic flow through web01's firewall with the following commands 
```
sudo firewall-cmd --permanent --add-port=80/tcp 
sudo firewall-cmd --permanent --add-port=443/tcp
sudo firewall-cmd --reload
```
### Testing 
 - added route to web01 with `ip route add 172.16.50.0/29 via 10.0.17.116` 
 - Loaded page: 
 ![Deliverable 6](https://github.com/aidanw039/sys350/blob/main/Lab1/deliverable/sec350-lab1-d6.png)
---
## Step 6: Configuring rsyslog services on log01
 - Rsyslog was not installed on the vm, so I installed / enabled it with 
```
sudo dnf install rsyslog
sudo systemctl enable rsyslog
sudo systemctl start rsyslog 
```
 - to allow for logs to be received,  un-commented the first few lines and restart the server.
### testing rsyslog
- to test the rsyslog server, i install rsyslog again on web01 and add the following line in /etc/rsyslog.d/sec350.conf: `user.notice @172.16.50.5`
- then, tailing `/var/log/messages` on log01, and using `logger` on web01, i was able to get the following:
 ![Deliverable 7](https://github.com/aidanw039/sys350/blob/main/Lab1/deliverable/sec350-lab1-d7.png)
---
## Step 7 Additional testing:
- ssh rw1 -> web01 -> log01
![deliverable 8](https://github.com/aidanw039/sys350/blob/main/Lab1/deliverable/sec350-lab1-d8.png)
---
# Current Network Diagram
[Online viewable version](https://asciiflow.com/#/share/eJztWEFrwjAU%2FislZ61Nbe30trGNDbYhTiiMXjobpuDqaDuxiDA87%2BBBhocdd9xP2K%2FxlyzqsFaT2jYROmwINv1Cvi%2Fvmffy6BDY5jMCNeD6blmVil3zERZtCxRA1%2FSRgyeGBugjx%2B30bAPU5IIBBvhZ1TQ88hdIVcIjDw08%2FGIAYbfNp%2B%2Fz6VvCPiEQ7W2GYRP1xzGgjPPrp3ela9tDjo28%2F7j%2Fg%2FJPKYfom36%2BZvz0g32kMipnz9lXw0RpMl6CTKA%2Bps4xKXzSTfgShIYOi2bHMu02P8WwTVASJRFqIqwcSoEyx0uBltwY0lpGTnxa9lQFRWT%2F%2BOHHFiswl1ZQHIG8trS474mTMd1H51%2FHA6yUZIU%2F%2F56W81%2FqUpDzDsAf3Y6SH2oyzv8iVCVRXh%2F6P3CFVZn4lzELhZvtmMWoLJzfPqTcf6LMz94jquWUF030TZDYKRll5%2FI3JXJ%2B3LVxbaCaRnLcBnqk%2FPT6g1ZGTNKtSr0%2FbGG953huLWQzEWfROJFKXutlV0OFSjDBqKEo5RDXpsarxUeDgBBxFo175PQ7LbRy%2FYbGNs6icdVs1i2CHQ3Xd7u9Jy52EBDuvso1co1DaOgXZ9ufG5a%2FODZCOItGUFaWQxoBrmbfV0lLmlm6VQYYgdEvOHEbrA%3D%3D)
```
                   ┌────────────────┐                                                    
                   │                │                                                    
                   │                │                                                    
                   │  WAN/Internet  │                                                    
                   │                │                                                    
                   │                │                                                    
                   └───────┬────────┘                                                    
                           │                                                             
                           │                                                             
                           │                                                             
                           │                                                             
                           │                                                             
                           │                                                             
                           │        ┌──────────────┐                                     
                           │        │              │                                     
                           ├────────┤  RW1-aidanh  │                                     
                           │        │  10.0.17.16  │                                     
                           │        │              │                                     
                           │        └──────────────┘                                     
                           │                                                             
                           │                                                             
┌──────────────────────────▼────────────────────────┐                                    
│                      eth0 WAN                     │                                    
│                    10.0.17.116/24                 │                                    
│                                                   │                                    
│                                                   │                                    
│                                                   │                                    
│                     FW01-aidanh                   │                                    
│                                                   │                                    
│                                                   │                                    
│                                                   │                                    
│        172.16.150.2/24      172.16.50.2/29        │                                    
│          eth1 LAN              eth2 DMZ           │                                    
└────────────────────────────────────┬──────────────┘                                    
                                     │                                                   
                                     │                                                   
                                     └──────────────────────┬───────────────────┬────────
                                                            │                   │        
                                                            │                   │        
                                                            │                   │        
                                                    ┌───────┼───────┐   ┌───────┼───────┐
                                                    │  Ports:       │   │  Ports:       │
                                                    │  80/tcp       │   │  514/tcp      │
                                                    │  443/tcp      │   │  514/udp      │
                                                    │               │   │               │
                                                    │  Services:    │   │  Services:    │
                                                    │  HTTPd        │   │  Rsyslog      │
                                                    │               │   │               │
                                                    │               │   │               │
                                                    │               │   │               │
                                                    │               │   │               │
                                                    │               │   │               │
                                                    │               │   │               │
                                                    │               │   │               │
                                                    │  WEB1-aidanh  │   │  log1-aidanh  │
                                                    │  172.16.50.3  │   │  172.16.50.5  │
                                                    │               │   │               │
                                                    └───────────────┘   └───────────────┘
```

