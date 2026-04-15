# Zeek Lab

**NETPLAN:**

network:
  version: 2
  ethernets:
    ens18:
      addresses:
        - 172.16.200.13/28
      nameservers:
        addresses:
          - 172.16.200.11
    ens19:
      addresses:
        - 172.16.50.6/29
      gateway4: 172.16.50.2

sudo chmod 600 /etc/netplan/00-installer-config.yaml

sudo netplan apply

**TEMP ACCESS FOR ZEEK**

set firewall ipv4 name DMZ-to-WAN rule 50 action accept

set firewall ipv4 name DMZ-to-WAN rule 50 description "temp internet for zeek"

set firewall ipv4 name DMZ-to-WAN rule 50 source address 172.16.50.6

**NTP FOR DMZ HOSTS**

set firewall ipv4 name DMZ-to-WAN rule 60 action accept

set firewall ipv4 name DMZ-to-WAN rule 60 description "NTP for DMZ"

set firewall ipv4 name DMZ-to-WAN rule 60 protocol udp

set firewall ipv4 name DMZ-to-WAN rule 60 destination port 123

**RDP NAT**

set nat destination rule 30 description "RDP->WKS1"

set nat destination rule 30 destination port 3389

set nat destination rule 30 inbound-interface name eth0

set nat destination rule 30 protocol tcp

set nat destination rule 30 translation address 172.16.150.100

set nat destination rule 30 translation port 3389

**RDP**

set firewall ipv4 name WAN-to-LAN rule 30 action accept

set firewall ipv4 name WAN-to-LAN rule 30 description "RDP to WKS1"

set firewall ipv4 name WAN-to-LAN rule 30 protocol tcp

set firewall ipv4 name WAN-to-LAN rule 30 destination port 3389

**DNS ENTRY(mgmt02)**

Add-DnsServerResourceRecordA -Name "zeek-andrewt" -ZoneName "andrewt.local" -IPv4Address "172.16.200.13"


**Zeek Installation**

echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list

curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/zeek.gpg > /dev/null

sudo apt update

sudo apt install zeek

**Zeek Configuration**

#SEC350
[logger]
type=logger
host=zeek-andrewt

[manager]
type=manager
host=zeek-andrewt

[proxy-1]
type=proxy
host=zeek-andrewt

[worker-1]
type=worker
host=zeek-andrewt
interface=ens18

[worker-2]
type=worker
host=zeek-andrewt
interface=ens19

**Networks.cfg**
#SEC350 NETWORKS
172.16.50.0/29 SEC350-DMZ
172.16.200.0/28 SEC350-MGMT

**JSON LOGGING**

echo ;@load policy/tuning/json-logs.zeek' | sudo tee -a /opt/zeek/share/zeek/site/local.zeek

**ROOT PATH**
sudo su
echo 'export PATH=$PATH:/opt/zeek/bin' >> /root/.profile
source /root/.profile

**Deploy Zeek**

seekctl

deploy

status

# LOG CAPTURING

**Start the capture**

timeout 60 tcpdump -i eth0 -w /tmp/dns_capture.pcap port 53

**SCP to Zeek**

scp /tmp/dns_capture.pcap andrewt@172.16.50.6:/home/andrewt/dns_capture.pcap

**Process on Zeek**

/opt/zeek/bin/zeek -C -r /home/andrewt/dns_capture.pcap policy/tuning/json-logs.zeek
cat dns.log | grep google.com

**Traveler Capture**

timeout 120 tcpdump -i eth0 -w /tmp/traveler_capture.pcap

scp /tmp/traveler_capture.pcap andrewt@172.16.50.6:/home/andrewt/traveler_capture.pcap
rm -f *.log
/opt/zeek/bin/zeek -C -r /home/andrewt/traveler_capture.pcap policy/tuning/json-logs.zeek
cat http.log | grep 10.0.17
cat ssh.log | grep 10.0.17
cat rdp.log | grep 10.0.17


