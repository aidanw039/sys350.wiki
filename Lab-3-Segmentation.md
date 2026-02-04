# Lab 3: Segmentation:
## Part 1: Configuring wks01:
WKS01-aidanh is similar in process in which I configure IP address/DNS, add super-user, and set hostnames. Unlike the repetattive processes for the past few servers/desktops, this is the first for this project that is done on a windows VM; as such the processes are a little different.
### Configuring IP/dns:
I set IP/DNS/Gateway settings under: 
`Ethernet Settings-> Change Adapter Properties -> Ethernet Status -> Properties -> Double-click IPv4 Feature`
<img width="2013" height="1085" alt="image" src="https://github.com/user-attachments/assets/46db7fbb-0466-4ef3-bf4b-02d82d0d4047" />
### Hostname:
View Your PC Name -> Rename This PC
### Adding user:
Under settings -> Family & Other Users I added myself as a user, then went back in to modify my new acct to be an admin
<img width="574" height="535" alt="image" src="https://github.com/user-attachments/assets/f073b3e5-4a17-41c6-a42e-8ac66865526b" />
### Deliverable 1:
Providing output of `whoami && hostname && ping -n champlain.edu`
<img width="894" height="699" alt="deliverable 1" src="https://github.com/user-attachments/assets/67ca81d8-861d-4b71-a974-4e1313203b07" />
### Deliverable 2:
Accesing the web01 page on the DMZ from the lan:
<img width="894" height="699" alt="image" src="https://github.com/user-attachments/assets/b248f692-d2fd-4e66-a52e-d111b5bbe1b7" />
## Part 2: Configuring fw-mgmt-aidanh
*Prior to configuring this, I added the appropriate bridges as eth1 & 2 on the VM* 
### Initial setup and adding users
For a basic setup on fw-mgmt-aidanh i did the following: 
```
configure

# add local superuser
set system login user aidan full-name "aidan hall"
set system login user aidan authentication plaintext-password "password123IPromise"

# set hostname
set system host-name fw-mgmt-aidanh

# configure interfaces
set interfaces ethernet eth0 description SEC350-aidanh-LAN
set interfaces ethernet eth1 description SEC350-aidanh-MGMT
set interfaces ethernet eth0 address 172.16.150.3/24
set interfaces ethernet eth1 address 172.16.200.2/28

# add default route and dns 
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 172.16.150.2 # local dns
set service dns forwarding listen-address 172.16.200.2 # subnet dns forwarding
set service dns forwarding allow-from 172.16.200.0/28 
set service dns forwarding system
```

## Part 3: Configuring mgmt02:
same as part 1, added ip addressing, hostname, dns, and named super user. Only because it's on windows server, user managment is done through lsusrmgr, where i added myself as a local user, and then modified the properties of the "member of" to include Administrators
<img width="1253" height="745" alt="image" src="https://github.com/user-attachments/assets/d8ac2fa6-7632-4557-8dc3-9bbd107b94d8" />
IP steps were the same as with wks01:
<img width="1928" height="1699" alt="image" src="https://github.com/user-attachments/assets/28fa9a0d-8946-4515-8723-92387b0c2fc1" />
## Part 4: adding RIP to fw01 and fw-mgmt
On fw01:
```
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
```
On fw-mgmt-aidanh:
```
set protocols rip interface eth1
set protocols rip network "172.16.200.0/28"
```
after configuration, showing proper routing:
<img width="1433" height="901" alt="image" src="https://github.com/user-attachments/assets/582e2e74-8f91-4080-a7a1-7e434aec6414" />
---
Other things to note:
took log01-aidanh out back to see the rabbits 😔
repeated the first half of [this](https://github.com/aidanw039/sys350/wiki/Lab-1-%7C%7C-Routing-&-DMZ#step-3-configuring-web01) to add a rule 30 for nat translation for the mgmt network.
removed stale rsyslog configurations from fw01 and web01 
---
## Part 4: Configuring wazuh
same as before with other servers, just this time having to use netplan instead of nmtui/`/etc/network/interfaces`. 
current config:
```
network:
    ethernets:
        ens18:
            dhcp4: false
            dhcp6: false
            addresses:
             - 172.16.200.10/28
            routes:
             - to: default
               via: 172.16.200.2
            nameservers:
                addresses: [172.16.200.2, 1.1.1.1]
    version: 2
```
**Proof of working networking on wazuh:**
<img width="1882" height="2069" alt="image" src="https://github.com/user-attachments/assets/76e774b8-30d0-4697-8c57-7164dbfef668" />




