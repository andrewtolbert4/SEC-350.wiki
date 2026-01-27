**Xubuntu Commands**

sudo nano /etc/rsyslog.conf

Find:

Comment Out: $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

or $FileDefaultTemplate RSYSLOG_TraditionalFileFormat

sudo systemctl restart rsyslog

**Rocky Linux**

sudo nano /etc/rsyslog.conf

Find:

Comment Out: $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat

or $FileDefaultTemplate RSYSLOG_TraditionalFileFormat

sudo systemctl restart rsyslog

**Did it Work?**

logger "test"
sudo tail -n 5 /var/log/messages
