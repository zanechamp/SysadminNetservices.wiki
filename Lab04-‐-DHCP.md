The first step in configuring my DHCP server is installing the DHCP server on the machine. I had an issue because the lab was showing the library name to be 'dhcp' but after some research I figured out that I needed dhcp-server:
 sudo yum -y install dhcp-server

Afterwards I configured the config file at /etc/dhcp/dhcpd.conf to statically assign the net details: net id, subnet, router IP, domain name, domain server IP, and the range of IPs that can be assigned.

Once configured I started the dhcp server and enabled it to run on start:
 systemctl start dhcpd
 systemctl enable dhcpd

Then I had to add an exception to the firewall using firewall-cmd:
 firewall-cmd --add-service=dhcp --permanent
 firewall-cmd --reload
then check the service is now listed:
 firewall-cmd --list-all

Finally I went to my windows machine and changed it's IP and DNS IP from static to automatic.

As a deliverable I was supposed to examine the logs showing the DORA(Discover, Offer, Request, ACK) process. The directory /var/log/messages wasn't found so I found them with
 journalctl -u dhcpd


