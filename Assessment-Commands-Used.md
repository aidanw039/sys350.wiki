# nginx-01
## Initially adding temp ip
```
ip link set ens18 up
ip add 172.16.50.3/29 dev ens18
ip route add default via 172.16.50.2
```
## User setup and initial OS configuration
```
sudo useradd aidan -G sudo,adm -m -s /bin/bash
sudo passwd aidan 
sudo hostnamectl hostname nginx-aidanh
sudo resolvectl dns 172.16.50.2
```
## Adding permanent IP configuration & installation of nginx
```
sudo apt install nginx network-manager
sudo systemctl enable --now NetworkManager
sudo systemctl enable --now nginx
nmtui

sudo rm -rf /var/www/index.*
echo "hi from nginx-aidanh" | sudo tee -a /var/www/index.html
```
## Download and setup wazuh agent
``` 
curl -so wazuh-agent-4.3.11.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.11-1_amd64.deb && sudo WAZUH_MANAGER='172.16.200.10' dpkg -i ./wazuh-agent-4.3.11.deb
sudo systemctl daemon-reload
sudo systemctl enable --now wazuh-agent
```


# dhcp-01 
## Initially adding temp ip
```
ip link set ens18 up
ip add 172.16.150.11/24 dev ens18
ip route add default via 172.16.150.2
```
## User setup and initial OS configuration
```
sudo useradd aidan -G sudo,adm -m -s /bin/bash
sudo passwd aidan 
sudo hostnamectl hostname nginx-aidanh
sudo resolvectl dns 172.16.150.2
```
## Adding permanent IP configuration & installation of isc-dhcp-server
```
sudo apt install nginx network-manager
sudo systemctl enable --now NetworkManager
nmtui
sudo vim /etc/dhcp/dhcpd.conf

sudo systemctl enable --now isc-dhcp-server
```
## Download and setup wazuh agent
``` 
curl -so wazuh-agent-4.3.11.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.11-1_amd64.deb && sudo WAZUH_MANAGER='172.16.200.10' dpkg -i ./wazuh-agent-4.3.11.deb
sudo systemctl daemon-reload
sudo systemctl enable --now wazuh-agent
```




# edge-01
see [backup config](https://github.com/aidanw039/sys350/blob/main/edge01-aidanh_configBackup.txt)
