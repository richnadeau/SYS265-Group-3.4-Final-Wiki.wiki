First, change the network adapter to LAN on both w VMs on VSphere.

When Powered on keep going through prompts and skip network setting for now. To temporarily setup the network before we setup DHCP later on, right click the network symbol on the bottom right of the screen and Open Network and Sharing Center. From there you will click on Ethernet0 2 next to connections, in the new window open properties, then double-click "Internet Protocol Version 4 Properties. Set it up to be static address with IP being 172.16.1.80, subnet being 255.255.255.0, and default gateway being 172.16.1.2. The DNS will be 172.16.1.12. Do the same for w2 but the IP will be 172.16.1.81 for now.

On either of the workstations, we can finish configuring fw1 by going into chrome and typing in 172.16.1.2 into the URL space. The default creds are admin & pfsense, when logged in you will do the setup wizard to complete firewall config. Change hostname of fw to fw1-sys, domain to sys.local, primary DNS to 8.8.8.8, uncheck block RFC1918 Private Networks in step 4, and change the password and make note of it.

We will now be able to add these workstations to the domain (NOTE: Change workstations names before joining domain)

To join the domain, right-click on the Windows logo and click "System". Now you can choose the "Join a Domain" button, and enter the name of the domain you want to join. For us, enter "sys.local" and join with the Administrator credentials. Make sure to restart after the successful joining!