# Windows Logging Lab

**Firewall Changes(EDGE and FW-MGMT)**

set firewall group port-group AD_TCP_PORTS port 53

set firewall group port-group AD_TCP_PORTS port 88

set firewall group port-group AD_TCP_PORTS port 135

set firewall group port-group AD_TCP_PORTS port 139

set firewall group port-group AD_TCP_PORTS port 389

set firewall group port-group AD_TCP_PORTS port 445

set firewall group port-group AD_TCP_PORTS port 464

set firewall group port-group AD_TCP_PORTS port 636

set firewall group port-group AD_TCP_PORTS port 3268

set firewall group port-group AD_TCP_PORTS port 3269

set firewall group port-group AD_TCP_PORTS port 49152-65535

set firewall group port-group AD_UDP_PORTS port 53

set firewall group port-group AD_UDP_PORTS port 88

set firewall group port-group AD_UDP_PORTS port 123

set firewall group port-group AD_UDP_PORTS port 389

set firewall group port-group AD_UDP_PORTS port 464

**Firewall Changes(Edge)**

set firewall ipv4 name LAN-to-MGMT rule 100 action accept

set firewall ipv4 name LAN-to-MGMT rule 100 description "AD TCP ports"

set firewall ipv4 name LAN-to-MGMT rule 100 protocol tcp

set firewall ipv4 name LAN-to-MGMT rule 100 destination group port-group AD_TCP_PORTS

set firewall ipv4 name LAN-to-MGMT rule 101 action accept

set firewall ipv4 name LAN-to-MGMT rule 101 description "AD UDP ports"

set firewall ipv4 name LAN-to-MGMT rule 101 protocol udp

set firewall ipv4 name LAN-to-MGMT rule 101 destination group port-group 
AD_UDP_PORTS

**Firewall Changes(FW-MGMT)**

set firewall ipv4 name LAN-to-MGMT rule 50 action accept

set firewall ipv4 name LAN-to-MGMT rule 50 description "AD TCP ports"

set firewall ipv4 name LAN-to-MGMT rule 50 protocol tcp

set firewall ipv4 name LAN-to-MGMT rule 50 destination address 172.16.200.11

set firewall ipv4 name LAN-to-MGMT rule 50 destination group port-group AD_TCP_PORTS

set firewall ipv4 name LAN-to-MGMT rule 60 action accept

set firewall ipv4 name LAN-to-MGMT rule 60 description "AD UDP ports"

set firewall ipv4 name LAN-to-MGMT rule 60 protocol udp

set firewall ipv4 name LAN-to-MGMT rule 60 destination address 172.16.200.11

set firewall ipv4 name LAN-to-MGMT rule 60 destination group port-group AD_UDP_PORTS

**Changing the DHCP Server DNS Address**

In /etc/dhcp/dhcpd.conf (isc-dhcp-server)

option domain-name-servers 172.16.200.11;

sudo systemctl restart isc-dhcp-server

Back on wks01

ipconfig /release

ipconfig /renew

**Domain Join Command**

Add-Computer -DomainName andrewt.local -Credential andrewt\andrewt -Restart

**Installing the Wazuh Agent** 

My solution was to download the MSI to the routers and then share them on an HTTP site that could be accessed.

curl -L -o /tmp/wazuh-agent.msi https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi

python3 -m http.server 8080 --directory /tmp

set firewall ipv4 name LAN-to-MGMT rule 75 action accept

set firewall ipv4 name LAN-to-MGMT rule 75 description "temp HTTP for wazuh agent"

set firewall ipv4 name LAN-to-MGMT rule 75 protocol tcp

set firewall ipv4 name LAN-to-MGMT rule 75 destination address 172.16.200.10

set firewall ipv4 name LAN-to-MGMT rule 75 destination port 8080

Then on MGMT02 or WKS01 

http://172.16.200.2:8080/wazuh-agent.msi 

Download the agent and configure it for the Wazuh IP.

NET START WazuhSvc
