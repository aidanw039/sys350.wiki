# Lab 2 || Timezones & Logging 
---
## Part 1: reconfiguring logging for precise timestamps 
### Step 1: configuring rw01
to combat the issue of rsyslog logging not being verbose enough with the time, i edited the main (`/etc/rsyslog.conf`) config file to use high percision timestamps by commenting out the directive to use the traditional timestamp format
Deliverable 1: 
![Lab 2 Deliverable 1](https://github.com/aidanw039/sys350/blob/main/Lab2/deliverable/sec350-lab2-d1.png)
### Step 2: configuring web01 & log01
Repeated step one on `web01` and `log01`, and reloaded all services
Shown in web01: 
![Lab 2 Deliverable 2](https://github.com/aidanw039/sys350/blob/main/Lab2/deliverable/sec350-lab2-d2.png)
Shown in Log01:
![Lab 2 Deliverable 3](https://github.com/aidanw039/sys350/blob/main/Lab2/deliverable/sec350-lab2-d3.png)
---
## Part 2: Setting up mgmt01
### Step 1: finish setting up LAN
Because I initially only set up the DMZ network, i had to go back and follow the same procedures to allow NAT & DNS requests on the LAN (172.16.150.0/24) network. 
 - On VyOS:
```
configure
set nat source rule 11 outbound-interface name eth0
set nat source rule 11 source address 172.16.150.0/24
set nat source rule 11 translation address masquerade
set serivce dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
commit 
save
exit
```
### Step 2: Set up mgmt01 itself