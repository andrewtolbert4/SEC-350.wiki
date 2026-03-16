set firewall ipv4 name LAN-to-MGMT default-action 'drop'

set firewall ipv4 name LAN-to-MGMT default-log

set firewall ipv4 name LAN-to-MGMT rule 1 action 'accept'

set firewall ipv4 name LAN-to-MGMT rule 1 state 'established'

set firewall ipv4 name LAN-to-MGMT rule 1 state 'related'

set firewall ipv4 name LAN-to-MGMT rule 10 action 'accept'

set firewall ipv4 name LAN-to-MGMT rule 10 description 'LAN to MGMT'

set firewall ipv4 name LAN-to-MGMT rule 10 destination address '172.16.200.10'

set firewall ipv4 name LAN-to-MGMT rule 10 destination port '1514-1515'

set firewall ipv4 name LAN-to-MGMT rule 10 protocol 'tcp'

set firewall ipv4 name LAN-to-MGMT rule 20 action 'accept'

set firewall ipv4 name LAN-to-MGMT rule 20 description 'allow HTTPS from mgmt01 to wazuh'

set firewall ipv4 name LAN-to-MGMT rule 20 destination address '172.16.200.10'

set firewall ipv4 name LAN-to-MGMT rule 20 destination port '443'

set firewall ipv4 name LAN-to-MGMT rule 20 protocol 'tcp'

set firewall ipv4 name LAN-to-MGMT rule 20 source address '172.16.150.10'

set firewall ipv4 name LAN-to-MGMT rule 30 action 'accept'

set firewall ipv4 name LAN-to-MGMT rule 30 description 'SSH from MGMT to wazuh'

set firewall ipv4 name LAN-to-MGMT rule 30 destination address '172.16.200.10'

set firewall ipv4 name LAN-to-MGMT rule 30 destination port '22'

set firewall ipv4 name LAN-to-MGMT rule 30 protocol 'tcp'

set firewall ipv4 name LAN-to-MGMT rule 30 source address '172.16.150.10'

set firewall ipv4 name MGMT-to-LAN default-action 'drop'

set firewall ipv4 name MGMT-to-LAN default-log

set firewall ipv4 name MGMT-to-LAN rule 1 action 'accept'

set firewall ipv4 name MGMT-to-LAN rule 1 state 'established'

set firewall ipv4 name MGMT-to-LAN rule 1 state 'related'

set firewall ipv4 name MGMT-to-LAN rule 10 action 'accept'

set firewall ipv4 name MGMT-to-LAN rule 10 description 'allow MGMT to LAN'

set firewall ipv4 name MGMT-to-LAN rule 10 destination address '172.16.150.0/24'

set firewall ipv4 name MGMT-to-LAN rule 20 action 'accept'

set firewall ipv4 name MGMT-to-LAN rule 20 description 'allow MGMT to DMZ'

set firewall ipv4 name MGMT-to-LAN rule 20 destination address '172.16.50.0/29'

set firewall zone LAN from MGMT firewall name 'MGMT-to-LAN'

set firewall zone LAN member interface 'eth0'

set firewall zone MGMT from LAN firewall name 'LAN-to-MGMT'

set firewall zone MGMT member interface 'eth1'

set interfaces ethernet eth0 address '172.16.150.3/24'

set interfaces ethernet eth0 description 'SEC350-LAN'

set interfaces ethernet eth1 address '172.16.200.2/28'

set interfaces ethernet eth1 description 'SEC350-MGMT'

set nat source rule 100 description 'MGMT to LAN'

set nat source rule 100 outbound-interface name 'eth0'

set nat source rule 100 source address '172.16.200.0/28'

set nat source rule 100 translation address 'masquerade'

set protocols rip interface eth0

set protocols rip network '172.16.200.0/28'

set protocols static route 0.0.0.0/0 next-hop 172.16.150.2

set service dns forwarding allow-from '172.16.200.0/28'

set service dns forwarding listen-address '172.16.200.2'

set system host-name 'fw-mgmt-andrewt'

set system name-server '172.16.150.2'