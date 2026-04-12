## Changes to firewall neccessary to adopt wks01 to new domain 
created new port groups:
```
AD-ports: 
1024-65535
135
3268
3269
389
445
53
636
88
AD-ports.udp:
389
53
88
```
and I used these two port groups to allow wks01 to use those ports to join AD:
rule | action | protocol | conditions 
40   | accept | tcp      | ip daddr 172.16.200.11 tcp dport @P_AD-ports accept
41   | accept | udp      | ip daddr 172.16.200.11 udp dport @P_AD-ports.udp accept       
   
## process to add wazuh to mgmt01 & wks01
Using sftp I was able to download the .msi package to mgmt01, and use sftp back to mgmt01 from mgmt02 to download the file. 
