First step in RockOS is setting up IPv4. I checked there was no IP address configured with >ifconfig and looking for any ipv4 address.

Using the >nmtui tool I switched the IPv4 interface to manual and then entered my ip, gateway, domain, and dns.

Afterwards, I setup a local account with elevated privileges:
 >useradd zane
 >passwd zane
 >usermod -aG wheel zane
The 'wheel' group is the same as the 'sudo' group. Meaning the user has elevated privileges but is not system admin.

