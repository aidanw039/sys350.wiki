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

