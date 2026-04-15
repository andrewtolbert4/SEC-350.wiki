# EDGE FW CONFIGURATIONS

**Interfaces**

set interfaces ethernet eth0 address '10.0.17.132/24'
set interfaces ethernet eth0 description 'SEC350-WAN'
set interfaces ethernet eth0 hw-id 'bc:24:11:62:e9:9d'

set interfaces ethernet eth1 address '172.16.50.2/29'
set interfaces ethernet eth1 description 'andrewt-DMZ'
set interfaces ethernet eth1 hw-id 'bc:24:11:36:d7:f9'

set interfaces ethernet eth2 address '172.16.150.2/24'
set interfaces ethernet eth2 hw-id 'bc:24:11:e3:69:7b'

set interfaces loopback lo


**TCP**

set firewall group port-group AD_TCP_PORTS port '53'
set firewall group port-group AD_TCP_PORTS port '88'
set firewall group port-group AD_TCP_PORTS port '135'
set firewall group port-group AD_TCP_PORTS port '139'
set firewall group port-group AD_TCP_PORTS port '389'
set firewall group port-group AD_TCP_PORTS port '445'
set firewall group port-group AD_TCP_PORTS port '464'
set firewall group port-group AD_TCP_PORTS port '636'
set firewall group port-group AD_TCP_PORTS port '3268'
set firewall group port-group AD_TCP_PORTS port '3269'
set firewall group port-group AD_TCP_PORTS port '49152-65535'

**UDP**

set firewall group port-group AD_UDP_PORTS port '53'
set firewall group port-group AD_UDP_PORTS port '88'
set firewall group port-group AD_UDP_PORTS port '123'
set firewall group port-group AD_UDP_PORTS port '389'
set firewall group port-group AD_UDP_PORTS port '464'

**DMZ -> LAN**

set firewall ipv4 name DMZ-to-LAN default-action 'drop'
set firewall ipv4 name DMZ-to-LAN default-log

set firewall ipv4 name DMZ-to-LAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 1 description 'Allow established and related'
set firewall ipv4 name DMZ-to-LAN rule 1 state 'established'
set firewall ipv4 name DMZ-to-LAN rule 1 state 'related'

set firewall ipv4 name DMZ-to-LAN rule 10 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 10 description 'Allow Wazuh agent traffic'
set firewall ipv4 name DMZ-to-LAN rule 10 destination address '172.16.200.10'
set firewall ipv4 name DMZ-to-LAN rule 10 destination port '1514-1515'
set firewall ipv4 name DMZ-to-LAN rule 10 protocol 'tcp'

set firewall ipv4 name DMZ-to-LAN rule 20 action 'accept'
set firewall ipv4 name DMZ-to-LAN rule 20 destination address '172.16.200.11'
set firewall ipv4 name DMZ-to-LAN rule 20 destination port '3389'
set firewall ipv4 name DMZ-to-LAN rule 20 protocol 'tcp'

**DMZ -> WAN**

set firewall ipv4 name DMZ-to-WAN rule 1 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 1 description 'Allow established and related'
set firewall ipv4 name DMZ-to-WAN rule 1 state 'established'
set firewall ipv4 name DMZ-to-WAN rule 1 state 'related'

set firewall ipv4 name DMZ-to-WAN rule 10 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 10 description 'Allow ICMP from NGINX'
set firewall ipv4 name DMZ-to-WAN rule 10 protocol 'icmp'
set firewall ipv4 name DMZ-to-WAN rule 10 source address '172.16.50.3'

set firewall ipv4 name DMZ-to-WAN rule 50 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 50 description 'Temp internet for Zeek'
set firewall ipv4 name DMZ-to-WAN rule 50 source address '172.16.50.6'

set firewall ipv4 name DMZ-to-WAN rule 60 action 'accept'
set firewall ipv4 name DMZ-to-WAN rule 60 description 'NTP for DMZ'
set firewall ipv4 name DMZ-to-WAN rule 60 destination port '123'
set firewall ipv4 name DMZ-to-WAN rule 60 protocol 'udp'


**LAN -> DMZ**

set firewall ipv4 name LAN-to-DMZ default-action 'drop'
set firewall ipv4 name LAN-to-DMZ default-log

