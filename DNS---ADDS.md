To start off, the lab has me setting up the Active Directory VM within the network. This involves assigning the local IP, gateway and setting the computer name. Afterwards, I doublechecked my work with >hostname and >ping champlain.edu .

The next step is to install and setup Active Directory. This was accomplished by installing the AD Domain Services Role through Server Manager. Because this was the first AD on my network I first had to create a forest (zane.local).

After setting up Active Directory I configured a DNS server on my ad01 machine. This was fairly straightforward - just accessing the DNS role through server manager and then adding an A record for the firewall and active directory machines. I then right-clicked the 'reverse lookup zone' tab and added a new zone so that I could create PTR records for both machines. I confirmed that the DNS records went through by running >nslookup 10.5.0.2; (10.5.0.2 is the ipv4 for the firewall machine).

Now that DNS and AD are setup, I still needed to join my wks01 machine to the domain. I did this through control panel in the same menu used to change the computer name. I added the local wks01 account to the 'zane' domain by supplying the credentials of the domain admin (zane.poulsen-adm).

