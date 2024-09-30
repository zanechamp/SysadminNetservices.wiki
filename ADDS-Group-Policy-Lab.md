![netmap](https://github.com/user-attachments/assets/d0419816-8e7c-4c34-a61a-90f06f82176d)

In 'Active Directory Users and Computers' I created the OU SYS255 with the sub OUs Accounts, Groups, Computers.
 Then I made three new users in the Accounts OU
 I made a new security group in the Groups OU.

In the SYS255 OU I made a new GPO. I then edited the security filtering to remove Authorized Users and include a newly made group custom-desktop as well as Domain Computers.



Besides the lab work itself, I'm also developing a plan for rebuilding my infrastructure. The recommended methodology is:
 Phase 1 - Setup all the machines
 Phase 2 - Setup all the services

First part of phase 1 - configure hardware
 AD and WKS need 2 cpus  and 4 RAM
 dhcp needs 1 cpu and 2gb of ram
 FW only needs 1 cpu and 1gb of RAM. FW Also needs two interfaces: LAN and WAN

I then need to statically configure the Hostname, IPs, Default Gateways, and DNS servers.
 FW/Default Gateway/DNS 10.0.5.2 fw01-zane
 DHCP 10.0.5.3 dhcp01-zane
 AD 10.0.5.5 ad01-zane
 WKS 10.0.5.100 wks01-zane

After I've assigned the Hardware, Accounts, and IPs, I can move onto services.

I first want to setup FW01:
 Using PFSense:
  WAN on em0
  LAN on em1
 For each interface we don't use DHCP or IPv6
 The upstream gateway for WAN is 10.0.17.2 (fw is the gateway for LAN)
Then from WKS connect to the PFSense GUI using FW's lan IP (10.0.5.2)
Go through the wizard and change:
 hostname, domain, DNS
 Don't block private nets
 

AD:
 Go to server manager and install the ADDS Role
 Then promote the server to domain controller and add a new forest (zane.local is a good name for simplicity)
 Then open DNS Manager and add new A and PTR records for the other LAN machines.

 In the AD DS create new users to be part of the domain. Make a regular domain user and an admin domain user.
 To make a user admin, add it to the Domain Admins group.

 Go to AD Users and Groups and make a new OU SYS255.
 With subOUs Accounts, Groups, Computers
 Drag WKS to the Computers OU and Add a new Security Group(custom-desktop) to the Groups OU.
 Then in Group Policy Management, make a new GPO for SYS255 and add the custom-desktop group. Remove Authorized Users and add Domain Computers.
 Once the GPO is created, you can right-click and edit it to set specific settings.

DHCP:
 sudo yum -y install dhcp-server
 edit /etc/dhcp/dhcpd.conf:
subnet 10.0.5.0 netmask 255.255.255.0 {
<tab>option routers 10.0.5.2;
<tab>option subnet-mask 255.255.255.0;
<tab>option domain-name "zane.local";
<tab>option domain-name-servers 10.0.5.5;
<tab>range 10.0.5.100 10.0.5.150;

Once configured, >systemctl start dhcpd; systemctl enable dhcpd

Finally add an exception to the firewall >firewall-cmd --add-service=dhcp --permanent; firewall-cmd --reload;


WKS:
 Add to zane.local domain
 Once DHCP is setup, change IP and DNS IP from static to automatic.