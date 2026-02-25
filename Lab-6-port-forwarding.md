# Part 1: Netplan
The netplan configuration that i used for the jumpbox is the exact same format as the one used for wazuh [linked here](https://github.com/aidanw039/sys350/wiki/Lab-3-Segmentation#part-4-configuring-wazuh).
# Part 2: Port forwarding
i enabled port forwarding with the following command schemes:
nat destination:
```
set nat destination rule 20 description 'wan->jump ssh redirect'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface name 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'
```

firewall: 
```
set firewall ipv4 name wan-dmz rule 20 action 'accept'
set firewall ipv4 name wan-dmz rule 20 description 'wan->jump allow ssh'
set firewall ipv4 name wan-dmz rule 20 destination address '172.16.50.4'
set firewall ipv4 name wan-dmz rule 20 destination port '22'
set firewall ipv4 name wan-dmz rule 20 protocol 'tcp'
```
i followed this scheme for the 0.0.0.0:80/tcp -> 172.16.50.3:80 port forward as well.
# Part 3: jumpbox shenanigans 
I modified the `/etc/ssh/sshd_config` file to use the following directives:
```
AllowUsers jump-aidanh
Match User jump-aidanh
    PasswordAuthentication no
```
which only allowed jump-aidanh ssh sessions, and forced them to use keybased auth.
I copied a generated public key from rw-01 to jumpbox by copying it over from a ssh session established between mgmt01 -> rw01 & mgmt01-> jump-aidanh, before i modified the ssh rules.
## agent installation
I downloaded the wazuh-agent .deb file on mgmt01 and used scp to transfer it to jump-aidanh. on jump-aidanh i was able to follow the directions listed on wazuh to install and activate the agent without exposing it to the internet.

# Reflections & Notes
for nat destination rules, make sure to have the `nat destination rule xx destination port xx` defined otherwise itl forward all traffic from any rules above it to that port. 
