# Lab 1 || Routing & DMZ Lab 

## step 1 configuring rw1
- logged in under champuser and setup localuser with admin permissions (addeded to groups sudo,adm,plugdev)
- changed hostname to aidanh-rw01aq
- in the vm hardware config tab added a networking device using bridge sec03073 (sec350-02-wan)
- using nmtui added a static network configuration with the following configuriation: 
  - IP 10.0.17.16/24
  - Gateway: 10.0.17.2
- Using nano I edited the /etc/resolv.conf to use 10.0.17.2 as the default nameserver. 

![alt](url)