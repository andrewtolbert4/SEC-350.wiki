**Vyos New Password**

configure

set system login user vyos authentication plaintext-password NEWPASSWORD

commit

save

**SSH Key-Based Authentication**

ssh-keygen

ssh-copy-id andrewt@()

ssh andrew@()

**Logging authpriv messages on Linux**

sudo nano /etc/rsyslog.conf

add  authpriv.* @172.16.50.3:514

sudo systemctl restart rsyslog

**RSYSLOG drop-in file**

sudo nano /etc/rsyslog.d/03-sec350.conf

Automatically creates folders for each host

Separates logs by facility

sudo systemctl restart rsyslog

**Forwarding Events from VyOS**

configure

set system syslog host 172.16.50.3 facility authpriv level notice

commit

save

exit

**Reflections**

Had some major difficulties with a few sections. 

First ran into problems setting up the remote desktop. Right when I tried to set it up, it worked. Then I decided to reboot... bad idea. Following the reboot, I could not get anything going. I was able to see that it was active, but could not access it on the mgmt machine or my personal machine. I was able to see it blink in and out of being on and offline, but after about two hours, I gave in and decided to complete the rest of the lab through the terminal using ssh. 

Then I ran into some issues with the logs, and truthfully, I'm not sure what my problem was. They just weren't coming up. I then looked again using the full absolute path, and they came up. I'm not sure what directory I was looking in, but it was the wrong one. 

Another issue I ran into was at the beginning when it came to commenting out certain text. I was looking for text that read $ActionFIleDefaultTemplate... but in reality some of them were $FileDefaultTemplate. Similar, but stumped for a little bit.

Overall put my brain to work but learned something, so that's always good.