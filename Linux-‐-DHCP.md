First step in RockOS is setting up IPv4. I checked there was no IP address configured with >ifconfig and looking for any ipv4 address.

Using the >nmtui tool I switched the IPv4 interface to manual and then entered my ip, gateway, domain, and dns.

Afterwards, I setup a local account with elevated privileges:
 >useradd zane
 >passwd zane
 >usermod -aG wheel zane
The 'wheel' group is the same as the 'sudo' group. Meaning the user has elevated privileges but is not system admin.

I had some trouble trying to ping the firewall machine by name from my dhcp machine. At first I realized i forgot to set the netmask (/24). Afterwards it still wasn't working so I went back to double check I had the correct hostname. This is when I realized that the firewall machine is titled 'fw1-Zane' whereas all other machines are 'dhcp01-zane' or 'ad01-zane'. Naming conventions are important.

The lab went smoothly overall, the hardest part was keeping track of names and IPs.
One command I ended up learning was >cat /dev/null > ~/bash_history
This command was used to empty the .bash_history directory, although it can be used for anything. 
