**Commands to know**

Configure-Very important to know as needed to do any configuration.

(Commit + Save) Important to ensure settings are committed.

set system host-name fw01-andrewt


set interfaces ethernet eth0 description SEC350-WAN

set interfaces ethernet eth1 description ANDREWT-DMZ

set interfaces ethernet eth2 description ANDREWT-LAN


set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set system name-server 10.0.17.2


set nat source rule 10 description "NAT FROM DMZ to WAN"

set nat source rule 10 outbound-interface name eth0

set nat source rule 10 source address 172.16.50.0/29

set nat source rule 10 translation address masquerade 


set service dns forwarding listen-address 172.16.50.2

set service dns forwarding allow-from 172.16.50.0/0

set service dns forwarding system


show interfaces - Important to check and see if your commands were successful

show nat source rule 10

ping -c1 google.com - Important to use to check for connection