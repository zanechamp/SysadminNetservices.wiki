This lab was very straightforward: make two directories each with a file. The directories have to be restricted by group, the files by user.

First I created three users and two groups using the commands:
 useradd user
 usermod -aG group user
I confirmed the group was created by opening the /etc/group file and grepping for my two group names:
 less /etc/group | grep management

Afterwards I set the group permissions for each directory:
 chown -R :group groupdirectory/
 chmod -R g+rwx groupdirectory/

Then I set the specific permissions for the file newproducts.txt:
 chown fred:management newproducts.txt
 chmod 740 newproducts.txt

*Remember that permission values go xyz where x is owner, y is group, then z is others. So for this example I gave full permission to the user Fred but only read permissions to the group management.

* Also remember:
 r - 4;
 w - 2;
 x - 1;
 so 7 is r(4) + w(2) + x(1)