set firewall ipv4 name LAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 1 description 'Allow established and related'
set firewall ipv4 name LAN-to-DMZ rule 1 state 'established'
set firewall ipv4 name LAN-to-DMZ rule 1 state 'related'

set firewall ipv4 name LAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 10 description 'Allow HTTP to nginx'
set firewall ipv4 name LAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name LAN-to-DMZ rule 10 destination port '80'
set firewall ipv4 name LAN-to-DMZ rule 10 protocol 'tcp'

set firewall ipv4 name LAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name LAN-to-DMZ rule 20 description 'Allow SSH to DMZ from mgmt01'
set firewall ipv4 name LAN-to-DMZ rule 20 destination address '172.16.50.0/29'
set firewall ipv4 name LAN-to-DMZ rule 20 destination port '22'
set firewall ipv4 name LAN-to-DMZ rule 20 protocol 'tcp'
set firewall ipv4 name LAN-to-DMZ rule 20 source address '172.16.150.10'

**LAN -> MGMT**

set firewall ipv4 name LAN-to-MGMT rule 100 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 100 destination group port-group 'AD_TCP_PORTS'
set firewall ipv4 name LAN-to-MGMT rule 100 protocol 'tcp'

set firewall ipv4 name LAN-to-MGMT rule 101 action 'accept'
set firewall ipv4 name LAN-to-MGMT rule 101 destination group port-group 'AD_UDP_PORTS'
set firewall ipv4 name LAN-to-MGMT rule 101 protocol 'udp'


**LAN -> WAN**

set firewall ipv4 name LAN-to-WAN default-action 'accept'
set firewall ipv4 name LAN-to-WAN default-log

**WAN -> DMZ**

set firewall ipv4 name WAN-to-DMZ default-action 'drop'
set firewall ipv4 name WAN-to-DMZ default-log

set firewall ipv4 name WAN-to-DMZ rule 1 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 1 description 'Allow established and related'
set firewall ipv4 name WAN-to-DMZ rule 1 state 'established'
set firewall ipv4 name WAN-to-DMZ rule 1 state 'related'

set firewall ipv4 name WAN-to-DMZ rule 10 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 10 description 'Allow HTTP to NGINX'
set firewall ipv4 name WAN-to-DMZ rule 10 destination address '172.16.50.3'
set firewall ipv4 name WAN-to-DMZ rule 10 destination port '80'
set firewall ipv4 name WAN-to-DMZ rule 10 protocol 'tcp'

set firewall ipv4 name WAN-to-DMZ rule 20 action 'accept'
set firewall ipv4 name WAN-to-DMZ rule 20 description 'Allow SSH to Jump'
set firewall ipv4 name WAN-to-DMZ rule 20 destination address '172.16.50.4'
set firewall ipv4 name WAN-to-DMZ rule 20 destination port '22'
set firewall ipv4 name WAN-to-DMZ rule 20 protocol 'tcp'

**WAN -> LAN**

set firewall ipv4 name WAN-to-LAN default-action 'drop'
set firewall ipv4 name WAN-to-LAN default-log

set firewall ipv4 name WAN-to-LAN rule 1 action 'accept'
set firewall ipv4 name WAN-to-LAN rule 1 description 'Allow established and related'
set firewall ipv4 name WAN-to-LAN rule 1 state 'established'
set firewall ipv4 name WAN-to-LAN rule 1 state 'related'

set firewall ipv4 name WAN-to-LAN rule 10 action 'accept'
set firewall ipv4 name WAN-to-LAN rule 10 description 'Allow Wazuh agent traffic'
set firewall ipv4 name WAN-to-LAN rule 10 destination address '172.16.200.10'
set firewall ipv4 name WAN-to-LAN rule 10 destination port '1514-1515'
set firewall ipv4 name WAN-to-LAN rule 10 protocol 'tcp'

set firewall ipv4 name WAN-to-LAN rule 30 action 'accept'
set firewall ipv4 name WAN-to-LAN rule 30 description 'RDP to WKS01'
set firewall ipv4 name WAN-to-LAN rule 30 destination port '3389'
set firewall ipv4 name WAN-to-LAN rule 30 protocol 'tcp'

**ZONES**

