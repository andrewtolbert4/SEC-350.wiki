### WAZUH NOTES ###

**Server Installation**

curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i

Once installed, you will receive a random password correlated to admin... This will be important to keep note of

This will come with Wazuh Manager, Wazuh Indexer, Wazuh Dashboard and Filebeat.

**Agent Installation and Creation**

Create the agent group under Wazuh called linux on the Wazuh dashboard

Employ the new agent with:

OS: RedHat/CentOS

Version: Cent)S 6 or Higher

Architecture: x86_64

Manager Address: 172.16.200.10

Group: Linux

INSTALL PREREQUSITES:

ON web01

sudo dnf install chkconfig -y

sudo systemctl daemon-reload

sudo systemctl enable wazuh-agent

sudo systemctl start wazuh-agent

Ensure to change the MANAGER_IP under sudo nano /var/ossec/etc/ossec.conf to the correct IP Address.

The agent files are stored in /var/ossec/ on web01 and have key files including:

/var/ossec/etc/ossec.conf

/var/log/audit/audit.log

/var/ossec/logs/ossec.log

/var/ossec/etc/client.keys

You can also find error logs, access logs, and messages.


Ran into some issues with Wazuh, but eventually got it working with the use of wazuh-passwords-tool-sh.