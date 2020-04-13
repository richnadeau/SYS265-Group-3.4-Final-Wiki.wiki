First, change the network adapter to LAN on both w VMs on VSphere.

When powered on keep going through prompts and skip network setting for now. To set up IP, right click the network symbol on the bottom right of the screen and Open Network and Sharing Center. From there you will click on Ethernet0 2 next to connections, in the new window open properties, then double-click "Internet Protocol Version 4 Properties. Set it up to be static address with IP being 172.16.1.21, subnet being 255.255.255.0, and default gateway being 172.16.1.2. The DNS will be 172.16.1.12. 

Join the domain. To join the domain, right-click on the Windows logo and click "System". Now you can choose the "Join a Domain" button, and enter the name of the domain you want to join. For us, enter "sys.local" and join with the Administrator credentials. Make sure to restart after the successful joining!

Next, we will install some features onto Mgmt01. To do this, click Manage, and go to Add Roles and Features. Go through the wizard and in the Feature Page check off the following: Remote Server Administration Tools, Role Administration Tools, AD DS and AD LDS Tools, DHCP Server Tools, DNS Server Tools, File Services Tools. Continue through the wizard until you can select "Install". 

Now, we will add dc1 to the Servers List. To do this, go to the Server Manager, Manage, Add Servers, select DNS, in the DNS search bar type in the IP address of the server you're looking to add, click on the server and select the arrow to move the server into the list of servers you want to add. Once you hit ok, your server should be added into the Server Management. After this is added, you need to fix the authentication error that will pop up. To fix this, you need to right click on dc1-sys, which will be on the All Servers Dashboard. Manage As..., enter User Account Password. Type in sys\Administrator, and the credentials for that domain account.

Let's add the domain and normal users. Right-click on dc1, go down to Active Directory Users and Computers, click into forrest for your domain. Click users, which shows domain users. Right click to select New Users. 