set firewall zone DMZ default-action 'drop'
set firewall zone DMZ from LAN firewall name 'LAN-to-DMZ'
set firewall zone DMZ from WAN firewall name 'WAN-to-DMZ'
set firewall zone DMZ member interface 'eth1'

set firewall zone LAN default-action 'drop'
set firewall zone LAN from DMZ firewall name 'DMZ-to-LAN'
set firewall zone LAN from WAN firewall name 'WAN-to-LAN'
set firewall zone LAN member interface 'eth2'

set firewall zone WAN default-action 'drop'
set firewall zone WAN from DMZ firewall name 'DMZ-to-WAN'
set firewall zone WAN from LAN firewall name 'LAN-to-WAN'
set firewall zone WAN member interface 'eth0'

**NAT RULES**

set nat destination rule 10 description 'HTTP->NGINX01'
set nat destination rule 10 destination port '80'
set nat destination rule 10 inbound-interface name 'eth0'
set nat destination rule 10 protocol 'tcp'
set nat destination rule 10 translation address '172.16.50.3'
set nat destination rule 10 translation port '80'

set nat destination rule 20 description 'SSH->JUMP'
set nat destination rule 20 destination port '22'
set nat destination rule 20 inbound-interface name 'eth0'
set nat destination rule 20 protocol 'tcp'
set nat destination rule 20 translation address '172.16.50.4'
set nat destination rule 20 translation port '22'

set nat destination rule 30 description 'RDP->WKS1'
set nat destination rule 30 destination port '3389'
set nat destination rule 30 inbound-interface name 'eth0'
set nat destination rule 30 protocol 'tcp'
set nat destination rule 30 translation address '172.16.150.100'
set nat destination rule 30 translation port '3389'

set nat source rule 10 description 'NAT FROM DMZ to WAN'
set nat source rule 10 outbound-interface name 'eth0'
set nat source rule 10 source address '172.16.50.0/29'
set nat source rule 10 translation address 'masquerade'

set nat source rule 20 description 'NAT FROM LAN to WAN'
set nat source rule 20 outbound-interface name 'eth0'
set nat source rule 20 source address '172.16.150.0/29'
set nat source rule 20 translation address 'masquerade'

set nat source rule 30 description 'NAT FROM MGMT to WAN'
set nat source rule 30 outbound-interface name 'eth0'
set nat source rule 30 source address '172.16.200.0/28'
set nat source rule 30 translation address 'masquerade'

**Routing**

set protocols rip interface eth2
set protocols rip network '172.16.50.0/29'

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set protocols static route 172.16.200.0/24 next-hop 172.16.150.1

**DHCP**

set service dhcp-relay interface 'eth2'
set service dhcp-relay server '172.16.150.5'

**DNS FORWARDING**

set service dns forwarding allow-from '172.16.50.0/29'
set service dns forwarding allow-from '172.16.150.0/24'
set service dns forwarding allow-from '172.16.200.0/28'
set service dns forwarding listen-address '172.16.50.2'
set service dns forwarding listen-address '172.16.150.2'
set service dns forwarding system

**NTP**

set service ntp allow-client address '127.0.0.0/8'
set service ntp allow-client address '169.254.0.0/16'
set service ntp allow-client address '10.0.0.0/8'
set service ntp allow-client address '172.16.0.0/12'
set service ntp allow-client address '192.168.0.0/16'
set service ntp allow-client address '::1/128'
set service ntp allow-client address 'fe80::/10'
set service ntp allow-client address 'fc00::/7'
set service ntp server time1.vyos.net
set service ntp server time2.vyos.net
set service ntp server time3.vyos.net

**SYSTEM CONFIG**

set service ssh port '22'
set system config-management commit-revisions '100'
set system console device ttyS0 speed '115200'
set system host-name 'edge01-Andrewt'

set system login operator-group default command-policy allow '*'
set system login user deployer authentication encrypted-password '<hash>'
set system login user deployer full-name 'deployer'
set system login user newuser full-name 'deployer'
set system login user newuser disable
set system login user vyos authentication encrypted-password '<hash>'
set system login user vyos authentication plaintext-password ''

set system name-server '10.0.17.2'
set system option reboot-on-upgrade-failure '5'

set system syslog local facility all level 'info'
set system syslog local facility local7 level 'debug'
