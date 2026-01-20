**Important Commands**

passwd

sudo useradd -m andrewt

sudo passwd andrewt

sudo usermod -aG wheel andrewt

su andrewt


sudo hostnamectl set-hostname web01-andrewt

sudo nmtui

ip a

if config


sudo dnf install net-tools -y

sudo dnf install httpd -y

sudo dnf install firewalld -y

sudo dnf install rsyslog -y

sudo dnf install nano -y

sudo systemctl enable httpd/rsyslog

sudo systemctl start httpd/rsyslog

sudo systemctl status httpd/rsyslog

sudo systemctl restart httpd/rsyslog

sudo systemctl enable/start firewalld

sudo firewall-cmd --permanent --add-service=http/https

sudo firewall-cmd --permanent --add-port=514/udp or tcp

sudo firewall-cmd --reload

sudo firewall-cmd --list-all

sudo nano /etc/rsyslog.conf

ss -tupan | grep 514

sudo tail -f /var/log/messages

sudo nano /etc/rsyslog.d/sec350.conf

logger -t test TESTFROMWEB01TOLOG01

**TESTING**

ping -c1 8.8.8.8

ping -c1 google.com

ping -c1 172.16.50.2

ssh andrewt@172.16.50.3

**WITHIN /etc/rsyslog.conf (log01) **

Uncomment - module(load ="imudp")
input(type="imudp" port"514")

module(load ="imtcp")
input(type="imtcp" port"514")

**WITHIN /etc/rsyslog.d/sec350.conf (web 01) **

user.notice @172.16.50.5

