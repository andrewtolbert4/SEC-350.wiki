### FIREWALL ###

**Creating Zones**

set firewall zone WAN

set firewall zone DMZ

set firewall zone LAN

set firewall zone MGMT

set firewall zone WAN member interface eth0

set firewall zone DMZ member interface eth1

set firewall zone LAN member interface eth2


**Creating Drop Rules**

set firewall ipv4 name WAN-to-DMZ default-action drop

set firewall ipv4 name DMZ-to-WAN default-action drop

set firewall ipv4 name LAN-to-DMZ default-action drop

set firewall ipv4 name WAN-to-LAN default-action drop

set firewall ipv4 name LAN-to-WAN default-action drop

set firewall ipv4 name DMZ-to-LAN default-action drop

set firewall ipv4 name <> default-log


**Assigning Firewalls to Zones**

Set firewall zone <> from <> firewall name <Ruleset>

set firewall zone WAN from DMZ firewall name DMZ-to-WAN

set firewall zone DMZ from WAN firewall name WAN-to-DMZ
 
set firewall zone DMZ from LAN firewall name DMZ-to-LAN

set firewall zone LAN from DMZ firewall name DMZ-to-LAN

**Allowing HTTP to Web01**

set firewall ipv4 name WAN-to-DMZ rule 10 action accept

set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp

set firewall ipv4 name WAN-to-DMZ rule 10 destination address <ip>

set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80


**Allowing traffic back out**

set firewall ipv4 name DMZ-to-WAN rule 1 action accept 

set firewall ipv4 name DMZ-to-WAN rule 1 protocol all

set firewall ipv4 name DMZ-to-WAN rule 1 state established enable

set firewall ipv4 name LAN-to-DMZ rule 1 action accept

set firewall ipv4 name LAN-to-DMZ rule 1 state established enable


**Allowing Wazuh Agent Traffic**

set firewall ipv4 name DMZ-to-LAN rule 10 action accept

set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp

set firewall ipv4 name DMZ-to-LAN rule 10 destination address <ip>

set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1514-1515

set firewall ipv4 name LAN-to-DMZ rule 1 action accept

set firewall ipv4 name LAN-to-DMZ rule 1 state established enable

**Allowing Outbound LAN-WAN**

set firewall ipv4 name LAN-to-WAN rule 1 action accept

set firewall zone WAN from LAN firewall name LAN-to-WAN

set firewall ipv4 name WAN-to-LAN rule 1 action accept

set firewall ipv4 name WAN-to-LAN rule 1 state established enable

## MGMT FW ##

set firewall ipv4 name LAN-to-MGMT rule 10 action accept

set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp

set firewall ipv4 name LAN-to-MGMT rule 10 destination address <ip>

set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1514-1515

set firewall ipv4 name LAN-to-MGMT rule 20 action accept

set firewall ipv4 name LAN-to-MGMT rule 20 protocol tcp

set firewall ipv4 name LAN-to-MGMT rule 20 destination port 443

set firewall ipv4 name LAN-to-MGMT rule 30 action accept

set firewall ipv4 name LAN-to-MGMT rule 30 protocol tcp

set firewall ipv4 name LAN-to-MGMT rule 30 destination port 22

set firewall ipv4 name LAN-to-MGMT rule 1 state established enable

set firewall ipv4 name MGMT-to-LAN rule 1 action accept

set firewall ipv4 name MGMT-to-LAN rule 1 protocol all

set firewall ipv4 name MGMT-to-LAN rule 1 state established enable

## USEFUL COMMANDS ##

show firewall

show firewall ipv4 name <>

show firewall zone-policy

tail -f /var/log/messages | grep <zone>

cat /var/log/messages | grep 1514

cat /var/log/messages | grep 1515


**Updating VYOS**

sudo apt update

sudo apt upgrade


**Configuring RIP**

set protocols rip interface eth0

set protocols rip interface eth1

set protocols rip interface eth2

set protocols rip network <ip>

**Exporting Configuration**

show configuration > fw01-config.txt

show configuration > fw01-mgmt-config.txt 