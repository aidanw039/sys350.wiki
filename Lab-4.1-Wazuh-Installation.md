# Lab 4.1 Wazuh installation
## Part 1: server installation
The installation for the wazuh server was simple enough, as all it required was downloading the wazuh 4.3 installer from `curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh`, allowing the execution of the script with `chmod +x ./wazuh-install.sh`, and then I entered a root bash (one that exits on error) environment with `sudo bash -e` to execute the installer with `-a -i` flags to install the whole suite and ignore any hardware requirements. After it finished executing I kept note of the provided login and the installation was done.
## Part 2: Agent installation
Same with the server installation, installation of agents were simple enough, as all they required was adding a new agent in the dashboard, specifying the distribution & architecture of the agent, and installing the provided package and enabling any system services that it provides. In the case of adding it to web01, it gave me the following commands: 
```
sudo WAZUH_MANAGER='172.16.50.3' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```
## Part 2.1: Looking at installed Agent structure 
To look at the installed structure of the agent, I ended up grabbing the .rpm file that the commands above provided, converting it to a tarball, and looking at the structure of the files that it would install:
```
wget https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm
rpm2archive wazuh-agent-4.3.11-1.x86_64.rpm
tar xpf wazuh-agent-4.3.11-1.x86_64.rpm.tgz
```
Looking at what files it gives out, it installs one file in /etc/ and one in /usr, with the former being a basic `init.d` script (in /etc/rc.d/init.d/wazuh-agent) likely for older centos systems that rely on SYSV as its init system, and then the latter is a systemd unit file (located at usr/lib/systemd/system/wazuh-agent.service) which functions pretty much the same as the init.d script.

As for the majority of the files installed, they all reside under `/var/ossec/`. within these installed files, it looks to contain mainly the package files which are ran post-installation which likely install further files as agent is ran, some rudimentary libaries (libdbsync,librysnc,libsyscollector,libsysinfo,and libwazuh{ext,shared}). After that, it has some separate binaries for either standard use (under active-response/ afaik), and an agentless mode under agentless/. 
