### LAB 6-1 ### 

**Removing Static Route**

sudo ip route del <ip>

ip route show

**NAT Port Forwarding**

set nat destination rule 10 description 'HTTP->WEB01'

set nat destination rule 10 destination port 80

set nat destination rule 10 inbound-interface name eth0

set nat destination rule 10 protocol tcp

set nat destination rule 10 translation address 172.16.50.3

set nat destination rule 10 translation port 80

commit

**JumpBox Setup**

nano /etc/netplan/00-installer-config.yaml

sudo chmod 600 /etc/netplan/00-installer-config.yaml

sudo netplan apply

**Allowing ssh**

set firewall ipv4 name LAN-to-DMZ rule 20 action accept

set firewall ipv4 name LAN-to-DMZ rule 20 description 'Allow SSH from LAN to DMZ'

set firewall ipv4 name LAN-to-DMZ rule 20 destination port 22

set firewall ipv4 name LAN-to-DMZ rule 20 protocol tcp

set service ssh listen-address 172.16.150.2

commit

**ssh key gen**

mkdir ~/keys

cd ~/keys

ssh-keygen -t rsa -b 4096 -C "jump-box-access" -f ~/keys/jump-andrewt

Follow prompts

**Passwordless user on Jump**

sudo adduser --disabled-password --gecos "" andrewt-jump

sudo mkdir -p /home/andrewt-jump/.ssh

sudo touch /home/andrewt-jump/.ssh/authorized_keys

sudo chown -R andrewt-jump:andrewt-jump /home/andrewt-jump/.ssh

sudo chmod 700 /home/andrewt-jump/.ssh

sudo chmod 600 /home/andrewt-jump/.ssh/authorized_keys

# From rw01 → fw01 (temporarily allow SSH on all interfaces if needed)
scp ~/keys/jump-andrewt.pub vyos@10.0.17.132:~/

# From fw01 → jump
scp ~/jump-andrewt.pub champuser@172.16.50.4:~/

# On jump, append key to authorized_keys (use tee to avoid permission issues)
cat ~/jump-andrewt.pub | sudo tee -a /home/andrewt-jump/.ssh/authorized_keys

# Fix ownership
sudo chown andrewt-jump:andrewt-jump /home/andrewt-jump/.ssh/authorized_keys

**Port Forward TCP/22 to Jump**

set nat destination rule 20 description 'SSH->JUMP'

set nat destination rule 20 destination port 22

set nat destination rule 20 inbound-interface name eth0

set nat destination rule 20 protocol tcp

set nat destination rule 20 translation address 172.16.50.4

set nat destination rule 20 translation port 22

ALLOWING FROM WAN TO DMZ

set firewall ipv4 name WAN-to-DMZ rule 20 action accept

set firewall ipv4 name WAN-to-DMZ rule 20 description 'Allow SSH from WAN to JUMP'

set firewall ipv4 name WAN-to-DMZ rule 20 destination address 172.16.50.4

set firewall ipv4 name WAN-to-DMZ rule 20 destination port 22

set firewall ipv4 name WAN-to-DMZ rule 20 protocol tcp

**Wazuh Agent on Jump**

# On mgmt01: download the Wazuh agent .deb package
wget https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.x.x-1_amd64.deb

# SCP from mgmt01 to jump
scp wazuh-agent_*.deb andrewt@172.16.50.4:~/

# On jump: install the agent
sudo WAZUH_MANAGER='172.16.200.10' dpkg -i wazuh-agent_*.deb

# Start and enable
sudo systemctl daemon-reload

sudo systemctl enable wazuh-agent

sudo systemctl start wazuh-agent
