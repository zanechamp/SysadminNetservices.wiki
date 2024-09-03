In this lab I configured the firewall and windows VMs. At first I had to configure the net interfaces:
 For the firewall it needed a WAN and LAN interface
 The windows just needed LAN
The firewall involved configuring PFsense through the command-line. It was fairly straightforward since I already had the IPv4 addresses given to me. I just set the IPv4 address and then disabled DHCP. Also I made sure to set the PFSense WAN to em0 interface, and LAN to em1.

The harder part was setting up the Windows VM. First I had to add a local admin account, and then figure out how to statically assign an IP. The steps I took were to go to network settings, click on the LAN interface's properties, then scroll down to the IPv4 property and right click, then click on properties AGAIN. Then you'll be able to assign a default gateway and IPv4 address.

After I was able to access the PFSense gui on my windows VM, I walked through the setup wizard:
 Set hostname and domain (zane.local)
 Set primary dns (8.8.8.8) and then backup dns (1.1.1.1)
 The last thing is to uncheck the box that blocks private networks from entering the WAN

The only thing left in the lab was to double check my work with:
 whoami + hostname to check that I set the names correctly;
 ping -c 1 google.com to check internet access;
 and ipconfig /all to check the interfaces are correctly configured.
