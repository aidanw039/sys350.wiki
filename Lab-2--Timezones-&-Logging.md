# Lab 2 || Timezones & Logging 
---
## Part 1: reconfiguring logging for precise timestamps 
### Step 1: configuring rw01
to combat the issue of rsyslog logging not being verbose enough with the time, i edited the main (`/etc/rsyslog.conf`) config file to use high percision timestamps by commenting out the directive to use the traditional timestamp format
Deliverable 1: 
![Lab 2 Deliverable 1](https://github.com/aidanw039/sys350/blob/main/Lab2/deliverables/sec350-lab2-d1.png)
### Step 2: configuring web01 & log01
Repeated step one on `web01` and `log01`, and reloaded all services
Shown in web01: 
![Lab 2 Deliverable 2](https://github.com/aidanw039/sys350/blob/main/Lab2/deliverables/sec350-lab2-d2.png)
Shown in Log01:
![Lab 2 Deliverable 3](https://github.com/aidanw039/sys350/blob/main/Lab2/deliverables/sec350-lab2-d3.png)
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
As with the other devices thusforth added to the network I: 
 - Added a network adapter to the VM using the LAN bridge to put it on the right network
 - Configured a static IP/Gateway/DNS to match those given in the IP assignment sheet
 - Configured hostname to be `mgmt01-aidanh`
 - added user with `sudo` group
This time as well, I downloaded and configured Chrome Remote Desktop so i can more readily access the computer from any web browser:
![Lab 2 Deliverable 4](https://github.com/aidanw039/sys350/blob/main/Lab2/deliverables/sec350-lab2-d4.png)
---
## Part 3: Log organization
### Step 1: Further log01 configuration shenanigans:
I first disabled the prior modifications that I made to `/etc/rsyslog.conf` that enabled listening on 514/tcp&udp to replace it with the drop-in configuration. I then download & added said drop-in configuration file under `/etc/rsyslog.d/03-sec350.conf`. Finished with a standard restart of the `rsyslog` daemon. Testing was the same as with last lab by using `logger -t testing testingTesting123` on web01 to try sending a new notice to log01 in the new locations. 
![Lab 2 Deliverable 5](https://github.com/aidanw039/sys350/blob/main/Lab2/deliverables/sec350-lab2-d5.png)
## Part 4: logging auth events
### Step 1: changing web01 config again
yet again i ended up changing the `/etc/rsylog.d/sec-350.conf` on `web01-aidanh` to add the following line to log any authpriv events to `log01-aidanh`: `authpriv.* @172.16.50.5` To test, I tried logging into web01 from rw01 but made sure to fail the password check a few times: 
![Lab 2 Deliverable 6](https://github.com/aidanw039/sys350/blob/main/Lab2/deliverables/sec350-lab2-d6.png) 
## Part 5: logging auth events on fw01:
### step 1: changing default password: 
I ended up changing the default password on the vyos account for some basic security measures, which was done with the following commands:
```
configure 
set system login user vyos authentication plaintext-password "imNotTellingYouMyPasswordWhatKindOfFoolDoYoTakeMeForLol"
commit
save
```
### Step 2: configuring syslog:
Whilst the recomended steps were to configure it using `set system syslog remote ....`, I ended up adding the same `/etc/rsyslog.d/03-sec350.conf` file as was on `web01-aidanh`. I Restarted the service and tested by failing to log in a few times, checking the logs from mgmt01 logged into log01:
![Lab 2 Deliverable 7](https://github.com/aidanw039/sys350/blob/main/Lab2/deliverables/sec350-lab2-d8.png)


--- 
# Adding ssh-keybased authentation to mgmt01, web01, fw01, log01.
While I forgot to explicitly mention in for the various steps, I also ended up adding ssh-keys to each of the authorized user accounts (all `aidan`), by doing the following: 
```
ssh-keygen # default path, with password
ssh-copy-id aidan@(ip of one of the other machines)  # repeat for every other machine
# editing /etc/ssh/sshd_config
sed -e "s/.?PasswordAuthentication.*/PasswordAuthentication no/" -i /etc/ssh/sshd_config # disables any non-pubkey logins
sed -e "s/.?PermitRootLogin.*/PermitRootLogin no/" -i /etc/ssh/sshd_config # Completely disable logging in by root
```
repeat for each machine

--- 
# New Network Diagram
[Network Diagram viewable as txt](https://raw.githubusercontent.com/aidanw039/sys350/refs/heads/main/Lab2/networkDiagram.txt)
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
           └──────────────┬─────────────────────┬──────────────┘                                    
                          │                     │                                                   
                          │                     │                                                   
                          │                     └──────────────────────┬───────────────────┬────────
─────────────┬────────────┘                                            │                   │        
             │                                                         │                   │        
             │                                                         │                   │        
     ┌───────┼────────┐                                        ┌───────┼───────┐   ┌───────┼───────┐
     │  Ports:        │                                        │  Ports:       │   │  Ports:       │
     │                │                                        │  80/tcp       │   │  514/tcp      │
     │                │                                        │  443/tcp      │   │  514/udp      │
     │                │                                        │               │   │               │
     │  Services:     │                                        │  Services:    │   │  Services:    │
     │                │                                        │  HTTPd        │   │  Rsyslog      │
     │                │                                        │               │   │               │
     │                │                                        │               │   │               │
     │                │                                        │               │   │               │
     │                │                                        │               │   │               │
     │                │                                        │               │   │               │
     │                │                                        │               │   │               │
     │                │                                        │               │   │               │
     │  mgmt1-aidanh  │                                        │  WEB1-aidanh  │   │  log1-aidanh  │
     │  172.16.150.10 │                                        │  172.16.50.3  │   │  172.16.50.5  │
     │                │                                        │               │   │               │
     └────────────────┘                                        └───────────────┘   └───────────────┘
```
